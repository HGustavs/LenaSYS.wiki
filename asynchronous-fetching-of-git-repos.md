# Making bfs() function asynchronous

## Progress so far regarding this functionality (Including code)
In issue [#15041](https://github.com/HGustavs/LenaSYS/issues/15041) it was requested to make the fetching of github repos asynchronous and one recommendation was to check if bfs() function was the reason behind this because as it turned out it was the bfs() function that was synchronous. By observing the function carefully it was determined that what made the function synchronous was the file_get_contents() method. However, to make the function asynchronous cURL was used. Specifically curl_multi_init( ) and some other functions related to it. View the source code for a detailed description. 

```
function bfs($url, $cid, $opt) 
{
    // Different URL depending on operation
    date_default_timezone_set("Europe/Stockholm");
    if($opt == "GETCOMMIT"){
        $url = getGitHubURLCommit($url);
    }
    else{
        $url = getGitHubURL($url);
    }
    $filesToIgnore = getIndexFile($url);
    $filesVisited = array();
    $visited = array();
    $fifoQueue = array();
    array_push($fifoQueue, $url);
    setcookie("missingToken", 0, time() + (5), "/");
    global $pdoLite;
    $pdoLite = new PDO('sqlite:../../githubMetadata/metadata2.db');

	$query = $pdoLite->prepare('SELECT gitToken FROM gitRepos WHERE cid=:cid');
	$query->bindParam(':cid', $cid);

	$query->execute();
	foreach($query->fetchAll(PDO::FETCH_ASSOC) as $row){
		$token = $row['gitToken'];
	}

    $mh = curl_multi_init();
    $handles = array();

    while (!empty($fifoQueue)) {
        $currentUrl = array_shift($fifoQueue);
        $ch = curl_init($currentUrl);
        $curlOptions = array(
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_FOLLOWLOCATION => true,
            CURLOPT_USERAGENT => 'PHP',
            CURLOPT_HTTPHEADER => isset($token) ? array('Authorization: Bearer ' . $token) : [],
        );
        curl_setopt_array($ch, $curlOptions);
        curl_multi_add_handle($mh, $ch);
        $handles[$currentUrl] = $ch;
    }

    // Execute the multi-handle requests
    $active = null;
    do {
        $status = curl_multi_exec($mh, $active);
        curl_multi_select($mh);
    } while ($status === CURLM_CALL_MULTI_PERFORM || $active);

    // Process the responses
    foreach ($handles as $currentUrl => $ch) {
        $data = curl_multi_getcontent($ch);
        $httpCode = curl_getinfo($ch, CURLINFO_HTTP_CODE);
        curl_multi_remove_handle($mh, $ch);

        if ($httpCode == 200) {
            // Decodes the fetched data into JSON
            $json = json_decode($data, true);
            if($opt == "GETCOMMIT"){
                return $json['sha'];
            }
            // Loops through each item fetched in the JSON data
            if ($json) {
                foreach ($json as $item) {
                    // Checks if the fetched item is of type 'file'
                    if ($item['type'] == 'file') {
                        //If an index file has been found, check against the content of the index file
                        if ($item['name'] != ".gitignore") {
                            if ($filesToIgnore) {
                                // If the file is not part of files to ignore, resume (Index file)
                                if (!in_array($item['name'], $filesToIgnore) && !in_array($item['name'], $filesVisited)) {
                                    if ($opt == "REFRESH") {
                                        insertToMetaData($cid, $item);
                                        array_push($filesVisited,$item['name']);
                                    } else if ($opt == "DOWNLOAD") {
                                        insertToFileLink($cid, $item);
                                        insertToMetaData($cid, $item);
                                        downloadToWebserver($cid, $item);
                                        array_push($filesVisited,$item['name']);
                                    }
                                }
                                // Otherwise, fetch and download all files
                            } else {
                                if (!in_array($item['name'], $filesVisited)) {
                                    if ($opt == "REFRESH") {
                                        insertToMetaData($cid, $item);
                                        array_push($filesVisited,$item['name']);
                                    } else if ($opt == "DOWNLOAD") {
                                        insertToFileLink($cid, $item);
                                        insertToMetaData($cid, $item);
                                        downloadToWebserver($cid, $item);
                                        array_push($filesVisited,$item['name']);
                                    }
                                }
                            }
                        }
                        // Checks if the fetched item is of type 'dir'
                    } else if ($item['type'] == 'dir') {
                        if (!in_array($item['url'], $visited)) {
                            array_push($visited, $item['url']);
                            array_push($fifoQueue, $item['url']);
                        }
                    }
              }
            } else {
                //422: Unprocessable entity
                http_response_code(422);
                header('Content-type: application/json');
                $response = array(
                    'message' => "The JSON-file is invalid"
                );

                echo json_encode($response);
            }
        } else {
            // If unable to get file contents then it is logged into the specified textfile with
            // the specific http error code
            if($data === false || !$data) {
                if(strlen($token)<1)
                {
                    setcookie("missingToken", 1, time() + (5), "/");
                }
                else
                {
                    $curl = curl_init($url);
                    curl_setopt($curl, CURLOPT_USERAGENT, 'curl/7.48.0');
                    curl_setopt($curl, CURLOPT_HEADER, 0);
                    curl_setopt($curl, CURLOPT_RETURNTRANSFER, 1);
                    $response = json_decode(curl_exec($curl));
                    $http_response_code = curl_getinfo($curl, CURLINFO_HTTP_CODE);
                    $message = "\n" . date("Y-m-d H:i:s",time()) . " - Error: connection failed - Error code: ".$http_response_code."\n";
                    $file = '../../LenaSYS/log/gitErrorLog.txt';
                    
                    http_response_code($http_response_code);
                    error_log($message, 3, $file);
                }
            }
        }
    }

    // Close multi handle
    curl_multi_close($mh);
}
```

## What needs to be done in additionally to be able to implement the solution
The bfs() function however seems to miss the functionality for fetching and downloading directories from the given github URL that is provided. In order to fix this the bfs() function needs to be modified to actually fetch and download directories. Another thing to point out is that it may also be related to the function downloadToWebserver() as it also uses the file_get_contents() function. But this is uncertain. The function is below for reference.

```
function downloadToWebServer($cid, $item) 
{
    // Retrieves the contents of each individual file based on the fetched "download_url"
    $fileContents = file_get_contents($item['download_url']);
    // If unable to get file contents then it is logged into the specified textfile
    if ($fileContents === false) {
        $message = "\n" . date("Y-m-d H:i:s",time()) . " - Error: Failed to get file contents of " . $item['name'] . " from " . $item['download_url'] . "\n";
        $file = '../../LenaSYS/log/gitErrorLog.txt';
        error_log($message, 3, $file);
    }
    $path = '../../LenaSYS/courses/'. $cid . '/' . "Github" .'/' . $item['path'];
    // Creates the directory for each individual file based on the fetched "path"
    if (!file_exists((dirname($path)))) {
        mkdir(dirname($path), 0777, true);
    } 

    $content = file_put_contents($path, $fileContents);
    // If unable to get file contents then it is logged into the specified textfile
    if ($content === false) {
        $message = "\n" . date("Y-m-d H:i:s",time()) . " - Error: Failed to put " . $item['name'] . " in " . $path . "\n";
        $file = '../../LenaSYS/log/gitErrorLog.txt';
        error_log($message, 3, $file);
    }
}
```

## Small description of the purpose of the change
So far the bfs() works as follows: files are fetched and downloaded locally asynchronously from the given URL that is provided by the user. The tables gitRepos and fileLink are also populated with relevant data but are incomplete as not all files within directories are fetched and downloaded properly.

The path where the content is downloaded. C:\xampp\htdocs\LenaSYS\courses$cid\Github

![](https://github.com/HGustavs/LenaSYS/blob/master/wiki_images/inside_github_folder.png)

DB Browser (SQLite) the gitRepos table

![](https://github.com/HGustavs/LenaSYS/blob/master/wiki_images/gitRepos_table.png)

PhpMyAdmin the fileLink table

![](https://github.com/HGustavs/LenaSYS/blob/master/wiki_images/fileLink_table.png)