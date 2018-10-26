# Setting up Shibbloleth and Hyku

## Shibboleth Basics
There are two parts to shibboleth
* Service Provider (SP) - this is the application making the request to authenticate
* Identity Provider (IdP) - this is the application doing the authentication

This guide is about setting up a Service Provider.

There are two steps to setting up Shibboleth
1. Install Shibboleth and Configure Nginx
2. Make Shibboleth and Hyku work together

# Install Shibboleth and Configure Nginx
## Nginx, Shibboleth and Certbot
We decided to install [Shibboleth](https://www.shibboleth.net/products/service-provider/) with [NGinx](https://www.nginx.com/), rather than Apache, along with the use of [Let's Encrypt](https://letsencrypt.org/) as
the certificate authority to generate SSL certificates for the web service.

_Note: If you would like to use Apache, See [Julie Allinson](https://github.com/geekscruff)'s notes at https://github.com/research-technologies/leaf_addons/wiki/Shibboleth-Setup_

[nginx-http-shibboleth](https://github.com/nginx-shib/nginx-http-shibboleth) is a module that allows Nginx to work with Shibboleth, by way of Shibboleth's FastCGI authorizer. The repository has lots of information on how to integrate the module with Nginx and the configuration options available.

## Docker 
The application is built using [Docker](https://www.docker.com/), extending the existing [docker-compose file](https://github.com/anusharanganathan/hyku/commit/bc5117444d957864b4df98a51c9473bd9a4fcfb6#diff-4e5e90c6228fd48698d074241c2ba760), to install all of these components using docker.

There is an existing docker image installing Nginx with Shibboleth called [docker-nginx-http-shibboleth](https://github.com/criluc/docker-nginx-http-shibboleth)
which was built in 2015 with an earlier version of Nginx. 
   * We forked this repository ([forked repo](https://github.com/anusharanganathan/docker-nginx-http-shibboleth)) and modified the docker installation scripts to install the latest version of Nginx.
   * In order to install the shibboleth module with Nginx, it is necessary to compile Nginx from source and include this module. The latest version of Nginx available in Debian stretch (the current stable version of Debian) with backports is 1.14.0 and this is what we have used. 
   * We also installed Certbot to create and renew SSL certificate from Let's Encrypt

## Docker image
The new docker image has been tagged as version 1.0 and published in dockerhub : https://registry.hub.docker.com/u/anusha3/nginx-shibboleth-certbot/

## Running Hyku with nginx
 
Changes made to the [docker-compose file]()
* Replaced the load balancer (lb) with a [web_server container](https://github.com/anusharanganathan/hyku/blob/ssl_test/docker-compose.yml#L191) running nginx, certbot and shibboleth, the nginx and shibboleth services managed by supervisor
* This supports both a production and development environment. A self-signed certificate is installed for a dev environment while a certificate issued by the Let's Encrypt certificate authority is installed for production.
* The container takes care of renewing certificates when due
* For configuration settings see [wiki](https://github.com/anusharanganathan/hyku/wiki/Configuration-options-for-Nginx,-Certbot-and-Shibboleth-using-Docker)

## The web-server container
The docker container for the web server does the following 

1. Add the correct configuration options to NGinx
2. Create a self-signed certificate and configure Nginx to use it 
3. Create a certificate with certbot (if the domain can be verified). If successful
    * Nginx.conf will be updated to use these new certificates
    * Nginx will be reloaded
    * A cron job will be created to run twice a day to renew the certificate if needed
        - If successful, Nginx will be reloaded
    * When a new tenant is created, the following steps needs to be taken
        - Update the env file and add the tenant to the variable
        - You would need to restart the web_server container
4. Setup Shibboleth
    * Docker will look for a certificate (sp-cert.pem) and key (sp-key.pem) in docker/shibboleth directory. If no certificate and key is found, shibboleth will create a new certificate and key. 
        - Note: When this happens, the idp will need to modify your settings in their environment before you can authenticate with the idp
5. Start supervisor
    * Supervisor is used to manage the shibboleth services (shibauthorizer, shibresponder and shibd) and nginx

To get Hyku up and running
```
docker-compose up -d
```

# Make Shibboleth and Hyku work together

Using https://github.com/toyokazu/omniauth-shibboleth

Add `gem 'omniauth-shibboleth'` to the application [Gemfile](https://github.com/anusharanganathan/hyku/blob/ssl_test/Gemfile#L125) and run `bundle install`

configure omniauth in [config/intializers/devise.rb](https://github.com/anusharanganathan/hyku/blob/ssl_test/config/initializers/devise.rb#L293)

```ruby
## ==> OmniAuth
  ## Add a new OmniAuth provider. Check the wiki for more information on setting
  ## up on your models and hooks.
  ## config.omniauth :github, 'APP_ID', 'APP_SECRET', scope: 'user,public_repo'
  config.omniauth :shibboleth, {
    :uid_field => 'eppn',
    :request_type => :header,
    :info_fields => {
    },
  }
```

edit [app/models/user.rb](https://github.com/anusharanganathan/hyku/blob/ssl_test/app/models/user.rb#L18-L33)

```ruby
## allow omniauth (including shibboleth) logins - this will create a local user based on an omniauth/shib login
  ## if they haven't logged in before
  def self.from_omniauth(auth)
    # Rails.logger.debug "auth = #{auth.inspect}"
    # Uncomment the debugger above to capture what a shib auth object looks like for testing
    user = where(provider: auth[:provider], uid: auth[:uid]).first_or_create
    user.display_name = auth[:name]
    user.uid = auth[:uid]
    user.email = auth[:uid]
    user.password = Devise.friendly_token[0,20]
    user.save
user
```

add a controller, for example [app/controllers/omniauthcallbacks_controller.rb](https://github.com/anusharanganathan/hyku/blob/ssl_test/app/controllers/omniauthcallbacks_controller.rb)

```ruby
class OmniauthcallbacksController < Devise::OmniauthCallbacksController
  # handle omniauth logins from shibboleth
  def shibboleth
    auth_headers = {
      :uid => 'HTTP_EPPN',
      :shib_session_id => 'HTTP_SHIB_SESSION_ID',
      :shib_application_id => 'HTTP_SHIB_APPLICATION_ID',
      :provider => 'HTTP_SHIB_IDENTITY_PROVIDER',
      :name => 'HTTP_EPPN'
    }
    auth = {}
    auth_headers.each do |k,v|
      auth[k] = request.headers[v]
    end
    auth.delete_if { |k, v| v.blank? }
    @user = User.from_omniauth(auth)
    sign_in_and_redirect @user
  end

  ## when shib login fails
  def failure
    ## redirect them to the devise local login page
    # redirect_to new_local_user_session_path, :notice => "Shibboleth isn't available - local login only"
    redirect_to root_path, :notice => "Shibboleth isn't available - local login only"
  end

end

```

edit [config/routes.rb](https://github.com/anusharanganathan/hyku/blob/ssl_test/config/routes.rb#L28-L31)

```ruby
devise_for :users, :controllers => { :omniauth_callbacks => "omniauthcallbacks" }, :skip => [:sessions]
```

add a migration and run it

```
rails g migration AddColumnsToUsers provider uid
rake db:migrate
```
This will generate the database migration similar to [here](https://github.com/anusharanganathan/hyku/blob/ssl_test/db/migrate/20180817134527_add_columns_to_users.rb)

---
References:
 * https://github.com/research-technologies/leaf_addons/wiki/Shibboleth-Setup
 * https://github.com/nginx-shib/nginx-http-shibboleth
 * https://github.com/criluc/docker-nginx-http-shibboleth

---
Next: [Configuration options for Nginx, Certbot and Shibboleth using Docker](https://github.com/anusharanganathan/hyku/wiki/Configuration-options-for-Nginx,-Certbot-and-Shibboleth-using-Docker)
