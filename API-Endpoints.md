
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

## Get All Instruments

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
          "id": 1,
          "company_name": "SpaceX",
          "short_description": "Leading private space exploration company focusing on rocket launches and space travel.",
          "ai_prompt": "Provide a summary of SpaceX, including its recent innovations and future goals.",
          "founded_year": 2002,
          "identifier": "SPACEX-001",
          "location_identifiers": "Hawthorne, California, USA",
          "categories": ["Aerospace", "Defense", "Technology"],
          "num_employees_enum": "5000-10000",
          "revenue_range": "$2B-$5B",
          "operating_status": "Active",
          "website_url": "https://www.spacex.com",
          "instrument_name": "Series G Preferred Stock",
          "issued_on_et": "2022-11-15",
          "type": "Preferred Stock",
          "class": "A",
          "updated_value": 1200000000.00,
          "updated_issued_quantity": 5000000,
          "updated_price": 240.00,
          "highest_bid_price": 238.00,
          "lowest_ask_price": 245.00,
          "last_transaction_price": 242.50
        },
        { 
          "id": 2,
          "company_name": "Stripe",
          "short_description": "Leading online payment processing company providing financial infrastructure for the internet.",
          "ai_prompt": "Provide a summary of Stripe, highlighting its growth and impact in the payment industry.",
          "founded_year": 2010,
          "identifier": "STRIPE-002",
          "location_identifiers": "San Francisco, California, USA",
          "categories": ["Fintech", "Payments", "Technology"],
          "num_employees_enum": "2000-5000",
          "revenue_range": "B-B",
          "operating_status": "Active",
          "website_url": "https://www.stripe.com",
          "instrument_name": "Series H Preferred Stock",
          "issued_on_et": "2023-01-20",
          "type": "Preferred Stock",
          "class": "B",
          "updated_value": 800000000.00,
          "updated_issued_quantity": 3000000,
          "updated_price": 266.67,
          "highest_bid_price": 260.00,
          "lowest_ask_price": 270.00,
          "last_transaction_price": 265.00
        }
      ]
    }
    ```



---

## Get Instrument Details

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
          "company_name": "SpaceX",
          "short_description": "Leading private space exploration company focusing on rocket launches and space travel.",
          "ai_prompt": "Provide a summary of SpaceX, including its recent innovations and future goals.",
          "founded_year": 2002,
          "identifier": "SPACEX-001",
          "location_identifiers": "Hawthorne, California, USA",
          "categories": ["Aerospace", "Defense", "Technology"],
          "num_employees_enum": "5000-10000",
          "revenue_range": "$2B-$5B",
          "operating_status": "Active",
          "website_url": "https://www.spacex.com",
          "instrument_name": "Series G Preferred Stock",
          "issued_on_et": "2022-11-15",
          "type": "Preferred Stock",
          "class": "A",
          "updated_value": 1200000000.00,
          "updated_issued_quantity": 5000000,
          "updated_price": 240.00,
          "highest_bid_price": 238.00,
          "lowest_ask_price": 245.00,
          "last_transaction_price": 242.50,
          "instrument_prices": [
            {
               "recorded_on": "2023-01-01",
              "recorded_price": 240.00
            },
            {
              "recorded_on": "2023-02-01",
              "recorded_price": 242.00
            },
            {
              "recorded_on": "2023-03-01",
              "recorded_price": 245.00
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
      "message": "Instrument couldn't be found"
    }
    ```

---

## Get Current User's Portfolio Stocks

Returns all stocks in the current user's portfolio.

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/portfolio/current`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "portfolio_stocks": [
        {
          "id": 1,
          "ticker": "TSLA",
          "company_name": "Tesla",
          "image_url": "fake_image_of_graph.png",
          "company_info": "Tesla, Inc., founded in 2003, is a leader in electric vehicles and clean energy...",
          "share_price": 245.56,
          "Share_quantity": 2
        }
      ]
    }
    ```

---
SEPARATOR













## Add a Stock to Current User's Portfolio

Adds a specified stock to the current user's portfolio.

- **Require Authentication**: true
- **Request**:
  - **Method**: `POST`
  - **Route**: `/api/portfolio/:stockId/current`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "num_shares": 2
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
      "ticker": "TSLA",
      "company_name": "Tesla",
      "image_url": "fake_image_of_graph.png",
      "company_info": "Tesla, Inc., founded in 2003, is a leader in electric vehicles and clean energy...",
      "updated_price": 245.56,
      "Share_quantity": 2
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Stock couldn't be found"
    }
    ```

---

## Delete a Stock from Current User's Portfolio

Removes a specified stock from the current user's portfolio.

- **Require Authentication**: true
- **Request**:
  - **Method**: `DELETE`
  - **Route**: `/api/portfolio/:stockId/current`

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
      "message": "Stock couldn't be found"
    }
    ```
---

## Delete all stocks from Current User's Portfolio

Removes a specified stock from the current user's portfolio.

- **Require Authentication**: true
- **Request**:
  - **Method**: `DELETE`
  - **Route**: `/api/portfolio/current`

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

---

## Update a Stock in Current User's Portfolio

Updates the share quantity of a specified stock in the current user's portfolio.

- **Require Authentication**: true
- **Request**:
  - **Method**: `PATCH`
  - **Route**: `/api/portfolio/:stockId/current`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "num_shares": 3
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
      "ticker": "TSLA",
      "company_name": "Tesla",
      "image_url": "fake_image_of_graph.png",
      "company_info": "Tesla, Inc., founded in 2003, is a leader in electric vehicles and clean energy...",
      "updated_price": 245.56,
      "Share_quantity": 3
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Stock couldn't be found"
    }
    ```

---

## Get Current User's Watchlisted Stocks

Returns all stocks in the current user's watchlist.

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/watchlist/current`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "watchlist_stocks": [
        {
          "id": 1,
          "ticker": "TSLA",
          "company_name": "Tesla",
          "image_url": "fake_image_of_graph.png",
          "company_info": "Tesla, Inc., founded in 2003, is a leader in electric vehicles and clean energy...",
          "updated_price": 245.56
        }
      ]
    }
    ```

---

---

## Add a Stock to Current User's Watchlist

Adds a specified stock to the current user's watchlist.

- **Require Authentication**: true
- **Request**:
  - **Method**: `POST`
  - **Route**: `/api/watchlist/:stockId/current`

- **Successful Response**:
  - **Status Code**: `201`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "id": 1,
      "ticker": "TSLA",
      "company_name": "Tesla",
      "image_url": "fake_image_of_graph.png",
      "company_info": "Tesla, Inc., founded in 2003, is a leader in electric vehicles and clean energy...",
      "updated_price": 245.56,
      "Is_in_watchlist": true
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Stock couldn't be found"
    }
    ```

---

## Delete a Stock from Current User's Watchlist

Removes a specified stock from the current user's watchlist.

- **Require Authentication**: true
- **Request**:
  - **Method**: `DELETE`
  - **Route**: `/api/watchlist/:stockId/current`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "successfully deleted from watchlist"
    }
    ```

- **Error Response**:
  - **Status Code**: `404`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "message": "Stock couldn't be found"
    }
    ```

---

<!-- ## Get a Specific Stock's Historical Data -->

<!-- Retrieves historical price data for a specific stock.

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/stocks/:stockId/history`
  - **Query Parameters** (optional):
    - `start_date`: `YYYY-MM-DD`
    - `end_date`: `YYYY-MM-DD`

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "historical_data": [
        {
          "date": "2024-01-01",
          "open": 240.10,
          "close": 245.56,
          "high": 247.00,
          "low": 238.50,
          "volume": 1200000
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
      "message": "Stock couldn't be found"
    }
    ```

--- -->

## Search for Stocks by Ticker or Company Name

Searches for stocks based on a partial or full ticker symbol or company name.

- **Require Authentication**: true
- **Request**:
  - **Method**: `GET`
  - **Route**: `/api/stocks/search?input=<search string goes here>`
  - **Query Parameters**:
    - `query`: String (required, partial or full match of ticker or company name)

- **Successful Response**:
  - **Status Code**: `200`
  - **Headers**:
    - `Content-Type: application/json`
  - **Body**:
    ```json
    {
      "search_results": [
        {
          "id": 1,
          "ticker": "TSLA",
          "company_name": "Tesla",
          "image_url": "fake_image_of_graph.png",
          "updated_price": 245.56
        }
      ]
    }
    ```
# User Details API Endpoints

## Get Current User's Details

### Request
- **Method**: `GET`
- **URL**: `/api/users/current`

### Response
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:
  ```json
  {
     "id": 1,
     "username": "QuentinP",
     "email": "quentinepace@gmail.com",
     "cash_balance": 34562.86,
     "createdAt": "2021-11-19 20:39:36"
  }
  ```

## Update Current User's Cash Balance

### Request
- **Method**: `PATCH`
- **URL**: `/api/users/current`
- **Headers**: `Content-Type: application/json`
- **Body**:
  ```json
  {
     "New_balance": 2109.43
  }
  ```

### Response
- **Status Code**: `200`
- **Headers**:
  - `Content-Type`: `application/json`
- **Body**:
  ```json
  {
     "id": 1,
     "username": "QuentinP",
     "email": "quentinepace@gmail.com",
     "cash_balance": 2109.43,
     "createdAt": "2021-11-19 20:39:36"
  }
  

---

