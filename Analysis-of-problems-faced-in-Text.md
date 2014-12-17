<br>
The text is a sentence consisting of set of words connected with alphabets. The text in web-pages are classified into:-
1. Font-Type [bold][italics][underlined]<br>
2. Font-size<br>
3. Font-Family<br>
4. Font-Color<br>
5. Font-highlight-color<br>
6. Font-Animation/Graphics<br>
</p>
<br>
<b>Analyzing issues faced in Text:-</b>
<p>
The text rendering follows the following strategies such as,<br>
1. "Rasterization", where the alphabetical characters are designed as abstract drawings. <br>
2. "Black and White Rendering", which is referred as bi-level rendering, though individual pixels may be blurred or not seen at times.<br>
3. Grayscale rendering, where <a href="http://geekresearchlab.net/mtechproject/index.php?controller=post&action=view&id_post=87">anti-aliasing</a> is used to improve this rendering strategy.<br>
4. Sub-pixel rendering, where an highlighted pixel is rendered instead of a whole text pixel.
</p>
<p>The rendering issues causes in the unicode area, where it results blank after timeout in-case if fails to load. The delay occurs depending upon the fonts. The issue is common in graphical/animated fonts. Though, there are improvements, yet it is not enough.
</p>