# What is Progressive Enhancement?
> Progressive enhancement is a strategy for web design that emphasizes core web page content first. This strategy then progressively adds more nuanced and technically rigorous layers of presentation and features on top of the content as the end-user’s browser/Internet connection allow. — Wikipedia  
  
It basically says that the most important content/functionality of a site comes first, and the pleasing/useful (but not necessary) stuff comes second.  
 
A few principles that PE consists of:

- Basic content and functionality should be accessible to all web browsers.
- limited, semantic markup contains all content.
- An enhanced layout is created with CSS.
- Enhanced behavior is created with unobtrusive JavaScript.

Progressive enhancement is not graceful degradation!
While progressive enhancement is designing with the minimal functionality in mind, graceful degradation is stripping stuff away to make sure it works on older browsers. A good image I have found that explains those 2 points:  

![Graceful degradation](https://user-images.githubusercontent.com/60609760/162901989-3130cc7a-7271-4a67-a06e-3f3cac7de0a7.png)
![Progressive enhancement](https://user-images.githubusercontent.com/60609760/162902007-1efcaa29-00fe-4250-9947-5481916bb34b.png)

  
## Examples  
Some examples of PE that I've used in my application are 
### Font Fallbacks 
![image](https://user-images.githubusercontent.com/60609760/162849671-aaf099ae-18cb-4556-acc3-eeaff7cf3bce.png)  
Here I've defined a variable to use the font Montserrat, and in case something goes wrong with that font, it will use sans-serif.
### HTML forms
I've use quite a bit of form in my page for sending requests to the back end, this makes it so I don't need JavaScript to use the most of my web application.
### Noscript
There is a noscript tag that exists which will only execute the content if scripting is turned of. I have a modal popup that shows after clicking a button (checkbox) via javascript, so this wouldn't work without any javascript right? But thanks to the noscript tag it does, it will show a button once you have scripts turned off. You'll constantly see the button and its not the most pleasing, but it works.
![image](https://user-images.githubusercontent.com/60609760/162900841-aa5122bb-0421-4a2b-82ad-89a0d69740d8.png)

