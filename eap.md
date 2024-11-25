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
| US001 | Exact Match Search    | high | Rubem Neto | As a *User*, I want to perform an exact match search, so that I can find results that match my search query precisely. |
| US002 | Full-text Search      | high | Rubem Neto | As a *User*, I want to perform a full-text search, so that I can find items that contain my search query within its content.|
| US003 | News Item             | high | Afonso Moura, Diogo Goiana, Mansur Mustafin | As a *User*, I want to be able to access a single news item page, so that I can read a given news item's content. | 
| US004 | News Item Comments    | high | Diogo Goiana | As a *User*, I want to be able to see the comments of an individual news item, so that I can know other's opinions about the article. | 
| US005 | Top News Feed         | high | Rubem Neto | As a *User*, I want to be able to see the top news feed, so that I can see the most relevant news easily. |
| US302 | View Profile          | high | Mansur Mustafin | As an *Authenticated User*, I want to view my profile, so that I can review my personal information. |
| US303 | Edit Profile          | high | Mansur Mustafin | As an *Authenticated User*, I want to access a profile editing page, so that I can update my personal information. |
| US305 | News Item Details     | high | Afonso Moura, Diogo Goiana, Mansur Mustafin | As an *Authenticated User*, I want to see author, publication date, votes for each news, so that I can evaluate the credibility and relevance of the content. |
| US306 | News Comment Details  | high | Diogo Goiana | As an *Authenticated User*, I want to see author, publication date, votes for each comment in a news item, so that I can assess the relevance and trustworthiness of the comments. |
| US307 | Create News Item      | high | Afonso Moura, Diogo Goiana, Mansur Mustafin | As an *Authenticated User*, I want to post news, so that I can share information with other people and contribute to the dev's news community. |
| US308 | Vote on News Item     | high | Mansur Mustafin | As an *Authenticated User*, I want to vote on a specific news item, so that I can express my opinion on its relevance or quality. |
| US309 | Comment News Item     | high | Diogo Goiana | As an *Authenticated User*, I want to comment on a news item, so that I can express my opinion on it or add more information to it. |
| US310 | View Other Profiles   | high | Mansur Mustafin | As an *Authenticated User*, I want to see other users' profiles, so that I can know more about the user (e.g. posts, email, etc...). |
| US312 | Profile Picture       | medium | Mansur Mustafin | As an *Authenticated User*, I want to upload and manage my profile picture, so that I can personalize my account with a visual representation of myself. |
| US316 | View News' Tags       | medium | Mansur Mustafin | As an *Authenticated User*, I want to see the tags of each individual news, so that I can quickly understand its main topics. |
| US401 | Edit News Item        | high | Afonso Moura | As a *News Author*, I want to edit an already existing news item, so that I can update the information being displayed to users. |
| US402 | Delete News Item      | high | Mansur Mustafin | As a *News Author*, I want to delete a news item, so that I can remove outdated or incorrect information from the platform. |
| US501 | Edit Comment          | high | Diogo Goiana | As a *Comment Author*, I want to edit a comment I previously posted, so that I can correct mistakes or update the content of my comment. |
| US502 | Delete Comment        | high | Diogo Goiana | As a *Comment Author*, I want to remove a comment I previously posted, so that I can delete unwanted content from the platform. |
| US601 | Create User Accounts  | high | Rubem Neto | As an *Administrator*, I want to manually create new user accounts, so that I can onboard users who need assistance. |
| US602 | Edit User Accounts    | high | Rubem Neto | As an *Administrator*, I want to edit user account information, so that I can maintain records. |
| US603 | Search User Accounts  | high | Rubem Neto | As an *Administrator*, I want to search for user accounts by criteria such as username, email, so that I can quickly find specific users for management purposes. |

<!-- | US006 | Recent News Feed      | medium | Rubem Neto | As a *User*, I want to be able to see the most recent news, so that I can see most recent news. | -->
<!-- | US101 | Login                 | high    | Mansur Mustafin, Afonso Moura | As a *Visitor*, I want to log in to the platform, so that I can access personalized features and interact with the content. | -->
<!-- | US102 | Registration          | high    | Mansur Mustafin, Afonso Moura | As a *Visitor*, I want to register for an account, so that I can become an authenticated user and gain user privileges. | -->
<!-- | US301 | Logout                | high | Mansur Mustafin | As an *Authenticated User*, I want to log out of my account, so that I can ensure my account's security when I'm done using the platform. | -->
<!-- | US304 | User News Feed        | high | Rubem Neto | As a *Authenticated User*, I want to have a personalized news feed tailored for me, so that I can have easy access to news that interests me. | -->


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