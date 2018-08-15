## Using docker with NGinx, self-signed certificates and Certbot CA

 * Need to define the following environment variables
    - DOMAIN_NAME
    - TENANTS
    - EMAIL

* Docker will create a self-signed certificate and configure Nginx to use these
* Certbot will create a certificate if it is able to verify the domain.If successful
  - Nginx.conf will be updated to use these new certificates
  - Nginx will be reloaded
  - A cron job will be created to run twice a day to renew the certificate if needed
    - If successful, Nginx will be reloaded

* When a new tenant is created, the following steps needs to be taken
  - Update the .env file and add the tenant to the variable
  - You would need to update the certbot certificate and expand it for the new tenant (probably through a shell script)
  - Reload nginx