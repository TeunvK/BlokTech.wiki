# NodeJS

NodeJS is a Javascript runtime environment. It allows me to build server-side networking applications with Javascript.

## installation

I started with installing nvm, nvm stands for Node Version Manager and is a tool to manage multiple active Node.Js versions
> curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.37.2/install.sh | bash  

Restart terminal  
> nvm install stable  

Done, you can check if you've installed it correctly with  
> node -v  

After installing node I started creating a boilerplate with
> npm init  

## Dependencies

The dependencies I used
- camelcase
- dotenv
- express
- express-handlebars
- mongoose

### camelcase

Camelcase transforms unicode characters to safe strings
> camelCase('foo-bar');
//=> 'fooBar'

### dotenv

Dotenv allows me to store variables that I want to keep secret and don't want to push to version control.
Example .env
> S3_BUCKET="YOURS3BUCKET"  
SECRET_KEY="YOURSECRETKEYGOESHERE"

### express
Express is a NodeJs framework. Some of the features include:

   -  Robust routing
   - Focus on high performance
   - Super-high test coverage
   - HTTP helpers (redirection, caching, etc)
   - View system supporting 14+ template engines
   - Content negotiation
   - Executable for generating applications quickly

### express-handlebars
The tagline basically says it all:  
 "A Handlebars view engine for Express which doesn't suck"

### mongoose
Mongoose is a MongoDB object modeling tool designed to work in an asynchronous environment.  
It allows for the creation of schemas, which I'll be using to insert en get data from my database.