# White Noise Image Generator

## Table of Contents

 * [Demo](#demo)
 * [Explanation](#explanation)
 * [Live Version](#live-version)
 * [Compatibility](#compatibility)
 * [Testing](#testing) 
 * [File Descriptions](#file-descriptions)
 * [Technologies](#technologies)
 * [Validation](#validation)
 
## Demo

![Demo](https://raw.githubusercontent.com/Robson/White-Noise-Image-Generator/master/Demo.gif)

## Explanation

An interactive webpage for generating images that simulate white noise. 

Enable **Sparse output** to leave alternate rows and columns white, starting with the first row and column. The image dimensions stay the same.

## Live Version

https://robson.plus/white-noise-image-generator/

## Compatibility

The output for this project is designed for desktop and mobile.

| Platform | OS      | Browser          | Version | Status  |
| :------- | :------ | :--------------- | :------ | :------ |
| Desktop  | Windows | Firefox          | 85      | Working |
| Desktop  | Windows | Opera            | 74      | Working |
| Desktop  | Windows | Chrome           | 88      | Working |
| Desktop  | Windows | Edge             | 88      | Working |
| Mobile   | Android | Chrome           | 85      | Working |

Last tested on 21st February 2021.

## Testing

To run this on your computer:
 * [Download the repository](https://github.com/Robson/White-Noise-Image-Generator/archive/master.zip).
 * Unzip anywhere.
 * Open *index.html* in your browser.

To check sparse output, set **Columns** to 9, **Rows** to 7 and **Colours** to *Custom (2 Colours)*. Set both colours to black. With **Sparse output** checked, click **Generate**. You should see four black squares in each of rows 2, 4 and 6, in columns 2, 4, 6 and 8. Uncheck the option and generate again. The entire image should be black and the same size.

## File Descriptions

### index.html + page.js + style.css

These are the only required files to get this working.

This consists of the webpage, the JavaScript to power the page and the formatting to style the page.
 
## Technologies

This is built using:
 * HTML
 * CSS
 * JavaScript
   * <a href="https://github.com/d3/d3">D3.js</a>

## Validation
   
<a href="https://validator.w3.org/nu/?doc=https%3A%2F%2Frobson.plus%2Fwhite-noise-image-generator%2F"><img src="https://www.w3.org/Icons/valid-html401-blue" alt="Valid HTML" /></a>

<a href="https://jigsaw.w3.org/css-validator/validator?uri=https%3A%2F%2Frobson.plus%2Fwhite-noise-image-generator%2Fstyle.css&profile=css3svg&usermedium=all&warning=1&vextwarning=&lang=en"><img src="https://jigsaw.w3.org/css-validator/images/vcss-blue" alt="Valid CSS" /></a>   	    

[![X](https://www.codefactor.io/repository/github/robson/White-Noise-Image-Generator/badge?style=flat-square)](https://www.codefactor.io/repository/github/robson/White-Noise-Image-Generator)
