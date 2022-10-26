# Database Schema and Backend Routes

## Database Schema
![](https://user-images.githubusercontent.com/85040622/197644459-1bfbd3b5-a53c-4d06-b860-e277af69f9da.png)

## Backend Routes

### Users
GET /api/users/
* Returns the information for all users

GET /api/users/:id
* Returns the information for one user

### Sessions
GET /api/auth/
* Returns the information for the logged in user

POST /api/auth/signup
* Signs a new user up

POST /api/auth/login
* Logs in a user

DELETE /api/auth/
* Logs out a user

### Products
GET /api/products/
* Return all the products and all the images for the products

GET /api/products/:productId
* Return the product and product image data, as well as the review/image and seller data

