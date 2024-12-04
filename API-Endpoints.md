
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
	
# Feature 4: Listings 
## 4.1 Get all listings by Instrument ID
This is used to display all listings for a specific instrument on the detail page.

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/listings/instruments/:instrumentId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
       "listings":[
	      {
		  "id": 1,
		  "instrument_id": 1,
		  "listing_user_id": 2,
		  "status":"Not Filled",
		  "listed_price":12.00,
		  "initial_quantity": 100,
		  "remaining_quantity":100,
		  "listed_on_et":"2023-12-01",
		  "settled_on_et":Null
		  },
	      {
		  "id": 2,
		  "instrument_id": 1,
		  "listing_user_id": 5,
		  "status":"Partially Filled",
		  "listed_price":10.00,
		  "initial_quantity": 200,
		  "remaining_quantity":100,
		  "listed_on_et":"2024-01-01",
		  "settled_on_et":Null
		  },
		  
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
      "message": "Instrument couldn't be found"
    }
    ```

## 4.2 Get all listings by User ID
This is used to display all existing listings on the user dashboard page.

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/listings/users/:userId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
       "listings":[
	      {
		  "id": 1,
		  "instrument_id": 1,
		  "listing_user_id": 2,
		  "status":"Not Filled",
		  "listed_price":12.00,
		  "initial_quantity": 100,
		  "remaining_quantity":100,
		  "listed_on_et":"2023-12-01",
		  "settled_on_et":Null
		  },
	      {
		  "id": 2,
		  "instrument_id": 20,
		  "listing_user_id": 2,
		  "status":"Partially Filled",
		  "listed_price":18.00,
		  "initial_quantity": 400,
		  "remaining_quantity":100,
		  "listed_on_et":"2024-04-01",
		  "settled_on_et":Null
		  },
		  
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
      "message": "User couldn't be found"
    }
    ```

## 4.3 Post A New Listing By Instrument ID
This is used to add a new listing on the intrument detail page.

- **Require Authentication**: true
- **Request**:
  - **Method**: `POST`
  - **Route**: `/api/listings/instruments/:intrumentId`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
		  "listed_price":12.00,
		  "initial_quantity": 100,
		  "listing_user_id": 2,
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
		  "instrument_id": 1,
		  "listing_user_id": 2,
		  "status":"Not Filled",
		  "listed_price":12.00,
		  "initial_quantity": 100,
		  "remaining_quantity":100,
		  "listed_on_et":"2023-12-01",
		  "settled_on_et":Null
    }
    ```
- **Error Response**:

  - **Status Code**: `400`
   - **Headers**:
     - `Content-Type: application/json`
   - **Body**:
     ```json
     {
       "message": "Invalid request data"
     }
     ```

  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Instrument couldn't be found"
    }
    ```
## 4.4 Update A Listing By Listing ID
This is used in the User Dashboard to modify open listings

- **Require Authentication**: true
- **Request**:
  - **Method**: `PATCH`
  - **Route**: `/api/listings/:listingId`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
	  "listed_price":11.00,
	  "remaining_quantity": 150,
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
	  "instrument_id": 1,
	  "listing_user_id": 2,
	  "status":"Not Filled",
	  "listed_price":11.00,
	  "initial_quantity": 150,
	  "remaining_quantity":150,
	  "listed_on_et":"2024-12-01",
	  "settled_on_et":Null 
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Listing couldn't be found"
    }
  
## 4.5 Delete A Listing By Listing ID
This is used in the user dashboard section to delete a selected open listing

- **Require Authentication**: true
- **Request**:
  - **Method**: `DELETE`
  - **Route**: `/api/listings/:listingId`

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
      "message": "Listing couldn't be found"
    }
    ```

# Feature 5: Offerings
## 5.1 Get All Offerings by Instrument ID
This is used to display all offerings for a specific instrument on the detail page.

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/offerings/instruments/:instrumentId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
       "offerings":[
	      {
		  "id": 1,
		  "instrument_id": 1,
		  "offer_user_id": 2,
		  "status":"Not Filled",
		  "offered_price":12.00,
		  "initial_quantity": 100,
		  "remaining_quantity":100,
		  "offered_on_et":"2023-12-01",
		  "settled_on_et":Null
		  },
	      {
		  "id": 2,
		  "instrument_id": 1,
		  "offer_user_id": 5,
		  "status":"Partially Filled",
		  "offered_price":10.00,
		  "initial_quantity": 200,
		  "remaining_quantity":100,
		  "offered_on_et":"2024-01-01",
		  "settled_on_et":Null
		  },
		  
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
      "message": "Instrument couldn't be found"
    }
    ```

## 5.2 Get All Offerings by User ID
This is used to display all existing offerings on the user dashboard page.

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/offerings/users/:userId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
       "offerings":[
	      {
		  "id": 1,
		  "instrument_id": 1,
		  "offer_user_id": 2,
		  "status":"Not Filled",
		  "offered_price":12.00,
		  "initial_quantity": 100,
		  "remaining_quantity":100,
		  "offered_on_et":"2023-12-01",
		  "settled_on_et":Null
		  },
	      {
		  "id": 2,
		  "instrument_id": 20,
		  "loffer_user_id": 2,
		  "status":"Partially Filled",
		  "loffered_price":18.00,
		  "initial_quantity": 400,
		  "remaining_quantity":100,
		  "offered_on_et":"2024-04-01",
		  "settled_on_et":Null
		  },
		  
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
      "message": "User couldn't be found"
    }
    ```

## 5.3 Post A New Offering By Instrument ID
This is used to add a new offering on the intrument detail page.

- **Require Authentication**: true
- **Request**:
  - **Method**: `POST`
  - **Route**: `/api/offerings/instruments/:intrumentId`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
		  "offered_price":12.00,
		  "initial_quantity": 100,
		  "offer_user_id": 2,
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
		  "instrument_id": 1,
		  "offer_user_id": 2,
		  "status":"Not Filled",
		  "offered_price":12.00,
		  "initial_quantity": 100,
		  "remaining_quantity":100,
		  "offered_on_et":"2023-12-01",
		  "settled_on_et":Null
    }
    ```
- **Error Response**:
  - **Status Code**: `400`
   - **Headers**:
     - `Content-Type: application/json`
   - **Body**:
     ```json
     {
       "message": "Invalid request data"
     }
     ```
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Instrument couldn't be found"
    }
    ```
## 5.4 Update An Offering By Offering ID
This is used in the User Dashboard to modify open offerings

- **Require Authentication**: true
- **Request**:
  - **Method**: `PATCH`
  - **Route**: `/api/offerings/:offeringId`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
	  "offered_price":11.00,
	  "remaining_quantity": 150,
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
	  "instrument_id": 1,
	  "offer_user_id": 2,
	  "status":"Not Filled",
	  "offered_price":11.00,
	  "initial_quantity": 150,
	  "remaining_quantity":150,
	  "offered_on_et":"2024-12-01",
	  "settled_on_et":Null 
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Offering couldn't be found"
    }
  
## 5.5 Delete An Offering By Offering ID
This is used in the user dashboard section to delete a selected open offering

- **Require Authentication**: true
- **Request**:
  - **Method**: `DELETE`
  - **Route**: `/api/offerings/:offeringId`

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
      "message": "Offering couldn't be found"
    }
    ```

# Feature 6: Transactions
## 6.1 Get All [Settled] Transactions By Company ID
This is used to display all transactions( both settled and pending approval ones) in Issuer Panel

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/transactions/companies/:companyId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
       "pending_transactions":[
	      {
		  "id": 1,
		  "instrument_id": 1,
		  "offer_id": 2,
		  "listing_id": 5,
		  "status":"Pending",
		  "transaction_price":12.00,
		  "transaction_quantity": 100,
		  "settled_on_et":Null,
		  "transaction_fee":0,
		  "created_at_et":2024-11-24 19:07:47.961510,
		  "updated_at_et":2024-11-24 19:07:47.961510,
		  "offer_user_id": 1, 
		  "offer_user_first_name": "XX",
		  "offer_user_last_name":"YY",
		  "offer_user_email":"XX.YY@gmail.com",
		  "listing_user_id": 2, 
		  "listing_user_first_name": "XX",
		  "listing_user_last_name":"YY",
		  "listing_user_email":"XX.YY@gmail.com",
		  	"instrument_name":"Open AI Common Share",
		  "company_name": "Open AI",
		  },
	   ],
	   "non_pending_transactions":[
	      {
		  "id": 2,
		  "instrument_id": 1,
		  "offer_id": 1,
		  "listing_id": 3,
		  "status":"Completed",
		  "transaction_price":10.00,
		  "transaction_quantity": 1000,
		  "settled_on_et":"2024-02-01",
		  "transaction_fee":150,
		  "created_at_et":2024-01-24 19:07:47.961510,
		  "updated_at_et":2024-02-01 11:10:02.153864,
		  "offer_user_id": 1, 
		  "offer_user_first_name": "XX",
		  "offer_user_last_name":"YY",
		  "offer_user_email":"XX.YY@gmail.com",
		  "listing_user_id": 2, 
		  "listing_user_first_name": "XX",
		  "listing_user_last_name":"YY",
		  "listing_user_email":"XX.YY@gmail.com",
		  	"instrument_name":"Open AI Common Share",
		  "company_name": "Open AI",
		  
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

## 6.2 Get All Transactions By User ID
This is used display all historical transactions in the user dashboard page

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/transactions/users/:userId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
       "transactions":[
	      {
		  "id": 1,
		  "instrument_id": 1,
		  "offer_id": 2,
		  "listing_id": 5,
		  "status":"Pending",
		  "transaction_price":12.00,
		  "transaction_quantity": 100,
		  "settled_on_et":Null,
		  "transaction_fee":0,
		  "created_at_et":2024-11-24 19:07:47.961510,
		  "updated_at_et":2024-11-24 19:07:47.961510,
		  	"instrument_name":"Open AI Common Share",
		  "company_name": "Open AI",
		  "Position":"Sell"
		  },
	      {
		  "id": 2,
		  "instrument_id": 1,
		  "instrument_name":"Open AI Common Share"
		  "offer_id": 1,
		  "listing_id": 3,
		  "status":"Completed",
		  "transaction_price":10.00,
		  "transaction_quantity": 1000,
		  "settled_on_et":"2024-02-01",
		  "transaction_fee":150,
		  "created_at_et":2024-01-24 19:07:47.961510,
		  "updated_at_et":2024-02-01 11:10:02.153864,
  		   "instrument_name":"Open AI Common Share",
		  "company_name": "Open AI",
		  "Position":"Buy"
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
      "message": "User couldn't be found"
    }
    ```
	
## 6.3 (Get)Check If PendingTransactions by Listing ID
With the input listing ID, if there's any pending transactions related to that id, return true otherwise false

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/transactions/listings/:listingId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
       "Messsage":True
    }
    ```

## 6.4 (Get)Check If PendingTransactions by Offer ID
With the input offer ID, if there's any pending transactions related to that id, return true otherwise false

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/transactions/offers/:offerId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
       "Messsage":True
    }
    ```

	
## 6.5 Get One Transaction by Transaction ID
- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/transactions/trasactionId`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
	      {
		  "id": 1,
		  "instrument_id": 1,
		  "offer_id": 2,
		  "listing_id": 5,
		  "status":"Pending",
		  "transaction_price":12.00,
		  "transaction_quantity": 100,
		  "settled_on_et":Null,
		  "transaction_fee":0,
		  "created_at_et":2024-11-24 19:07:47.961510,
		  "updated_at_et":,
		  "offer_user_id": 1, 
		  "offer_user_first_name": "XX",
		  "offer_user_last_name":"YY",
		  "offer_user_email":"XX.YY@gmail.com",
		  "listing_user_id": 2, 
		  "listing_user_first_name": "XX",
		  "listing_user_last_name":"YY",
		  "listing_user_email":"XX.YY@gmail.com",
		  	"instrument_name":"Open AI Common Share",
		  "company_name": "Open AI",
		  }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Transaction couldn't be found"
    }
    ```
	

## 6.6 Add A New Transactions
This is used in the Instrument Detail Page when user chose to take an offer or offer to an open sell listing.

- **Require Authentication**: true
- **Request**:
  - **Method**: `POST`
  - **Route**: `/api/transactions`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
		  "instrument_id": 1,
		  "offer_id": 2,
		  "listing_id": 5,
		  "transaction_price":12.00,
		  "transaction_quantity": 100,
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
		  "instrument_id": 1,
		  "offer_id": 2,
		  "listing_id": 5,
		  "status":"Pending",
		  "transaction_price":12.00,
		  "transaction_quantity": 100,
		  "settled_on_et":Null,
		  "transaction_fee":0,
		  "created_at_et":2024-11-24 19:07:47.961510,
		  "updated_at_et":
    }
    ```

## 6.7 Update A Pending Transaction by Transaction ID
This is used in the issuer panel, an issuer to approve or reject the transaction.

- **Require Authentication**: true
- **Request**:
  - **Method**: `PATCH`
  - **Route**: `/api/tranasctions/:tranasctionId`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
	  "status":"Completed",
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
		  "instrument_id": 1,
		  "offer_id": 2,
		  "listing_id": 5,
		  "status":"Completed",
		  "transaction_price":12.00,
		  "transaction_quantity": 100,
		  "settled_on_et":2024-12-01,
		  "transaction_fee":60,
		  "created_at_et":2024-11-24 19:07:47.961510,
		  "updated_at_et":2024-12-01 19:07:47.961510
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Transaction couldn't be found"
    }


## 6.8 Delete Transaction By Transaction ID
This is used in the user dashboard page where user can cancel the selected pending transaction.

- **Require Authentication**: true
- **Request**:
  - **Method**: `DELETE`
  - **Route**: `/api/transactions/:transactionId`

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
      "message": "Transaction couldn't be found"
    }
    ```
















