#homework1 html5
By reading the given source, I learned many concepts and useful codes and applied to my homework. 
##1. The difference between the content in head and in body
Head: something shows on the tab --(meta) tag
Metadata is data (information) about data.
The <meta> tag provides metadata about the HTML document. Metadata will not be displayed on the page, but will be machine passable. Meta elements are typically used to specify page description, keywords, author of the document, last modified, and other metadata.The metadata can be used by browsers (how to display content or reload page), search engines (keywords), or other web services.
Body: something shows on the web 
##2.Layout 
*Useful codes

1.pre defines preformatted text.

2.hr  a thematic break, good way to separate context

3.br change a line

4.(ul style="list-style-type:none")no order, without any square or point. Default：point
   (or) order, with number

*Structure: header, nav, article, section, aside, and footer elements.
![](http://learn.shayhowe.com/assets/images/courses/html-css/getting-to-know-html/building-structure.png)
*(div) function and the meaning of padding, margin and border.
http://learn.shayhowe.com/assets/images/courses/html-css/opening-the-box-model/box-model.png
*Table -- a good way to organize the layout

Tables are defined with the (table) tag.
Tables are divided into table rows with the (tr) tag.
Table rows are divided into table data with the (td) tag.
A table row can also be divided into table headings with the (th) tag.

##3.Style 
 I c
an use style function to define the position, color, size, font,etc of the text and image. 
What I used in my HW

 (h1 style="font-family:Chalkduster;color:white;text-align:center;font-size:60px;"
		
    /h1)
Besides using the color names, RGB color values can be specified using this formula: rgb(red, green, blue), and hexadecimal color values in the form: #RRGGBB, where RR (red), GG (green) and BB (blue) are hexadecimal values between 00 and FF (same as decimal 0-255).

##4.video
 use the (video) element, src:source from, type


#homework2 CSS
**Specify:**
When the code declares after another, the later one will overrule the former.
So use id="A" in html5, #A{} in CSS(id sector).  The higher the specificity weight of a selector, the more superiority the selector is given when a styling conflict occurs.

**Combining:** all elements in A except for one element called b
html: div class="A"/ p class ="b"    css:.A p{}/.A P.b{}

**Character**
* animation: name(keyframe name) duration(in seoncds) timing-function(velocity) delay iteration-count direction(reverse or return);
* background:
background-color
background-position
background-size
background-repeat(value 3)
background-origin
background-clip(the area where the picture draws up)
background-attachment (fixed to floating)
background-image
* broder:
border-width
border-style
border-color
border-bottom/left/right/top
border-image