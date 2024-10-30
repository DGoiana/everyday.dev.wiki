# EBD: Database Specification Component

> everyday.dev is a community-driven platform designed to revolutionize how developers and tech enthusiasts share, discuss, and curate industry news. It will empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

## A4: Conceptual Data Model

> This artifact details the platform's data structure through a UML class diagram, illustrating the entities, their associations, and any relevant constraints or dependencies.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

<img src="uploads/5ffc517983998ac17f6249f65230caad/UML.png" alt="UML Model">
<figcaption style="text-align: center;">Figure 1: Class diagram.</figcaption>

### 2. Additional Business Rules
 
> Business rules that are not represented in the UML model:

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| BR15 | Self-follow            | A user cannot follow themselves. |
| BR16 | Private Posts          | Private posts can only be seen by users that follow its author. |
| BR17 | Upvotes and Downvotes  | Upvotes and downvotes are calculated by the sum of upvotes and downvotes associated to the post. |
| BR18 | Notification limit     | If a notification of vote/follow has been created, a new equal one can only be created after 24 hours. |
| BR19 | Ranking Calculation    | Rankings will be calculated based on the user's reputation, based on the following rules: <div><ul><li>(:999] - "noobie"</li><li>[1000:1999] - "code monkey"</li><li>[2000:2999] - "spaghetti code chef"</li><li>[3000:3999] - "rock star"</li><li>[4000:4999] - "10x developer"</li><li>[5000:) - "404 error evader"</li></ul></div>|
| BR20 | Self-report            | A user cannot report themselves. |
| BR21 | Type of comment        | A comment can be either a comment on a post (parent_comment_id NULL and news_post_id NOT NULL) or a comment on another comment (news_post_id NULL and parent_comment_id NOT NULL). |
| BR22 | Title image            | Each news post can have at **most one image** designated as the title image. | 

---


## A5: Relational Schema, validation and schema refinement

> This artifact includes the relational schema, which outlines how the data will be organized in the database and explains the structure of the tables used to store the information

### 1. Relational Schema

> The Relational Schema consists of relation schemas, attributes, data types (domains), primary keys, foreign keys, and integrity constraints like UNIQUE, DEFAULT, NOT NULL, and CHECK.

> The relation schemas are presented in a concise format, with attributes, data types, and constraints.: 


| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R1 | user(<ins>id</ins>, username **UK** **NN**, public_name **NN**, password **NN**, email **UK** **NN**, created_at **NN** **DF** Today **CK** created_at <= Today, /rank **NN** **DF** 'noobie' **CK** /rank IN Ranking, status **NN** **CK** status IN UserStatus, /reputation **NN** **DF** 0, is_admin **NN** **DF** False ) |
| R2 | news_post(<ins>id</ins>, title **NN**, created_at **NN** **DF** Today **CK** created_at <= Today, changed_at **CK** changed_at <= Today **DF** NULL, content **NN**, for_followers **NN** **DF** True, /upvotes **NN** **DF** 0 **CK** /upvotes >= 0, /downvotes **NN** **DF** 0 **CK** /downvotes >= 0, is_omitted **NN** **DF** False,  author_id -> user **NN** ) <br> **CK** (changed_at NULL OR created_at < changed_at) |
| R3 | comment(<ins>id</ins>, created_at **NN** **DF** Today **CK** created_at <= Today, content **NN**, author_id -> user **NN**, news_post_id -> news_post, parent_comment_id -> comment, <br> **CK** ( (news_post_id **NN** AND parent_comment_id NULL) OR (parent_comment_id **NN** AND news_post_id NULL) ) ) |
| R4 | vote(<ins>id</ins>, created_at **NN** **DF** Today **CK** created_at <= Today, is_upvote **NN**, vote_type **NN** **CK** vote_type in VoteType, user_id -> user **NN**, news_post_id -> news_post, comment_id -> comment, <br> **CK** ( (vote_type = 'PostVote' AND news_post_id **NN** AND comment_id NULL) <br> OR (vote_type = 'CommentVote' AND comment_id **NN** AND news_post_id NULL) ) ) |
| R5 | notification( <ins>id</ins>, is_viewed **NN** **DF** False, created_at **NN** **DF** Today **CK** created_at <= Today, notification_type **NN** **CK** notification_type IN NotificationType, user_id -> user **NN**, news_post_id -> news_post, vote_id -> vote, follower_id -> user, comment_id -> comment, <br> **CK** ( (notification_type = 'PostNotification' AND news_post_id NN) <br> OR (notification_type = 'VoteNotification' AND vote_id NN) <br> OR (notification_type = 'FollowNotification' AND follower_id NN) <br> OR (notification_type = 'CommentNotification' AND comment_id NN) ) ) |
| R6 | report( <ins>id</ins>, created_at **NN** **DF** Today **CK** created_at <= Today, description, report_type **NN** **CK** report_type IN ReportType, reporter_id -> user **NN**, news_post_id -> news_post, comment_id -> comment, reported_user_id -> user, <br> **CK** ( (report_type = 'PostReport' AND news_post_id NN) <br> OR (report_type = 'CommentReport' AND comment_id NN) <br> OR (report_type = 'UserReport' AND reported_user_id NN) ) <br> AND (reporter_id <> reported_user_id) ) |
| R7 | tag( <ins>id</ins>, name **UK** **NN** ) |
| R8 | news_post_tag(<ins>news_post_id</ins> -> news_post, <ins>tag_id</ins> -> tag ) |
| R9 | tag_proposal(<ins>id</ins>, description **NN**, is_resolved **NN** **DF** False, proposer_id -> user **NN**) |
| R10 | unblock_appeal(<ins>id</ins>, description **NN**, is_resolved **NN** **DF** False, user_id -> user **NN** ) |
| R11 | follows(<ins>follower_id</ins> -> user **NN**, <ins>followed_id</ins> -> user **NN**, <br> **CK** follower_id != followed_id ) |
| R12 | user_tag_subscribes( <ins>user_id</ins> -> user, <ins>tag_id</ins> -> tag )
| R13 | bookmarks( <ins>user_id</ins> -> user, <ins>news_post_id</ins> -> news_post ) |
| R14 | image(<ins>id</ins>, path **NN**, type **NN** **CK** image_type in ImageType, news_post_id -> news_post, user_id -> user, <br> **CK** ( (image_type = 'Profile' AND user_id **NN**) <br> OR (image_type = 'PostTitle' AND news_post_id **NN**) <br> OR (image_type = 'PostContent' AND news_post_id **NN**) ) ) |

<figcaption style="text-align: center;">Table 1: Relational Schema.</figcaption>

Legend:

* **UK** - UNIQUE;
* **NN** - NOT NULL;
* **DF** - DEFAULT;
* **CK** - CHECK.

---

### 2. Domains

> The specification of additional domains presented in this section:

| Domain Name | Domain Specification           |
| ----------- | ------------------------------ |
| Today	      | TIMESTAMP DEFAULT CURRENT_TIMESTAMP |
| Ranking     | ENUM ('noobie', 'code monkey', 'spaghetti code chef', 'rock star', '10x developer', '404 error evader') |
| UserStatus  | ENUM ('active', 'blocked', 'pending') |
| VoteType    | ENUM ('PostVote', 'CommentVote') |
| NotificationType | ENUM ('PostNotification', 'VoteNotification', 'FollowNotification', 'CommentNotification') |
| ReportType  | ENUM ('PostReport', 'UserReport', 'CommentReport') |
| ImageType   | ENUM ('Profile', 'PostTitle', 'PostContent') |

<figcaption style="text-align: center;">Table 2: Domains.</figcaption>

### 3. Schema validation

> To validate the Relational Schema derived from the Conceptual Model, all functional dependencies are identified, and each relation schema is normalized.


| **TABLE R01**   | user                           |
| --------------  | ---                            |
| **Keys**        | { id }, { email }, {username}  |
| **Functional Dependencies:** |                   |
| FD0101          | { id } → {username, public_name, password, email, created_at, rank, status, reputation, is_admin}                |
| FD0102          | { email } → {id, username, public_name, password, email, created_at, rank, status, reputation, is_admin}    |
| FD0103          | { username } -> {id, public_name, password, email, created_at, rank, status, reputation, is_admin}                |
| **NORMAL FORM** | BCNF                           |


| **TABLE R02**   | news_post                       |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD0201          | { id } → {title, created_at, changed_at, content, for_followers, upvotes, downvotes, is_omitted, author_id}         |
| **NORMAL FORM** | BCNF                            |


| **TABLE R03**   | comment                         |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD0301          | { id } → {created_at, content, author_id, news_post_id, parent_comment_id}             |
| **NORMAL FORM** | BCNF                            |


| **TABLE R04**   | vote                            |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD0401          | { id } → {created_at, vote_type, user_id, is_upvote, news_post_id, comment_id}             |
<!-- TOOD:
| FD0402          | { user_id, news_post_id } → {id, created_at, vote_type, is_upvote, comment_id}             |
| FD0403          | { user_id, comment_id } → {id, created_at, vote_type, is_upvote, news_post_id}             | -->

| **NORMAL FORM** | BCNF                            |


| **TABLE R05**   | notification                    |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD0501          | { id } → {is_viewed, created_at, notification_type, user_id, news_post_id, vote_id, follower_id, comment_id}             |
| **NORMAL FORM** | BCNF                            |


| **TABLE R06**   | report                          |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD0601          | { id } → {created_at, description, report_type, reporter_id, news_post_id, comment_id, reported_user_id}             |
| **NORMAL FORM** | BCNF                            |


| **TABLE R07**   | tag                             |
| --------------  | ---                             |
| **Keys**        | { id }, { name }                |
| **Functional Dependencies:** |                    |
| FD0701          | { id } → { name }               |
| FD0702          | { name } → { id }               |
| **NORMAL FORM** | BCNF                            |


| **TABLE R08**   | news_post_tag                   |
| --------------  | ---                             |
| **Keys**        | { news_post_id, tag_id }        |
| **Functional Dependencies:** | *none*             |
| **NORMAL FORM** | BCNF                            |


| **TABLE R09**   | tag_proposal                    |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |    
| FD0901          | { id } -> {description, is_resolved, proposer_id}             |
| **NORMAL FORM** | BCNF                            |


| **TABLE R10**   | unblock_appeal                  |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD1001         | { id } -> {description, is_resolved, user_id} |
| **NORMAL FORM** | BCNF                            |


| **TABLE R11**   | follows                         |
| --------------  | ---                             |
| **Keys**        | { follower_id, followed_id }    |
| **Functional Dependencies:** | *none*             |
| **NORMAL FORM** | BCNF                            |


| **TABLE R12**   | user_tag_subscribes             |
| --------------  | ---                             |
| **Keys**        | { user_id, tag_id }             |
| **Functional Dependencies:** | *none*             |
| **NORMAL FORM** | BCNF                            |


| **TABLE R13**   | bookmarks                       |
| --------------  | ---                             |
| **Keys**        | { user_id, news_post_id }       |
| **Functional Dependencies:** | *none*             |
| **NORMAL FORM** | BCNF                            |


| **TABLE R14**   | image                           |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD01401         | { id } -> {path, image_type, news_post_id, user_id}  |
| **NORMAL FORM** | BCNF                            |

<!-- > If necessary, description of the changes necessary to convert the schema to BCNF.  
> Justification of the BCNF.   -->

> All of the Functional Dependencies (FD) present in this section are in BCNF form, because the closure of the left side on each FD contains all the attributes in the relation, making it a superkey. (By definition.)

---


## A6: Indexes, triggers, transactions and database population

> This artifact defines physical schema of the database, the proposed indices, information about the triggers and the transactions. Also, it contains the database workload, the complete database creation script, including the necessary constraints, index and triggers. Finally, a script to populate the database.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
| ----------------- | --------------------- | ------| --------- |
| R01               | user                  | 10k   | 10/day    |
| R02               | news_post             | 10k   | 100/day   |
| R03               | comment               | 100k  | 100/day   |
| R04               | vote                  | 100k  | 1k/day    |
| R05               | notification          | 100k  | 1k/day    |
| R06               | report                | 1k    | 10/day    |
| R07               | tag                   | 10    | 1/month   |
| R08               | news_post_tag         | 10k   | 200/day   |
| R09               | tag_proposal          | 10    | 10/month  |
| R10               | unblock_appeal        | 10    | 10/day    |
| R11               | follows               | 10k   | 100/day   |
| R12               | user_tag_subscribes   | 10k   | 100/day   |
| R13               | bookmarks             | 10k   | 100/day   |
| R14               | image                 | 10k   | 100/day   | 

### 2. Proposed Indices

#### 2.1. Performance Indices
 
> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX001      |
| ---                 | ---         |
| **Relation**        | news_post   |
| **Attribute**       | author_id   |
| **Type**            | B-Tree      |
| **Cardinality**     | Medium      |
| **Clustering**      | Yes         |
| **Justification**   | To efficiently retrieve all news posts by a specific author and optimize profile and feed queries (such as displaying news from followed authors), a B-Tree index will be used due to its suitability for clustering. This choice is based on the low update frequency and medium cardinality of the data and the frequent use of range-based queries. |
| `SQL code`          ||
```sql
CREATE INDEX idx_news_post_author_id ON news_post USING btree (author_id);

CLUSTER news_post USING idx_news_post_author_id;
```


| **Index**           | IDX002                                  |
| ---                 | ---                                     |
| **Relation**        | news_post                               |
| **Attribute**       | created_at                              |
| **Type**            | B-Tree                                  |
| **Cardinality**     | High                                    |
| **Clustering**      | No                                      |
| **Justification**   | To quickly retrieve the most recent news items, improving the performance of recent news feeds. B-Tree type will be used, because queries are ranged-based with comparation (`<`) by time. |
| `SQL code`          ||

```sql
CREATE INDEX idx_news_post_created_at ON news_post USING btree (created_at);
```

| **Index**           | IDX003      |
| ---                 | ---         |
| **Relation**        | comments    |
| **Attribute**       | news_post_id|
| **Type**            | Hash        |
| **Cardinality**     | Medium      |
| **Clustering**      | No          |
| **Justification**   | To efficiently retrieve comments associated with a specific news post, optimizing queries that filter by news_post_id. The filtering will be made by comparison (`=`), making hash indexing the most suitable choice. Clustering will not be used due to the high update frequency of comments in a given post. |
| `SQL code`          ||

```sql
CREATE INDEX idx_comments_news_post_id ON comment USING hash (news_post_id);
```


#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX101                                 |
| ---                 | ---                                    |
| **Relation**        | news_post                              |
| **Attribute**       | title, content                         |
| **Type**            | GIN                                    |
| **Clustering**      | No                                     |
| **Justification**   | Enable efficient full-text search of the posts based on title and content. The index type is GIN because the indexed fields are not expected to change often and it faster then GiST. |
| `SQL code`                                                  ||

```sql
-- Add to store computed ts_vectors.
ALTER TABLE news_post
ADD COLUMN tsvectors TSVECTOR;

-- Function automatically update ts_vectors
CREATE FUNCTION news_post_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = (
            setweight(to_tsvector('english', NEW.title), 'A') ||
            setweight(to_tsvector('english', NEW.content), 'B')
        );
    ELSIF TG_OP = 'UPDATE' THEN
        IF (NEW.title <> OLD.title OR NEW.content <> OLD.content) THEN
            NEW.tsvectors = (
                setweight(to_tsvector('english', NEW.title), 'A') ||
                setweight(to_tsvector('english', NEW.content), 'B')
            );
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Trigger before insert or update
CREATE TRIGGER news_post_search_update
    BEFORE INSERT OR UPDATE ON news_post
    FOR EACH ROW
    EXECUTE FUNCTION news_post_search_update();

-- Create GIN index
CREATE INDEX idx_news_post_search ON news_post USING GIN (tsvectors);
```

| **Index**           | IDX102                                  |
| ---                 | ---                                     |
| **Relation**        | comment                                 |
| **Attribute**       | content                                 |
| **Type**            | GIN                                     |
| **Clustering**      | No                                      |
| **Justification**   | Enable efficient full-text search of the post's comments based its content. The index type is GIN because the indexed fields are not expected to change often and it faster then GiST. |
| `SQL code`                                                  ||

```sql
-- Add to store computed ts_vectors.
ALTER TABLE comment
ADD COLUMN tsvectors TSVECTOR;

-- Function automatically update ts_vectors
CREATE FUNCTION news_comment_search_update() RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.tsvectors = to_tsvector('english', NEW.content);
    ELSIF TG_OP = 'UPDATE' THEN
        IF (NEW.content <> OLD.content) THEN
            NEW.tsvectors = to_tsvector('english', NEW.content);
        END IF;
    END IF;
    RETURN NEW;
END $$
LANGUAGE plpgsql;

-- Trigger before insert or update
CREATE TRIGGER news_comment_search_update
    BEFORE INSERT OR UPDATE ON comment
    FOR EACH ROW
    EXECUTE FUNCTION news_comment_search_update();

-- Create GIN index
CREATE INDEX idx_news_comment_search ON comment USING GIN (tsvectors);
```


### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  |  Updates "changed_at" timestamp whenever a news_post record is modified. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION update_changed_at()
RETURNS TRIGGER AS $$
BEGIN
    NEW.changed_at := CURRENT_TIMESTAMP;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_update_changed_at
BEFORE UPDATE ON news_post
FOR EACH ROW
EXECUTE FUNCTION update_changed_at();
```

| **Trigger**      | TRIGGER02                              |
| ---              | ---                                    |
| **Description**  |  Creates a notification for the user who authored a post whenever a new vote is recorded. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION create_vote_notification()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO notification (is_viewed, created_at, notification_type, user_id, vote_id, news_post_id, comment_id)
    VALUES (FALSE, CURRENT_TIMESTAMP, 'VoteNotification', NEW.user_id, NEW.id, NEW.news_post_id, NULL);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_create_vote_notification
AFTER INSERT ON vote
FOR EACH ROW
EXECUTE FUNCTION create_vote_notification();
```

| **Trigger**      | TRIGGER03                              |
| ---              | ---                                    |
| **Description**  |  Creates a notification for the user who authored a comment whenever a new vote is recorded. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION create_vote_notification_b()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO notification (is_viewed, created_at, notification_type, user_id, vote_id, news_post_id, comment_id)
    VALUES (FALSE, CURRENT_TIMESTAMP, 'VoteNotification', NEW.user_id, NEW.id, NULL, NEW.comment_id);
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_create_vote_notification_b
AFTER INSERT ON vote
FOR EACH ROW
EXECUTE FUNCTION create_vote_notification_b();
```

| **Trigger**      | TRIGGER04                              |
| ---              | ---                                    |
| **Description**  |  Creates a tag when a tag_proposal is marked as resolved (is_resolver = TRUE). |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION create_tag_from_proposal()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.is_resolved = TRUE THEN
        INSERT INTO tag (name) VALUES (NEW.description);
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_create_tag_from_proposal
AFTER UPDATE ON tag_proposal
FOR EACH ROW
WHEN (NEW.is_resolved = TRUE)
EXECUTE FUNCTION create_tag_from_proposal();
```


| **Trigger**      | TRIGGER05                              |
| ---              | ---                                    |
| **Description**  |  Deletes all comments associated with a post when the post is deleted. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION delete_related_comments()
RETURNS TRIGGER AS $$
BEGIN
    DELETE FROM comment WHERE news_post_id = OLD.id;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_delete_related_comments
AFTER DELETE ON news_post
FOR EACH ROW
EXECUTE FUNCTION delete_related_comments();
```

| **Trigger**      | TRIGGER06                              |
| ---              | ---                                    |
| **Description**  |  Anonymizes user-shared information upon account deletion. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION anonymize_user_data()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE news_post SET author_id = NULL WHERE author_id = OLD.id;
    UPDATE comment SET author_id = NULL WHERE author_id = OLD.id;
    UPDATE vote SET user_id = NULL WHERE user_id = OLD.id;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_anonymize_user_data
AFTER DELETE ON "user"
FOR EACH ROW
EXECUTE FUNCTION anonymize_user_data();
```

| **Trigger**      | TRIGGER07                              |
| ---              | ---                                    |
| **Description**  |  Automatically calculates and updates a user's reputation based on upvotes/downvotes on his posts. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION update_reputation_on_post_vote()
RETURNS TRIGGER AS $$
BEGIN
    IF (NEW.is_upvote = TRUE) THEN
        UPDATE "user" SET reputation = reputation + 10 WHERE id = NEW.user_id;
    ELSIF (NEW.is_upvote = FALSE) THEN
        UPDATE "user" SET reputation = reputation - 10 WHERE id = NEW.user_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_reputation_post_vote
AFTER INSERT ON vote
FOR EACH ROW
WHEN (NEW.vote_type = 'PostVote')
EXECUTE FUNCTION update_reputation_on_post_vote();
```

| **Trigger**      | TRIGGER08                              |
| ---              | ---                                    |
| **Description**  |  Automatically calculates and updates a user's reputation based on upvotes/downvotes on his comments. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION update_reputation_on_comment_vote()
RETURNS TRIGGER AS $$
BEGIN
    IF (NEW.is_upvote = TRUE) THEN
        UPDATE "user" SET reputation = reputation + 50 WHERE id = NEW.user_id;
    ELSIF (NEW.is_upvote = FALSE) THEN
        UPDATE "user" SET reputation = reputation - 50 WHERE id = NEW.user_id;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_reputation_comment_vote
AFTER INSERT ON vote
FOR EACH ROW
WHEN (NEW.vote_type = 'CommentVote')
EXECUTE FUNCTION update_reputation_on_comment_vote();
```


| **Trigger**      | TRIGGER09                              |
| ---              | ---                                    |
| **Description**  |  Automatically calculates and updates a user's reputation when a post is removed or omitted. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION update_reputation_on_post_removal()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE "user" SET reputation = reputation - 100 WHERE id = OLD.author_id;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_reputation_post_removal
AFTER DELETE ON news_post
FOR EACH ROW
EXECUTE FUNCTION update_reputation_on_post_removal();
```

| **Trigger**      | TRIGGER10                              |
| ---              | ---                                    |
| **Description**  |  Ensures that a user's reputation is only calculated if they have at least 10 votes. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION enforce_reputation_requirements()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM vote WHERE user_id = NEW.user_id) < 10 THEN
        UPDATE "user" SET reputation = 0 WHERE id = NEW.user_id;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_enforce_reputation_requirements
AFTER INSERT OR DELETE ON vote
FOR EACH ROW
EXECUTE FUNCTION enforce_reputation_requirements();
```

| **Trigger**      | TRIGGER11                              |
| ---              | ---                                    |
| **Description**  |  Prevents users from creating more than 10 posts per day. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION limit_daily_posts()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM news_post WHERE author_id = NEW.author_id AND day(created_at::date) = day(CURRENT_DATE) AND month(created_at::date) = month(CURRENT_DATE) AND year(created_at::date) = year(CURRENT_DATE)) >= 10  THEN
        RAISE EXCEPTION 'User cannot create more than 10 posts per day.';
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_limit_daily_posts
BEFORE INSERT ON news_post
FOR EACH ROW
EXECUTE FUNCTION limit_daily_posts();
```

| **Trigger**      | TRIGGER12                              |
| ---              | ---                                    |
| **Description**  |  Allows a user to like or dislike a post only once. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION enforce_unique_vote()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM vote WHERE user_id = NEW.user_id AND news_post_id = NEW.news_post_id) THEN
        RAISE EXCEPTION 'User can only like or dislike a post once.';
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_enforce_unique_vote
BEFORE INSERT ON vote
FOR EACH ROW
EXECUTE FUNCTION enforce_unique_vote();
```

| **Trigger**      | TRIGGER13                              |
| ---              | ---                                    |
| **Description**  |  Omit posts from the news feed after receiving 10 reports. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION omit_post_after_reports()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM report WHERE news_post_id = NEW.news_post_id) >= 10 THEN
        UPDATE news_post SET is_omitted = TRUE WHERE id = NEW.news_post_id;
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_omit_post_after_reports
AFTER INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION omit_post_after_reports();
```

| **Trigger**      | TRIGGER14                              |
| ---              | ---                                    |
| **Description**  |  Ensures users are at least 13 years old upon registration. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION check_user_age()
RETURNS TRIGGER AS $$
BEGIN
    IF (YEAR(CURRENT_DATE) - YEAR(NEW.birthDate) < 13) THEN
        RAISE EXCEPTION 'User must be at least 13 years old.';
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_check_user_age
BEFORE INSERT ON "user"
FOR EACH ROW
EXECUTE FUNCTION check_user_age();
```

| **Trigger**      | TRIGGER15                              |
| ---              | ---                                    |
| **Description**  |  Prevents users from posting identical posts. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION prevent_duplicate_posts()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM news_post WHERE title = NEW.title AND content = NEW.content AND author_id = NEW.author_id) THEN
        RAISE EXCEPTION 'Duplicate posts are not allowed.';
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_prevent_duplicate_posts
BEFORE INSERT ON news_post
FOR EACH ROW
EXECUTE FUNCTION prevent_duplicate_posts();
```

| **Trigger**      | TRIGGER16                              |
| ---              | ---                                    |
| **Description**  |  Limits users to only making 3 reports per day. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION limit_daily_reports()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM report WHERE reporter_id = NEW.reporter_id AND day(created_at::date) = day(CURRENT_DATE) AND month(created_at::date) = month(CURRENT_DATE) AND year(created_at::date) = year(CURRENT_DATE)) >= 3 THEN
        RAISE EXCEPTION 'User cannot make more than 3 reports per day.';
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_limit_daily_reports
BEFORE INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION limit_daily_reports();
```

| **Trigger**      | TRIGGER17                              |
| ---              | ---                                    |
| **Description**  |  Prevents users from reporting the same post multiple times. |
| **SQL code** ||
```sql 
-- Create the trigger function
CREATE OR REPLACE FUNCTION enforce_unique_report_per_item()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM report WHERE reporter_id = NEW.reporter_id AND 
               news_post_id = NEW.news_post_id) THEN
        RAISE EXCEPTION 'User cannot report the same post more than once.';
    END IF;
    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Create the trigger
CREATE TRIGGER trigger_enforce_unique_report_per_item
BEFORE INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION enforce_unique_report_per_item();
```

### 4. Transactions

> Transactions needed to assure the integrity of the data.  

| SQL Reference   | Transaction Name                    |
| --------------- | ----------------------------------- |
| Transaction     | TRAN01                              |
| Description     | Unblock user and set their unblock appeal as resolved.  |
| Justification   | If an error occurs while a user is being unblocked, a ROLLBACK would be issued. The isolation is Serializable because another transaction might update the same user or unblock_appeal records simultaneously, leading to conflicting changes. |
| Isolation level | Serializable READ WRITE. |
| `Complete SQL Code`                                   ||


```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ WRITE;

UPDATE "user"
SET status = 'active'
WHERE id = user_id AND status = 'blocked';

UPDATE unblock_appeal
SET is_resolved = TRUE
WHERE id = appeal_id;

END TRANSACTION;
```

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
* Mansur Mustafin, up202102355@fe.up.pt (Editor)
* Rubem Neto, up202207086@fe.up.pt 