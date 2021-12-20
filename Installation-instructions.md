At first `git clone` this project. 

## Frontend

Go to the [ui](https://github.com/OnlineStore-DistSys/online-store/tree/main/ui)-package. 

1. Install depencyt with `npm install`
2. Run the user interface with `npm start`

## Product-service

Go to the [product-service](https://github.com/OnlineStore-DistSys/online-store/tree/main/product-service)-package. Then:

1. Use `npm install` to install all the necessary dependencies.
2. Create `.env` file to set environment variables.
3. Run `npm run dev` to develop the service.
4. Run `npm start` to run server in production.


## Redis the messagebroker

The software is using Redis as a messagebroker. [Here](https://redis.io/topics/quickstart) are instructions to install Redis. 

## Nginx the load balancer

The software is using Nginx as a load balancer. These installation instructions are for Linux OS (tested with Ubuntu 18.04 & 20.04). 

At first, install Nginx to your computer with `sudo apt update && sudo apt install nginx`. [Here](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04) are some additional information to manage nginx on your computer. 

Next, lets configure Nginx for the application.

1. What we need is to setup our nginx server for load balancing requests sent from the user interface. For this we will create a file with `touch online-store` in the 'sites-available' folder (you might need sudos for this). The default where the folder is located is /etc/nginx/sites-available and the content would be:

```
upstream backend {
  server 127.0.0.1:3001;
  server 127.0.0.1:3002;
  server 127.0.0.1:3003;
 }

server {
     listen 80;
     server_name localhost;
     location / {
        proxy_pass "http://backend";
    }
}
```
@ upstream backend: set your servers here with <ip>:<port>. Above the requests are directed to three localhosts.

@ server: Nginx is listening port 80 and the `server_name` will be your server name, where can be accessed with ```http://localhost/```. `proxy_pass` is the same as upstream (backend), thus nginx will redirect the requests there. 

2. Then lets move sites-available to sites-enabled with hard symbolic link: `sudo ln -s /etc/nginx/sites-available/online-store /etc/nginx/sites-enabled`
3. Final step is to restart Nginx service with `sudo service nginx restart`
4. Start your application. You can check from `http://localhost/` that the products are there in json-format, as some of the servers has responsed to get-request. 

You will need Nginx in frontend and backend. 
