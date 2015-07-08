# Things to know about wkhtmltopdf and their influence in Qweb reports

http://blog.gluga.com/2012/05/wkhtmltopdf-font-and-sizing-issues.html

Some excerpts:
> The fix for this is to set a constant fixed width to your HTML page container with CSS.

(...)
> You may also want to us the flag --disable-smart-shrinking which disables "the intelligent shrinking strategy used by WebKit that makes the pixel/dpi ratio none constant".

(...)
> Another got-cha is that the WebKit engine used seems to be picky with the font-family CSS setting. Namely, it seems to only accept a font-family with a single entry, e.g.
```CSS
body {
  font-family: "serif";
}
```
>If you try and list multiple families separated by commas, they'll be ignored.