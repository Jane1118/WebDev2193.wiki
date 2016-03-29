##0125
Web !== Internet 

IP (address)
LAN (Local Area Network)
DNS DOMAIN Name System (human readable name for IP)
TCP (Transmission Control Protocol) the way to contactSending message over the system 
- SMTP -->html <head>
- FTP
- HTTP

Important to test browser --> the way people gonna use for 

language of Web
- HTML (what is on the page, where, how large, color, structure)
- CSS (describe the page, style the page )
- Java

Web Standards Committee (framework)

UX (User Experience)
- Responsive 
- UI (User Interface)
- IA(Information Architecture) most needed info, organize the info
- Visual Design 

Web  Display 
- Etsy handmade

##0127

Server(Back-end) VS Client (Front-end/HTML/CSS)
both have IP, and Client request info from Server, Server can have database to update 
HTML: 
<html> opening tag
  <HEAD> users cannot see, title
  </HEAD>
  <BODY>
   elements 
   attributes -->link 
href http reference
  </BODY>
</html> closing tag, to respond to the opening 

##0208
JEPG:fit for many colors  
PNG:A= alpha channel -->Best for icons, logos, or when you need to use transparency.  
GIF: not too many colors, animation small size, video formats (MPEG / WEBM) have better compression.  
SVG:Vector-->animation(path)   
**Everything** is copyrighted.  
Sources:Flickr advanced search  /  freevectorfinder.com / iconfinder.com  /  thenounproject.com  
picture tag:Container for Responsive Images andBrowser loads the image that best fits the screen size. Using many sources to fit in the different sizes.
##0210
**Selector Types:**  
Universal: *  
Element / Tag Name: li  
Class: .class-name  
Pseuo-Element: a:hover, li:first-child, li:before  
Pseudo-class: .class-name:hover   
ID: #id-name 
Child (direct descendant): li > a    
Descendant (any child): li a
**Grid**  
12 columns (3/4)  
Header - Main content/ siderbar  
Nesting: boxes insider other boxes  
**Css: display:** 
block：div, h1/h6,p
inline(内联的):span, a, img  
Float
Clear  
Overflow  
padding has the same background, but margin does not.

##0321
Document (DOM:JS-->MODEL)-->html-->HEAD & BODY-->DIV
Document is an object in JS. 
Eg, Jason is an object.
*Properties* (Name: Jason, Age:30) *Methods*: getOlder() age=age+1  *Events(driven, trigger methods)*: wake up 
getElementById: search the element by ID
save them: Put them in variable--> var myVar; var myVar = "hello world"; 输入myVar， 出现"hello world"

* 20.0 (floating number)/= 20
3 Basic Data types: string (text, does not matter by using "" or '') numbers(myVar = myVar +"" --> myVar += "", ++, --) Booleans(True/False)
Elts [0] number them 
length 有几个， [0] 0 position,第一个
arr.push("X") 加上X
arr.pop()清除？

##0323
&&, !, ||=or    
*Event*
function myFunc(){
alert("")-->means the other function 
} 

##0328
1、 the scope of variable, only can access under the function (), local variabl, ue, 
outside the function(), global variable,  global var default 
2、e.stopPropagation; stop things. 
3、Var obj = {“name”: "JJ", "age":"30", "getOlder": function(){this.age++;}}
这里变量就是 obj.name. obj.age， function是 obj.getOlder
在{}里用 ;-->Syntaxerror!!!using comma, last one, no comma. this 这里就是obj. = obj.age++
4、var flavor = [{}{}{}] array about objects, can do the *for loop* 
{"name":"A","allergies":["dairy", "nuts"]}，{},{}
建一个 var flavorContainer = document.getElementById('flavors');(html 中建一个main id="flavors")就不用everytime for loop
.join(', ')表示连个用， 连接

flavors.Container.appendChild(i) or document.body.appendChild(li);把这个element添加到body去
5、search <input type="" >
6. JQuery, using $('#flavors') to replace the getElementById('flavors'), using append instead of appendChild 
  search: "keyup"
 $('#search').on（{'keyup'}, blur function）
