# API Integration

Integrating EMnify RESTful API allows the scalability of your solution, integrating the EMcore features into your system making it more flexible and adding an automation level for your IoT deployment.

Characteristics:
* Communication via HTTP(S) requests
* JSON body content
* Content-Type "application/json"
* Authentication token required in every API call (header)

EMnify Rest API documentation is available [here](https://cdn.emnify.net/api/doc/EMnify-API-collapsible.html).

# Testing EMnify API Capabilities

An easy way to test the management of your EMnify SIM-enabled devices via API calls is simply using an API tool before the integration in your system. 

Our suggestion goes to [Postman](https://www.getpostman.com/), an intuitive and quick way to test, run and document all the necessary APIs to make your solution bullet-proof. 

## Authentication Process

To access the management features of your devices via API you are required to authenticate your session, as you have to do on our [EUI](https://cdn.emnify.net/eui) with user credentials. However, for API communication you need to create an _Application Token_ to retrieve an _Authorization token_ that will be used in every subsequent APIs.

### Application Token

In your EUI account go to the section _Tokens, IPs and VPN Setup_ displayed in the top right corner with a **Link** icon. The green button _Create Application Token_ will allow you to name the referred token and you should store the given key in a safe place for future use. You won't be able to view this token in the EUI anymore. 

### Authentication API





