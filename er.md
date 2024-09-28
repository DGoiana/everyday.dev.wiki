# ER: Requirements Specification Component

<!-- > Project vision. -->

> everyday.dev is a community-driven platform designed to revolutionize how developers and tech enthusiasts share, discuss, and curate industry news. It will empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

## A1: everyday.dev

In today's rapidly evolving technology landscape, staying updated on the latest industry trends and tools can be challenging, but having a community of developers who actively engage with each other to discuss new technologies and adopt the best ones helps cut through the noise. A small group of developers, working under supervision, will create an online-based platform to facilitate this engagement. ...

<!-- > Goals, business context and environment.  
> Motivation.  
> Main features.  
> User profiles. -->


---


## A2: Actors and User stories

<!-- > Brief presentation of the artifact goals. -->

> This artifact outlines the **actors** and **user stories** that define the project's functional requirements and user interactions with the system, ensuring it meets user needs by specifying key roles and their interactions, while also highlighting **supplementary requirements** such as business rules and technical constraints.

### 1. Actors

> This section includes a diagram of the everyday.dev actors and their relationships, followed by a table briefly describing each actor's role and responsibilities.

<!-- > Diagram identifying actors and their relationships. -->


<img src="uploads/dc98b9e16bf1f5583199a4ae7dafe0fb/LBAW_actors.png" alt="Actors diagram">
<figcaption style="text-align: center;">Figure 1: Actors and Their Relationships in everyday.dev</figcaption>

<br>
<br>

<!-- > Table identifying actors, including a brief description. -->

| Identifier            | Description |
| --------------------- | ----------- |
| User                  | A user who can access public information, such as searching for news feeds and comments. |
| Visitor               | An unauthenticated user who can register or log in to the platform. |
| Authenticated User    | A registered user who has logged in, can access personalized news feeds, create news, and interact with content by voting and commenting, edit their profile, follow other users and tags, and receive notifications. |
| News Author           | An authenticated user who creates news items, can edit and delete their own news items, subject to business rules. |
| Comment Author        | An authenticated user who comments on news items, can edit and delete their own comments, subject to business rules. |
| Administrator         | An authenticated user with elevated privileges responsible for managing and moderating the platform, including user accounts, content administration, and handling reports on users or content. |
| OAuth API             | An external API that allows users to register and log in using existing accounts, simplifying the authentication process. |
| Cloud Vision API      | Google Cloud Vision API can be used to automatically detect and handle inappropriate images or text in user-generated content. |

<figcaption style="text-align: center;">Table 1: Descriptions of everyday.dev Actors</figcaption>


### 2. User Stories

<!-- > User stories organized by actor. -->
<!-- > For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern). -->

> This section lists user stories by actor, with each story including an identifier, name, priority, and description.

#### 2.1. User

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |

<figcaption style="text-align: center;">Table 2: User user stories.</figcaption>

#### 2.2. Visitor

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US1   | Login             | high    | As a *Visitor*, I want to log in to the platform, so that I can access personalized features and interact with the content. |
| US1   | Register          | high    | As a *Visitor*, I want to register for an account, so that I can become an authenticated user and gain user privileges. |
 
<figcaption style="text-align: center;">Table 2: Visitor user stories.</figcaption>

#### 2.3. Authenticated User

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US2   | Logout            | high    | As an *Authenticated User*, I want to log out of my account, so that I can ensure my account's security when I'm done using the platform. |
| US2   | Delete Account    | high    | As an *Authenticated User*, I want to delete my account, so that I can remove my personal information from the platform. |
| US2   | Recover Password  | medium  | As an *Authenticated User*, I want to recover forgotten password, so that I can regain access to my account. |

<figcaption style="text-align: center;">Table 2: Authenticated User user stories.</figcaption>

#### 2.4. News Author

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |

<figcaption style="text-align: center;">Table 2: News Author user stories.</figcaption>

#### 2.5. Comment Author

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |

<figcaption style="text-align: center;">Table 2: Comment Author user stories.</figcaption>

#### 2.6. Administrator

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |

<figcaption style="text-align: center;">Table 2: Administrator user stories.</figcaption>

### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

#### 3.2. Technical requirements

#### 3.3. Restrictions


---


## A3: Information Architecture

> Brief presentation of the artifact goals.


### 1. Sitemap

> Sitemap presenting the overall structure of the web application.  
> Each page must be identified in the sitemap.  
> Multiple instances of the same page (e.g. student profile in SIGARRA) are presented as page stacks.


### 2. Wireframes

> Wireframes for, at least, two main pages of the web application.
> Do not include trivial use cases (e.g. about page, contacts).


#### UIxx: Page Name

#### UIxx: Page Name


---


## Revision history

No changes have been made yet.

<!-- Changes made to the first submission:
1. Item 1
1. ... -->

***
GROUP24041, 03/10/2024

* Afonso Moura, up202207931@fe.up.pt (Editor)
* Diogo Goiana, up202207944@fe.up.pt
* Mansur Mustafin, up202102355@fe.up.pt
* Rubem Neto, up202207086@fe.up.pt