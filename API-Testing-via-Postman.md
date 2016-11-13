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

To access the management features of your devices via API you are required to authenticate your session, as you have to do on our [EUI](https://cdn.emnify.net/eui) with user credentials. The API authentication is also possible via user credentials but it is recommended to be done with an _Application Token_ created in the EUI.

Both options allow us to retrieve an _Authentication token_ that will be used in every subsequent APIs.

### Application Token

In your EUI account go to the section _Tokens, IPs and VPN Setup_ displayed in the top right corner with a **Link** icon. 

<p align="center">
  <img src="https://raw.githubusercontent.com/vitor-rlopes/EMnify/master/app_token.png?raw=true"/>
</p>

The green button _Create Application Token_ will allow you to name the referred token and you should store the given key in a safe place for future use. You won't be able to view this token in the EUI anymore. 

<p align="center">
  <img src="https://raw.githubusercontent.com/vitor-rlopes/EMnify/master/app_token3.PNG?raw=true"/>
</p>

### Authentication API

Now we are ready to jump into Postman, roll up our sleeves and get some APIs running. First step? We need to retrieve the _Authentication Token_ through the Authentication API.

    POST https://cdn.emnify.net/api/v1/authenticate

Headers

    "Content-Type: application/json"

<p align="center">
  <img src="https://raw.githubusercontent.com/vitor-rlopes/EMnify/master/postman_auth_header.PNG?raw=true"/>
</p>

Body

a) User credentials

    {
      "username": "user@domain.com",
      "password": "2fd4e1c67a2d28fced849ee1bb76e7391b93eb12"
    }

b) Application token

    {
      "application_token": "8Y8knYSkeyYV23kd86qb1Vwt6PJGPYetg"
    }

<p align="center">
  <img src="https://raw.githubusercontent.com/vitor-rlopes/EMnify/master/postman_auth_body.PNG?raw=true"/>
</p>

The response will give us the authentication token needed. Since it has a short validation period, this step has to be repeated once the token expires.

    {
      "auth_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjEzODY4OTkxMzEsImlzcyI6ImppcmE6MTU0ODk1OTUiLCJxc2giOiI4MDYzZmY0Y2ExZTQxZGY3YmM5MGM4YWI2ZDBmNjIwN2Q0OTFjZjZkYWQ3YzY2ZWE3OTdiNDYxNGI3MTkyMmU5IiwiaWF0IjoxMzg2ODk4OTUxfQ.uKqU9dTB6gKwG6jQCuXYAiMNdfNRw98Hw_IWuA5MaMo",
    }

<p align="center">
  <img src="https://raw.githubusercontent.com/vitor-rlopes/EMnify/master/postman_auth_response.PNG?raw=true"/>
</p>

### Authorization header 

Now that we have an _auth token_ we have to add it to the header of any future API call to manage our SIMs and endpoints. 

Headers

    {
      "Content-Type": "application/json",
      "Authorization": "Bearer auth_token"
    }

Example below for the API to collect list of endpoints on your organisation:

<p align="center">
  <img src="https://raw.githubusercontent.com/vitor-rlopes/EMnify/master/postman_auth_endpoints.PNG?raw=true"/>
</p>

## SIM Management

After the first step, there is a vast array of APIs to control the status of your SIMs and endpoints, as well as to retrieve usage statistics (e.g. data and SMS) and device location.

It is necessary to activate your SIMs after these were added to your repository with the registration process in the EUI. This can be done using the API below:

    PATCH https://cdn.emnify.net/api/v1/sim/{sim_id}

To verify the status of your entire SIM collection or just a specific SIM, respectively:

    GET https://cdn.emnify.net/api/v1/sim?

    GET https://cdn.emnify.net/api/v1/sim/{sim_id}

These actions can be forced on demand, whenever your system receives a triggered alert. E.g., a device is taken for decommissioning and the SIM should be suspended. Another situation, SIMs can be activated or suspended according to the deployment status of your end-clients. 
