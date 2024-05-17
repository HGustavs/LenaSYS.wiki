# The Toast System
A toast is an in-built alert which creates a pop-up containing a message. 
Toasts can be one of four types: **success**, **error**, **warning**, **undo**, **confirm** and **default**. We can use toasts to convey a message, such as "Operation failed!" or similar. Toasts will appear in the top right corner of the page.

## The code location
The HTML/PHP/Javascript code can be found in the `toast.php` file, located in the `LenaSYS/Shared` directory. 
The CSS can be found in `style.css` and `blackTheme.css`, located in the `LenaSYS/Shared/css` directory. Toast.php also includes a link to Google Icons, which were used for the toast icons. 

## How can the code be used? 
1. To be able to use the toast system in your target php file, you must first include the `toast.php` file. 
This can be done in the following way:
`include "../Shared/toast.php";`

**OBS!** It's important to note that the path may vary from file to file, if toast is not working for you then 
you should make sure that the provided path is correct for your usage. 

Now the toast system is ready to be used. 

2. In your target javascript file, which must be linked to your target php file, you can call the toast (type, text, duration, arguments, arguments2) method. You should call this method instead of creating alerts. 

These are the parameters used by the toast() method:

**Type** is the type of toast message **(string)**.
 * Type should be a string containing either **"error", "warning", "success", "undo" or "confirm"**.
 * All other values will create a **default** toast without a type.

**Text** is the text that the toast method should contain **(string)**.

**Duration** is the duration the toast message should appear for, expressed in seconds **(integer)**.
 * If the duration is left as null or zero, then the toast will not have a timer.

**Arguments1** and **Arguments2** **(both string)** are used to pass through arguments, such as calling functions or similar, to be used in functional parts of toasts like buttons. These arguments are only used for the "confirm" and "undo" toast buttons.
* When passing functions through, they should be passed through as string. Check example code below.
* Arguments can be left as NULL if not needed or when using other toast types.

## An example usage
For example, you can include the toast system in sectioned.php like this:

```php
<?php
    session_start();
    . . .
    include "../Shared/toast.php";
    . . .
    pdoConnect();
?>
```
Then we can use the toast() method like this in `sectioned.js`:

`toast("success", "Hello world!", 6);`

When opening up `sectioned.php` in a web browser, it should look something like this in the top right corner:

![Skärmavbild 2024-04-23 kl  10 25 30](https://github.com/HGustavs/LenaSYS/assets/129263915/3606ae7a-8046-432f-8562-180d1ba96bb1)

***

Toasts can also be stacked. 

For example, we can do this in `sectioned.js`:

```javascript
toast("success", "Hello world!", 6);

toast("warning", "You are not permitted to do that.", 12);

toast("error", "Operation failed! Something went horribly wrong...", 8);

toast("confirm", "Are you sure you want to do that?", 0, "arguments1()", "arguments2()");

toast("undo", "Do you have regrets?", 0, "arguments1()");

toast("", "I'm not sure what type this toast should be.... Hmmm...", 10);
```

After this, `sectioned.js` should look like this until the toasts fade away:

![image](https://github.com/HGustavs/LenaSYS/assets/129257945/b6b452f2-95c5-4162-9097-663bb2cb360b)
