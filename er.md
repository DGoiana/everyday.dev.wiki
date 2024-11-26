# ER: Requirements Specification Component

<!-- > Project vision. -->

> everyday.dev is a community-driven platform designed to revolutionize how developers and tech enthusiasts share, discuss, and curate industry news. It will empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

## A1: everyday.dev

In today's rapidly evolving technology landscape, staying updated on the latest industry trends and tools can be challenging, but having a community of developers who actively engage with each other to discuss new technologies and adopt the best ones helps cut through the noise. A small group of developers, working under supervision, will create an online-based platform to facilitate this engagement. 

The main goal is the development of a web-based information system for all developers to be up to date and contribute with the news in the tech world. Bringing together the dev community with a news feed that is focused on them and made by them and filtered by AI.

The website has three categories of users: Visitors (non-authenticated), Authenticated Users and Admins.

New users are set as **Visitors** until they create an account, log in with an existing account or authenticate in one click via OAuth.

**Visitors** or **non-authenticated** users can see other people's news items and explore different feeds of news items. They can also filter news items based on their interests, use advanced search (full-text and exact search) for news and browse lists of posts.

**Authenticated users** can create or delete their own news items, comment or vote on existing news items, follow users or tags and logout from their account. Each authenticated user has a profile page where their news items and personal information are available. Users have a reputation, which is calculated based on the votes in their posts.

**Administrators** are responsible for posts, users and tags. They can ban accounts (User becomes **Blocked User**), create, edit or remove tags,users and posts and delete undesirable or offensive posts. There is also a dashboard with useful information, graphics and statistics about the website which is accessible only by administrators.

**Blocked Users** are users which have their account blocked. They can't access their personal information, and have to appeal for their account to be unblocked.

A given news item has comments, publication date, author, and votes.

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
| Blocked User          | An authenticated user who has been blocked, has the ability to submit an appeal for unblocking. | 
| Authenticated User    | A registered user who has logged in, can access personalized news feeds, create news, and interact with content by voting and commenting, edit their profile, follow other users and tags, and receive notifications. |
| News Author           | An authenticated user who creates news items, can edit and delete their own news items, subject to business rules. |
| Comment Author        | An authenticated user who comments on news items, can edit and delete their own comments, subject to business rules. |
| Administrator         | An authenticated user with elevated privileges responsible for managing and moderating the platform, including user accounts, content administration, and handling reports on users or content. |
| OAuth API             | Google external API that allows users to register and log in using existing accounts, simplifying the authentication process. |
| Cloud Vision API      | Google Cloud Vision API can be used to automatically detect and handle inappropriate images or text in user-generated content. |

<figcaption style="text-align: center;">Table 1: Descriptions of everyday.dev Actors</figcaption>


### 2. User Stories

<!-- > User stories organized by actor. -->
<!-- > For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern). -->

> This section lists user stories by actor, with each story including an identifier, name, priority, and description.

#### 2.1. User

| Identifier | Name | Priority | Responsible | Description |
| ---------- | ---- | -------- | ----------- | ----------- |
| US001   | Exact Match Search        | high | Diogo Goiana | As a *User*, I want to perform an exact match search, so that I can find results that match my search query precisely. |
| US002   | Full-text Search          | high | Diogo Goiana | As a *User*, I want to perform a full-text search, so that I can find items that contain my search query within its content.|
| US003   | News Item                 | high | Mansur Mustafin | As a *User*, I want to be able to access a single news item page, so that I can read a given news item's content. | 
| US004   | News Item Comments        | high | Mansur Mustafin | As a *User*, I want to be able to see the comments of an individual news item, so that I can know other's opinions about the article. | 
| US005   | Top News Feed             | high | Rubem Neto | As a *User*, I want to be able to see the top news feed, so that I can see the most relevant news easily. |
| US006   | Recent News Feed                  | medium    | Rubem Neto | As a *User*, I want to be able to see the most recent news, so that I can see most recent news. |
| US007   | Search over Multiple Attributes   | medium | Rubem Neto | As a *User*, I want to search over multiple attributes, so that I can efficiently find related news by filtering across different fields: title, tags, author, and content. |
| US008   | Contextual Error Messages | medium | Afonso Moura | As a *User*, I want to have Contextual Error Messages, so that I can see if there were any errors and why they happened. |
| US009   | Placeholders in Form Inputs       | medium | Rubem Neto | As a *User*, I want to have placeholders in form input, so that I can be certain on how to fill out a given form input. |
| US010   | Search Filters            | medium | Afonso Moura | As a *User*, I want to search using filters, so that I can see all posts related to my selected filters. |
| US011   | Zen Mode                          | medium | Diogo Goiana | As a *User*, I want to open a news item in Zen mode, so that I can focus entirely on reading the body of the news without any distractions, such as comments, tags, or other page elements. |
| US012   | Contextual Help   | medium | Mansur Mustafin | As a *User*, I want to see hints based on the page context, so that I can avoid getting lost or not knowing what to do. |
| US013   | About Us          | medium | Rubem Neto | As a *User*, I want to be able to see an about us page, so that I can know about some information about the project and the development team. |
| US014   | Main Features     | medium | Afonso Moura | As a *User*, I want to see the website's main features, so that I can see what I can do on the website. |
| US015   | Contacts          | medium | Rubem Neto | As a *User*, I want to be able to see a contact's page, so that I can access the contact information of the website's team. |
| US016   | Ordering Results  | low | Mansur Mustafin | As a *User*, I want to order results based on different attributes, so that I can prioritize the information that is relevant to me. |

<figcaption style="text-align: center;">Table 2: User user stories.</figcaption>

#### 2.2. Visitor

| Identifier | Name | Priority | Responsible | Description |
| ---------- | ---- | -------- | ----------- | ----------- |
| US101   | Login             | high    | Diogo Goiana | As a *Visitor*, I want to log in to the platform, so that I can access personalized features and interact with the content. |
| US102   | Registration      | high    | Mansur Mustafin | As a *Visitor*, I want to register for an account, so that I can become an authenticated user and gain user privileges. |
| US103   | Recover Password      | medium  | Afonso Moura | As a *Visitor*, I want to recover my forgotten password, so that I can regain access to my account. |

<figcaption style="text-align: center;">Table 3: Visitor user stories.</figcaption>

#### 2.3. Blocked User

| Identifier | Name | Priority | Responsible | Description |
| ---------- | ---- | -------- | ----------- | ----------- |
| US201   | Appeal for Unblock | low  | Rubem Neto | As a Blocked User, I want to submit an appeal to have my account unblocked, so that I can request to regain access to the platform. |

<figcaption style="text-align: center;">Table 4: Blocked User user stories.</figcaption>

#### 2.4. Authenticated User

| Identifier | Name | Priority | Responsible | Description |
| ---------- | ---- | -------- | ----------- | ----------- |
| US301   | Logout                | high | Mansur Mustafin | As an *Authenticated User*, I want to log out of my account, so that I can ensure my account's security when I'm done using the platform. |
| US302   | View Profile          | high | Diogo Goiana | As an *Authenticated User*, I want to view my profile, so that I can review my personal information. |
| US303   | Edit Profile          | high | Afonso Moura | As an *Authenticated User*, I want to access a profile editing page, so that I can update my personal information. |
| US304   | User News Feed        | high | Rubem Neto | As a *Authenticated User*, I want to have a personalized news feed tailored for me, so that I can have easy access to news that interests me. |
| US305   | News Item Details     | high | Diogo Goiana | As an *Authenticated User*, I want to see author, publication date, votes for each news, so that I can evaluate the credibility and relevance of the content. |   
| US306   | News Comment Details  | high | Afonso Moura | As an *Authenticated User*, I want to see author, publication date, votes for each comment in a news item, so that I can assess the relevance and trustworthiness of the comments. |
| US307   | Create News Item      | high | Mansur Mustafin | As an *Authenticated User*, I want to post news, so that I can share information with other people and contribute to the dev's news community. |
| US308   | Vote on News Item     | high | Afonso Moura | As an *Authenticated User*, I want to vote on a specific news item, so that I can express my opinion on its relevance or quality. |
| US309   | Comment News Item     | high | Rubem Neto | As an *Authenticated User*, I want to comment on a news item, so that I can express my opinion on it or add more information to it. |
| US310   | View Other Profiles   | high | Diogo Goiana | As an *Authenticated User*, I want to see other users' profiles, so that I can know more about the user (e.g. posts, email, etc...). |
| US311   | Delete Account        | medium | Mansur Mustafin | As an *Authenticated User*, I want to delete my account, so that I can remove my personal information from the platform. |
| US312   | Profile Picture       | medium  | Afonso Moura | As an *Authenticated User*, I want to upload and manage my profile picture, so that I can personalize my account with a visual representation of myself. |
| US313   | View Personal Notifications | medium | Rubem Neto | As an *Authenticated User*, I want to access my personal notifications history, so that I can see notifications that I have received. |
| US314   | Vote on News Comment  | medium | Diogo Goiana | As an *Authenticated User*, I want to vote on a comment, so that I can express my opinion on its relevance or quality. |
| US315   | View Other Users' Reputation| medium | Afonso Moura | As an *Authenticated User*, I want to see the reputation of other users, so that I can know how reliable their news is. |
| US316   | View News' Tags       | medium | Mansur Mustafin | As an *Authenticated User*, I want to see the tags of each individual news, so that I can quickly understand its main topics. |
| US317   | Follow Users          | medium | Diogo Goiana | As an *Authenticated User*, I want to follow other users, so that I can see the user's posts on my feed. |
| US318   | Unfollow Users        | medium | Diogo Goiana | As an *Authenticated User*, I want to unfollow users that I have followed, so that I can adjust my preferences. |
| US319   | Follow Tags           | medium | Rubem Neto | As an *Authenticated User*, I want to follow tags, so that I can see posts with that tag on my feed. |
| US320   | Unfollow Tags         | medium | Rubem Neto | As an *Authenticated User*, I want to unfollow tags that I have followed, so that I can adjust my preferences. |
| US321   | Report User           | low    | Afonso Moura | As an *Authenticated User*, I want to send a report about comment or news item, so that administrators can review it and keep the platform environment safe and respectful. |
| US322   | Propose New Tag       | low    | Afonso Moura | As an *Authenticated User*, I want to propose new news tag, so that I can increase the diversity of news in the platform. |
| US323   | Bookmarks             | low    | Mansur Mustafin | As an *Authenticated User*, I want to add/remove bookmarks on posts, so that I can easily save interesting news items for future reading. |
| US324   | See Bookmarks         | low    | Mansur Mustafin | As an *Authenticated User*, I want to see posts with my bookmarks, so that I can easily revisit and manage the content I've saved. |
| US325   | Toggle notifications  | low    | Diogo Goiana | As an *Authenticated User*, I want to toggle notifications, so that I can control whether I receive alerts or updates. |
<!-- | US3   | Favorite News         | low    | Rubem Neto | As an *Authenticated User*, I want to add/remove news items from favorites, so that I can be able to access more easily the news that I like the most. | -->

<figcaption style="text-align: center;">Table 5: Authenticated User user stories.</figcaption>

#### 2.5. News Author

| Identifier | Name | Priority | Responsible | Description |
| ---------- | ---- | -------- | ----------- | ----------- |
| US401        | Edit News Item                | high   | Diogo Goiana | As a *News Author*, I want to edit an already existing news item, so that I can update the information being displayed to users. |
| US402        | Delete News Item              | high   | Rubem Neto | As a *News Author*, I want to delete a news item, so that I can remove outdated or incorrect information from the platform. |
| US403        | Receive Comment Notifications | medium | Mansur Mustafin | As a *News Author*, I want to be notified when someone comments on my news item, so that I won't miss information. | 
| US404        | Receive Vote Notifications    | medium | Afonso Moura | As a *News Author*, I want to be notified when someone votes on my news item, so that I can understand how my content is being received by the community. |
| US405        | Support for Markdown in Posts | medium | Mansur Mustafin | As a *News Author*, I want to write news in Markdown, so that I can structure my news' body in a more elegant and personalized way. |
| US406        | Set News Item for Followers| low    | Afonso Moura | As a *News Author*, I want to create news only available to my followers, so that I incentivize people to follow me. | 

<figcaption style="text-align: center;">Table 6: News Author user stories.</figcaption>

#### 2.6. Comment Author

| Identifier | Name | Priority | Responsible | Description |
| ---------- | ---- | -------- | ----------- | ----------- |
| US501        | Edit Comment                  | high   | Mansur | As a *Comment Author*, I want to edit a comment I previously posted, so that I can correct mistakes or update the content of my comment. |
| US502        | Delete Comment                | high   | Rubem Neto | As a *Comment Author*, I want to remove a comment I previously posted, so that I can delete unwanted content from the platform. |
| US503        | Receive Comment Notifications | medium | Diogo Goiana | As a *Comment Author*, I want to be notified when someone replies on my comment, so that I won't miss information. | 
| US504        | Receive Vote Notifications    | medium | Afonso Moura |As a *Comment Author*, I want to be notified when someone votes on my comment, so that I can understand how my content is being received by the community. |

<figcaption style="text-align: center;">Table 7: Comment Author user stories.</figcaption>

#### 2.7. Administrator

| Identifier | Name | Priority | Responsible | Description |
| ---------- | ---- | -------- | ----------- | ----------- |
| US601   | Create User Accounts  | high | Rubem Neto | As an *Administrator*, I want to manually create new user accounts, so that I can onboard users who need assistance. |
| US602   | Edit User Accounts    | high | Afonso Moura | As an *Administrator*, I want to edit user account information, so that I can maintain records. |
| US603   | Search User Accounts  | high | Diogo Goiana | As an *Administrator*, I want to search for user accounts by criteria such as username, email, so that I can quickly find specific users for management purposes. |
| US604   | Delete User Accounts  | medium | Mansur Mustafin | As an *Administrator*, I want to delete user accounts, so that I can remove fraudulent content. |
| US605   | Block User Accounts   | medium | Afonso Moura | As an *Administrator*, I want to block user accounts, so that I can restrict access to users and maintain a safe platform. | 
| US606   | Unblock User Accounts | medium | Diogo Goiana |  As an *Administrator*, I want to unblock user accounts, so that users who have been blocked can regain access to the platform. |
| US607   | Manage Tag Proposals  | medium | Mansur Mustafin | As an *Administrator*, I want to view all proposals for a tag creation, so that I can decide if it will contribute to a better diversity in the news feed. | 
| US611   | Elevate User          | medium | Mansur Mustafin | As an *Administrator*, I want to elevate a user up to admin privileges, so that I can add more admins to the platform. |
| US608   | View All Reports      | low | Afonso Moura | As an *Administrator*, I want to view all reports submitted by users, so that I can review users' reported content and take appropriate action. |
| US609   | Take Action on Reports| low | Diogo Goiana | As an *Administrator*, I want to take actions like deleting content, blocking users, or deleting reports, so that I can resolve reports fast. |
| US610   | Create Tag            | low | Rubem Neto | As an *Administrator*, I want to create new tags, so that I can improve the discoverability of content on the platform. |
| US612   | View Unblock Appeals  | low | Mansur Mustafin | As an *Administrator*, I want to view all appeals for unblock, so that I can review them and decide on appropriate actions. | 

<figcaption style="text-align: center;">Table 8: Administrator user stories.</figcaption>

### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.

#### 3.1. Business rules

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| BR01 | Deleted Accounts           | Upon account deletion, user-shared information must be anonymized. |
| BR02 | User Reputation            | The user reputation is calculated based on the following rules: <div><ul><li>Your post is upvoted [10]</li><li>Your post is downvoted [-10]</li><li>Your post is banned or removed [-100]</li><li>Your comment is upvoted [50]</li><li>Your comment is downvoted [-50]</li><li>You report a post and it got removed by a admin [100]</li></ul></div>|
| BR03 | Delete Posts or Comments   | A post or comment cannot be deleted by its author if it has received votes or comments. |
| BR04 | Own Posts                  | Users can vote, comment and review their own posts. |
| BR05 | Post  and Comments Date    | The timestamp displayed for posts and comments must always show a time that is greater than or equal to the actual time when the content was published. |
| BR06 | Unique Username            | Each user must have a unique username across the platform to avoid identity confusion. | 
| BR07 | Posts Limit                | Each user cannot make more than 10 posts per day. | 
| BR08 | Likes per Post             | A given user can only like or dislike a post once. | 
| BR09 | Unique Report per Item     | Users cannot report a post or comment more than once. |
| BR10 | Omit Posts                 | After a post gets 10 reports, the post is omitted from the top news feed and user's feed. | 
| BR11 | Minimum Age                | To use the platform, Users must be at least 13 years old. | 
| BR12 | Unique News Items          | Users cannot have two identical posts on the platform at the same time. |
| BR13 | Reports per day            | Users can only make 3 reports per day. |

<figcaption style="text-align: center;">Table 9: Business Rules.</figcaption>

#### 3.2. Technical requirements

> The highlighted items are the most critical technical requirements for the everyday.dev platform.

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| TR01 | Performance    | The system must respond to a user request within 2 seconds. |
| TR02 | Robustness     | The system must continue functioning in the event of a runtime error. |
| **TR03** | **Scalability**    | **The system must be able to scale according to an increase in the number of users and their actions.<br><br> everyday.dev is designed to uphold a high number of posts and comments for any given user, therefore having a good scalability is critical.** |
| TR04 | Accessibility  | The system must ensure accessibility for all users, regardless of disabilities. |
| **TR05** | **Web Application** | **The system must be a web application implemented using dynamic and responsive pages(HTML, CSS, JS, PHP). There should be no external dependencies for the system to work.<br><br> Since one of the main focuses of the application is to provide easy to access to information, it must be accessible without any external dependencies.** |
| TR06 | Database       | The system must be implemented using PostgreSQL database management system. |
| TR07 | Security | The system must secure all users' data from malicious attacks. |
| **TR08** | **Usability**| **The system must be designed in a way that the user experience is intuitive and easy to understand.<br><br> everyday.dev is designed for users to spend some time reading posts, so the system must take user experience into consideration at all times, so that the user can focus on the news content.** |
| TR09 | Portability    | The system must be accessible by different devices(Mobile, Linux, macOS, etc...). |


<figcaption style="text-align: center;">Table 10: Technical Requirements.</figcaption>

#### 3.3. Restrictions

<!-- A restriction on the design limits the degree of freedom in the search for a solution -->

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| C01        | Project Timeline | The project must be presented by mid-December. |
<figcaption style="text-align: center;">Table 11: Restrictions.</figcaption>

---

## A3: Information Architecture

<!-- > Brief presentation of the artifact goals. -->

> This artifact is a concise summary of the information architecture for `everyday.dev`, aiming to clarify user requirements, test the user interface, and support iterative design improvements. It includes key components for organizing and refining the product's structure and functionality.
> 
> It consists of two sections: the sitemap and the wireframes.

### 1. Sitemap

> A Sitemap can be seen as a visual representation of a website structure. Its main goal is to present the website's pages and how they connect.

<!-- > Sitemap presenting the overall structure of the web application.  
> Each page must be identified in the sitemap.  
> Multiple instances of the same page (e.g. student profile in SIGARRA) are presented as page stacks. -->

<img src="uploads/363071417070fd49ebc21d473710ab32/LBAW_Sitemap.png" alt="Sitemap diagram">
<figcaption style="text-align: center;">Figure 2: everyday.dev sitemap.</figcaption>

### 2. Wireframes

> A wireframe is a visual guide used in web and app design to outline the basic structure and layout of a page or screen. It serves as a blueprint, showing where elements would be and how would they look like without including detailed design elements.

> For **everyday.dev** webapp system, the wireframes for the homepage (UI01), single news item page (UI20) and profile page (UI07) are presented in Figures 3, 4 and 5, respectively.


#### UI01: Home Page

<img src="uploads/91936bc6bcf1cd7d1fd32e0965efe6ed/landing.png" alt="Landing page diagram">
<figcaption style="text-align:center;">Figure 3: everyday.dev home page(UI01) wireframe.</figcaption>

#### UI20: News Item Page

<img src="uploads/bb754e6398fbb536034adc2e6e135b72/item_page.png" alt="Item page wireframe">
<figcaption style="text-align: center;">Figure 4: everyday.dev news item page(UI20) wireframe.</figcaption>

#### UI07: User Profile Page

<img src="uploads/43123db24ac75e0285b044a9c66949a3/profile_page.png" alt="Profile page wireframe">
<figcaption style="text-align: center;">Figure 5: everyday.dev profile page(UI07) wireframe.</figcaption>


---


## Revision history

Changes made to the first submission:
1. BR02 -> updated the reputation calculation rules
2. Actors diagram -> Updated the diagram to show that *Blocked User* is now an extension of *User*.
3. US604 (View Unblock Appeals) -> Renamed to US612 and assigned a priority of `low`.
4. US007 -> Specified the attributes that will be used in the search functionality.
5. OAuth API Specification
6. US611 -> medium priority

***
GROUP24041, 03/10/2024

* Afonso Moura, up202207931@fe.up.pt 
* Diogo Goiana, up202207944@fe.up.pt
* Mansur Mustafin, up202102355@fe.up.pt
* Rubem Neto, up202207086@fe.up.pt (Editor)