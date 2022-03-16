I looked at a few templating engines.  
I'll give a brief summary of each of them.

- Pug
- EJS
- Handlebars
- Nunjucks

## Pug
Pug is a templating engine based on Haml  
  
The syntax of pug is very clean, and whitespace sensitive.  
In these images you can see how the pug transforms into html.  
  
Pug:  
![pug_pug](https://github.com/TeunvK/BlokTech/blob/main/assets/pugpug.png)  
  
HTML:  
![pug_html](https://github.com/TeunvK/BlokTech/blob/main/assets/pughtml.png)  
  
Available features include:  
- Case
- Code
- Comments
- Conditionals
- Filters
- Includes
- Inheritance: Extends and Block
- Interpolation
- Iteration
- Mixins
- Tags  

Since this is (one of) my first time working with a templating engine and with NodeJs (backend in general), I decided to look for a templating engine more similair to vanilla HTML.

## EJS
EJS (Embedded Javascript Templates)  
  
Ejs looks a lot more like regular html.  
![ejs](https://github.com/TeunvK/BlokTech/blob/main/assets/ejs2.png)  
  
Available features include:  
- Control flow with <% %>
- Escaped output with <%= %> (escape function configurable)
- Unescaped raw output with <%- %>
- Newline-trim mode ('newline slurping') with -%> ending tag
- Whitespace-trim mode (slurp all whitespace) for control flow with <%_ _%>
- Custom delimiters (e.g. [? ?] instead of <% %>)
- Includes
- Client-side support
- Static caching of intermediate JavaScript
- Static caching of templates
- Complies with the Express view system


## Nunjucks

Nunjucks looks like a mix between EJS and Handlebars

![nunjucks](https://github.com/TeunvK/BlokTech/blob/main/assets/nunjucks.png)  
  
Available features include:  
- builtin filters to work with variables
- keyword arguments
- Template inheritance
- write asynchronous templates  
  
## Handlebars  
### hbs vs. express-hbs vs. express-handlebars

![hbs](https://github.com/TeunvK/BlokTech/blob/main/assets/hbs.png)

There isn't that much difference between the 3 templating engines.
Express-handlebars was created out of frustration with express-hbs and some of the extra features include:
- Add back the concept of "layout", which was removed in Express 3.x.
- Add back the concept of "partials" via Handlebars' partials mechanism.
- Support a directory of partials; e.g., {{> foo/bar}} which exists on the file system at views/partials/foo/bar.handlebars, by default.
- Smart file system I/O and template caching. When in development, templates are always loaded from disk. In production, raw files and compiled templates are cached, including partials.
- All async and non-blocking. File system I/O is slow and servers should not be blocked from handling requests while reading from disk. I/O queuing is used to avoid doing unnecessary work.
- Ability to easily precompile templates and partials for use on the client, enabling template sharing and reuse.
- Ability to use a different Handlebars module/implementation other than the Handlebars npm package.

Since express-handlebars seemed not too crazy and it was recommended to me, I'll be using that templating engine for my project.
