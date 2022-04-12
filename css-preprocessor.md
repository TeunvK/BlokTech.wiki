A CSS Preprocessor is a tool used to extend the basic functionality of default vanilla CSS through its own scripting language. It turns written syntax into css before it is processed, hence "preprocessor"

Some commonly known css-preprocessors I've found:
- Stylus
- Less
- Sass (scss)

## Stylus
![Stylus](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRx8t-VrobMLfru-BmC1NrcuoTK8dE7YcEVpvmosFvEd9dQUDCqOWPl96KszA0mCTGE-vs&usqp=CAU)

Stylus is popular with nodeJS and was influenced by Sass and Less  
It doesn't make use of $ or @ signs, and can be written with or without curly braces and semicolons.  


## Less
![Less](https://lesscss.org/public/img/less_logo.png)
  
Less (Leaner StyleSheets) was written in Javascript. It has the 2nd largest userbase (right behind Sass).
Less is fairly similair to Sass but doesn't support functions. The syntax is also pretty similair to Scss except for the fact that Less uses an @ sign instead of an $ for variable declaration

## Sass
![Sass](https://upload.wikimedia.org/wikipedia/commons/thumb/9/96/Sass_Logo_Color.svg/600px-Sass_Logo_Color.svg.png)  

Sass is the most used css preprocessor and can be written with 2 syntaxes:
the **Sass** syntax  
and the **Scss** syntax  
the difference is basically curly braces and semicolons  
  
Sass:  
````Sass
$font-color: #fff
$bg-color: #00f
 
#box
  color: $font-color
  background: $bg-color
````
Scss:  
````Scss
$font-color: #fff;
$bg-color: #00f;
 
#box{
  color: $font-color;
  background: $bg-color;
}
````



## Chosen preprocessor
I have worked once beforce with Sass (Scss). 
Since all 3 seem pretty similair, I'll be using Scss since I'm more used to it and have things I can and want to improve on.

The difference between Sass and Sccs is the syntax and I like Scss better (it keeps the curly braces).  

I had read about the 7-1 architecture and wanted to try it.
Shortly summarized: It is an architecture existing out of 7 different subdirectories.  
A commonly used one is depicted below  
   
>sass/  
|  
|– abstracts/  
|   |– _variables.scss    # Sass Variables  
|   |– _mixins.scss       # Sass Mixins  
|  
|– vendors/  
|   |– _bootstrap.scss    # Bootstrap  
|  
|– base/  
|   |– _reset.scss        # Reset/normalize  
|   |– _typography.scss   # Typography rules  
|  
|– layout/  
|   |– _navigation.scss   # Navigation  
|   |– _grid.scss         # Grid system  
|   |– _header.scss       # Header  
|   |– _footer.scss       # Footer  
|   |– _sidebar.scss      # Sidebar  
|   |– _forms.scss        # Forms  
|  
|– components/  
|   |– _buttons.scss      # Buttons  
|   |– _carousel.scss     # Carousel  
|   |– _cover.scss        # Cover  
|   |– _dropdown.scss     # Dropdown  
|  
|– pages/  
|   |– _home.scss         # Home specific styles  
|   |– _contact.scss      # Contact specific styles  
|  
|– themes/  
|   |– _theme.scss        # Default theme  
|   |– _admin.scss        # Admin theme  
|  
 – main.scss              # Main Sass input file  