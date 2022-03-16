![Sass](https://upload.wikimedia.org/wikipedia/commons/thumb/9/96/Sass_Logo_Color.svg/600px-Sass_Logo_Color.svg.png)  

I have worked once beforce with Sass (Scss). The difference between the 2 is the syntax and I like Scss better (it keeps the curly braces)
.
I had read about the 7-1 architecture and wanted to try it.
Shortly summarize: It is a architecture existing out of 7 different subdirectories.  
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