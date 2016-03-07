*Query Invoices*
----
  fetch invoices by company and date

* **URL**

  /billing/invoice

* **Method:**
  
  `GET`  
*  **URL Params** 

   **Required:**
 
   `NONE`

   **Optional:**
 
   `companyId=[uuid]`  
   `from=[yyyy-mm-dd]`   
   `to=[yyyy-mm-dd]`  

   **Pageable:**  
   `YES`

* **Data Params**

  `NONE`

* **Success Response:**
 
  * **Code:** 200 <br />
    **Content:** `{ id : [uuid], companyId : [uuid], numOfUser : [int], feePerUser : [double], issuedDate: [date], paymentDate : [date], paymentMethod : [date], userIncrement : [int] }`
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `not implemented`

* **Sample Call:**

  /billing/invoice?companyId=de305d54-75b4-431b-adb2-eb6b9e546014&from=2016-03-01&to=2016-04-01

* **Notes:**

  [2016-03-07] currently this api will response with status 500 internal server error if any error happens