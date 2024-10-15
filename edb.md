# EBD: Database Specification Component

> everyday.dev is a community-driven platform designed to revolutionize how developers and tech enthusiasts share, discuss, and curate industry news. It will empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

## A4: Conceptual Data Model

> This artifact details the platform's data structure through a UML class diagram, illustrating the entities, their associations, and any relevant constraints or dependencies.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

### 2. Additional Business Rules
 
> Business rules can be included in the UML diagram as UML notes or in a table in this section.


---


## A5: Relational Schema, validation and schema refinement

> Brief presentation of the artifact goals.

### 1. Relational Schema

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.  
> Relation schemas are specified in the compact notation:  

<!--
| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | Table1(<ins>id</ins>, attribute **NN**)                     |
| R02                | Table2(<ins>id</ins>, attribute → Table1 **NN**)            |
| R03                | Table3(<ins>id</ins>, id2 → Table2, attribute **UK NN**)   |
| R04                | Table4((<ins>id1</ins>, <ins>id2</ins>) → Table3, id3, attribute **CK** attribute > 0) |
-->

| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R1 | user(<ins>id</ins>, username **UK** **NN**, public_name **NN**, password **NN**, image_path, email **UK** **NN**, created_at **NN** **DF** Today **CK** created_at <= Today, rank **NN** **DF** 'noobie' **CK** rank IN Ranking, status **NN** **CK** status IN UserStatus, reptation **NN** **DF** 0, is_admin **NN** **DF** False ) |
| R2 |  news_post(<ins>id</ins>, title **NN**, created_at **NN** **DF** Today **CK** created_at <= Today, changed_at **CK** changed_at <= Today **DF** NULL, content **NN**, hash **NN**, is_public **NN** **DF** True, image_path, /upvotes **NN** **DF** 0 **CK** /upvotes >= 0, /downvotes **NN** **DF** 0 **CK** /downvotes >= 0, author_id -> user **NN** ) <br> **CK** created_at < changed_at |
| R3 | comment(<ins>id</ins>, created_at **NN** **DF** Today **CK** created_at <= Today, content **NN**, author_id -> user **NN**, news_post_id -> news_post, parent_comment_id -> comment, <br> **CK** ( (news_post_id **NN** AND parent_comment_id NULL) OR (parent_comment_id **NN** AND news_post_id NULL) ) ) |
| R4 | vote(<ins>id</ins>, created_at **NN** **DF** Today **CK** created_at <= Today, type **NN** **CK** type in VoteType, user_id -> user **NN**, news_post_id -> news_post, comment_id -> comment, <br> **CK** ( (type = 'PostVote' AND news_post_id **NN** AND comment_id NULL) <br> OR (type = 'CommentVote' AND comment_id **NN** AND news_post_id NULL) ) ) |
| R5 | notification( <ins>id</ins>, is_viewed **NN** **DF** False, created_at **NN** **DF** Today **CK** created_at <= Today, notification_type **NN** **CK** notification_type IN NotificationType, user_id -> user **NN**, news_post_id -> news_post, vote_id -> vote, follower_id -> user, comment_id -> comment, <br> **CK** ( (notification_type = 'PostNotification' AND news_post_id NN) <br> OR (notification_type = 'VoteNotification' AND vote_id NN) <br> OR (notification_type = 'FollowNotification' AND follower_id NN) <br> OR (notification_type = 'CommentNotification' AND comment_id NN) ) ) |
| R6 | report( <ins>id</ins>, created_at **NN** **DF** Today **CK** created_at <= Today, description, report_type **NN** **CK** report_type IN ReportType, reporter_id -> user **NN**, news_post_id -> news_post, comment_id -> comment, reported_user_id -> user, <br> **CK** ( (report_type = 'PostReport' AND news_post_id NN) <br> OR (report_type = 'CommentReport' AND comment_id NN) <br> OR (report_type = 'UserReport' AND reported_user_id NN) ) <br> AND (reporter_id <> reported_user_id) ) |
| R7 | tag( <ins>id</ins>, name **UK** **NN** ) |
| R8 | news_post_tag(<ins>news_post_id</ins> -> news_post, <ins>tag_id</ins> -> tag ) |
| R9 | tag_proposal(<ins>id</ins>, description **NN**, is_resolver **NN** **DF** False, proposer_id -> user **NN**) |
| R10 | unblock_appeal(<ins>id</ins>, description **NN**, is_resolved **NN** **DF** False, user_id -> user **NN** ) |
| R11 | follows(<ins>follower_id</ins> -> user **NN**, <ins>followed_id</ins> -> user **NN**, <br> **CK** follower_id != followed_id ) |
| R12 | user_tag_subscribes( <ins>user_id</ins> -> user, <ins>tag_id</ins> -> tag )
| R13 | bookmarks( <ins>user_id</ins> -> user, <ins>news_post_id</ins> -> news_post ) |

<figcaption style="text-align: center;">Table 1: Relational Schema.</figcaption>

Legend:

* **UK** - UNIQUE;
* **NN** - NOT NULL;
* **DF** - DEFAULT;
* **CK** - CHECK.

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:  

<!--
| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | DATE DEFAULT CURRENT_DATE      |
| Priority    | ENUM ('High', 'Medium', 'Low') |
-->

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | DATE DEFAULT CURRENT_DATE      |
| Ranking     | ENUM ('noobie', 'code monkey', 'spaghetti code chef', 'rock star', '10x developer', '404 error evader') |
| UserStatus  | ENUM ('active', 'blocked', 'pending') |
| VoteType    | ENUM ('upvote', 'downvote') |
| NotificationType | ENUM ('PostNotification', 'VoteNotification', 'FollowNotification', 'CommentNotification') |
| ReportType  | ENUM ('PostReport', 'UserReport', 'CommentReport') |


<figcaption style="text-align: center;">Table 2: Domains.</figcaption>

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **TABLE R01**   | user                           |
| --------------  | ---                            |
| **Keys**        | { id }, { email }, {username}  |
| **Functional Dependencies:** |                   |
| FD0101          | { id } → {username, public_name, password, image_path, email, created_at, rank, statys, reputation, is_admin}                |
| FD0102          | { email } → {id, username, public_name, password, image_path, email, created_at, rank, statys, reputation, is_admin}    |
| FD0103          | { username } -> {id, public_name, password, image_path, email, created_at, rank, status, reputation, is_admin}                |
| **NORMAL FORM** | BCNF                           |


| **TABLE R02**   | news_post                       |
| --------------  | ---                            |
| **Keys**        | { id }                         |
| **Functional Dependencies:** |                   |
| FD0201          | { id } → {title, created_at, changed_at, content, hash, is_public, image_path, upvotes, downvotes, author_id}         |
| **NORMAL FORM** | BCNF                           |


| **TABLE R03**   | comment                        |
| --------------  | ---                            |
| **Keys**        | { id }  |
| **Functional Dependencies:** |                   |
| FD0301          | { id } → {created_at, content, author_id, news_post_id, parent_comment_id}             |
| **NORMAL FORM** | BCNF                           |


| **TABLE R04**   | vote                        |
| --------------  | ---                            |
| **Keys**        | { id }  |
| **Functional Dependencies:** |                   |
| FD0401          | { id } → {created_at, type, user_id, news_post_id, comment_id}             |
| **NORMAL FORM** | BCNF                           |


| **TABLE R05**   | notification                        |
| --------------  | ---                            |
| **Keys**        | { id }  |
| **Functional Dependencies:** |                   |
| FD0501          | { id } → {is_viewed, created_at, notification_type, user_id, news_post_id, vote_id, follower_id, comment_id}             |
| **NORMAL FORM** | BCNF                           |


| **TABLE R06**   | report                        |
| --------------  | ---                            |
| **Keys**        | { id }  |
| **Functional Dependencies:** |                   |
| FD0601          | { id } → {created_at, description, report_type, reporter_id, news_post_id, comment_id, reported_user_id}             |
| **NORMAL FORM** | BCNF                           |


| **TABLE R07**   | tag                        |
| --------------  | ---                            |
| **Keys**        | { id }, { name }  |
| **Functional Dependencies:** |                   |
| FD0701          | { id } → { name }             |
| FD0702          | { name } → { id }             |
| **NORMAL FORM** | BCNF                           |


| **TABLE R08**   | news_post_tag                       |
| --------------  | ---                            |
| **Keys**        | { news_post_id }, { tag_id }  |
| **Functional Dependencies:** | *none* |
| **NORMAL FORM** | BCNF                           |


| **TABLE R09**   | tag_proposal                       |
| --------------  | ---                            |
| **Keys**        | { id }  |
| **Functional Dependencies:** |                   |
| FD0901          | { id } -> {description, is_resolved, proposer_id}             |
| **NORMAL FORM** | BCNF                           |


| **TABLE R10**   | unblock_appeal                       |
| --------------  | ---                            |
| **Keys**        | { id }  |
| **Functional Dependencies:** |                   |
| FD01001         | { id } -> {description, is_resolved, user_id}             |
| **NORMAL FORM** | BCNF                           |


| **TABLE R11**   | follows                       |
| --------------  | ---                            |
| **Keys**        | { follower_id }, { followed_id }  |
| **Functional Dependencies:** | *none* |
| **NORMAL FORM** | BCNF                           |


| **TABLE R12**   | user_tag_subscribes                       |
| --------------  | ---                            |
| **Keys**        | { user_id }, { tag_id }  |
| **Functional Dependencies:** | *none* |
| **NORMAL FORM** | BCNF                           |


| **TABLE R13**   | bookmarks                       |
| --------------  | ---                            |
| **Keys**        | { user_id }, { news_post_id }  |
| **Functional Dependencies:** | *none* |
| **NORMAL FORM** | BCNF                           |


> If necessary, description of the changes necessary to convert the schema to BCNF.  
> Justification of the BCNF.  


---


## A6: Indexes, triggers, transactions and database population

> Brief presentation of the artifact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | Table1        | units|dozens|hundreds|etc | order per time |
| R02                | Table2        | units|dozens|hundreds|etc | dozens per month |
| R03                | Table3        | units|dozens|hundreds|etc | hundreds per day |
| R04                | Table4        | units|dozens|hundreds|etc | no growth |


### 2. Proposed Indices

#### 2.1. Performance Indices
 
> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Cardinality**     | Attribute cardinality: low/medium/high |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||


#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||


### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  | Trigger description, including reference to the business rules involved |
| `SQL code`                                             ||

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference   | Transaction Name                    |
| --------------- | ----------------------------------- |
| Justification   | Justification for the transaction.  |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code`                                   ||


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
> 
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

> The complete database creation must be included here and also as a script in the repository.

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.

---


## Revision history

No changes have been made yet.

***
GROUP24041, 10/10/2024

* Afonso Moura, up202207931@fe.up.pt 
* Diogo Goiana, up202207944@fe.up.pt
* Mansur Mustafin, up202102355@fe.up.pt
* Rubem Neto, up202207086@fe.up.pt (Editor)