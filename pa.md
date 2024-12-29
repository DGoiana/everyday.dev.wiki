# PA: Product and Presentation

> everyday.dev is a community-driven platform designed to revolutionize how developers and tech enthusiasts share, discuss, and curate industry news. It will empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

## A9: Product

everyday.dev is a news website focused on developers and made by the developers.

Users can share interesting stories and new concepts by creating news posts. Other users can interact with those posts by commenting, liking and bookmarking.

everyday.dev is a platform where developers share ideas, learn new things, and connect. Built by developers, it's simple and fun to use. You can explore a personalized feed, bookmark favorite posts, leave comments, and stay updated with notifications when someone interacts with you.

Profiles let you show off your interests and connect with others. With tools to sort posts by trends, topics, or what's new, there's always something interesting to discover. Everyday.dev isn't just a news site-it's a community for developers to grow and share together.

### 1. Installation

<!-- > Link to the release with the final version of the source code in the group's Git repository.
> Include the full Docker command to start the image available at the group's GitLab Container Registry using the production database. -->

The release is available at this [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/tree/PA?ref_type=tags).

To start the Docker image, execute the following command (supports both amd and arm architectures):

```bash
docker run -d --name lbaw2441 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw24041
```

> **Note** Ensure you are connected to the FEUP VPN or using the eduroam Wi-Fi to access the Container Registry. Alternatively, you may need to log in using this command: `docker login gitlab.up.pt:5050`

After starting the Docker container, open your web browser and navigate to: http://localhost:8001/home

### 2. Usage

#### 2.1. Administration Credentials

> Administration URL: http://localhost:8001/admin

| Username          | Password |
| ----------------- | -------- |
| admin@example.com | admin    |

> **Note** the administrative password to demote other admins: `secure-by-design`

#### 2.2. User Credentials

| Type          | Username           | Password |
| ------------- | ------------------ | -------- |
| basic account | rubem@example.com  | 123123   |
| basic account | mansur@example.com | 1234     |
| news author   | afonso@example.com | 1234     |
| basic account | diogo@example.com  | 1234     |

#### 2.3. Mailtrap Credentials

| Login              | Password |
| ------------------ | -------- |
| lbaw2441@gmail.com | lbaw2441 |

### 3. Application Help

### 3.1 Notifications

Notifications help users understand what is happening with their post and their account. Whenever someone follows or likes your posts, will be notified. For the followers, they'll also receive a notification whenever you make a post.

<img src="uploads/9ae8fcdfe021bdd14bbae1022649c4a5/image.png" alt="">
<figcaption style="text-align: center;">Figure 1: Notification message after upvote.</figcaption>

### 3.2 Error messages

For all necessary actions, after completion it appears a message signaling success or failure on those actions. This helps users understand their actions and its effects.

<img src="uploads/84ca9e3ed5e913888e30374f425e635c/Screenshot_from_2024-12-22_15-47-57.png" alt="">
<figcaption style="text-align: center;">Figure 2: Message displayed after successful post creationf.</figcaption>

### 3.3 Tooltips

Sometimes an icon or an image don't pass enough information to the user, thats why there are tooltips which help users understand what the buttons and links do.

<img src="uploads/6ee2177365e42bb2e4cf9bec9db5c162/Screenshot_from_2024-12-22_16-17-04.png" alt="">
<figcaption style="text-align: center;">Figure 3: Description of Notification icon.</figcaption>

### 3.3 Contextual Help

For more complicated actions, the user can become confused or not understand what they can or cannot do. Contextual Help provides assistance using validation,placeholders, etc.

### 4. Input Validation

#### 4.1 Server-side validation

For complex or extensive validation of request data, the validation logic was extracted into a separate class for better organization and reusability:

```php
class RegisterRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'public_name' => ['required', 'string', 'max:250'],
            'username' => ['required', 'string', 'max:40', 'unique:user', 'regex:/^\S*$/'],
            'email' => ['required', 'email', 'max:250', 'unique:user'],
            'password' => ['required', 'min:4', 'confirmed'],
        ];
    }

    public function messages(): array
    {
        return [
            'email.unique' => 'The email address is already registered.',
            'username.regex' => 'The username cannot contain spaces.'
        ];
    }

    public function validated($key = null, $default = null)
    {
        $validated = parent::validated($key, $default);

        $validated['password'] = Hash::make($this->input('password'));

        return $validated;
    }
}
```

For simpler cases, validation is handled directly at the beginning of the controller function:

```php
function send(Request $request)
{
    $validated = $request->validate([
        'email' => 'required|email'
    ]);

    // rest of code
}
```

#### 4.2 Client-side validation

For simple cases, such as email validation, we utilized HTML validation with the pattern attribute, styled using Tailwind CSS to provide users with clear error feedback.

In more complex scenarios, JavaScript was used to validate form inputs before submission (e.g. news post creation).

<img src="uploads/8063b2c107c39c6595d6f7cadc51966f/Screenshot_from_2024-12-22_15-02-46.png" alt="Login form error">
<figcaption style="text-align: center;">Figure 4: Login form validation with errors.</figcaption>

### 5. Check Accessibility and Usability

> Accessibility: 17/18

The report is available at this [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/reports/Checklist_de_Acessibilidade-SAPO_UX.pdf?ref_type=heads)

* *Form submissions are made via input/button instead of links and JavaScript*, the "Create Post" functionality uses a button with JavaScript to submit the form due to the need for validation and processing of images added via Quill.

> Usability: 27/28

The report is available at this [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/reports/Checklist_de_Usabilidade-SAPO_UX.pdf?ref_type=heads)

* The only missing point is for having a style page specific for printing. However, the website is still accessible and easy to read when printing.

### 6. HTML & CSS Validation

> Provide HTML and CSS validation results for the central page of your product (e.g., auction page, event page, product page).
> Use the following tools and upload the reports as PDFs to the group's repository and link them here.

> HTML(https://validator.w3.org/nu/) \
> The only warning/error showing in the report is injected by a dependency.

The report is available at this [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/reports/Html_Checker.pdf?ref_type=heads)

> CSS (https://jigsaw.w3.org/css-validator/): \
> In the project, all the CSS is done using TailwindCSS, aside from the Quill style and the style for emails.

The reports are available at:
* [app_css](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/reports/app_csss_validation.pdf?ref_type=heads)
* [emails](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/reports/update_user_csss_validation.pdf?ref_type=heads)

### 7. Revisions to the Project

#### Database:

- **Trigger Removal:** Initially, triggers were implemented to automatically create notifications (e.g., when a new vote is added, a corresponding vote notification would be created). To integrate this system with a pusher for real-time updates, we would need a DB listener to generate these notifications. To simplify the implementation, we removed all triggers and instead handle notification creation at the app level using the `booted()` function.
- **Password Recovery Table:** To enable password recovery via unique links, we added a table to store tokens associated with each user.

#### User Stories

- **Alignment with DB:** Some user stories were missing but are now being added to match the database schema. For example, a user story for receiving a notification when someone votes on a user's content has been included.
- **Rich Text Editor:** The original plan to use Markdown for creating news posts was replaced with the Quill Text Editor. To offer a more user-friendly editing experience.

### 8. Implementation Details

#### 8.1. Libraries Used

<!-- > Include reference to all the libraries and frameworks used in the product.
> Include library name and reference, description of the use, and link to the example where it's used in the product. -->

Used Libraries:

| **Styles**             |                                                                                                                       |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Name & Reference**   | [**Tailwind CSS**](https://tailwindcss.com/)                                                                          |
| **Description**        | Used to add styles on html, princliply were used in .blade                                                            |
| **Example in product** | [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/resources/views/pages/about.blade.php?ref_type=heads) |
| **Code**               | `<div class="flex tablet:hidden gap-2 mb-2 mt-1 items-center"></div>`                                                 |

| **Email**              |                                                                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Name & Reference**   | [**Mailtrap**](https://mailtrap.io/)                                                                                    |
| **Description**        | Used to test email sending                                                                                              |
| **Example in product** | [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/app/Http/Controllers/MailController.php?ref_type=heads) |

| **Authentication OAuth** |                                                                                                                                |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| **Name & Reference**     | [**Google OAuth 2.0**](https://developers.google.com/identity/protocols/oauth2)                                                |
| **Description**          | Used to authenticate user using it's google account                                                                            |
| **Example in product**   | [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/app/Http/Controllers/Auth/GoogleController.php?ref_type=heads) |

| **Notifications**      |                                                                                                                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Name & Reference**   | [**Pusher**](https://pusher.com/)                                                                                                                                                                                                    |
| **Description**        | Used to send real-time notification                                                                                                                                                                                                  |
| **Example in product** | [PHP Code](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/app/Events/SendNotification.php?ref_type=heads), [JS Code](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/resources/js/notification.js?ref_type=heads) |

| **Reach Text Editor**  |                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| **Name & Reference**   | [**Quill**](https://quilljs.com/)                                                                      |
| **Description**        | Used to create news post with text formatting, e.g. make text bold                                      |
| **Example in product** | [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/resources/js/editor.js?ref_type=heads) |

| **Admin Dashboard**    |                                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| **Name & Reference**   | [**Laravel Chart.js**](https://icehouse-ventures.github.io/laravel-chartjs/)                                             |
| **Description**        | Used to create charts on Admin Dashboard                                                                                 |
| **Example in product** | [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/app/Http/Controllers/ChartController.php?ref_type=heads) |


#### 8.2 User Stories

<!-- > This subsection should include all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below.
>
> If there are new user stories, also include them in this table.
> The owner of the user story should have the name in **bold**.
> This table should be updated when a user story is completed and another one started. -->

| US Identifier | Name                            | Module | Priority | Team Members                                    | State |
| ------------- | ------------------------------- | ------ | -------- | ----------------------------------------------- | ----- |
| US001         | Exact Match Search              | M06    | high     | **Rubem Neto**                                  | 100%  |
| US002         | Full-text Search                | M06    | high     | **Rubem Neto**                                  | 100%  |
| US003         | News Item                       | M03    | high     | **Diogo Goiana**, Mansur Mustafin               | 100%  |
| US004         | News Item Comments              | M04    | high     | **Diogo Goiana**                                | 100%  |
| US005         | Top News Feed                   | M03    | high     | **Rubem Neto**, Mansur Mustafin                 | 100%  |
| US006         | Recent News Feed                | M03    | medium   | **Rubem Neto**, Mansur Mustafin                 | 100%  |
| US101         | Login                           | M01    | high     | **Mansur Mustafin**, Afonso Moura               | 100%  |
| US102         | Registration                    | M01    | high     | **Mansur Mustafin**, Afonso Moura               | 100%  |
| US301         | Logout                          | M01    | high     | **Mansur Mustafin**                             | 100%  |
| US302         | View Profile                    | M02    | high     | **Mansur Mustafin**                             | 100%  |
| US303         | Edit Profile                    | M02    | high     | **Mansur Mustafin**                             | 100%  |
| US304         | User News Feed                  | M03    | high     | **Rubem Neto**, Mansur Mustafin                 | 100%  |
| US305         | News Item Details               | M03    | high     | **Diogo Goiana**, Mansur Mustafin               | 100%  |
| US306         | News Comment Details            | M04    | high     | **Diogo Goiana**, Afonso Moura                  | 100%  |
| US307         | Create News Item                | M03    | high     | **Diogo Goiana**, Mansur Mustafin, Afonso Moura | 100%  |
| US308         | Vote on News Item               | M05    | high     | **Mansur Mustafin**                             | 100%  |
| US309         | Comment News Item               | M04    | high     | **Diogo Goiana**                                | 100%  |
| US310         | View Other Profiles             | M02    | high     | **Mansur Mustafin**                             | 100%  |
| US312         | Profile Picture                 | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US314         | Vote on News Comment            | M05    | medium   | **Mansur Mustafin**                             | 100%  |
| US315         | View Other Users' Reputation    | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US316         | View News' Tags                 | M03    | medium   | **Mansur Mustafin**, Diogo Goiana               | 100%  |
| US317         | Follow Users                    | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US318         | Unfollow Users                  | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US401         | Edit News Item                  | M03    | high     | **Diogo Goiana**, Afonso Moura                  | 100%  |
| US402         | Delete News Item                | M03    | high     | **Mansur Mustafin**                             | 100%  |
| US501         | Edit Comment                    | M04    | high     | **Diogo Goiana**                                | 100%  |
| US502         | Delete Comment                  | M04    | high     | **Diogo Goiana**                                | 100%  |
| US601         | Create User Accounts            | M07    | high     | **Rubem Neto**                                  | 100%  |
| US602         | Edit User Accounts              | M07    | high     | **Rubem Neto**                                  | 100%  |
| US603         | Search User Accounts            | M07    | high     | **Rubem Neto**                                  | 100%  |
| US611         | Elevate User                    | M07    | medium   | **Mansur Mustafin**                             | 100%  |
| US613         | Demote Admin                    | M07    | medium   | **Mansur Mustafin**                             | 100%  |
| US007         | Search over Multiple Attributes | M06    | medium   | **Rubem Neto**                                  | 100%  |
| US008         | Contextual Error Messages       | M02    | medium   | **Mansur Mustafin**, Diogo Goiana               | 100%  |
| US009         | Placeholders in Form Inputs     | M02    | medium   | **Diogo Goiana**                                | 100%  |
| US010         | Search Filters                  | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US012         | Contextual Help                 | M02    | medium   | **Diogo Goiana**                                | 100%  |
| US013         | About Us                        | M02\*  | medium   | **Afonso Moura**                                | 100%  |
| US014         | Main Features                   | M02\*  | medium   | **Afonso Moura**                                | 100%  |
| US015         | Contacts                        | M02\*  | medium   | **Afonso Moura**                                | 100%  |
| US016         | Ordering Results                | M03    | medium   | **Mansur Mustafin**                             | 100%  |
| US103         | Recover Password                | M01    | medium   | **Mansur Mustafin**                             | 100%  |
| US311         | Delete Account                  | M02    | medium   | **Rubem Neto**, Afonso Moura                    | 100%  |
| US313         | View Personal Notifications     | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US319         | Follow Tags                     | M02    | medium   | **Rubem Neto**                                  | 100%  |
| US320         | Unfollow Tags                   | M02    | medium   | **Rubem Neto**                                  | 100%  |
| US403         | Receive Comment Notifications   | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US404         | Receive Vote Notifications      | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US407         | Receive Follow Notifications    | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US408         | Receive New Post Notifications  | M02    | medium   | **Mansur Mustafin**                             | 100%  |
| US405         | Reach Text Editor               | M03    | medium   | **Diogo Goiana**                                | 100%  |
| US604         | Delete User Accounts            | M07    | medium   | **Rubem Neto**, Afonso Moura                    | 100%  |
| US605         | Block User Accounts             | M07    | medium   | **Rubem Neto**                                  | 100%  |
| US606         | Unblock User Accounts           | M07    | medium   | **Rubem Neto**                                  | 100%  |
| US607         | Manage Tag Proposals            | M07    | medium   | **Rubem Neto**                                  | 100%  |
| US611         | Elevate User                    | M07    | medium   | **Rubem Neto**                                  | 100%  |
| US614         | Omit Comment                    | M07    | medium   | **Rubem Neto**                                  | 100%  |
| US615         | Omit Post                       | M07    | medium   | **Rubem Neto**                                  | 100%  |

<!--
| US201         | Appeal for Unblock              | M01    | low      | **Rubem Neto**                    | 100%  |

| US322         | Propose New Tag                 | M02    | low      | **Rubem Neto**                    | 100%  |
| US323         | Bookmarks                       | M03    | low      | **Mansur Mustafin**               | 100%  |
| US324         | See Bookmarks                   | M03    | low      | **Mansur Mustafin**               | 100%  |
| US325         | Toggle notifications            | M02    | low      | **Mansur Mustafin**               | 100%  |

| US406         | Set News Item for Followers     | M03    | low      | **Mansur Mustafin**, Diogo Goiana | 100%  |

| US608         | View All Reports                | M07    | low      | **Afonso Moura**                  | TODO  |
| US609         | Take Action on Reports          | M07    | low      | **Afonso Moura**                  | TODO  |
| US610         | Create Tag                      | M07    | low      | **Rubem Neto**                    | 100%  |
| US612         | View Unblock Appeals            | M07    | low      | **Rubem Neto**                    | 100%  |
| US104         | Authenticate via OAuth          | M01    | low      | **Mansur Mustafin**               | 100%  |
| US011         | Zen Mode                        | M02    | low      | **TODO**                          | 0%    |
| US321         | Report User                     | M07    | low      | **Afonso Moura**                  | 0%    |
-->

---

## A10: Presentation

This artifact contains the product's presentation and a short video to present the website's main features.

### 1. Product presentation

**Everyday.dev** is a community-driven platform designed in order to empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

Our app offers a comprehensive suite of features designed to enhance the experience of developers and tech enthusiasts. From powerful search tools like exact match and full-text search to staying engaged with recent news feeds and interactive comments, the platform ensures users find and discuss the most relevant content. With strong moderation and tools to create, share, vote and comment, Everyday.dev fosters a safe and vibrant community. Customizable profiles and bookmarking features allow users to tailor their experience, while rich text support and the option to follow users and tags help developers connecting and sharing ideas professionally. Lastly, it has a seamless account management, offering quick and secure login, registration, password recovery, and easy profile updates.

<!-- > Brief presentation of the product and it's main features (2 paragraphs max).
>
> Groups are expected to present the product using the delivered version.
> No presentation slides are required. -->

### 2. Video presentation

* The demo is available through this [YouTube link](https://www.youtube.com/watch?v=xIJnOZA8t3E) 
* MP4 file can be accessed through this [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/reports/LBAW2441.mp4)

![image](uploads/bb2684d1114d80ac20c19fa6ddeaa5cd/image.png){width=909 height=392}


--- 

## Revision history

No changes have been made yet.

---

GROUP24041, 05/11/2024

- Afonso Moura, up202207931@fe.up.pt (Editor)
- Diogo Goiana, up202207944@fe.up.pt
- Mansur Mustafin, up202102355@fe.up.pt
- Rubem Neto, up202207086@fe.up.pt
