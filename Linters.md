# What are linters?
- Linters catch mistakes while writing code.
- They stop mistakes from happening earlier and reduce time used by debugging.
- It reduces costs since critical errors are caught before deployment.
- Helps enforce a style guide across a project, to keep code consistent. This is done by the use of a config file.
- Code reviews are sped up, since basic issues are fixed by the linter.
  

After you install a linter you can often customize your settings to add your own coding rules, so that the linter will check for problems/styling issues.  


# Eslint

Eslint checks javascript from problematic patterns.  
Eslint is chosen on a lot of websites as the "best" js linter, some of the pro's I've read about are:  
- Good ES6 support
- Highly flexible ruleset
- Clear warnings and error messages
- Can be used with a wide variety of plugins 



# TSLint

TSLint only supports typescript while Eslint supports both typescript and javascript.
Besides that TSLint was deprecated in 2019 and has less features than ESLint, so I probably won't be installing TSLint.

# Stylelint  

Some of the features from the download page:
  
![image](https://user-images.githubusercontent.com/60609760/162906991-e96fb5d2-35a0-4700-88a8-fcf928765281.png)

# Prettier

"Prettier is an opinionated code formatter". 
It takes your code and reprints it from scratch to create a consistent style.
The main difference between prettier and eslint is that prettier takes care of your code formatting and eslint takes care of your code style.
An exmaple of what it can do
### input:
````js
foo(reallyLongArg(), omgSoManyParameters(), IShouldRefactorThis(), isThereSeriouslyAnotherOne());
````
### output:
````js
foo(
  reallyLongArg(),
  omgSoManyParameters(),
  IShouldRefactorThis(),
  isThereSeriouslyAnotherOne()
);
````

# (JS-)Beautify

From what I can find, JS-beautify is an older (and now a bit lacking) version of prettier. But since I already have use it before and got it installed already. I will probably opt to use this, since it fits my basic needs. (formatting javascript, JSON, CSS, Sass, and HTML).

# Chosen linter(s)
## I'll be using eslint (Since it's popular, up-to-date and I've heard good things about it). And Beautify, since I'm already familiar with it and it fits my needs.  
For ESlint I chose a basic preset and added a few of my own rules  
I kept it fairly simple with the rules and only included some basic ones.  
  
![eslint](https://github.com/TeunvK/BlokTech/blob/main/assets/eslint.png)  
For beautify I didn't touch the config and opted for the standard settings (which suited me before).