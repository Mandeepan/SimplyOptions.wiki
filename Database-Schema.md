
![database-schema](https://github.com/user-attachments/assets/523d5328-0679-4cd4-a203-09439f4bde7e)

---
### Users Table
| Field Name       | Data Type  | Specific Requirement |
|------------------|------------|----------------------|
| id               | integer    |                      |
| first_name       | text       | not null             |
| last_name        | text       | not null             |
| email            | text       | unique               |
| password_hashed  | text       | more than 8 characters |
| user_balance     | float      | default at 0         |
| is_issuer        | boolean    | default False        |
| company_id       | integer    | foreign              |
| created_on_et    | date       |                      |
| created_at_et    | timestamp  |                      |
| updated_at_et    | timestamp  |                      |
---
### Companies Table
| Field Name       | Data Type  | Specific Requirement |
|------------------|------------|----------------------|
| id               | integer    |                      |
| company_name     | text       | not null             |
| short_description | text      |                      |
| ai_prompt        | text       |                      |
| founded_year     | integer    |                      |
| identifier       | text       |                      |
| location_identifiers | text   |                      |
| categories       | text       |                      |
| num_employees_enum | integer  |                      |
| revenue_range    | text       |                      |
| operating_status | text       |                      |
| website_url      | text       |                      |
| created_at_et    | timestamp  |                      |
| updated_at_et    | timestamp  |                      |
---
### Instruments Table
| Field Name           | Data Type  | Specific Requirement |
|----------------------|------------|----------------------|
| id                   | integer    |                      |
| company_id           | integer    | not null, foreign    |
| instrument_name      | text       | not null             |
| issued_on_et         | date       |                      |
| type                 | text       | not null             |
| class                | text       | not null             |
| updated_value        | float      |                      |
| updated_issued_quantity | integer |                      |
| updated_price        | float      | not null             |
| created_at_et        | timestamp  |                      |
| updated_at_et        | timestamp  |                      |
---
### Instrument Prices Table
| Field Name    | Data Type  | Specific Requirement |
|---------------|------------|----------------------|
| id            | integer    |                      |
| instrument_id | integer    | not null, foreign    |
| recorded_on_et | date      |                      |
| recorded_price| float      |                      |
| created_at_et | timestamp  |                      |
| updated_at_et | timestamp  |                      |
---
### Transactions Table
| Field Name          | Data Type  | Specific Requirement |
|---------------------|------------|----------------------|
| id                  | integer    |                      |
| offer_id            | integer    |                      |
| listing_id          | integer    |                      |
| status              | text       | default listed       |
| transaction_date    | date       |                      |
| created_at_et       | timestamp  |                      |
| updated_at_et       | timestamp  |                      |
---
### Documents Table
| Field Name     | Data Type  | Specific Requirement |
|----------------|------------|----------------------|
| id             | integer    |                      |
| transaction_id | integer    | not null, foreign    |
| doc_url        | text       |                      |
| key_doc        | boolean    | default true         |
| created_at_et  | timestamp  |                      |
| updated_at_et  | timestamp  |                      |
---
### Offers Table
| Field Name          | Data Type  | Specific Requirement |
|---------------------|------------|----------------------|
| id                  | integer    |                      |
| instrument_id       | integer    | not null, foreign    |
| issuer_user_id      | integer    | not null, foreign    |
| ask_user_id         | integer    |                      |
| status              | text       |                      |
| offered_price       | float      |                      |
| initial_quantity    | integer    |                      |
| remaining_quantity  | integer    |                      |
| offered_on_et       | date       |                      |
| settled_on_et       | date       |                      |
| created_at_et       | timestamp  |                      |
| updated_at_et       | timestamp  |                      |
---
### Listings Table
| Field Name          | Data Type  | Specific Requirement |
|---------------------|------------|----------------------|
| id                  | integer    |                      |
| instrument_id       | integer    | not null, foreign    |
| bid_user_id         | integer    | foreign              |
| status              | text       |                      |
| listed_price        | float      |                      |
| listed_quantity     | integer    |                      |
| listed_on_et        | date       |                      |
| settled_on_et       | date       |                      |
| created_at_et       | timestamp  |                      |
| updated_at_et       | timestamp  |                      |
---
