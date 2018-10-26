## Using docker with NGinx, self-signed certificates and Certbot CA

1. Define the following environment variables in [docker/web_server_env.sh](https://github.com/anusharanganathan/hyku/commit/6c79fc73e1fe429b560d2c733cf3d9723e0a23c6) <br/><br/>
    * DOMAIN <br/>
    The default host for hyku and it's tenants <br/><br/>
    __Let's encrypt settings__<br/> 
    Note: Let's encrypt will need to be able to contact your domain<br/><br/>
    * USE_LETS_ENCRYPT=true|false <br/>
    Enable or disable obtaining ssl certificates from let's encrypt. <br/><br/>
    * TENANTS="repo1 repo2" <br/>
    Obtain an ssl certificate for the domain and each tenant mentioned above. <br/>
    Separate each tenant with a space. <br/>
    If no tenants, the certificate is obtained just for the domain  <br/><br/>
    * EMAIL=test@example.com <br/>
    The email address used to obtain the certificate.<br/>
    Let's encrypt will send emails regarding the state of your certificates to this email address. <br/><br/>
    * USE_TEST_CERT=true|false <br/>
    This flag is used to obtain a test certificate rather than a real one from let's encrypt. <br/>
    Set to false for production <br/><br/>
    __Shibboleth settings__ <br/><br/>
    * USE_SHIBBOLETH=true|false<br/>
    Enable or disable shibboleth as an authentication mechanism <br/><br/>
    * SHIBBOLETH_TENANT=repo1 <br/>
    The tenant that requires shibboleth authentication <br/><br/>
2. Define the default domain in [docker-compose.yml](https://github.com/anusharanganathan/hyku/blob/b4427238ab1a1926602519a69005bb337959aee8/docker-compose.yml#L126) <br/><br/>
    * DOMAIN <br/>
    The default host for hyku admin and it's tenants <br/><br/>
3. Docker will create a self-signed certificate and configure Nginx to use these <br/><br/>
4. Certbot will create a certificate if it is able to verify the domain.If successful
    * Nginx.conf will be updated to use these new certificates
    * Nginx will be reloaded
    * A cron job will be created to run twice a day to renew the certificate if needed
      - If successful, Nginx will be reloaded <br/><br/>
    * When a new tenant is created, the following steps needs to be taken
      - Update the env file and add the tenant to the variable
      - You would need to restart the web_server container <br/><br/>
5. Shibboleth setup