# ER: Requirements Specification Component

<!-- > Project vision. -->

> everyday.dev is a community-driven platform designed to revolutionize how developers and tech enthusiasts share, discuss, and curate industry news. It will empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

## A1: everyday.dev

In today's rapidly evolving technology landscape, staying updated on the latest industry trends and tools can be challenging, but having a community of developers who actively engage with each other to discuss new technologies and adopt the best ones helps cut through the noise. A small group of developers, working under supervision, will create an online-based platform to facilitate this engagement. 

The main goal is the development of a web-based information system for all developers to be up to date and contribute with the news in the tech world. Bringing together the dev's community with a news feed that is focused on them and made by them and filtered by AI.


The website has three categories of users: Visitors (non-authenticated), Authenticated users and admins.

New users are set as **Visitors** until they create an account, login with an existing account or authenticate in one click via OAuth.

Visitors or non-authenticated users can see other people's news items and explore different feeds of news items. They can also filter news items based on their interests, use advanced search (full-text and exact search) for news and browse lists of posts.

**Authenticated users** can create or delete their own news items, comment or vote on existing news items and follow users or tags. Each authenticated user has a profile page where their news items and personal information are available. Users have a reputation which is calculated based on the votes in their posts.

**Administrators** are responsible for posts, users and tags. They can ban accounts, create or remove tags and remove undesirable or offensive posts. There is also a dashboard with useful information, graphics and statistics about the website which is accessible only by administrators.

A given news item has comments, publication date, author and votes.

The platform's design will be responsive, ensuring users enjoy a seamless browsing experience on any device, be it desktop, tablet, or smartphone. The product will offer simple navigation and a great user experience as well.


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

<img src="uploads/6688984841e8042a0bf722a0dbb60057/LBAW_actors.png" alt="Actors diagram">
<figcaption style="text-align: center;">Figure 1: Actors and Their Relationships in everyday.dev</figcaption>

<br>
<br>

<!-- > Table identifying actors, including a brief description. -->

| Identifier            | Description |
| --------------------- | ----------- |
| User                  | A user who can access public information, such as searching for news feeds and comments. |
| Visitor               | An unauthenticated user who can register or log in to the platform. |
| Blocked User          | A authenticated user who has been blocked, has the ability to submit an appeal for unblocking. | 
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
| US0   | Exact Match Search    | high  | As a *User*, I want to perform an exact match search, so that I can find results that match my search query precisely. |
| US0   | Full-text Search      | high  | As a *User*, I want to perform a full-text search, so that I can find items that contain my search query whithin its content.|
| US0   | Search Filters        | high | As a *User*, I want to search using filters, so that I can see all posts related to my selected filters. |
| US0   | Contextual Error Messages         | high | As a *User*, I want to have Contextual Error Messages, so that I can see if there were any errors and why did they happen. |
| US0   | Search over Multiple Attributes   | medium | As a *User*, I want to search over multiple attributes, so that I can efficiently find related news by filtering across different fields (e.g., title, tags, author, and content). |
| US0   | Placeholders in Form Inputs       | medium | As a *User*, I want to have placeholders in form input, so that I can be certain on how to fill a given form input. |
| US0   | Ordering Results  | low | As a *User*, I want to order results based on different attributes, so that I can prioritize the information that is relevant to me. |
| US0   | Contextual Help   | low | As a *User*, I want to see hints based on the page context, so that I can avoid getting lost or not knowing what to do. |
| US0   | About Us          | low | As a *User*, I want to able to see an about us page, so that I can know about some information about the project and the development team. |
| US0   | Main Features     | low | As a *User*, I want to see the website's main features, so that I can see what can I do on the website. |
| US0   | Contacts          | low | As a *User*, I want to be able to see a contact's page, so that I can access the contact information of the website's team. |
| US0   | Top News Feed     | high    | As a *User*, I want to be able to see the top news feed, so that I can see the most relevant happening around the world easily. |
| US0   | Recent News Feed     | medium    | As a *User*, I want to be able to see the most recent news, so that I can see what is happening around the world right now. |
| US0   | News Item         | high    | As a *User*, I want to be able to see an individual page for each news, so that I can know in more detail about what happened. | 
| US0   | News Item Comments | medium    | As a *User*, I want to be able to see the comments of each individual news, so that I can be more informed about other's opinions. | 
| US0   | Search News and Comments | medium    | As a *User*, I want to be able to search for a specific news or comment, so that I can access more easily and rapidly what I want. |



<figcaption style="text-align: center;">Table 2: User user stories.</figcaption>

#### 2.2. Visitor

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US1   | Login             | high    | As a *Visitor*, I want to log in to the platform, so that I can access personalized features and interact with the content. |
| US1   | Registration      | high    | As a *Visitor*, I want to register for an account, so that I can become an authenticated user and gain user privileges. |

<figcaption style="text-align: center;">Table 3: Visitor user stories.</figcaption>

#### 2.3. Blocked User

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US2   | Appeal for Unblock | low  | As a Blocked User, I want to submit an appeal to have my account unblocked, so that I can request to regain access to the platform. |

<figcaption style="text-align: center;">Table 4: Blocked User user stories.</figcaption>

#### 2.4. Authenticated User

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US3   | Logout            | high    | As an *Authenticated User*, I want to log out of my account, so that I can ensure my account's security when I'm done using the platform. |
| US3   | Delete Account    | high    | As an *Authenticated User*, I want to delete my account, so that I can remove my personal information from the platform. |
| US3   | View Profile      | high    | As an *Authenticated User*, I want to view my profile, so that I can review my personal information. |
| US3   | Edit Profile      | high    | As an *Authenticated User*, I want to access a profile editing page, so that I can update my personal information. |
| US3   | Recover Password  | medium  | As an *Authenticated User*, I want to recover forgotten password, so that I can regain access to my account. |
| US3   | Profile Picture   | medium  | As an *Authenticated User*, I want to upload and manage my profile picture, so that I can personalize my account with a visual representation of myself. |
| US3   | View Personal Notifications  | medium | As an *Authenticated User*, I want to access my personal notifications history, so that I can see notification that I received. |
| US3   | Report User                  | low    | As an *Authenticated User*, I want to send a report about comment or news item, so that administrators can review it and keep safe and respectful platform environment. |
| US3   | User News Feed  | high    | As an *Authenticated User*, I want to see the news feed of any user, so that I can know more about what is being posted and from who. |
| US3   | News Item Details  | high    | As an *Authenticated User*, I want to see specific details for each news, so that I can interact with the author and check the integrity of it through comments and votes. |
| US3   | News Comment Details  | medium    | As an *Authenticated User*, I want to see specific details for each comment on each news, so that I can interact with the author and check the integrity of it through votes. |
| US3   | Create News Item  | high    | As an *Authenticated User*, I want to post a new news item, so that I can share information to other people and contribute to global information. |
| US3   | Vote News Item  | medium    | As an *Authenticated User*, I want to vote on a specific news item, so that I can express my opinion on the liability of it. |
| US3   | Vote News Comment  | medium    | As an *Authenticated User*, I want to vote on a specific news item comment, so that I can express my opinion on the liability of it. |
| US3   | Comment News Item  | medium    | As an *Authenticated User*, I want to comment on a news item, so that I can express my opinion on it or add more information to it. |
| US3   | View Other Profiles  | high    | As an *Authenticated User*, I want to see other users' profiles, so that I can see what a specific user is posting and interact with him. |
| US3   | View Other Reputations  | medium    | As an *Authenticated User*, I want to see the reputation of each other user, so that I can trust check their news. |
| US3   | View News' Tags  | medium    | As an *Authenticated User*, I want to see the tags of each individual news, so that I can understand in which category it fits in. |
| US3   | Follow/Unfollow Users  | medium    | As an *Authenticated User*, I want to follow and unfollow other users, so that I can track/untrack their news more easily. |
| US3   | Follow/Unfollow Tags  | medium    | As an *Authenticated User*, I want to follow and unfollow news' tags, so that I can track/untrack news that fit on them more easily. |
| US3   | Propose New Topic  | low    | As an *Authenticated User*, I want to propose new news topics, so that the diversity of the news feed it higher. |
| US3   | Favorite News  | low    | As an *Authenticated User*, I want to add/remove news items from favorites, so that I can be able to access more easily the news that I like the most. |
| US3   | User Report  | low    | As an *Authenticated User*, I want to report users/content, so that I can be able to see a news feed without inapropriate news and comments. |


<figcaption style="text-align: center;">Table 5: Authenticated User user stories.</figcaption>

#### 2.5. News Author

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US4        | Edit News Item   | high     | As a *News Author*,  I want to edit an already existing news item, so that I can update the information being displayed to users. |
| US4        | Delete News Item | high     | As a *News Author*,  I want to delete a news item, so that I can remove outdated or incorrect information from the platform. |
| US4        | Receive Comment Notifications  | medium | As a *News Author*, I want to be notified when someone comments on my news item, so that I won't miss information. | 
| US4        | Receive Vote Notifications   | medium | As a *News Author*, I want to be notified when someone votes on my news item, so that I can understand how my content is being received by the community. |


<figcaption style="text-align: center;">Table 6: News Author user stories.</figcaption>

#### 2.6. Comment Author

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US5        | Edit Comment     | high     | As a *Comment Author*,  I want to edit a comment I previously posted, so that I can correct mistakes or update the content of my comment. |
| US5        | Delete Comment   | high     | As a *Comment Author*,  I want to remove a comment I previously posted, so that I can delete unwanted content from the platform. |
| US5        | Receive Comment Notifications    | medium | As a *Comment Author*, I want to be notified when someone comments on my comment, so that I won't miss information. | 
| US5        | Receive Vote Notifications       | medium | As a *Comment Author*, I want to be notified when someone votes on my comment, so that I can understand how my content is being received by the community. |

<figcaption style="text-align: center;">Table 7: Comment Author user stories.</figcaption>

#### 2.7. Administrator

| Identifier | Name | Priority | Description |
| ---------- | ---- | -------- | ----------- |
| US6   | Block User Accounts   | high | As an *Administrator*, I want to block user accounts, so that I can restrict access to users and maintain a safe platform. | 
| US6   | Unblock User Accounts | high | As an Administrator, I want to unblock user accounts, so that users who have been blocked can regain access to the platform. |
| US6   | Delete User Accounts  | medium | As an *Administrator*, I want to delete user accounts, so that I can remove fraudulent content. |
| US6   | View All Reports      | low | As an *Administrator*, I want to view all reports submitted by users, so that I can review user's reported content and take appropriate action. |
| US6   | Take Action on Reports| low | As an *Administrator*, I want to take actions like deleting content, blocking users, or deleting reports, so that I can resolve reports fast. |
| US6   | Create User Accounts  | low  | As an *Administrator*, I want to manually create new user accounts, so that I can onboard users who need assistance. |
| US6   | Edit User Accounts    | low  | As an *Administrator*, I want to edit user account inforamtion, so that I can maintain records. |
| US6   | Search User Accounts  | low  | As an *Administrator*, I want to search for user accounts by criteria such as username, email, so that I can quickly find specific users for management purposes. |
| US6   | View Unblock Appeals  | low  | As an *Administrator*, I want to view all appeals for unblock and accept or not, so that I can review them and decide on appropriate actions. | 
| US6   | Manage Topic Proposals  | medium  | As an *Administrator*, I want to view all appeals for a topic creation, so that I can decide if it will contribute to a better diversity in the news feed. | 

<figcaption style="text-align: center;">Table 8: Administrator user stories.</figcaption>

### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.

#### 3.1. Business rules

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| BR01 | Deleted Accounts | Upon account deletion, user-shared information must be anonymized. |
| BR02 | User Reputation | Each user has a reputation score, calculated based on likes or dislikes on their posts. |
| BR03 | Delete Posts or Comments | A post or comment cannot be deleted by its author if it has received votes or comments. |
| BR04 | Unique Username | Each user must have a unique username across the platform to avoid identity confusion. | 

<figcaption style="text-align: center;">Table 9: Business Rules.</figcaption>


#### 3.2. Technical requirements

> The highlighted items are the most critical technical requirements for the everyday.dev platform.

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| TR01 | Perfomance | The system must respond to a user request within 2 seconds. |
| TR02 | Robustness | The system must continue functioning in the event of a runtime error. |
| TR03 | Scalability | The system must be able to scale according to an increase in the number of users and their actions. |
| TR04 | Accessibility | The system must ensure accessibility for all users, regardless of disabilities. |

<figcaption style="text-align: center;">Table 10: Technical Requirements.</figcaption>

#### 3.3. Restrictions

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| C01        | Project Timeline | The project must be presented by mid-December. |

<figcaption style="text-align: center;">Table 11: Restrictions.</figcaption>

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