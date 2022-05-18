# Color Schemes
Following is only color schemes for codeviewer. To see the the color schemes for LenaSYS in general see https://github.com/HGustavs/LenaSYS/wiki/Light-Dark-Mode-Color-Themes.

Below is the currently implemented color schemes for both light mode (left png) and dark mode (right png). If there are no marks on the png on the right it means that there are no differences compared to the light theme.

## Background
> | theme | `icons` | `.box`  | `.codeborder` | `header` | `.buttonmenu2` |   
> | ------| --------| --------| --------------| ---------| ---------------|
> | light | #FFFFFF | #F2F2F2 | #614875       | #614875  | #464646        |
> | dark  |         | #121212 |               |          |                |
![backgrounds](https://user-images.githubusercontent.com/81631818/168992651-12b1f5d0-5423-4700-b028-a9e3ad831752.png)

## Constant elements
> | theme | `line numbers` | `icons`                       |
> | ------| ---------------| ------------------------------|
> | light | #D8D8D8        | #FFFFFF                       |
> | dark  |                |                               |
> |       |                | color is set in the .svg file |
![constants](https://user-images.githubusercontent.com/81631818/168992708-5cdb990f-571e-44d3-a5c6-a23ab435f737.png)

## HTML tags
> | theme | `<script>` | `<link>` | `<html>` | `<header>` | `attribute values` | `<title>` | `<body>` | `<h1>`   | `p`     |    
> | ------| -----------| ---------| ---------| -----------| -------------------| ----------| ---------|----------|---------|
> | light | #FF8000    | #0000FF  | #FF0000  | #FF1493    | #0033BB            | #008000   | #941535  | #9932CC  | #A3A300 |
> | dark  |            |          |          |            |                    |           |          |          |         |
![html-tags](https://user-images.githubusercontent.com/81631818/168992753-cf563c25-a001-42fe-9158-5c24960addab.png)

## States
> | theme | `.impono` | `.impo`               | `.normtext:hover` | `.html .hi` / `.hi:hover`                                               |  
> | ------| ----------| ----------------------| ------------------| ------------------------------------------------------------------------|
> | light | #9569BD   | rgba(186,96,255,0.09) | #rgba(0,0,0,0.1)  | #9569BD                                                                 |
> | dark  |           |                       |                   |                                                                         |
> |       |           |                       |                   | class `html`is added in method `highlightHtml()`in file `codeviewer.js` |
![states](https://user-images.githubusercontent.com/81631818/168992781-1b9563ba-ebdd-4741-95b9-b13ec803a903.png)




# Mock-up for CodeViewer in dark mode. 
<img width="720" alt="correct" src="https://user-images.githubusercontent.com/81618770/165704031-9d8d2bcf-fa22-4114-b2c3-2a23933601fb.png"> <br> Reference issue: https://github.com/HGustavs/LenaSYS/issues/11449. 

We want to use Material Design because it´s a design system that can give us the combined principles of good design with technical and scientific innovation. It can be said that it is a set of guidelines for how we interact with our devices or products, in this case Lenayss CodeViewer. Material Design focuses on the design rather than technology. 

## Dark Mode:
Using a dark theme will extend over a larger area of the screen. It is designed to be a supplemental mode to a default (or light) theme. What dark mode does is reduce the brightness emitted by device screens. There are many benefits to having dark mode, one of which is that it helps users' ergonomics by reducing the strain on the eyes, it also adapts the brightness to current lighting conditions and it facilitates screen use in dark environments. When darkmode is used, you will save battery.

## Mockup changes: 

* We can see that the background (which is the primary color) is darker and uses the color #121212. Material design suggests not having a completely black background.

* I would say that there are two types of navigation bars. The first one contains overall Lenasys (the purple one), which is the primary color. And the second navigation bar contains more control over CodeViewer. Here we use a slightly grayer color from the black color. It uses a color on #464646. This is a slightly lighter gray because the customer wanted to see the contrast better. 

* We can see that the HTML and Head and Style tags use different colors. It uses different colors because it is easier to read. Before it used a much stronger color which does not agree with Material design. Now it change according to Material design particularly in dark mode, as it is recommended to use lighter tones (200-50). Now 200-tones were chosen in both colors. (red - #ef9a9a, blue - #90caf9). This makes it more friendly to the eyes.

* The choice of the description text should have a color of #ffffff (white), that is the standard. White is a strong color for a dark background, so Google Material design recommends using a slightly darker white, to fix this you should be using an opacity of 87%. The icons should also be white.

* The background for the example in the description uses a background that has an overlay of 5% from the original “dark gray”. 


* The font uses Roboto. Which have been the standards of Lenses sens always. 

(OBS, I know that the number in the right Template (HTML) does not match with code.) <br>
*NOTE.* Why the “preview” view has a white background is because it is fetched from a different webpage (external source).

#### *If you want to read more about Material design:*
- WCAG AA standard - https://www.w3.org/WAI/standards-guidelines/wcag/
- Material design - https://material.io/ 
- Material design, Dark mode- https://material.io/design/color/dark-theme.html  
- Material design, Color system - https://material.io/design/color/the-color-system.html 
- Material design, Color use - https://material.io/design/color/color-usage.html
- Material design, Elevation (Overlay on a surface) https://material.io/design/color/dark-theme.html#properties
- Saturated colors vs desaturated colors - https://helpx.adobe.com/photoshop-elements/key-concepts/saturation-desaturation.html 
- Material design Color tool - https://material.io/resources/color/#!/?view.left=1&view.right=0&primary.color=EEEEEE&secondary.color=E0E0E0 
