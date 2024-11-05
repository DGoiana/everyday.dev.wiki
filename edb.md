# EBD: Database Specification Component

> everyday.dev is a community-driven platform designed to revolutionize how developers and tech enthusiasts share, discuss, and curate industry news. It will empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

## A4: Conceptual Data Model

> This artifact details the platform's data structure through a UML class diagram, illustrating the entities, their associations, and any relevant constraints or dependencies.

### 1. Class diagram

> UML class diagram containing the classes, associations, multiplicity and roles.  
> For each class, the attributes, associations and constraints are included in the class diagram.

<img src="uploads/66556ec4ad9e7d8361f7251c02526e4f/UML.png" alt="UML Model">
<figcaption style="text-align: center;">Figure 1: Class diagram.</figcaption>

### 2. Additional Business Rules
 
> Business rules that are not represented in the UML model:

| Identifier | Name | Description |
| ---------- | ---- | ----------- |
| BR14 | Self-follow            | A user cannot follow themselves. |
| BR15 | Private Posts          | Private posts can only be seen by users that follow its author. |
| BR16 | Upvotes and Downvotes  | Upvotes and downvotes are calculated by the sum of upvotes and downvotes associated to the post. |
| BR17 | Ranking Calculation    | Rankings will be calculated based on the user's reputation, based on the following rules: <div><ul><li> <= 999 - "noobie"</li><li>[1000:1999] - "code monkey"</li><li>[2000:2999] - "spaghetti code chef"</li><li>[3000:3999] - "rock star"</li><li>[4000:4999] - "10x developer"</li><li> >= 5000 - "404 error evader"</li></ul></div>|
| BR18 | Self-report            | A user cannot report themselves. |
| BR19 | Type of comment        | A comment can be either a comment on a post (parent_comment_id NULL and news_post_id NOT NULL) or a comment on another comment (news_post_id NULL and parent_comment_id NOT NULL). |
| BR20 | Title image            | Each news post can have at **most one image** designated as the title image. | 

---


## A5: Relational Schema, validation and schema refinement

> This artifact includes the relational schema, which outlines how the data will be organized in the database and explains the structure of the tables used to store the information

### 1. Relational Schema

> The Relational Schema consists of relation schemas, attributes, data types (domains), primary keys, foreign keys, and integrity constraints like UNIQUE, DEFAULT, NOT NULL, and CHECK.

> The relation schemas are presented in a concise format, with attributes, data types, and constraints.: 


| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R1 | user(<ins>id</ins>, username **UK** **NN**, public_name **NN**, password **NN**, email **UK** **NN**, created_at **NN** **DF** Today **CK** created_at <= Today, rank **NN** **DF** 'noobie' **CK** rank IN Ranking, status **NN** **DF** 'active' **CK** status IN UserStatus, reputation **NN** **DF** 0, is_admin **NN** **DF** False ) |
| R2 | news_post(<ins>id</ins>, title **NN**, created_at **NN** **DF** Today **CK** created_at <= Today, changed_at **CK** changed_at <= Today **DF** NULL, content **NN**, for_followers **NN** **DF** True, upvotes **NN** **DF** 0 **CK** upvotes >= 0, downvotes **NN** **DF** 0 **CK** downvotes >= 0, is_omitted **NN** **DF** False,  author_id -> user **NN** ) <br> **CK** (changed_at NULL OR created_at < changed_at) |
| R3 | comment(<ins>id</ins>, created_at **NN** **DF** Today **CK** created_at <= Today, content **NN**, upvotes **NN** **DF** 0 **CK** upvotes >= 0, downvotes **NN** **DF** 0 **CK** downvotes >= 0, is_omitted **NN** **DF** False, author_id -> user **NN**, news_post_id -> news_post, parent_comment_id -> comment, <br> **CK** ( (news_post_id **NN** AND parent_comment_id NULL) OR (parent_comment_id **NN** AND news_post_id NULL) ) ) |
| R4 | vote(<ins>id</ins>, created_at **NN** **DF** Today **CK** created_at <= Today, is_upvote **NN**, vote_type **NN** **CK** vote_type in VoteType, user_id -> user **NN**, news_post_id -> news_post, comment_id -> comment, <br> **CK** ( (vote_type = 'PostVote' AND news_post_id **NN** AND comment_id NULL) <br> OR (vote_type = 'CommentVote' AND comment_id **NN** AND news_post_id NULL) ) ) |
| R5 | notification( <ins>id</ins>, is_viewed **NN** **DF** False, created_at **NN** **DF** Today **CK** created_at <= Today, notification_type **NN** **CK** notification_type IN NotificationType, user_id -> user **NN**, news_post_id -> news_post, vote_id -> vote, follower_id -> user, comment_id -> comment, <br> **CK** ( (notification_type = 'PostNotification' AND news_post_id NN) <br> OR (notification_type = 'VoteNotification' AND vote_id NN) <br> OR (notification_type = 'FollowNotification' AND follower_id NN) <br> OR (notification_type = 'CommentNotification' AND comment_id NN) ) ) |
| R6 | report( <ins>id</ins>, created_at **NN** **DF** Today **CK** created_at <= Today, description, report_type **NN** **CK** report_type IN ReportType, reporter_id -> user **NN**, news_post_id -> news_post, comment_id -> comment, reported_user_id -> user, <br> **CK** ( (report_type = 'PostReport' AND news_post_id NN) <br> OR (report_type = 'CommentReport' AND comment_id NN) <br> OR (report_type = 'UserReport' AND reported_user_id NN) ) <br> AND (reporter_id <> reported_user_id) ) |
| R7 | tag( <ins>id</ins>, name **UK** **NN** ) |
| R8 | news_post_tag(<ins>news_post_id</ins> -> news_post, <ins>tag_id</ins> -> tag ) |
| R9 | tag_proposal(<ins>id</ins>, description **NN**, is_resolved **NN** **DF** False, proposer_id -> user **NN**) |
| R10 | unblock_appeal(<ins>id</ins>, description **NN**, is_resolved **NN** **DF** False, user_id -> user **NN** ) |
| R11 | follows(<ins>follower_id</ins> -> user **NN**, <ins>followed_id</ins> -> user **NN**, <br> **CK** follower_id <> followed_id ) |
| R12 | user_tag_subscribes( <ins>user_id</ins> -> user, <ins>tag_id</ins> -> tag )
| R13 | bookmarks( <ins>user_id</ins> -> user, <ins>news_post_id</ins> -> news_post ) |
| R14 | image(<ins>id</ins>, path **NN** **UK**, type **NN** **CK** image_type in ImageType, news_post_id -> news_post, user_id -> user, <br> **CK** ( (image_type = 'Profile' AND user_id **NN**) <br> OR (image_type = 'PostTitle' AND news_post_id **NN**) <br> OR (image_type = 'PostContent' AND news_post_id **NN**) ) ) |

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
| UserStatus  | ENUM ('active', 'blocked', 'pending', 'deleted') |
| VoteType    | ENUM ('PostVote', 'CommentVote') |
| NotificationType | ENUM ('PostNotification', 'VoteNotification', 'FollowNotification', 'CommentNotification') |
| ReportType  | ENUM ('PostReport', 'UserReport', 'CommentReport') |
| ImageType   | ENUM ('Profile', 'PostTitle', 'PostContent') |

<figcaption style="text-align: center;">Table 2: Domains.</figcaption>

### 3. Schema validation

> To validate the relational schema derived from the conceptual model, all functional dependencies are identified, and each relation schema is normalized. If any schema does not meet the requirements of Boyce–Codd Normal Form (BCNF), the schema is further refined through normalization.


| **TABLE R01**   | user                           |
| --------------  | ---                            |
| **Keys**        | { id }, { email }, {username}  |
| **Functional Dependencies:** |                   |
| FD0101          | { id } → {username, public_name, password, email, created_at, rank, status, reputation, is_admin}           |
| FD0102          | { email } → {id, username, public_name, password, email, created_at, rank, status, reputation, is_admin}    |
| FD0103          | { username } → {id, public_name, password, email, created_at, rank, status, reputation, is_admin}          |
| **NORMAL FORM** | BCNF                           |

<!-- TODO: check FD {title, author_id, content} -> {...} -->
| **TABLE R02**   | news_post                       |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD0201          | { id } → {title, created_at, changed_at, content, for_followers, upvotes, downvotes, is_omitted, author_id} |
| **NORMAL FORM** | BCNF                            |


| **TABLE R03**   | comment                         |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD0301          | { id } → {created_at, content, upvotes, downvotes, is_omitted, author_id, news_post_id, parent_comment_id}             |
| **NORMAL FORM** | BCNF                            |


| **TABLE R04**   | vote                            |
| --------------  | ---                             |
| **Keys**        | { id }                          |
| **Functional Dependencies:** |                    |
| FD0401          | { id } → {created_at, vote_type, user_id, is_upvote, news_post_id, comment_id}             |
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
| FD01402         | { path } -> {id, image_type, news_post_id, user_id}  |
| **NORMAL FORM** | BCNF                            |

<!-- > If necessary, description of the changes necessary to convert the schema to BCNF.  
> Justification of the BCNF.   -->

> All of the Functional Dependencies (FD) present in this section are in BCNF form, because the closure of the left side on each FD contains all the attributes in the relation, making it a superkey. (By definition.)

---


## A6: Indexes, triggers, transactions and database population

> This artifact provides a comprehensive definition of the physical schema of the database, detailing the proposed indices, along with specific information about the triggers designed to enforce data integrity and the transactions required to manage data consistency during concurrent access.
>
> It also outlines the expected workload the database will handle and a complete database creation script, with all necessary SQL commands to define tables, constraints, indexes, and triggers, ensuring data integrity and efficient data retrieval.
>
> Finally, it provides a separate script with INSERT statements to populate the database with initial data, allowing for a fully operational setup from scratch.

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
| R09               | tag_proposal          | 100   | 10/month  |
| R10               | unblock_appeal        | 100   | 10/month  |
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
| **Justification**   | To quickly retrieve the most recent news items, improving the performance of recent news feeds. B-Tree type will be used, because queries are ranged-based with comparison (`<`) by time. |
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
| **Justification**   | Enable efficient full-text search of the posts based on title and content. The index type is GIN because the indexed fields are not expected to change often and it faster than GiST. |
| `SQL code`                                                  ||

```sql
ALTER TABLE news_post
ADD COLUMN tsvectors TSVECTOR;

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

CREATE TRIGGER news_post_search_update
    BEFORE INSERT OR UPDATE ON news_post
    FOR EACH ROW
    EXECUTE FUNCTION news_post_search_update();

CREATE INDEX idx_news_post_search ON news_post USING GIN (tsvectors);
```

| **Index**           | IDX102                                  |
| ---                 | ---                                     |
| **Relation**        | comment                                 |
| **Attribute**       | content                                 |
| **Type**            | GIN                                     |
| **Clustering**      | No                                      |
| **Justification**   | Enable efficient full-text search of the post's comments based on its content. The index type is GIN because the indexed fields are not expected to change often and it faster then GiST. |
| `SQL code`                                                  ||

```sql
ALTER TABLE comment
ADD COLUMN tsvectors TSVECTOR;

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

CREATE TRIGGER news_comment_search_update
    BEFORE INSERT OR UPDATE ON comment
    FOR EACH ROW
    EXECUTE FUNCTION news_comment_search_update();

CREATE INDEX idx_news_comment_search ON comment USING GIN (tsvectors);
```


### 3. Triggers
 
> User-defined functions and trigger procedures, which introduce control structures to SQL or carry out complex computations, are identified and described to ensure they are trusted by the database server. Each type of function—whether an SQL function, stored procedure, or trigger procedure—can accept parameters of base types, composite types, or a combination of these. Additionally, functions can return either a base type or a composite type and can be defined to return sets of base or composite values as well.  

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  |  Updates "changed_at" timestamp whenever a news_post record is modified. |
| **SQL code** ||
```sql 
CREATE OR REPLACE FUNCTION update_changed_at()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.content <> OLD.content OR NEW.title <> OLD.title THEN
        NEW.changed_at := CURRENT_TIMESTAMP;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_changed_at
BEFORE UPDATE ON news_post
FOR EACH ROW
EXECUTE FUNCTION update_changed_at();
```

| **Trigger**      | TRIGGER02                              |
| ---              | ---                                    |
| **Description**  |  Updates ranking based on reputation. |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION update_user_ranking()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.reputation <= 999 THEN
        NEW.rank := 'noobie';
    ELSIF NEW.reputation BETWEEN 1000 AND 1999 THEN
        NEW.rank := 'code monkey';
    ELSIF NEW.reputation BETWEEN 2000 AND 2999 THEN
        NEW.rank := 'spaghetti code chef';
    ELSIF NEW.reputation BETWEEN 3000 AND 3999 THEN
        NEW.rank := 'rock star';
    ELSIF NEW.reputation BETWEEN 4000 AND 4999 THEN
        NEW.rank := '10x developer';
    ELSE
        NEW.rank := '404 error evader';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_user_ranking
BEFORE UPDATE OF reputation ON "user"
FOR EACH ROW
EXECUTE FUNCTION update_user_ranking();
```

| **Trigger**      | TRIGGER03                              |
| ---              | ---                                    |
| **Description**  |  Prevents users from creating more than 10 posts per day. |
| **SQL code** ||
```sql 
CREATE OR REPLACE FUNCTION limit_daily_posts()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM news_post WHERE author_id = NEW.author_id AND created_at::DATE = CURRENT_DATE) >= 10  THEN
        RAISE EXCEPTION 'User cannot create more than 10 posts per day.';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_limit_daily_posts
BEFORE INSERT ON news_post
FOR EACH ROW
EXECUTE FUNCTION limit_daily_posts();
```

| **Trigger**      | TRIGGER04                              |
| ---              | ---                                    |
| **Description**  |  Omit posts from the news feed after receiving 10 reports. |
| **SQL code** ||
```sql 
CREATE OR REPLACE FUNCTION omit_post_after_reports()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM report WHERE news_post_id = NEW.news_post_id) >= 10 THEN
        UPDATE news_post SET is_omitted = TRUE WHERE id = NEW.news_post_id AND is_omitted = FALSE;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_omit_post_after_reports
AFTER INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION omit_post_after_reports();
```

| **Trigger**      | TRIGGER05                              |
| ---              | ---                                    |
| **Description**  |  Limits users to making no more than 3 reports per day. |
| **SQL code** ||
```sql 
CREATE OR REPLACE FUNCTION limit_daily_reports()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM report WHERE reporter_id = NEW.reporter_id AND created_at::DATE = CURRENT_DATE) >= 3 THEN
        RAISE EXCEPTION 'User cannot make more than 3 reports per day.';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_limit_daily_reports
BEFORE INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION limit_daily_reports();
```

| **Trigger**      | TRIGGER06                              |
| ---              | ---                                    |
| **Description**  |  Prevents the deletion of a news_post if it has any associated comments or votes.  |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION prevent_post_deletion_with_references()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM comment WHERE news_post_id = OLD.id) THEN
        RAISE EXCEPTION 'Cannot delete post: It has associated comments.';
    END IF;

    IF OLD.upvotes > 0 OR OLD.downvotes > 0 THEN
        RAISE EXCEPTION 'Cannot delete post: It has associated votes.';
    END IF;

    RETURN OLD;  
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_prevent_post_deletion_with_references
BEFORE DELETE ON news_post
FOR EACH ROW
EXECUTE FUNCTION prevent_post_deletion_with_references();
```

| **Trigger**      | TRIGGER07                              |
| ---              | ---                                    |
| **Description**  |  Prevents the deletion of a comment if it has any associated comments or votes.  |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION prevent_comment_deletion_with_references()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM comment WHERE parent_comment_id = OLD.id) THEN
        RAISE EXCEPTION 'Cannot delete comment: It has associated replies.';
    END IF;

    IF OLD.upvotes > 0 OR OLD.downvotes > 0 THEN
        RAISE EXCEPTION 'Cannot delete comment: It has associated votes.';
    END IF;

    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_prevent_comment_deletion_with_references
BEFORE DELETE ON comment
FOR EACH ROW
EXECUTE FUNCTION prevent_comment_deletion_with_references();
```

| **Trigger**      | TRIGGER08                              |
| ---              | ---                                    |
| **Description**  | Notifies the author of a post when a comment is made on their post. <br> Notifies the author of a comment when a reply is made to their comment. |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION notify_on_comment() RETURNS TRIGGER AS $$
DECLARE authorid INTEGER;
BEGIN

    IF NEW.news_post_id IS NOT NULL THEN 
        SELECT author_id INTO authorid FROM news_post WHERE id = NEW.news_post_id;
        IF authorid <> NEW.author_id THEN
            INSERT INTO notification (notification_type, user_id, comment_id) 
            VALUES ('CommentNotification', authorid, NEW.id);
        END IF;
    
    ELSIF NEW.parent_comment_id IS NOT NULL THEN
        SELECT author_id INTO authorid FROM comment WHERE id = NEW.parent_comment_id;
        IF authorid <> NEW.author_id THEN
            INSERT INTO notification (notification_type, user_id, comment_id) 
            VALUES ('CommentNotification', authorid, NEW.id);
        END IF;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_on_comment
AFTER INSERT ON comment
FOR EACH ROW
EXECUTE FUNCTION notify_on_comment();
```

| **Trigger**      | TRIGGER09                              |
| ---              | ---                                    |
| **Description**  | Notifies all followers of a user when that user makes a new post. |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION notify_on_new_post()
RETURNS TRIGGER AS $$
BEGIN
    -- Insert a notification for each follower of the post author
    INSERT INTO notification (notification_type, user_id, news_post_id)
    SELECT 'PostNotification', follower_id, NEW.id
    FROM follows
    WHERE followed_id = NEW.author_id;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_on_new_post
AFTER INSERT ON news_post
FOR EACH ROW
EXECUTE FUNCTION notify_on_new_post();
```

| **Trigger**      | TRIGGER10                              |
| ---              | ---                                    |
| **Description**  | Notifies a user when someone follows them. |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION notify_on_follow() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO notification ( notification_type, user_id, follower_id) 
    VALUES ('FollowNotification', NEW.followed_id, NEW.follower_id);

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_on_follow
AFTER INSERT ON follows
FOR EACH ROW
EXECUTE FUNCTION notify_on_follow();
```

| **Trigger**      | TRIGGER11                              |
| ---              | ---                                    |
| **Description**  | Notifies a user when someone votes on their comment or post. |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION notify_on_vote() RETURNS TRIGGER AS $$
DECLARE
    authorid INTEGER;
BEGIN

    IF NEW.vote_type = 'PostVote' THEN
        SELECT author_id INTO authorid FROM news_post WHERE id = NEW.news_post_id;
        
        INSERT INTO notification (notification_type, user_id, vote_id) 
        VALUES ('VoteNotification', authorid, NEW.id);

    ELSIF NEW.vote_type = 'CommentVote' THEN
        SELECT author_id INTO authorid FROM comment WHERE id = NEW.comment_id;
        
        INSERT INTO notification (notification_type, user_id, vote_id) 
        VALUES ('VoteNotification', authorid, NEW.id);
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_on_vote
AFTER INSERT ON vote
FOR EACH ROW
EXECUTE FUNCTION notify_on_vote();
```

| **Trigger**      | TRIGGER12                              |
| ---              | ---                                    |
| **Description**  | Adjusts the reputation of a post's author when the post receives a vote. <br> Increases reputation by 10 for upvotes and decreases by 10 for downvotes.|
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION adjust_reputation_on_post_vote()
RETURNS TRIGGER AS $$
DECLARE
    post_author_id INTEGER;
    reputation_change INTEGER;
BEGIN
    IF TG_OP = 'INSERT' AND NEW.vote_type = 'PostVote' THEN
        IF NEW.is_upvote THEN
            reputation_change := 10;
        ELSE
            reputation_change := -10;
        END IF;
        SELECT author_id INTO post_author_id FROM news_post WHERE id = NEW.news_post_id;
        UPDATE "user" SET reputation = reputation + reputation_change WHERE id = post_author_id;

    ELSIF TG_OP = 'DELETE' AND OLD.vote_type = 'PostVote' THEN
        IF OLD.is_upvote THEN
            reputation_change := -10;
        ELSE
            reputation_change := 10;
        END IF;
        SELECT author_id INTO post_author_id FROM news_post WHERE id = OLD.news_post_id;
        UPDATE "user" SET reputation = reputation + reputation_change WHERE id = post_author_id;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_reputation_on_post_vote
AFTER INSERT OR DELETE ON vote
FOR EACH ROW
EXECUTE FUNCTION adjust_reputation_on_post_vote();
```

| **Trigger**      | TRIGGER13                              |
| ---              | ---                                    |
| **Description**  | Adjusts the reputation of a comment's author when the comment receives a vote. <br> Increases reputation by 50 for upvotes and decreases by 50 for downvotes.  |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION adjust_reputation_on_comment_vote()
RETURNS TRIGGER AS $$
DECLARE
    comment_author_id INTEGER;
    reputation_change INTEGER;
BEGIN
    IF TG_OP = 'INSERT' AND NEW.vote_type = 'CommentVote' THEN
        IF NEW.is_upvote THEN
            reputation_change := 50;
        ELSE
            reputation_change := -50;
        END IF;
        SELECT author_id INTO comment_author_id FROM comment WHERE id = NEW.comment_id;
        UPDATE "user" SET reputation = reputation + reputation_change WHERE id = comment_author_id;

    ELSIF TG_OP = 'DELETE' AND OLD.vote_type = 'CommentVote' THEN
        IF OLD.is_upvote THEN
            reputation_change := -50;
        ELSE
            reputation_change := 50;
        END IF;
        SELECT author_id INTO comment_author_id FROM comment WHERE id = OLD.comment_id;
        UPDATE "user" SET reputation = reputation + reputation_change WHERE id = comment_author_id;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_reputation_on_comment_vote
AFTER INSERT OR DELETE ON vote
FOR EACH ROW
EXECUTE FUNCTION adjust_reputation_on_comment_vote();

```

| **Trigger**      | TRIGGER14                              |
| ---              | ---                                    |
| **Description**  |  Reduces the author's reputation by 100 points when their post is omitted. |
| **SQL code** ||
```sql 
CREATE OR REPLACE FUNCTION update_reputation_on_post_omit()
RETURNS TRIGGER AS $$
BEGIN
    IF (NEW.is_omitted = TRUE AND OLD.is_omitted = FALSE) THEN
        UPDATE "user" SET reputation = reputation - 100 WHERE id = OLD.author_id;
    ELSIF (NEW.is_omitted = FALSE AND OLD.is_omitted = TRUE) THEN
        UPDATE "user" SET reputation = reputation + 100 WHERE id = OLD.author_id;
    END IF;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_reputation_post_omit
AFTER UPDATE OF is_omitted ON news_post
FOR EACH ROW
WHEN (OLD.is_omitted IS DISTINCT FROM NEW.is_omitted)
EXECUTE FUNCTION update_reputation_on_post_omit();
```

| **Trigger**      | TRIGGER15                              |
| ---              | ---                                    |
| **Description**  | Rewards each unique user who reported a post with 100 points in reputation if the post is omitted. |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION adjust_reputation_on_successful_report()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE "user"
    SET reputation = reputation + 100
    FROM (
        SELECT reporter_id
        FROM report
        WHERE news_post_id = NEW.id AND report_type = 'PostReport'
    ) AS unique_reporters
    WHERE "user".id = unique_reporters.reporter_id;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_reputation_on_successful_report
AFTER UPDATE OF is_omitted ON news_post
FOR EACH ROW
WHEN (NEW.is_omitted = TRUE AND OLD.is_omitted = FALSE)
EXECUTE FUNCTION adjust_reputation_on_successful_report();
```

| **Trigger**      | TRIGGER16                              |
| ---              | ---                                    |
| **Description**  | Updates the `upvotes` and `downvotes` counts on a `news_post` whenever a vote is added or removed. |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION adjust_post_votes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' AND NEW.vote_type = 'PostVote' THEN
        IF NEW.is_upvote THEN
            UPDATE news_post SET upvotes = upvotes + 1 WHERE id = NEW.news_post_id;
        ELSE
            UPDATE news_post SET downvotes = downvotes + 1 WHERE id = NEW.news_post_id;
        END IF;
    
    ELSIF TG_OP = 'DELETE' AND OLD.vote_type = 'PostVote' THEN
        IF OLD.is_upvote THEN
            UPDATE news_post SET upvotes = upvotes - 1 WHERE id = OLD.news_post_id;
        ELSE
            UPDATE news_post SET downvotes = downvotes - 1 WHERE id = OLD.news_post_id;
        END IF;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_post_votes
AFTER INSERT OR DELETE ON vote
FOR EACH ROW
EXECUTE FUNCTION adjust_post_votes();
```

| **Trigger**      | TRIGGER17                              |
| ---              | ---                                    |
| **Description**  | Updates the `upvotes` and `downvotes` counts on a `comment` whenever a vote is added or removed. |
| **SQL code** ||
```sql
CREATE OR REPLACE FUNCTION adjust_comment_votes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' AND NEW.vote_type = 'CommentVote' THEN
        IF NEW.is_upvote THEN
            UPDATE comment SET upvotes = upvotes + 1 WHERE id = NEW.comment_id;
        ELSE
            UPDATE comment SET downvotes = downvotes + 1 WHERE id = NEW.comment_id;
        END IF;
    
    ELSIF TG_OP = 'DELETE' AND OLD.vote_type = 'CommentVote' THEN
        IF OLD.is_upvote THEN
            UPDATE comment SET upvotes = upvotes - 1 WHERE id = OLD.comment_id;
        ELSE
            UPDATE comment SET downvotes = downvotes - 1 WHERE id = OLD.comment_id;
        END IF;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_comment_votes
AFTER INSERT OR DELETE ON vote
FOR EACH ROW
EXECUTE FUNCTION adjust_comment_votes();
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
WHERE id = user_id AND status <> 'active';

UPDATE unblock_appeal
SET is_resolved = TRUE
WHERE id = appeal_id;

END TRANSACTION;
```


| SQL Reference   | Transaction Name                    |
| --------------- | ----------------------------------- |
| Transaction     | TRAN02                              |
| Description  |  Anonymizes user-shared information upon account deletion. |
| Justification   | It is important when a user deletes their account that all of the actions necessary are done safely and all at once. The isolation level is Serializable to avoid other transactions from accessing data from a deleted user. |
| Isolation level | Serializable READ WRITE. |
| `Complete SQL Code`                                   ||
```sql 
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ WRITE;

UPDATE "user"
SET username = 'deleted_user_' || user_id,
    public_name = 'Anonymous',
    email = 'deleted_' || user_id || '@example.com',
    password = '',
    status = 'deleted'
WHERE id = user_id;

DELETE FROM bookmarks WHERE user_id = user_id;
DELETE FROM user_tag_subscribes WHERE user_id = user_id;
DELETE FROM notification WHERE user_id = user_id;
DELETE FROM follows WHERE follower_id = user_id;

END TRANSACTION;
```


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.

### A.1. Database schema

> The complete database creation script is presented below and through this [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/create.sql?ref_type=heads).

```sql
--
-- Drop old schema
--
DROP SCHEMA IF EXISTS lbaw2441 CASCADE;

--
-- Set lbaw2441 as a default schema.
--
CREATE SCHEMA IF NOT EXISTS lbaw2441;
SET search_path TO lbaw2441;

--
-- Define enums
--
CREATE TYPE Ranking AS ENUM ('noobie', 'code monkey', 'spaghetti code chef', 'rock star', '10x developer', '404 error evader');
CREATE TYPE UserStatus AS ENUM ('active', 'blocked', 'pending', 'deleted');
CREATE TYPE VoteType AS ENUM ('PostVote', 'CommentVote');
CREATE TYPE NotificationType AS ENUM ('PostNotification', 'VoteNotification', 'FollowNotification', 'CommentNotification');
CREATE TYPE ReportType AS ENUM ('PostReport', 'UserReport', 'CommentReport');
CREATE TYPE ImageType AS ENUM ('Profile', 'PostTitle', 'PostContent');

--
-- Create Tables
--
CREATE TABLE "user" (
    id SERIAL PRIMARY KEY,
    username VARCHAR(256) NOT NULL UNIQUE,
    public_name VARCHAR(256) NOT NULL,
    password VARCHAR NOT NULL,
    email VARCHAR(256) NOT NULL UNIQUE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK (created_at <= CURRENT_TIMESTAMP),
    rank Ranking NOT NULL DEFAULT 'noobie',
    status UserStatus NOT NULL DEFAULT 'active',
    reputation INTEGER NOT NULL DEFAULT 0,
    is_admin BOOLEAN NOT NULL DEFAULT FALSE
);

CREATE TABLE news_post (
    id SERIAL PRIMARY KEY,
    title VARCHAR NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK (created_at <= CURRENT_TIMESTAMP),
    changed_at TIMESTAMP DEFAULT NULL CHECK (changed_at <= CURRENT_TIMESTAMP),
    content TEXT NOT NULL,
    for_followers BOOLEAN NOT NULL DEFAULT TRUE,
    upvotes INTEGER NOT NULL DEFAULT 0 CHECK (upvotes >= 0),
    downvotes INTEGER NOT NULL DEFAULT 0 CHECK (downvotes >= 0),
    is_omitted BOOLEAN NOT NULL DEFAULT FALSE,
    author_id INTEGER NOT NULL REFERENCES "user"(id),
    CHECK (changed_at IS NULL OR created_at < changed_at)
);

CREATE TABLE image (
    id SERIAL PRIMARY KEY,
    path VARCHAR NOT NULL UNIQUE,
    image_type ImageType NOT NULL,
    news_post_id INTEGER REFERENCES news_post(id),
    user_id INTEGER REFERENCES "user"(id),
    CHECK (
        (image_type = 'Profile' AND user_id IS NOT NULL) OR
        ((image_type = 'PostTitle' OR image_type = 'PostContent') AND news_post_id IS NOT NULL)
    )
);

CREATE TABLE comment (
    id SERIAL PRIMARY KEY,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK (created_at <= CURRENT_TIMESTAMP),
    content TEXT NOT NULL,
    is_omitted BOOLEAN NOT NULL DEFAULT FALSE,
    upvotes INTEGER NOT NULL DEFAULT 0 CHECK (upvotes >= 0),
    downvotes INTEGER NOT NULL DEFAULT 0 CHECK (downvotes >= 0),
    author_id INTEGER NOT NULL REFERENCES "user"(id),
    news_post_id INTEGER REFERENCES news_post(id),
    parent_comment_id INTEGER REFERENCES comment(id),
    CHECK (
        (news_post_id IS NOT NULL AND parent_comment_id IS NULL) OR
        (parent_comment_id IS NOT NULL AND news_post_id IS NULL)
    )
);

CREATE TABLE vote (
    id SERIAL PRIMARY KEY,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK (created_at <= CURRENT_TIMESTAMP),
    vote_type VoteType NOT NULL,
    is_upvote BOOLEAN NOT NULL,
    user_id INTEGER NOT NULL REFERENCES "user"(id),     -- vote's author
    news_post_id INTEGER REFERENCES news_post(id),
    comment_id INTEGER REFERENCES comment(id),
    CHECK (
        (vote_type = 'PostVote' AND news_post_id IS NOT NULL AND comment_id IS NULL) OR
        (vote_type = 'CommentVote' AND comment_id IS NOT NULL AND news_post_id IS NULL)
    )
);

CREATE TABLE notification (
    id SERIAL PRIMARY KEY,
    is_viewed BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK (created_at <= CURRENT_TIMESTAMP),
    notification_type NotificationType NOT NULL,
    user_id INTEGER NOT NULL REFERENCES "user"(id),     -- notified user
    news_post_id INTEGER REFERENCES news_post(id),
    vote_id INTEGER REFERENCES vote(id) ON DELETE CASCADE,
    follower_id INTEGER REFERENCES "user"(id),
    comment_id INTEGER REFERENCES comment(id),
    CHECK (
        (notification_type = 'PostNotification' AND news_post_id IS NOT NULL) OR
        (notification_type = 'VoteNotification' AND vote_id IS NOT NULL) OR
        (notification_type = 'FollowNotification' AND follower_id IS NOT NULL) OR
        (notification_type = 'CommentNotification' AND comment_id IS NOT NULL)
    )
);

CREATE TABLE report (
    id SERIAL PRIMARY KEY,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP CHECK (created_at <= CURRENT_TIMESTAMP),
    description TEXT,
    report_type ReportType NOT NULL,
    reporter_id INTEGER NOT NULL REFERENCES "user"(id),
    news_post_id INTEGER REFERENCES news_post(id),
    comment_id INTEGER REFERENCES comment(id),
    reported_user_id INTEGER REFERENCES "user"(id),
    CHECK (
        (
            (report_type = 'PostReport' AND news_post_id IS NOT NULL) OR
            (report_type = 'CommentReport' AND comment_id IS NOT NULL) OR
            (report_type = 'UserReport' AND reported_user_id IS NOT NULL)
        ) AND
        (report_type <> 'UserReport' OR reporter_id <> reported_user_id)
    )
);

CREATE TABLE tag (
    id SERIAL PRIMARY KEY,
    name VARCHAR(64) NOT NULL UNIQUE
);

CREATE TABLE news_post_tag (
    news_post_id INTEGER NOT NULL REFERENCES news_post(id),
    tag_id INTEGER NOT NULL REFERENCES tag(id) ON DELETE CASCADE,
    PRIMARY KEY (news_post_id, tag_id)
);

CREATE TABLE tag_proposal (
    id SERIAL PRIMARY KEY,
    description TEXT NOT NULL,
    is_resolved BOOLEAN NOT NULL DEFAULT FALSE,
    proposer_id INTEGER NOT NULL REFERENCES "user"(id)
);

CREATE TABLE unblock_appeal (
    id SERIAL PRIMARY KEY,
    description TEXT NOT NULL,
    is_resolved BOOLEAN NOT NULL DEFAULT FALSE,
    user_id INTEGER NOT NULL REFERENCES "user"(id)
);

CREATE TABLE follows (
    follower_id INTEGER NOT NULL REFERENCES "user"(id),     -- who follows
    followed_id INTEGER NOT NULL REFERENCES "user"(id),     -- who is followed
    PRIMARY KEY (follower_id, followed_id),
    CHECK (follower_id <> followed_id)
);

CREATE TABLE user_tag_subscribes (
    user_id INTEGER NOT NULL REFERENCES "user"(id),
    tag_id INTEGER NOT NULL REFERENCES tag(id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, tag_id)
);

CREATE TABLE bookmarks (
    user_id INTEGER NOT NULL REFERENCES "user"(id),
    news_post_id INTEGER NOT NULL REFERENCES news_post(id),
    PRIMARY KEY (user_id, news_post_id)
);

--
-- Unique Indexes
--
CREATE UNIQUE INDEX unique_title_image_per_post
ON image (news_post_id)
WHERE image_type = 'PostTitle';

CREATE UNIQUE INDEX unique_report_post
ON report (reporter_id, news_post_id)
WHERE report_type = 'PostReport';

CREATE UNIQUE INDEX unique_report_comment
ON report (reporter_id, comment_id)
WHERE report_type = 'CommentReport';

CREATE UNIQUE INDEX unique_report_user
ON report (reporter_id, reported_user_id)
WHERE report_type = 'UserReport';

CREATE UNIQUE INDEX unique_user_post_vote
ON vote (user_id, news_post_id)
WHERE vote_type = 'PostVote';

CREATE UNIQUE INDEX unique_user_comment_vote
ON vote (user_id, comment_id)
WHERE vote_type = 'CommentVote';

CREATE UNIQUE INDEX unique_user_post_content 
ON news_post (author_id, title, content);

--
-- Performance Indexes
--

CREATE INDEX idx_news_post_author_id ON news_post USING btree (author_id);

CREATE INDEX idx_news_post_created_at ON news_post USING btree (created_at);

CREATE INDEX idx_comments_news_post_id ON comment USING hash (news_post_id);

--
-- Full-Text Search Indexes
--

ALTER TABLE news_post
ADD COLUMN tsvectors TSVECTOR;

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

CREATE TRIGGER news_post_search_update
    BEFORE INSERT OR UPDATE ON news_post
    FOR EACH ROW
    EXECUTE FUNCTION news_post_search_update();

CREATE INDEX idx_news_post_search ON news_post USING GIN (tsvectors);


ALTER TABLE comment
ADD COLUMN tsvectors TSVECTOR;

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

CREATE TRIGGER news_comment_search_update
    BEFORE INSERT OR UPDATE ON comment
    FOR EACH ROW
    EXECUTE FUNCTION news_comment_search_update();

CREATE INDEX idx_news_comment_search ON comment USING GIN (tsvectors);

--
-- Triggers
--

-- Trigger 1
CREATE OR REPLACE FUNCTION update_changed_at()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.content <> OLD.content OR NEW.title <> OLD.title THEN
        NEW.changed_at := CURRENT_TIMESTAMP;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_changed_at
BEFORE UPDATE ON news_post
FOR EACH ROW
EXECUTE FUNCTION update_changed_at();

-- Trigger 2
CREATE OR REPLACE FUNCTION update_user_ranking()
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.reputation <= 999 THEN
        NEW.rank := 'noobie';
    ELSIF NEW.reputation BETWEEN 1000 AND 1999 THEN
        NEW.rank := 'code monkey';
    ELSIF NEW.reputation BETWEEN 2000 AND 2999 THEN
        NEW.rank := 'spaghetti code chef';
    ELSIF NEW.reputation BETWEEN 3000 AND 3999 THEN
        NEW.rank := 'rock star';
    ELSIF NEW.reputation BETWEEN 4000 AND 4999 THEN
        NEW.rank := '10x developer';
    ELSE
        NEW.rank := '404 error evader';
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_update_user_ranking
BEFORE UPDATE OF reputation ON "user"
FOR EACH ROW
EXECUTE FUNCTION update_user_ranking();

-- Trigger 3
CREATE OR REPLACE FUNCTION limit_daily_posts()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM news_post WHERE author_id = NEW.author_id AND created_at::DATE = CURRENT_DATE) >= 10  THEN
        RAISE EXCEPTION 'User cannot create more than 10 posts per day.';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_limit_daily_posts
BEFORE INSERT ON news_post
FOR EACH ROW
EXECUTE FUNCTION limit_daily_posts();

-- Trigger 4
CREATE OR REPLACE FUNCTION omit_post_after_reports()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM report WHERE news_post_id = NEW.news_post_id) >= 10 THEN
        UPDATE news_post SET is_omitted = TRUE WHERE id = NEW.news_post_id AND is_omitted = FALSE;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_omit_post_after_reports
AFTER INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION omit_post_after_reports();

-- Trigger 5
CREATE OR REPLACE FUNCTION limit_daily_reports()
RETURNS TRIGGER AS $$
BEGIN
    IF (SELECT COUNT(*) FROM report WHERE reporter_id = NEW.reporter_id AND created_at::DATE = CURRENT_DATE) >= 3 THEN
        RAISE EXCEPTION 'User cannot make more than 3 reports per day.';
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_limit_daily_reports
BEFORE INSERT ON report
FOR EACH ROW
EXECUTE FUNCTION limit_daily_reports();

-- Trigger 6
CREATE OR REPLACE FUNCTION prevent_post_deletion_with_references()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM comment WHERE news_post_id = OLD.id) THEN
        RAISE EXCEPTION 'Cannot delete post: It has associated comments.';
    END IF;

    IF OLD.upvotes > 0 OR OLD.downvotes > 0 THEN
        RAISE EXCEPTION 'Cannot delete post: It has associated votes.';
    END IF;

    RETURN OLD;  
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_prevent_post_deletion_with_references
BEFORE DELETE ON news_post
FOR EACH ROW
EXECUTE FUNCTION prevent_post_deletion_with_references();

-- Trigger 7
CREATE OR REPLACE FUNCTION prevent_comment_deletion_with_references()
RETURNS TRIGGER AS $$
BEGIN
    IF EXISTS (SELECT 1 FROM comment WHERE parent_comment_id = OLD.id) THEN
        RAISE EXCEPTION 'Cannot delete comment: It has associated replies.';
    END IF;

    IF OLD.upvotes > 0 OR OLD.downvotes > 0 THEN
        RAISE EXCEPTION 'Cannot delete comment: It has associated votes.';
    END IF;

    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_prevent_comment_deletion_with_references
BEFORE DELETE ON comment
FOR EACH ROW
EXECUTE FUNCTION prevent_comment_deletion_with_references();


-- Trigger 8
CREATE OR REPLACE FUNCTION notify_on_comment() RETURNS TRIGGER AS $$
DECLARE authorid INTEGER;
BEGIN

    IF NEW.news_post_id IS NOT NULL THEN 
        SELECT author_id INTO authorid FROM news_post WHERE id = NEW.news_post_id;
        IF authorid <> NEW.author_id THEN
            INSERT INTO notification (notification_type, user_id, comment_id) 
            VALUES ('CommentNotification', authorid, NEW.id);
        END IF;
    
    ELSIF NEW.parent_comment_id IS NOT NULL THEN
        SELECT author_id INTO authorid FROM comment WHERE id = NEW.parent_comment_id;
        IF authorid <> NEW.author_id THEN
            INSERT INTO notification (notification_type, user_id, comment_id) 
            VALUES ('CommentNotification', authorid, NEW.id);
        END IF;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_on_comment
AFTER INSERT ON comment
FOR EACH ROW
EXECUTE FUNCTION notify_on_comment();


-- Trigger 9
CREATE OR REPLACE FUNCTION notify_on_new_post()
RETURNS TRIGGER AS $$
BEGIN
    -- Insert a notification for each follower of the post author
    INSERT INTO notification (notification_type, user_id, news_post_id)
    SELECT 'PostNotification', follower_id, NEW.id
    FROM follows
    WHERE followed_id = NEW.author_id;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_on_new_post
AFTER INSERT ON news_post
FOR EACH ROW
EXECUTE FUNCTION notify_on_new_post();


-- Trigger 10
CREATE OR REPLACE FUNCTION notify_on_follow() RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO notification ( notification_type, user_id, follower_id) 
    VALUES ('FollowNotification', NEW.followed_id, NEW.follower_id);

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_on_follow
AFTER INSERT ON follows
FOR EACH ROW
EXECUTE FUNCTION notify_on_follow();


-- Trigger 11
CREATE OR REPLACE FUNCTION notify_on_vote() RETURNS TRIGGER AS $$
DECLARE
    authorid INTEGER;
BEGIN

    IF NEW.vote_type = 'PostVote' THEN
        SELECT author_id INTO authorid FROM news_post WHERE id = NEW.news_post_id;
        
        INSERT INTO notification (notification_type, user_id, vote_id) 
        VALUES ('VoteNotification', authorid, NEW.id);

    ELSIF NEW.vote_type = 'CommentVote' THEN
        SELECT author_id INTO authorid FROM comment WHERE id = NEW.comment_id;
        
        INSERT INTO notification (notification_type, user_id, vote_id) 
        VALUES ('VoteNotification', authorid, NEW.id);
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_notify_on_vote
AFTER INSERT ON vote
FOR EACH ROW
EXECUTE FUNCTION notify_on_vote();


-- Trigger 12
CREATE OR REPLACE FUNCTION adjust_reputation_on_post_vote()
RETURNS TRIGGER AS $$
DECLARE
    post_author_id INTEGER;
    reputation_change INTEGER;
BEGIN
    IF TG_OP = 'INSERT' AND NEW.vote_type = 'PostVote' THEN
        IF NEW.is_upvote THEN
            reputation_change := 10;
        ELSE
            reputation_change := -10;
        END IF;
        SELECT author_id INTO post_author_id FROM news_post WHERE id = NEW.news_post_id;
        UPDATE "user" SET reputation = reputation + reputation_change WHERE id = post_author_id;

    ELSIF TG_OP = 'DELETE' AND OLD.vote_type = 'PostVote' THEN
        IF OLD.is_upvote THEN
            reputation_change := -10;
        ELSE
            reputation_change := 10;
        END IF;
        SELECT author_id INTO post_author_id FROM news_post WHERE id = OLD.news_post_id;
        UPDATE "user" SET reputation = reputation + reputation_change WHERE id = post_author_id;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_reputation_on_post_vote
AFTER INSERT OR DELETE ON vote
FOR EACH ROW
EXECUTE FUNCTION adjust_reputation_on_post_vote();


-- Trigger 13
CREATE OR REPLACE FUNCTION adjust_reputation_on_comment_vote()
RETURNS TRIGGER AS $$
DECLARE
    comment_author_id INTEGER;
    reputation_change INTEGER;
BEGIN
    IF TG_OP = 'INSERT' AND NEW.vote_type = 'CommentVote' THEN
        IF NEW.is_upvote THEN
            reputation_change := 50;
        ELSE
            reputation_change := -50;
        END IF;
        SELECT author_id INTO comment_author_id FROM comment WHERE id = NEW.comment_id;
        UPDATE "user" SET reputation = reputation + reputation_change WHERE id = comment_author_id;

    ELSIF TG_OP = 'DELETE' AND OLD.vote_type = 'CommentVote' THEN
        IF OLD.is_upvote THEN
            reputation_change := -50;
        ELSE
            reputation_change := 50;
        END IF;
        SELECT author_id INTO comment_author_id FROM comment WHERE id = OLD.comment_id;
        UPDATE "user" SET reputation = reputation + reputation_change WHERE id = comment_author_id;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_reputation_on_comment_vote
AFTER INSERT OR DELETE ON vote
FOR EACH ROW
EXECUTE FUNCTION adjust_reputation_on_comment_vote();


-- Trigger 14
CREATE OR REPLACE FUNCTION update_reputation_on_post_omit()
RETURNS TRIGGER AS $$
BEGIN
    IF (NEW.is_omitted = TRUE AND OLD.is_omitted = FALSE) THEN
        UPDATE "user" SET reputation = reputation - 100 WHERE id = OLD.author_id;
    ELSIF (NEW.is_omitted = FALSE AND OLD.is_omitted = TRUE) THEN
        UPDATE "user" SET reputation = reputation + 100 WHERE id = OLD.author_id;
    END IF;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_reputation_post_omit
AFTER UPDATE OF is_omitted ON news_post
FOR EACH ROW
WHEN (OLD.is_omitted IS DISTINCT FROM NEW.is_omitted)
EXECUTE FUNCTION update_reputation_on_post_omit();


-- Trigger 15
CREATE OR REPLACE FUNCTION adjust_reputation_on_successful_report()
RETURNS TRIGGER AS $$
BEGIN
    UPDATE "user"
    SET reputation = reputation + 100
    FROM (
        SELECT reporter_id
        FROM report
        WHERE news_post_id = NEW.id AND report_type = 'PostReport'
    ) AS unique_reporters
    WHERE "user".id = unique_reporters.reporter_id;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_reputation_on_successful_report
AFTER UPDATE OF is_omitted ON news_post
FOR EACH ROW
WHEN (NEW.is_omitted = TRUE AND OLD.is_omitted = FALSE)
EXECUTE FUNCTION adjust_reputation_on_successful_report();


-- Trigger 16
CREATE OR REPLACE FUNCTION adjust_post_votes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' AND NEW.vote_type = 'PostVote' THEN
        IF NEW.is_upvote THEN
            UPDATE news_post SET upvotes = upvotes + 1 WHERE id = NEW.news_post_id;
        ELSE
            UPDATE news_post SET downvotes = downvotes + 1 WHERE id = NEW.news_post_id;
        END IF;
    
    ELSIF TG_OP = 'DELETE' AND OLD.vote_type = 'PostVote' THEN
        IF OLD.is_upvote THEN
            UPDATE news_post SET upvotes = upvotes - 1 WHERE id = OLD.news_post_id;
        ELSE
            UPDATE news_post SET downvotes = downvotes - 1 WHERE id = OLD.news_post_id;
        END IF;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_post_votes
AFTER INSERT OR DELETE ON vote
FOR EACH ROW
EXECUTE FUNCTION adjust_post_votes();


-- Trigger 17
CREATE OR REPLACE FUNCTION adjust_comment_votes()
RETURNS TRIGGER AS $$
BEGIN
    IF TG_OP = 'INSERT' AND NEW.vote_type = 'CommentVote' THEN
        IF NEW.is_upvote THEN
            UPDATE comment SET upvotes = upvotes + 1 WHERE id = NEW.comment_id;
        ELSE
            UPDATE comment SET downvotes = downvotes + 1 WHERE id = NEW.comment_id;
        END IF;
    
    ELSIF TG_OP = 'DELETE' AND OLD.vote_type = 'CommentVote' THEN
        IF OLD.is_upvote THEN
            UPDATE comment SET upvotes = upvotes - 1 WHERE id = OLD.comment_id;
        ELSE
            UPDATE comment SET downvotes = downvotes - 1 WHERE id = OLD.comment_id;
        END IF;
    END IF;

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_adjust_comment_votes
AFTER INSERT OR DELETE ON vote
FOR EACH ROW
EXECUTE FUNCTION adjust_comment_votes();
```

### A.2. Database population

> A sample of the database population script is included below. The full script is available in this [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/populate.sql?ref_type=heads).

```sql
--
-- Set lbaw2441 as a default schema.
--
SET search_path TO lbaw2441;

--
-- Inserting values
--
INSERT INTO "user" (username, public_name, password, email, rank, status, reputation, is_admin)
VALUES
('johndoe', 'John Doe', 'password123', 'johndoe@example.com', 'noobie', 'active', 0, FALSE),
('janedoe', 'Jane Doe', 'securepassword', 'janedoe@example.com', 'noobie', 'active', 150, FALSE),
('adminuser', 'Admin User', 'adminpass', 'admin@example.com', 'code monkey', 'active', 1000, TRUE),
('samsmith', 'Sam Smith', 'samspassword', 'samsmith@example.com', 'code monkey', 'active', 20, FALSE),
('lindajones', 'Linda Jones', 'lindapass', 'lindajones@example.com', 'noobie', 'active', 250, FALSE),
('mikebrown', 'Mike Brown', 'mikepassword', 'mikebrown@example.com', '10x developer', 'active', 500, FALSE),
('emilywhite', 'Emily White', 'emilypass', 'emilywhite@example.com', 'code monkey', 'blocked', -15, FALSE),
('davidjohnson', 'David Johnson', 'davidpass', 'davidjohnson@example.com', 'noobie', 'active', 80, FALSE),
('sarahlee', 'Sarah Lee', 'sarahpassword', 'sarahlee@example.com', 'noobie', 'active', 30, FALSE),
('alexmartin', 'Alex Martin', 'alexpass', 'alexmartin@example.com', 'noobie', 'pending', 200, FALSE);
```


## Revision history

No changes have been made yet.

***
GROUP24041, 10/10/2024

* Afonso Moura, up202207931@fe.up.pt 
* Diogo Goiana, up202207944@fe.up.pt
* Mansur Mustafin, up202102355@fe.up.pt (Editor)
* Rubem Neto, up202207086@fe.up.pt 