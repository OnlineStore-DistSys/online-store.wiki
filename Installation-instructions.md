At first `git clone` this project. 

## Ui the client

Go to the [ui](https://github.com/OnlineStore-DistSys/online-store/tree/main/ui)-package. 

1. Install depencyt with `npm install`
2. Run the user interface with `npm start`

## Product-service the server

Go to the [product-service](https://github.com/OnlineStore-DistSys/online-store/tree/main/product-service)-package. Then:

1. Use `npm install` to install all the necessary dependencies.
2. Create `.env` file to set environment variables.
3. Run `npm run dev` to develop the service.
4. Run `npm start` to run server in production.


## Redis the messagebroker

The software is using Redis as a messagebroker. [Here](https://redis.io/topics/quickstart) are instructions to install Redis. Ensure that you have Redis up with `redis-cli`. 

## Nginx the load balancer

The software is using Nginx as a load balancer. These installation instructions are for Linux OS (tested with Ubuntu 18.04 & 20.04). 

At first, install Nginx to your computer with `sudo apt update && sudo apt install nginx`. [Here](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04) are some additional information to manage nginx on your computer. 

Next, lets configure Nginx for the application.

1. What we need is to setup our nginx server for load balancing requests sent from the user interface. For this we will create a file with `touch online-store` in the 'sites-available' folder (you might need sudos for this). The default where the folder is located is /etc/nginx/sites-available and the content would be:

```
upstream backend {
  server 127.0.0.1:3001; // here your server <ip:port>
  server 127.0.0.1:3002; // here your server <ip:port>
  server 127.0.0.1:3003; // here your server <ip:port>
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

### Installation script

*Note* that there is `nginx-installation.sh` script for nginx installation at the root of this repository. You can configure the servers in the file `online-store` (at the root) and then run the script with `./nginx-installation.sh` or `sudo ./nginx-installation.sh`. This installation script assumes that the nginx files are at /etc/nginx/* folder. 

## Environment

You will need .env file for every product-service server with following environemnt variables:

### local environment variables

LOCAL_PS=? // here your server port number

LOCAL_PS_R1=? // here your replica 1. port number

LOCAL_PS_R2=? // here your replica 2. port number

REDIS_PORT=? // here your local redis port number

REDIS_HOST=? // here your local redis ip

### virtual environment variables

PROD_PS=? // here your virtual machine ip and port number f.ex <ip>:<port>

PROD_PS_R1=? // here your 2. virtual machine ip and port number f.ex <ip>:<port>

PROD_PS_R2=? // here your 3. virtual machine ip and port number f.ex <ip>:<port>

PROD_REDIS_PORT=? // here your virtual machine redis port

PROD_REDIS_HOST=? // here your virtual machine redis ip