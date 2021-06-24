### WEEK3

CSS(Cascading Style Sheets)is the language we use to style a Web page that describes how HTML elements are to be displayed on screen, paper, or in other media and saves a lot of work. It can control the layout of multiple web pages all at once External stylesheets are stored in CSS files

https://www.w3schools.com/css/selector.gif
```html
<!DOCTYPE html>
<html>
<head>
<style>
p {
  color: red;
  text-align: center;
} 
</style>
</head>
<body>

<p>Hello World!</p>
<p>These paragraphs are styled with CSS.</p>
<p>p is a selector in CSS (it points to the HTML element you want to style: <p>).<br>
color is a property, and red is the property value<br>
text-align is a property, and center is the property value</p>
<p>Selector<br>
#id<br>	
.class<br>
element.class<br>
*<br>
element<br>
element,element,......<br>	
</p>
/* This is a single-line comment */
<p>A CSS comment is placed inside the <style> element, and starts with /* and ends with */</p>
<p>For colors CSS has the same way with HTML</p>
<p>For the background colors we can add it same as in HTML inside of the style.</p>
<p>border styles and outline styles</p>
<p>dotted - Defines a dotted border<br>
dashed - Defines a dashed border<br>
solid - Defines a solid border<br>
double - Defines a double border<br>
groove - Defines a 3D grooved border. The effect depends on the border-color value<br>
ridge - Defines a 3D ridged border. The effect depends on the border-color value<br>
inset - Defines a 3D inset border. The effect depends on the border-color value<br>
outset - Defines a 3D outset border. The effect depends on the border-color value<br>
none - Defines no border<br>
hidden - Defines a hidden border<br>
</p>
<style>
p.dotted {border-style: dotted;}
p.dashed {border-style: dashed;}
p.solid {border-style: solid;}
p.double {border-style: double;}
p.groove {border-style: groove;}
p.ridge {border-style: ridge;}
p.inset {border-style: inset;}
p.outset {border-style: outset;}
p.none {border-style: none;}
p.hidden {border-style: hidden;}
p.mix {border-style: dotted dashed solid double;}
</style>
<p class="dotted">A dotted border.</p>
<p class="dashed">A dashed border.</p>
<p class="solid">A solid border.</p>
<p class="double">A double border.</p>
<p class="groove">A groove border.</p>
<p class="ridge">A ridge border.</p>
<p class="inset">An inset border.</p>
<p class="outset">An outset border.</p>
<p class="none">No border.</p>
<p class="hidden">A hidden border.</p>
<p class="mix">A mixed border.</p>

<p>margins</p>
<p>
If the margin property has four values:

margin: 25px 50px 75px 100px;<br>
top margin is 25px<br>
right margin is 50px<br>
bottom margin is 75px<br>
left margin is 100px<br>

If the margin property has three values:
margin: 25px 50px 75px;<br>
top margin is 25px<br>
right and left margins are 50px<br>
bottom margin is 75px<br>

If the margin property has two values:
margin: 25px 50px;<br>
top and bottom margins are 25px<br>
right and left margins are 50px<br>

If the margin property has one values:
margin: 25px;<br>
all four margins are 25px<br>

we can use the auto and inherit mode for the margin.
</p>
<p>padding</p>
<p>
If the padding property has four values:<br>

padding: 25px 50px 75px 100px;<br>
top padding is 25px<br>
right padding is 50px<br>
bottom padding is 75px<br>
left padding is 100px<br>

If the padding property has three values:<br>

padding: 25px 50px 75px;<br>
top padding is 25px<br>
right and left paddings are 50px<br>
bottom padding is 75px<br>

If the padding property has two values:<br>

padding: 25px 50px;<br>
top and bottom paddings are 25px<br>
right and left paddings are 50px<br>

If the padding property has one value:<br>

padding: 25px;<br>
all four paddings are 25px<br>

we can add width element for padding too
</p>

<p>height and width values</p>
<p>The height and width properties may have the following values:<br>

auto - This is default. The browser calculates the height and width<br>
length - Defines the height/width in px, cm etc.<br>
% - Defines the height/width in percent of the containing block<br>
initial - Sets the height/width to its default value<br>
inherit - The height/width will be inherited from its parent value<br></p>

<p>CSS box model</p>
<p>Content - The content of the box, where text and images appear<br>
Padding - Clears an area around the content. The padding is transparent<br>
Border - A border that goes around the padding and content<br>
Margin - Clears an area outside the border. The margin is transparent<br></p>

<p>CSS Combinators</p>
<p>There are four different combinators in CSS:<br>

descendant selector (space)<br>
child selector (>)<br>
adjacent sibling selector (+)<br>
general sibling selector (~)<br>
</p>

</body>
</html>
```
https://www.w3schools.com/css/css_intro.asp <br>
https://www.w3schools.com/css/css_syntax.asp <br>
https://www.w3schools.com/css/css_selectors.asp <br>
https://www.w3schools.com/css/css_howto.asp <br>
https://www.w3schools.com/css/css_comments.asp <br>
https://www.w3schools.com/css/css_colors.asp <br>
https://www.w3schools.com/css/css_background.asp <br>
https://www.w3schools.com/css/css_website_layout.asp <br>
https://www.w3schools.com/css/css_border.asp <br>
https://www.w3schools.com/css/css_margin.asp <br>
https://www.w3schools.com/css/css_padding.asp <br>
https://www.w3schools.com/css/css_dimension.asp <br>
https://www.w3schools.com/css/css_boxmodel.asp <br>
https://www.w3schools.com/css/css_outline.asp <br>
https://www.w3schools.com/css/css_font.asp <br>
https://www.w3schools.com/css/css_icons.asp <br>
https://www.w3schools.com/css/css_link.asp <br>
https://www.w3schools.com/css/css_list.asp <br>
https://www.w3schools.com/css/css_table.asp <br>
https://www.w3schools.com/css/css_display_visibility.asp <br>
https://www.w3schools.com/css/css_max-width.asp <br>
https://www.w3schools.com/css/css_positioning.asp <br>
https://www.w3schools.com/css/css_overflow.asp <br>
https://www.w3schools.com/css/css_combinators.asp <br>

source: w3schools