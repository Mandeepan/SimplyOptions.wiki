
![database-schema](https://github.com/user-attachments/assets/01bf594e-1e00-4cbf-8383-17c7b6ed10aa)


---
### Users Table
| Field Name       | Data Type  | Specific Requirement |
|------------------|------------|----------------------|
| id               | integer    |                      |
| first_name       | text       | not null             |
| last_name        | text       | not null             |
| email            | text       | unique               |
| password_hashed  | text       | more than 8 characters |
| user_cash_balance     | float      | default at 0         |
| amount_to_be_credited    | float      | default at 0         |
| amount_to_be_debited     | float      | default at 0         |
| remaining_balance     | float      | default at 0         |
| is_issuer        | boolean    | default False        |
| company_id       | integer    | foreign, default at 0             |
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
| api_identifier   | text       |                      |
| location_identifiers | text   |                      |
| categories       | text       |                      |
| num_employees_enum | integer  |                      |
| revenue_range    | text       |                      |
| operating_status | text       |                      |
| website_url      | text       |                      |
| logo_url         | text       |                      |
| investors        | text       |                      |
| created_at_et    | timestamp  |                      |
| updated_at_et    | timestamp  |                      |
---
### Instruments Table
| Field Name           | Data Type  | Specific Requirement |
|----------------------|------------|----------------------|
| id                   | integer    |                      |
| company_id           | integer    | not null, foreign    |
| instrument_name      | text       | not null             |
| issuer_user_id       | integer    |                      |
| issued_on_et         | date       | not null             |
| instrument_type      | text       | not null             |
| instrument_class     | text       | not null             |
| updated_value        | float      |                      |
| updated_issued_quantity | integer |                      |
| updated_price        | float(2)   | not null             |
| created_at_et        | timestamp  |                      |
| updated_at_et        | timestamp  |                      |
---
### Instrument Prices Table
| Field Name    | Data Type  | Specific Requirement |
|---------------|------------|----------------------|
| id            | integer    |                      |
| instrument_id | integer    | not null, foreign    |
| recorded_on_et | date      | not null                   |
| recorded_price| float(2)      |                      |
| created_at_et | timestamp  |                      |
| updated_at_et | timestamp  |                      |
---
### Transactions Table
| Field Name          | Data Type  | Specific Requirement |
|---------------------|------------|----------------------|
| id                  | integer    |                      |
| instrument_id       | integer    | not null, foreign    |
| offer_id            | integer    | not null, foreign    |
| listing_id          | integer    | not null, foreign    |
| status              | text       | default Pending, can be Completed      |
| transaction_price    | float(2)      |                      |
| transaction_quantity | integer |                      |
| settled_on_et    | date       |                      |
| transaction_fee     | float (2)     |                      |
| created_at_et       | timestamp  |                      |
| updated_at_et       | timestamp  |                      |
---
### Documents Table
| Field Name     | Data Type  | Specific Requirement |
|----------------|------------|----------------------|
| id             | integer    |                      |
| listing_id | integer    | not null, foreign    |
| offer_id | integer    | not null, foreign    |
| doc_url        | text       |                      |
| user_id        | integer    | not null, foreign    |
| created_at_et  | timestamp  |                      |
| updated_at_et  | timestamp  |                      |
---
### Offers Table
| Field Name          | Data Type  | Specific Requirement |
|---------------------|------------|----------------------|
| id                  | integer    |                      |
| instrument_id       | integer    | not null, foreign    |
| offer_user_id       | integer    | not null, foreign                      |
| status              | text       | default ="Not Filled", can be "Partially Filled" or "Filled" or "Reserved"                    |
| offered_price       | float(2)   | not null                  |
| initial_quantity    | integer    | not null              |
| remaining_quantity  | integer    | default at initial_quantity                  |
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
| listing_user_id        | integer    | not null, foreign    |
| status              | text       | default ="Not Filled", can be "Partially Filled" or "Filled" or "Reserved"                     |
| listed_price        | float(2)   | not null                  |
| initial_quantity    | integer    | not null                  |
| remaining_quantity  | integer    | default at initial_quantity                     |
| listed_on_et        | date       |                      |
| settled_on_et       | date       |                      |
| created_at_et       | timestamp  |                      |
| updated_at_et       | timestamp  |                      |
---
