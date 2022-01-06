# Third Party Runtime Libraries

Full page content is analyzed and isolated by means of the [Mozilla Readability Library](https://github.com/mozilla/readability). The version in this project is modified for linting and exported as an es6 module. One change was made from using `innerHTML` to using `DOMParser` for security. No other changes have been made to the library logic.