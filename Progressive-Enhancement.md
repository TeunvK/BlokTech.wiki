# What is Progressive Enhancement?
> Progressive enhancement is a strategy for web design that emphasizes core web page content first. This strategy then progressively adds more nuanced and technically rigorous layers of presentation and features on top of the content as the end-user’s browser/Internet connection allow. — Wikipedia  
  
It basically says that the most important content/functionality of a site comes first, and the pleasing/useful (but not necessary) stuff comes second.  
 
A few principles that PE consists of:

- Basic content and functionality should be accessible to all web browsers.
- limited, semantic markup contains all content.
- An enhanced layout is created with CSS.
- Enhanced behavior is created with unobtrusive JavaScript.
  
## Examples  
Some examples of PE that I've used in my application are 
### Font Fallbacks 
![image](https://user-images.githubusercontent.com/60609760/162849671-aaf099ae-18cb-4556-acc3-eeaff7cf3bce.png)  
Here I've defined a variable to use the font Montserrat, and in case something goes wrong with that font, it will use sans-serif.
### HTML forms
I've use quite a bit of form in my page for sending requests to the back end, this makes it so I don't need JavaScript for most of my web application.