
# SimplyOptions API Documentation

## Authentication Requirement

All endpoints (except for authentication-related endpoints) require a logged-in user. If a user is not logged in, the following response is returned:

- **Error Response**:
  - **Status Code**: `401`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Authentication required"
    }
    ```

---

# Feature 1 : Instrument
---
## 1.1 Get All Instruments

Returns a list of all available instruments

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/instruments`
  
- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "instruments": [
        {
           "id":1
		   "instrument_name": "Series G Preferred Stock",
		   "issuer_user_id":2,
           "issued_on_et": "2022-11-15",
           "instrument_type": "Preferred Stock",
           "instrument_class": "B",
           "updated_value": 1200000000.00,
           "updated_issued_quantity": 5000000,
           "updated_price": 240.00,
           "created_at_et":2024-11-24 19:07:47.961510,
 		   "updated_at_et":2024-11-24 19:07:47.961510,
		   "company_id":1,
           "company_name": "SpaceX",
           "founded_year": 2002,
           "location_identifiers": "Hawthorne, California, USA",
           "num_employees_enum": "5000-10000",
           "revenue_range": "$2B-$5B",
           "operating_status": "Active",
           "website_url": "https://www.spacex.com",
           "logo_url":"",
		   
        },
        {
           "id":2
		   "instrument_name": "Series G Common Stock",
		   "issuer_user_id":2,
           "issued_on_et": "2022-11-15",
           "instrument_type": "Common Stock",
           "instrument_class": "A",
           "updated_value": 2000000000.00,
           "updated_issued_quantity": 10000000,
           "updated_price": 200.00,
           "created_at_et":2024-11-24 19:07:47.961510,
 		   "updated_at_et":2024-11-24 19:07:47.961510,
		   "company_id":1,
           "company_name": "SpaceX",
           "founded_year": 2002,
           "location_identifiers": "Hawthorne, California, USA",
           "num_employees_enum": "5000-10000",
           "revenue_range": "$2B-$5B",
           "operating_status": "Active",
           "website_url": "https://www.spacex.com",
           "logo_url":"",
        }
      ]
    }
    ```



---

## 1.2 Get Instrument Details By Insturment ID

Returns details for a specific stock by `stockId`.

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/instruments/:instrumentId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
          "id": 1,
          "instrument_name": "Series G Preferred Stock",
		  "issuer_user_id":2,
          "issued_on_et": "2022-11-15",
          "instrument_type": "Preferred Stock",
          "instrument_class": "A",
          "updated_value": 1200000000.00,
          "updated_issued_quantity": 5000000,
          "updated_price": 240.00,
          "highest_bid_price": 238.00,
          "lowest_ask_price": 245.00,
          "last_transaction_price": 242.50,
          "instrument_prices": [
            {
               "recorded_on_et": "2023-01-01",
              "recorded_price": 240.00
            },
            {
              "recorded_on_et": "2023-02-01",
              "recorded_price": 242.00
            },
            {
              "recorded_on_et": "2023-03-01",
              "recorded_price": 245.00
            }
          ],
		  "company":{
			  "company_id":1,
	          "company_name": "SpaceX",
	          "short_description": "Leading private space exploration company focusing on rocket launches and space travel.",
	          "ai_prompt": "Provide a summary of SpaceX, including its recent innovations and future goals.",
	          "founded_year": 2002,
	          "api_identifier": "SPACEX-001",
	          "location_identifiers": "Hawthorne, California, USA",
	          "categories": ["Aerospace", "Defense", "Technology"],
	          "num_employees_enum": "5000-10000",
	          "revenue_range": "$2B-$5B",
	          "operating_status": "Active",
	          "website_url": "https://www.spacex.com",
			  "logo_url":"",
			  "investors": "Saudi Arabia's Public Investment Fund, Intesa Sanpaolo, Craft Ventures, Google, Sequoia Capital"
		  }
        }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Instrument couldn't be found"
    }
    ```

---

## 1.3 Add A New Instrument
- **Require Authentication**: true
- **Request**:
  - **Method**: `POST`
  - **Route**: `/api/instruments`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "instrument_name": "Series G Preferred Stock",
          "company_id":1,
          "issuer_user_id":2,
	  "issued_on_et": "2022-11-15",
	  "instrument_type": "Preferred Stock",
	  "instrument_class": "A",
	  "updated_value": 1200000000.00,
	  "updated_issued_quantity": 5000000,
	  "updated_price": 240.00,
    }
    ```

- **Successful Response**:
  - **Status Code**: `201`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
        "id": 1,
        "instrument_name": "Series G Preferred Stock",
	    "issuer_user_id":2,
        "issued_on_et": "2022-11-15",
        "instrument_type": "Preferred Stock",
        "instrument_class": "A",
        "updated_value": 1200000000.00,
        "updated_issued_quantity": 5000000,
        "updated_price": 240.00,
    }
    ```

## 1.4 Update An Instrument By Instrument ID
- **Require Authentication**: true
- **Request**:
  - **Method**: `PATCH`
  - **Route**: `/api/instruments/:instrumentId`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "instrument_name": "Series G Preferred Stock",
	  "issued_on_et": "2022-11-15",
	  "instrument_type": "Preferred Stock",
	  "instrument_class": "Class A",
	  "updated_value": 1200000000.00,
	  "updated_issued_quantity": 5000000,
	  "updated_price": 240.00,
    }
    ```

- **Successful Response**:
  - **Status Code**: `201`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
        "id": 1,
        "instrument_name": "Series G Preferred Stock",
	    "issuer_user_id":2,
        "issued_on_et": "2022-11-15",
        "instrument_type": "Preferred Stock",
        "instrument_class": "Class A",
        "updated_value": 1200000000.00,
        "updated_issued_quantity": 5000000,
        "updated_price": 240.00,
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Instrument couldn't be found"
    }
    ```

## 1.5 Delete An Instrument
- **Require Authentication**: true
- **Request**:
  - **Method**: `DELETE`
  - **Route**: `/api/instruments/:instrumentId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "successfully deleted"
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Instrument couldn't be found"
    }
    ```

---
# Feature 2 : Company
---
## 2.1 Get Company Detail By Company ID
- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/companiess/:companyId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
          "id": 1,
          "company_name": "SpaceX",
          "short_description": "Leading private space exploration company focusing on rocket launches and space travel.",
          "ai_prompt": "Provide a summary of SpaceX, including its recent innovations and future goals.",
          "founded_year": 2002,
          "api_identifier": "SPACEX-001",
          "location_identifiers": "Hawthorne, California, USA",
          "categories": ["Aerospace", "Defense", "Technology"],
          "num_employees_enum": "5000-10000",
          "revenue_range": "$2B-$5B",
          "operating_status": "Active",
          "website_url": "https://www.spacex.com",
          "logo_url":"",
		  "investors": "Saudi Arabia's Public Investment Fund, Intesa Sanpaolo, Craft Ventures, Google, Sequoia Capital",
          "created_at_et":2024-11-24 19:07:47.961510,
		  "updated_at_et":2024-11-24 19:07:47.961510
          "instruments": [
            {
	           "id":1
			   "instrument_name": "Series G Preferred Stock",
			   "issuer_user_id":2,
	           "issued_on_et": "2022-11-15",
	           "instrument_type": "Preferred Stock",
	           "class": "B",
	           "updated_value": 1200000000.00,
	           "updated_issued_quantity": 5000000,
	           "updated_price": 240.00,
	           "created_at_et":2024-11-24 19:07:47.961510,
	 		   "updated_at_et":2024-11-24 19:07:47.961510
            },
            {
	           "id":2
			   "instrument_name": "Series G Common Stock",
			   "issuer_user_id":2,
	           "issued_on_et": "2022-11-15",
	           "instrument_type": "Common Stock",
	           "class": "A",
	           "updated_value": 2000000000.00,
	           "updated_issued_quantity": 10000000,
	           "updated_price": 200.00,
	           "created_at_et":2024-11-24 19:07:47.961510,
	 		   "updated_at_et":2024-11-24 19:07:47.961510
            }
          ]
        }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Company couldn't be found"
    }
    ```
	
## 2.2 Add A New Company
- **Require Authentication**: true
- **Request**:
  - **Method**: `POST`
  - **Route**: `/api/companies`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "company_name": "Tesla.Inc",
      "short_description": "",
      "ai_prompt": "",
      "founded_year": ,
      "api_identifier": "",
      "location_identifiers": "",
      "categories": "",
      "num_employees_enum": "",
      "revenue_range": "",
      "operating_status": "",
      "website_url": "",
      "logo_url":"",
	  "investors": ""
    }
    ```

- **Successful Response**:
  - **Status Code**: `201`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
          "id": 1,
          "company_name": "SpaceX",
          "short_description": "",
          "ai_prompt": "",
          "founded_year": ,
          "api_identifier": "",
          "location_identifiers": "",
          "categories": "",
          "num_employees_enum": "",
          "revenue_range": "",
          "operating_status": "",
          "website_url": "",
          "logo_url":"",
		  "investors": "",
          "created_at_et":2024-11-24 19:07:47.961510,
		  "updated_at_et":2024-11-24 19:07:47.961510
    }
    ```
	
## 2.3 Update Company Detail By Company ID
- **Require Authentication**: true
- **Request**:
  - **Method**: `PATCH`
  - **Route**: `/api/companies/:companyId`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "company_name": "Tesla 2.Inc",
      "short_description": "",
      "ai_prompt": "",
      "founded_year": ,
      "api_identifier": "",
      "location_identifiers": "",
      "categories": "",
      "num_employees_enum": "",
      "revenue_range": "",
      "operating_status": "",
      "website_url": "",
      "logo_url":"",
	  "investors": ""
    }
    ```

- **Successful Response**:
  - **Status Code**: `201`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
	  "company_id":4
      "company_name": "Tesla 2.Inc",
      "short_description": "",
      "ai_prompt": "",
      "founded_year": ,
      "api_identifier": "",
      "location_identifiers": "",
      "categories": "",
      "num_employees_enum": "",
      "revenue_range": "",
      "operating_status": "",
      "website_url": "",
      "logo_url":"",
	  "investors": ""
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Company couldn't be found"
    }
    ```
	
## 2.4 Delete A Company By Company ID
- **Require Authentication**: true
- **Request**:
  - **Method**: `DELETE`
  - **Route**: `/api/Companies/:companyId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "successfully deleted"
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Company couldn't be found"
    }
    ```
---
# Feature 3: User
---
## 3.1 Get A User By User ID
- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/users/:userId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
          "id": 1,
		  "first_name": "Elon",
		  "last_name":"Musk",
		  "email":elon@tesla.com,
		  "password_hashed":"sbdfksjblksdfshghljfghflsdjghsldhgsdjgruiehvnc",
		  "user_cash_balance":12000000.00,
		  "amount_to_be_credited": 20000.00,
		  "amount_to_be_debited": 0,
		  "user_available_balance":11980000.00,
		  "is_issuer":true,
		  "company_id":1,          
        }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "User couldn't be found"
    }
    ```
## 3.2 Update A User By User ID
- **Require Authentication**: true
- **Request**:
  - **Method**: `PATCH`
  - **Route**: `/api/users/:userId`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
		  "is_issuer":false,
		  "company_id":0, 
    }
    ```

- **Successful Response**:
  - **Status Code**: `201`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
          "id": 1,
		  "first_name": "Elon",
		  "last_name":"Musk",
		  "email":elon@tesla.com,
		  "password_hashed":"sbdfksjblksdfshghljfghflsdjghsldhgsdjgruiehvnc",
		  "user_cash_balance":12000000.00,
		  "amount_to_be_credited": 20000.00,
		  "amount_to_be_debited": 0,
		  "user_available_balance":11980000.00,
		  "is_issuer":false,
		  "company_id":null,  
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "User couldn't be found"
    }
  
## 3.3 Delete A User by User ID
- **Require Authentication**: true
- **Request**:
  - **Method**: `DELETE`
  - **Route**: `/api/users/:userId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "successfully deleted"
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "User couldn't be found"
    }
    ```
