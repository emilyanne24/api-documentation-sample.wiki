# TaskManager API

## Introduction
The TaskManger API allows users to create, retrieve, update and delete tasks. It is designed for task management applications, providing endpoints to manage the tasks efficiently. 
### Base URL
https://api.taskmanager.com/v1
### Authentication
API uses Bearer Token Authentication. Every request must include an Authorization header with a valid token.
### Data Format
The API accepts and returns data in JSON format.
### Rate Limits
Users can make up to 100 requests per minute.

## Authentication
* A valid token is required  in the Authorisation header of each request.
* The token must be prefixed with "Bearer" followed by a space.
* To obtain a token, users must first log in by sending a POST request to https://api.taskmanager.com/v1/auth/login.
* The request must be in JSON format with an email and password.
* If the credentials are correct, the response will contain a token and an expiration time of 3600 seconds.
## Example Request Body
{
  "email": "user@example.com",
  "password": "yourpassword"
}
## Example Response
{
  "token": "your_access_token",
  "expires_in": 3600
}






