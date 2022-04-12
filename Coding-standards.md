Some coding standards I aim to apply

### HTML
- Consistent indentation
- Write semantic HTML
- Lowercase element names
- Close all elements
- Quote attributed values

### (S)css
- Don't nest too much, keep classes flat
- Generic -> Specific class naming
- Use the 7-1 architecture

### Javascript
- Use semicolons
- Add comments
- Const -> let
- full words variable and function with lower first case


## Class naming 

As for class naming I wanted to try the [BEM](https://css-tricks.com/bem-101/) class naming.
Which stands for Block, Element, Modifier.

Some reasons on why I wanted to implement this  
- Consitent
- Gives an idea on how something would look if you see the HTML
- To improve my class naming and write cleaner code  
  
An example of how this would look:  
````CSS
/* Block component */
.btn {}

/* Element that depends upon the block */ 
.btn__price {}
.btn__text {}

/* Modifier that changes the style of the block */
.btn--orange {} 
.btn--big {}
````
````HTML
<a class="btn btn--big btn--orange" href="https://css-tricks.com">
  <span class="btn__price">$9.99</span>
  <span class="btn__text">Subscribe</span>
</a>
````