# Swagger

The following is a list of exposed endpoints, they can also be found at localhost:\<port\>/swagger when running locally.

The swagger page allows for testing all endpoints, including ones that require authentication.

The expected request formats can be found on the swagger page.


# Postman

The full API documentation is available through Postman. You can view the available endpoints, parameters, and responses directly in Postman or download the Postman collection to test the API locally.

- **View API Documentation on Postman**: [Postman Documentation Link](https://documenter.getpostman.com/view/28444651/2sAXqtcMfV)
- **Download Postman Collection**: You can also download the Postman collection from the Postman documentation page for easy testing of the API on your local machine.

> Simply click the "Run in Postman" button or download the collection to import it into your Postman workspace.




# Endpoints
## Initial
GET /api/databaseseed
## UseCases
GET /api/usecases
## Audit logs
GET /api/auditLogs/entries

GET /api/auditLogs/errors

GET /api/auditLogs/errors/{id}

## Categories

POST /api/categories

DELETE /api/categories/{id}

PUT /api/categories/{id}

PATCH /api/categories/{id}/activate

GET /api/categories/{id}

GET /api/categories

## Roles

POST /api/roles

PUT /api/roles/{id}

DELETE /api/roles/{id}

GET /api/roles/{id}

GET /api/roles

PATCH /api/roles/{id}/activate

## Publishers

POST /api/publishers

PUT /api/publishers/{id}

DELETE /api/publishers/{id}

GET /api/publishers/{id}

GET /api/publishers

PATCH /api/publishers/{id}/activate

## Order Statuses

POST /api/orderStatuses

PUT /api/orderStatuses/{id}

DELETE /api/orderStatuses/{id}

GET /api/orderStatuses/{id}

GET /api/orderStatuses

PATCH /api/orderStatuses/{id}/activate

## Delivery Types

POST /api/deliveryTypes

PUT /api/deliveryTypes/{id}

DELETE /api/deliveryTypes/{id}

GET /api/deliveryTypes/{id}

GET /api/deliveryTypes

PATCH /api/deliveryTypes/{id}/activate

## File Uploads

POST /api/files

GET /api/files/{id}

## Users

POST /api/users

GET /api/users/{id}/verify

GET /api/users/profile

PUT /api/users

GET /api/users

DELETE /api/users

PATCH /api/users/{id}/ban

PATCH /api/users/{id}/unban

POST /api/users/favoriteCategories

POST /api/users/userusecase

## Auth

POST /api/auth

DELETE /api/auth

## Books

POST /api/books

PUT /api/books/{id}

PATCH /api/books/{id}/activate

GET /api/books/{id}

GET /api/books

PUT /api/reviews/{id}

## Reviews

POST  /api/reviews

PUT /api/reviews/{id}

## Comments

POST /api/comments

PUT /api/comments/{id}

DELETE /api/comments/{id}

GET /api/comments/{id}

GET /api/comments

## Messages

POST /api/messages

DELETE /api/messages/{id}

GET /api/messages

## Wishlists

POST /api/wishlists

DELETE /api/wishlists/{id}

GET /api/wishlists

## Shop

POST /api/shop/cart

GET /api/shop/cart/{id}

POST /api/shop/submit


