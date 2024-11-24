# EAP: Architecture Specification and Prototype

> everyday.dev is a community-driven platform designed to revolutionize how developers and tech enthusiasts share, discuss, and curate industry news. It will empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

## A7: Web Resources Specification

> Brief presentation of the artifact's goals.

### 1. Overview

> Identify and overview the modules that will be part of the application.  

| Module Identifier and Name                     | Description |
| ---------------------------------------------- | ----------- |       
| **M01: Authentication and Individual Profile** | This module handles user authentication, including registration, login, logout, password recovery, and management of individual user profiles: view and edit their own profiles, upload profile pictures, delete their accounts, follow/unfollow other users, and view other users' profiles. |


### 2. Permissions

> Define the permissions used by each module, necessary to access its data and features.  

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| **PUB** | Public          | Users without privileges. |
| **USR** | User            | Authenticated user.       |
| **ADM** | Administrator   | Administrator.            |

### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

> Link to the `a7_openapi.yaml` file in the group's repository.


```yaml
openapi: 3.0.0

info:
  version: '1.0'
  title: 'everyday.dev API'
  description: 'Web Resources Specification (A7) for everyday.dev web application.'

servers:
- url: http://lbaw.fe.up.pt
  description: Production server

externalDocs:
  description: Find more info here.
  url: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/wikis/eap

tags:
  - name: M01
    description: Operations related to user authentication and their profiles.

paths:
  /register:
    get:
      operationId: R101
      summary: 'R101: Register Form.' 
      description: 'Display the registration form. Access: PUB'
      tags:
        - M01
      responses:
        '200':
          description: Ok. Returns registration form HTML.

    post:
      operationId: R102
      summary: 'R102: Register Action.' 
      description: 'Register a new user. Access: PUB'
      tags:
        - M01
      requestBody:
        description: User registration data.
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                public_name:
                  type: string
                email:
                  type: string
                password:
                  type: string
                  format: password
                password_confirmation:
                  type: string
                  format: password
                picture:
                  type: string
                  format: binary
                age:
                  type: integer
              required:
                - username
                - email
                - password 
                - password_confirmation
                - age 
      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful registration. Redirect to home page.'
                  value: '/home'
                302Failure:
                  description: 'Failed registration. Redirect to register form.'
                  value: '/register'
  
  /login:
    get:
      operationId: R103
      summary: 'R103: Login Form.'
      description: 'Display the login form. Access: PUB'
      tags:
        - M01
      
      responses:
        '200':
          description: Ok. Returns login form HTML.
    
    post:
      operationId: R104
      summary: 'R104: Login Action.' 
      description: 'Authenticate a user and start a session. Access: PUB'
      tags:
        - M01
      requestBody:
        description: User login credentials.
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                password:
                  type: string
                  format: password
              required:
                - username
                - password
      responses:
        '302':
          description: 'Redirect after processing login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to home page.'
                  value: '/home'
                302Failure:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'

  /logout:
    post:
      operationId: R104
      summary: 'R104: Logout Action.' 
      description: 'Logout the current user. Access: USR, ADM'
      tags:
        - M01
      responses:
        '302':
          description: 'Redirect after processing logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to home page.'
                  value: '/home'

```

---


## A8: Vertical prototype

> Brief presentation of the artifact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.  

| User Story reference | Name      | Priority    | Responsible        | Description                                           |
| -------------------- | --------- | ----------- | ------------------ | ----------------------------------------------------- |
| US01                 | Name of the user story | Priority of the user story | Main responsible by the implementation | Description of the user story |

...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.  

> Module M01: Module Name  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Web resource name | URL to access the web resource |

...

> Module M02: Module Name  

...

### 2. Prototype

#### Docker Image 
To start the Docker image, execute the following command:
```bash
docker run -d --name lbaw2441 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24041
```
> **Note** Ensure you are connected to the FEUP VPN or using the eduroam Wi-Fi to access the Container Registry. Or you may need to login using this command: `docker login gitlab.up.pt:5050`

After starting the Docker container, open your web browser and navigate to: http://localhost:8001/home

#### User Credentials

| Email | Passoword | Role |
| ----- | --------- | ---- |
| johndoe@example.com | 1234 | Administrator |
| ... | ... | User |

#### Source Code Repository

The source code is available in the group's Git repository: https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041

---

## Revision history

No changes have been made yet.

***
GROUP24041, 05/11/2024

* Afonso Moura, up202207931@fe.up.pt 
* Diogo Goiana, up202207944@fe.up.pt (Editor)
* Mansur Mustafin, up202102355@fe.up.pt 
* Rubem Neto, up202207086@fe.up.pt 