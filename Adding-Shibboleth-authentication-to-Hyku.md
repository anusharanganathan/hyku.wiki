In order to extend the Hyku authentication means to support Shibboleth, we would need to run Hyku with a web server that supports shibboleth, in addition to ensuring the Hyku application supports Shibboleth

# Adding shibboleth support to Nginx
## Nginx
We decided on trying to install [Shibboleth](https://www.shibboleth.net/products/service-provider/) with [NGinx](https://www.nginx.com/), rather than Apache, along with the use of [Let's Encrypt](https://letsencrypt.org/) as
the certificate authority to generate SSL certificates for the web service.

[nginx-http-shibboleth](https://github.com/nginx-shib/nginx-http-shibboleth) is a module that allows Nginx to work with Shibboleth, by way of Shibboleth's FastCGI authorizer. The repository has lots of information on how to integrate the module with Nginx and the configuration options available.

## Docker 
The application is built using [Docker](https://www.docker.com/), extending the existing [docker-compose file](https://github.com/anusharanganathan/hyku/commit/bc5117444d957864b4df98a51c9473bd9a4fcfb6#diff-4e5e90c6228fd48698d074241c2ba760), to install all of these components using docker.

There is an existing docker image installing Nginx with Shibboleth called [docker-nginx-http-shibboleth](https://github.com/criluc/docker-nginx-http-shibboleth)
which was built in 2015 with an earlier version of Nginx. 
   * We forked this repository and modified the docker installation scripts to install the latest version of Nginx. See [anusharanganathan/docker-nginx-http-shibboleth]()https://github.com/anusharanganathan/docker-nginx-http-shibboleth 
   * In order to install the shibboleth module with Nginx, it is necessary to compile Nginx from source and include this module. The latest version of Nginx available in Debian stretch (the current stable version of Debian) with backports is 1.14.0 and this is what we have used. 

## SSL support
We decided to also include the certbot package in this image to support ssl certificates using letsencrypt.

## Docker image
This image has been tagged as version 1.0 and published in dockerhub : https://registry.hub.docker.com/u/anusha3/nginx-shibboleth-certbot/
