## Interactions between the Shibboleth service provider and the identity provider

### Service provider metadata

Once you have Shibboleth running in your service, your service will provide a metadata file (which can be downloaded from your_ip_or_host/Shibboleth.sso/Metadata). This metadata file describes your service and used by the identity providers. Of note are  
  * entityID: It is the ID by which the identity providers will identity you
  * X509Certificate: The certificate displayed in here will be used by the identity provider to encrypt messages. 

### Setting up an identity provider 
In order to ensure your service can talk to an identity provider, you would need the identity provider to 
  * add your service into their configuration
  * Provide you with their entityID and the url of their idp metadata

Add the identity provider settings in your shibboleth instance. For this,  modify the file [shibboleth2.xml](https://github.com/anusharanganathan/hyku/blob/ssl_test/docker/shibboleth/shibboleth2.xml) and change the settings for the following 
  * [SSO Entity ID](https://github.com/anusharanganathan/hyku/blob/ssl_test/docker/shibboleth/shibboleth2.xml#L39)
  * [The URL for the IDP metadata](https://github.com/anusharanganathan/hyku/blob/ssl_test/docker/shibboleth/shibboleth2.xml#L72-L73)
    - It would also be good to download that metadata file and save it in the backingFilePath mentioned above

Once this is done, restart the shibboleth processes and you should be able to authenticate with the new identity provider.

## Testing with testshib.org
[testshib.org](http://www.testshib.org) provides a sandbox for testing shibboleth configuration. It's highly recommended for getting the initial setup working and provides a step by step guide, and a ready-made shibboleth.xml file for your server.

Follow the guide on the testshib site to guide you through installation and configuration.

Thanks to [Julie Allinson](https://github.com/geekscruff) for pointing to this useful service.

**NOTE (Jan 2021)**: [testshib.org](http://www.testshib.org) is in transition and no longer provides this service. They suggest using [samltest.id](https://samltest.id/)

### Identity Attributes

The user attributes that will be returned on successful login with the authentication response by the Shibboleth identity provider will depend on two things:

1) what the IdP supports
2) The attributes accepted by your service, defined in [attributes-map.xml](https://github.com/anusharanganathan/hyku/blob/ssl_test/docker/shibboleth/attribute-map.xml)

There are some common attributes pre-defined in attributes-map.xml. Others will need to be added. Very likely, you will need to request the identity provider to release attributes needed or desired by your service and ensure these are also accepted by your service, by defining them in attributes-map.xml.

