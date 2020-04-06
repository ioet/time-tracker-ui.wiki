[Original document](https://docs.google.com/document/d/1K0zSzsMnMPqAZcRCgF5eaWKQGLfBZGj7KzHlitKmckA/edit#heading=h.ar5kk4gx6186)
# OVERVIEW
Time tracker is an application intended to help ioet members to  keep track of the activities they do during the work day. It is currently being built and one of the requirements this application has is that it must be secured so that only allowed members are able to use it. This document proposes a mechanism for securing this application.
# GOALS
1. Share with the team the strategy to handle authentication and authorization inside the time tracker app.
2. Define a plan to adopt the auth strategy into the time tracker application.
# BIG PICTURE OF THE APPLICATION
This application mainly consists of a frontend application built as a SPA and a backend application built on top of flask framework and deployed as a docker container. This is a common architecture and there are well-defined strategies to implement authentication/authorization around the architecture this application has. 
Going through the OAuth2 documentation the approach we can include in our application is Implicit grant flow.
# IMPLICIT GRANT FLOW
This diagram shows the flow the application must follow to implement the implicit grant flow. Below, this flow is detailed:
1. The SPA redirects the user to sign in using the ID server (Google).
2. The ID server shows the users a page where they can enter their credentials.
3. If the credentials are correct, the ID server returns an ID token. 
4. The ID token is used to contact Azure AD B2C and receive an access token. The access token contains the user’s information including their custom attributes 
5. The SPA calls the web API to get/set the information the users demand/send.
6. The call is intercepted by the API gateway solution Azure offers ( Azure API management).
7. The API management using policies grants access to the backend checking the access token included as part of the request sent from the SPA. 
# AUTHORIZATION
The access token is going to contain all the info related to the user. This access token is going to be a JWT [RFC 7519]. This is an example of a decoden JWT.
> {
>   "exp": 1586215102,
>   "nbf": 1586211502,
>   "ver": "1.0",
>   "iss": "https://securityioet.b2clogin.com/b21c4e98-c4bf-420f-9d76-e51c2515c7a4/v2.0/",
>   "sub": "eb5c6ff2-2b14-4919-a611-e866d0fc3c1a",
>   "aud": "b7e72a5b-c054-4bf8-99e7-f11bbf99a6b1",
>   "nonce": "0912f8af-3d62-4f4f-99ba-9eaf1a063fdc",
>   "iat": 1586211502,
>   "auth_time": 1586211502,
>   "idp_access_token": "ya29.a0Ae4lvC3FH0pON5guFQ8jgVKusawREXi3uziqb_rsFAbehil9XxidH-C6Q4cq7mt6nZhS6CIMj7AsIYIvdNarUNOGk6x5VDTjiHmvHCMDFfCjt6Gy6SK_k9mgSjqr0NQHPsKkfXUo3yiOIN0pwr5_fn1FzvflYZ1JdGwP",
>   "given_name": "Juan",
>   "family_name": "Guzmán",
>   "name": "Juan Gabriel Guzman",
>   "idp": "google.com",
>   "oid": "eb5c6ff2-2b14-4919-a611-e866d0fc3c1a",
>    "emails": [
>     "jguzman@ioet.com"
>   ],
>   "tfp": "B2C_1_securityioetweb",
>  "extension_role": "admin of admins"

> }

