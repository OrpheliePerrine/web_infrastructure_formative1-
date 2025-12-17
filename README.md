API Testing with Postman – GitHub Issues

This project demonstrates the use of Postman to explore and test the GitHub REST API, focusing on CRUD operations on repository issues.

## API & Authentication

* **API:** GitHub REST API
* **Base URL:** [https://api.github.com](https://api.github.com)
* **Authentication:** Personal Access Token stored in a Postman environment variable
 
## CRUD Operations
* **GET:** Retrieve issues
* **POST:** Create a new issue
* **PATCH:** Update an issue
* **PATCH (Close):** Close an issue (delete equivalent)
  
## Postman Environment & Automation
Environment variables are used to store the base URL, repository details, authentication token, and issue ID.
Postman test scripts automatically validate responses and save the issue ID, enabling automated execution with the Collection Runner.

## How to Run
Import the Postman collection and environment, set your GitHub token, and run the collection in Postman.
