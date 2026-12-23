IBM Cloudant – Practical Documentation

1. Objective

To understand IBM Cloudant, create a cloud database, store JSON documents, and retrieve stored data using IBM Cloud and Postman.

2. Introduction

IBM Cloudant is a fully managed NoSQL document database service provided by IBM Cloud. It stores data in JSON format and allows applications to access information through REST APIs.

3. Tools Used

- IBM Cloud
- IBM Cloudant
- Postman
- JSON
- REST APIs

4. Practical Implementation

Step 1: Creating a Cloudant Service Instance

1. Logged into the IBM Cloud account.
2. Opened the IBM Cloud Catalog.
3. Searched for IBM Cloudant.
4. Created a Cloudant service instance.
5. Opened the Cloudant dashboard.

Step 2: Creating a Database

1. Accessed the Cloudant dashboard.
2. Navigated to the database section.
3. Created a new database.
4. Verified successful database creation.

Step 3: Creating a JSON Document

1. Opened the created database.
2. Created a new JSON document.
3. Added sample information in JSON format.
4. Saved the document successfully.

Step 4: IAM Authentication Using Postman

1. Opened Postman.
2. Generated an IBM Cloud IAM access token.
3. Configured the required authentication details.
4. Used the access token to authenticate API requests.

Step 5: Inserting Data Using POST Request

1. Selected the POST HTTP method.
2. Entered the Cloudant database API endpoint.
3. Added JSON data in the request body.
4. Sent the request.
5. Received a successful response confirming document insertion.

Step 6: Retrieving Data Using GET Request

1. Selected the GET HTTP method.
2. Used the Cloudant "_all_docs" endpoint with "include_docs=true".
3. Sent the request with the required authentication.
4. Received a successful response containing the stored documents.

5. Sample JSON Document

{
  "_id": "bhavya001",
  "name": "Bhavya_Aggarwal",
  "department": "B.Tech_CSE",
  "subject": "Cloud_Computing",
  "location": "Delhi",
  "lecture_response": "Good",
  "lab_response": "Excellent"
}

6. HTTP Methods Used

Method| Purpose
POST| Insert a JSON document
GET| Retrieve stored documents

7. Observations

- Cloudant stores information in JSON document format.
- IAM authentication is used to access protected APIs.
- POST requests successfully inserted documents.
- GET requests successfully retrieved stored information.
- Postman helped verify API responses and status codes.

8. Learning Outcomes

- Learned to create and manage a Cloudant database.
- Understood JSON document storage.
- Learned IAM authentication.
- Practised REST API integration using Postman.
- Successfully performed POST and GET requests.

9. Conclusion

This practical provided hands-on experience with IBM Cloudant and REST API integration. It helped in understanding cloud database management, JSON document storage, authentication, and data retrieval.
