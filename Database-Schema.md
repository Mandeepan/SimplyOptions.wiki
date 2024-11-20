
![darkmode-image](https://github.com/user-attachments/assets/c3649815-d87f-4e79-b77e-f367cb9a7485)
![lightmode-image](https://github.com/user-attachments/assets/cedb3209-1067-484d-af60-261321489d42)
<picture>
  <source srcset="https://github.com/your-repo/wiki/uploads/darkmode-image.png" media="(prefers-color-scheme: dark)">
  <img src="https://github.com/your-repo/wiki/uploads/lightmode-image.png" alt="Light Mode Image">
</picture>


---
### Users Table
| Field Name       | Data Type  | Specific Requirement |
|------------------|------------|----------------------|
| id               | integer    |                      |
| first_name       | text       |not null              |
| last_name        | text       |not null              |
| email            | text       |unique                |
| password_hashed  | text       |more than 8 characters|
| user_balance     | float      |default at 0          |
| is_issuer        | boolean    |default False         |
| company_id       | integer    |foreign               |
| created_on_et    | date       |                      |
---
### Companies Table
| Field Name       | Data Type  | Specific Requirement |
|------------------|------------|----------------------|
| id               | integer    |                      |
| company_name     | text       |not null              |
| company_info     | text       |                      |
| ai_prompt        | text       |                      |
| founded_year     | integer    |                      |
---
### Instruments Table
| Field Name           | Data Type  | Specific Requirement |
|----------------------|------------|----------------------|
| id                   | integer    |                      |
| company_id           | integer    |not null, foreign     |
| instrument_name      | text       |not null              |
| issued_on            | date       |                      |
| type                 | text       |not null              |
| class                | text       |not null              |
| updated_value        | float      |                      |
| updated_issued_quantity | integer |                      |
| updated_price        | float      |not null              |
---
### Instrument Prices Table
| Field Name    | Data Type  | Specific Requirement |
|---------------|------------|----------------------|
| id            | integer    |                      |
| instrument_id | integer    |not null, foreign     |
| recorded_on   | date       |                      |
| recorded_price| float      |                      |
---
### Transactions Table
| Field Name          | Data Type  | Specific Requirement |
|---------------------|------------|----------------------|
| id                  | integer    |                      |
| instrument_id       | integer    |not null, foreign     |
| issuer_user_id      | integer    |not null, foreign     |
| ask_user_id         | integer    |not null, foreign     |
| bid_user_id         | integer    |foreign               |
| initial_quantity    | integer    |                      |
| remaining_quantity  | integer    |                      |
| bid_quantity        | integer    |                      |
| status              | text       |default listed        |
| listed_on           | date       |                      |
| bidden_on           | date       |                      |
| settled_on          | date       |                      |
---
### Documents Table
| Field Name     | Data Type  | Specific Requirement |
|----------------|------------|----------------------|
| id             | integer    |                      |
| transaction_id | integer    |not null, foreign     |
| doc_url        | text       |                      |
| key_doc        | boolean    |default true          |
---
