
##LL1. The difference between the content in head and in body
Head: something shows on the tab --(meta) tag
Metadata is data (information) about data.
The <meta> tag provides metadata about the HTML document. Metadata will not be displayed on the page, but will be machine passable. Meta elements are typically used to specify page description, keywords, author of the document, last modified, and other metadata.The metadata can be used by browsers (how to display content or reload page), search engines (keywords), or other web services.
Body: something shows on the web 
HTML Elements: http://www.w3schools.com/html/html_elements.asp

##LL2.Layout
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
Although we can achieve pretty nice layouts with HTML tables, but tables weren't really designed as a layout tool. Tables are more suited to presenting tabular data.
So, another popular way is to use  <div> element,  a block level element used for grouping HTML elements. While the <div> tag is a block-level element, the HTML <span> element is used for grouping elements at an inline level.
     http://www.tutorialspoint.com/html/html_layouts.htm








##LL3 connection with HTML and CSS
 I can use style function to define the position, color, size, font,etc of the text and image. 
What I used in my HW1
 (h1 style="font-family:Chalkduster;color:white;text-align:center;font-size:60px;"	
    /h1)
Besides using the color names, RGB color values can be specified using this formula: rgb(red, green, blue), and hexadecimal color values in the form: #RRGGBB, where RR (red), GG (green) and BB (blue) are hexadecimal values between 00 and FF (same as decimal 0-255).
But we can use css to edit all the style elements of web, and transition property is really interesting since it can show some cool animation and effects.
http://www.w3schools.com/css/default.asp
**Specify:**
When the code declares after another, the later one will overrule the former.
So use id="A" in html5, #A{} in CSS(id sector).  The higher the specificity weight of a selector, the more superiority the selector is given when a styling conflict occurs.

**Combining:** all elements in A except for one element called b
html: div class="A"/ p class ="b"    css:.A p{}/.A P.b{}

**Character**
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

##LL4.Transition and transform by CSS
http://www.w3schools.com/cssref/css3_pr_transform.asp
The transform property applies a 2D or 3D transformation to an element. This property allows users to rotate, scale, move, skew, etc., elements, leading to a very interesting animation. Notice: they have different functions for different browser supports. In general, using all functions can avoid errors due to different browsers.
      Syntax: transform: none|transform-functions|initial|inherit; 
For instance,
translateX(x)	Defines a translation, using only the value for the X-axis	
translateY(y)	Defines a translation, using only the value for the Y-axis	
translateZ(z)	Defines a 3D translation, using only the value for the Z-axis		
rotate(angle)	Defines a 2D rotation, the angle is specified in the parameter
rotate3d(x,y,z,angle)	Defines a 3D rotation	
rotateX(angle)	Defines a 3D rotation along the X-axis	
rotateY(angle)	Defines a 3D rotation along the Y-axis	
rotateZ(angle)	Defines a 3D rotation along the Z-axis	
The following is popular to use combined with making cool button. 
skew(x-angle,y-angle)	Defines a 2D skew transformation along the X- and the Y-axis	
skewX(angle)	Defines a 2D skew transformation along the X-axis	
skewY(angle)	Defines a 2D skew transformation along the Y-axis	
http://codepen.io/jcoulterdesign/pen/xVJWvz
These transition properties allow elements to change values over a specified duration, animating the property changes, rather than having them occur immediately.
https://css-tricks.com/almanac/properties/t/transition/


##LL5 How to use @media 
http://www.w3schools.com/cssref/css3_pr_mediaquery.asp
Using @media to define different style rules for different media types/devices, which can help to solve the problems occured due to the change of view port. It can be used to check many things, such as: width and height of the viewport or width and height of the device. It is good for containe  to limit the mix weight or height to avoid the change in position of sections.
I used the nth-child(n)  to try to select more than one parts which have something in common to define the same charater to them only using one function. The :nth-child(n) selector matches every element that is the nth child, regardless of type, of its parent. n can be a number, a keyword, or a formula. I use n=2 to make the every second picture to float right to make two columns. But I met some problems. When I zoom in or out the web in a brower, it will misaliagn. I tried to use @media to solve it, but it didn't work. So it mignt not due to this? Also, you can use, nth-child (odd)/nth-child(even). Or using a formula (an + b), and  a represents a cycle size, n is a counter (starts at 0), and b is an offset value, just Arithmetic progression！  It is  much more conveninet to use when seperating different orders, like 3th, 8th, 13th, 18th, not only odd and even.
Using transition funtion to realize animation! It was super cool!! Transitions allows you to change property values smoothly (from one value to another), over a given duration. To create a transition effect, you must specify two things: the property you want to add an effect to and the duration of the effect. If the duration part is not specified, the transition will have no effect, a sudden change, because the default value is 0. 

##LL6 Cross fading multiple images 
http://css3.bradshawenterprises.com/cfimg/

Instead of Javascript to toggel class with a delay, I realized the effect of cross fading multiple images in my home page by easy CSS @keyframes Rule.  First, insert images abosolutely positioned on top of each other and define them by id. Secondly, use CSS keyframes to define them with different states, one with top image transparent, one with bottom imageopaque.The @keyframes Rule specifies the animation that  is created by gradually changing from one set of CSS styles to another. When the style change will happen can be specified  in percent, or with the keywords "from" and "to", which is the same as 0% (from, start) and 100% (to, end).  
So, based on the number of images, the presenationa time and the duration for cross fading, I calculated the keyframes betweem 0% and 100%. The opacity for 0%, 100% and the first keyframe after 0 should be 1, which accounts for the transition time. And the opacity for the rest keyframes should be 0, which  accounts for the persentation time.  Due to many images locates in the same positon and uses the same rule, setting different time for delay can realize the effect by using animation-delay. And for many images, using nth-of-type (n) to define them is much easier than naming them with different classes.  But, there exits a problem that will not occur by using Javascript: it is not seamless. Due to there is no image after the last one, the next round will transform from blank (opacity:1) to the image. @-webkit-keyframes is used for Chrome, Safari, Opera and @keyframes is for  Standard syntax.
  In addition, @keyframes Rule can realize the movement or other charater changing, such as color changing  of objects.



##LL7 getElementById & window
http://www.w3schools.com/js/js_intro.asp
To change the content by using easy JavaScript with click
In CSS, we can realize the change of the content with display none or not, or keyframe to define its different status in different time point. However with JavaScript, it will be easier to do that, particularly, on many parts of content in html. 
For instance, the most useful  getElement ById & innerHTML

    <h1>Click button to get the answer</h1>
     <p id="question">Are Jane a genius?</p>
     <button type="button"
         onclick="document.getElementById('question').innerHTML = ''Of course!!">
          Click Me!</button>
      
Also, it can be applied to the change of font or style instead of CSS hover, active, because JavaScript functions as changing CSS, the html style. For instance, 

      <h1>Are Jane a genius?</h1>
     <p id="strong">Of course!!</p>
      <button type="button" onclick="myFunction()">Click Me!</button>
       <script>
       function myFunction() {
      var x = document.getElementById("strong");
      x.style.fontSize = "30px";
     x.style.fontFamily = "Herculanum"
     x.style.color = "#f2a4a";
     }
      </script>

Notice, you need to assign a variable x to put instructions on it.  And differing from CSS coding by font-family, we use fontFamily, capitalise the first letter of the second word instead of using dash.

Another interesting but easy thing to do with JavaScript is to use a box window to display something. For instance, 

          <h1>My Web</h1>
            <script>
         window.alert("welcome");
          </script>

It was super easy to get window popup!!


##LL8: Document.querySelectorAll()&Document.querySelector()

The querySelectorAll() method returns a collection of an element's child elements that match a specified CSS selectors, and it was used in my calcualtor homework to collect all elements with a certain class and made function on them. It can used as a static NodeList object that means a collection of nodes and changes in the DOM has no effect in the collection.         These nodes can be accessed by index numbers, starting from 0.
The querySelector() method returns the first element within the document that matches the specified group of selectors.
      In my homework, the querySelectorAll() method was accessed with for loop
       var keys = document.querySelectorAll('#calculator span');
for(var i = 0; i < keys.length; i++) {
keys[i].addEventListener('click', keysClicked);
}
And when I wanted to build the output variable that was my first div in my html, I used query.Selector()
      function keysClicked(e){
var outputElt = document.querySelector('.output');
...
}
    Thus, we can use the length property of the NodeList object to determine the number of child nodes that matches the specified selector, then we can loop through all nodes.
https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelectorAll
Document.querySelectorAll()
Returns a list of the elements within the document (using depth-first pre-order traversal of the document's nodes) that match the specified group of selectors. The object returned is a NodeList.
https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector
Document.querySelector()
Returns the first element within the document (using depth-first pre-order traversal of the document's nodes|by first element in document markup and iterating through sequential nodes by order of amount of child nodes) that matches the specified group of selectors.


##LL9: Install a jQuery plugin
http://www.tutorialspoint.com/jquery/jquery-plugins.html

Using jQuery plugin is a good way of learning a magic of JavaScript for beginners and relatively easy to learn. In addition to download the plugin and understand README, the first step is to load jQuery Library with geogle server and put it in <header> as we learned in class. And then, put the download files into corresponding folders, that is, put .js to js folders and .css to CSS folders. Also, just like linking to the regular .css stylesheet or javaScript, link to these files in <header> with your own .css file first in line to override parts of the pre-set from the plugin. Next, write according HTML and js based on the jQuery plugin documentation instructions to initialize the plugin. For example, Magnific Popup, a responsive lightbox & dialog script with focus on performanc with any device. http://dimsemenov.com/plugins/magnific-popup/documentation.html
It instrcuts you from getting the files from Github repo to initializing popup by three ways: build an HTML element, build a group of childerns of one parent, build the "item" option whose value can be a single object or an array of objetcs. In general, it basically has two parts: the $(window).load and $(document).ready, and then the call to activate the plugin. In addition, users can make changes to default setting to the configurable JS options,make changes. For instance, https://www.woothemes.com/flexslider/
Once the plugin is up and works, we can make some stylistic changes by writing CSS. Instead of revising the original one, overwriting the changes by writing you own classes in your .css file is better.
Grid Plugin: http://gridster.net/#demos
Scroll: http://alvarotrigo.com/multiScroll/#first
multiscroll.js - split multi-scrolling pages plugin
multiscroll plugin by Alvaro Trigo. Create divided multi-scrolling pages with two splited vertical layouts or panels.
Lighter slideshow: http://austenpayan.github.io/skippr/
Typeahead: http://twitter.github.io/typeahead.js/
jQuery: http://plugins.jquery.com/tag/animation/page/3/


##LL 10: Use Array filter() Method to help search
Syntax
array.filter(function(currentValue,index,arr), thisValue)
Inside, function(currentValue, index,arr) refers to requiring a function to be run for each element in the array. The index and arr are optional arguement, referring the array index and array object, respectively.
For example,
var ages = [32, 33, 16, 40];
function checkAdult(age) {
return age >= 18;
}
function myFunction() {
document.getElementById("demo").innerHTML = ages.filter(checkAdult);
}
The result will be numbers that are larger than 18, that is, 32, 33, 40.    

We can use jQuery with filter,hidden or moveup/down to help us realize searching and filtering.
Syntax
$(selector).filter(criteria,function(index))
http://api.jquery.com/filter/
.filter() | jQuery API Documentation
jQuery: The Write Less, Do More, JavaScript Library
For example to filter color:
$('div').filter('.'+color).slideDown();
$('div').filter(':not(.'+color+')').slideUp();
http://codepen.io/mburnette/pen/asgmt

