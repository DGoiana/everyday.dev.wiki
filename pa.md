# PA: Product and Presentation

> everyday.dev is a community-driven platform designed to revolutionize how developers and tech enthusiasts share, discuss, and curate industry news. It will empower developers to stay updated with industry trends, enhance their skills, and streamline their learning.

## A9: Product

> Brief presentation of the product developed.

### 1. Installation

> Link to the release with the final version of the source code in the group's Git repository.  
> Include the full Docker command to start the image available at the group's GitLab Container Registry using the production database.

### 2. Usage

#### 2.1. Administration Credentials

> Administration URL: http://localhost:8000/admin;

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

> Describe where help has been implemented, pointing to working examples.

### 4. Input Validation

#### 4.1 Server-side validation

For complex or extensive validation of request data, the validation logic was extracted into a separate class for better organization and reusability:

```php
class StoreRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'title' => 'required|string|max:250',
            'content' => 'required|string',
            'for_followers' => 'required|string',
            'image' => 'nullable|image|max:2048',
            'tags' => 'nullable|string',
            'content_images' => 'nullable|string'
        ];
    }

    public function messages(): array
    {
        return [
            'title.required' => 'Custom message'
        ];
    }

    public function after(): array
    {
        return [
            function (Validator $validator) {
                if ($condition) {
                    $validator->errors()->add('name', 'A post with the same title and content already exists.');
                }
            }
        ];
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

<!-- > Describe how input data was validated, and provide examples to scenarios using both client-side and server-side validation. -->

TODO

### 5. Check Accessibility and Usability

> Provide the results of accessibility and usability tests using the following checklists. Include the results as PDF files in the group's repository. Add individual links to those files here.
>
> Accessibility: https://ux.sapo.pt/checklists/acessibilidade/  
> Usability: https://ux.sapo.pt/checklists/usabilidade/

### 6. HTML & CSS Validation

> Provide HTML and CSS validation results for the central page of your product (e.g., auction page, event page, product page).
> Use the following tools and upload the reports as PDFs to the group’s repository and link them here.
>
> HTML: https://validator.w3.org/nu/  
> CSS: https://jigsaw.w3.org/css-validator/

### 7. Revisions to the Project

#### Database:

- **Trigger Removal:** Initially, triggers were implemented to automatically create notifications (e.g., when a new vote is added, a corresponding vote notification would be created). To integrate this system with a pusher for real-time updates, we would need a DB listener to generate these notifications. To simplify the implementation, we removed all triggers and instead handle notification creation at the app level using the `booted()` function.

- **Password Recovery Table:** To enable password recovery via unique links, we added a table to store tokens associated with each user.

#### User Stories

- **Alignment with DB:** Some user stories were missing but are now being added to match the database schema. For example, a user story for receiving a notification when someone votes on a user's content has been included.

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
| **Description**          | Used to authenticake user using it's google account                                                                            |
| **Example in product**   | [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/app/Http/Controllers/Auth/GoogleController.php?ref_type=heads) |

| **Notifications**      |                                                                                                                                                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Name & Reference**   | [**Pusher**](https://pusher.com/)                                                                                                                                                                                                    |
| **Description**        | Used to send real-time notification                                                                                                                                                                                                  |
| **Example in product** | [PHP Code](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/app/Events/SendNotification.php?ref_type=heads), [JS Code](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/resources/js/notification.js?ref_type=heads) |

| **Reach Text Editor**  |                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------ |
| **Name & Reference**   | [**Quill**](https://quilljs.com/)                                                                      |
| **Description**        | Used to create news post with text formating, e.g. make text bold                                      |
| **Example in product** | [link](https://gitlab.up.pt/lbaw/lbaw2425/lbaw24041/-/blob/main/resources/js/editor.js?ref_type=heads) |

TODO: image resize,

#### 8.2 User Stories

> This subsection should include all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below.
>
> If there are new user stories, also include them in this table.
> The owner of the user story should have the name in **bold**.
> This table should be updated when a user story is completed and another one started.

| US Identifier | Name      | Module   | Priority | Team Members              | State |
| ------------- | --------- | -------- | -------- | ------------------------- | ----- |
| US01          | US Name 1 | Module A | High     | **John Silva**, Ana Alice | 100%  |
| US02          | US Name 2 | Module A | Medium   | **Ana Alice**, John Silva | 75%   |
| US03          | US Name 3 | Module B | Low      | **Francisco Alves**       | 5%    |
| US04          | US Name 4 | Module A | Low      | -                         | 0%    |

---

## A10: Presentation

> This artifact corresponds to the presentation of the product.

### 1. Product presentation

> Brief presentation of the product and its main features (2 paragraphs max).
>
> Groups are expected to present the product using the delivered version.
> No presentation slides are required.

### 2. Video presentation

> Screenshot of the video plus the link to the lbawYYgg.mp4 file.

> - Upload the lbawYYgg.mp4 file to Moodle.
> - The video must not exceed 2 minutes.

---

## Revision history

No changes have been made yet.

---

GROUP24041, 05/11/2024

- Afonso Moura, up202207931@fe.up.pt (Editor)
- Diogo Goiana, up202207944@fe.up.pt
- Mansur Mustafin, up202102355@fe.up.pt
- Rubem Neto, up202207086@fe.up.pt
