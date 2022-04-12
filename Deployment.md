Some popular deployments I've found are 
- Herokuapp
- DigitalOcean
- Vercel

## HerokuApp

Heroku is a Platform as a Service (PaaS). 
It has a lot of features   
![image](https://user-images.githubusercontent.com/60609760/162916565-9c30b3e6-510f-4347-8b6e-ae5bc1862157.png)

Some important features to note (for me) 
- Github integration
 I'll be using github for version control, so this will be really usefull.
- Add-Ons 
It has MongoDB as pre-integrated service, which I'll also be using as my database
- It is free
- The setup is pretty straigth forward (it has a node deploy guide)

## DigitalOcean
- Easy to understand, clear ui
- Allows for protection of servers with cloud firewalls
- Free (with the Github student pack)
- It runs on droplets which are basically VM's, which allow you to increase the memory and cpu usage of your application

### Differences with Heroku
1. Digitalocean is Iaas while heroku is Paas (Heroku manages the cloud infrastructure and developers can focus on app development.)  
2. Heroku offers more freedom for optimization.  
3. Heroku (basic) is completely free.  
4. Digital Ocean allows you to create a virtual private server.  


## Vercel

Vercel also has a free option and integration with git  
Some features that are included in the free option are:  
- For non-commercial & hobby sites
- Deploy from CLI or personal git integrations
- Built-in CI/CD
- Automatic HTTPS/SSL
- Previews for every git push

It has an intuïtive UI, with mininmal configuration.
But vercel is (mainly) for front-end deployment


## Github pages
It is nice, but it is only for static pages.  

## Chosen Deployment
I've chosen for Heroku. Heroku was explained and recommended in the classes + it looks pretty simple to set-up.