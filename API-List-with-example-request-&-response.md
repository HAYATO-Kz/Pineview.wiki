### User & Authorization

1. Sign in: `/signIn`
 - Request: 
```json
{ "body": {"email":"email@email.com", "password":"password"} }
```
 - Response: 
```json
{ "authToken": "example_jwt_token_xxx" }
```
2. Sign up: `/signUp`
 - Request: 
```json
{ "body": { "email": "email@email.com", "password": "password", "username": "username" } }
```
 - Response: 
```json
{ "kratoo": { "authToken": "example_jwt_token_xxx" } }
```
3. Get user: `/user/:userToken`
 - Request: 
```json
{ "params": {"userToken": "example_jwt_token_xxx"} }
```
 - Response: 
```json
{ "user": {"username": "username", "email": "email@email.com", "user_color": "#ffffff" } }
```
4. Edit Profile: `/user/:userToken`
 - Request: 
```json
{ "params": {"userToken": "example_jwt_token_xxx"}, "body": {"username": "username", "user_color": "#ffffff"} }
```
 - Response: 
```json
{ "message": "Updated" }
```
5. Change password: `/user/:userToken/password`
 - Request: 
```json
{ "params": { "userToken": "example_jwt_token_xxx" }, "body": {"oldPassword": "oldPassowrd", "newPassword": "newPassword"} }
```
 - Response: 
```json
{ "message": "Update success" }
```

### Map

1. Pin: `/pin`
 - Request: 
```json
{ "query": {"type": "all", "maxLat": "123.12", "minLat": "123.00", "maxLng": "20.21", "minLng": "20.00"} }
```
 - Response: 
```json
({"kratooTitle": "kratoo title", "kratooID": "0123456789", "postions": {"lat": "-123.212", "lng": "12.21"}, "type": "all"}[])[]
```
2. Review content: `/kratoo/:kratooId`
 - Request:
```json
{ "query": { "kratooId": "0123456789"} }
```
 - Response: 
```json
{ "kratoo": { "kratooTitle": "kratoo title", "kratooID": "0123456789", "postions":  {"lat": "-123.212", "lng": "12.21"}, "type": "all"}}
```

### Collection

1. Create new collection: `/create_new_collection`
 - Request: 
```json
{ "body": {"collection_title": "collection title", "userToken": "example_jwt_token_xxx", "collection_icon": "king", "collectio_color": "#ffffff"} }
```
 - Response: 
```json
{ "message" :"Created" }
```
2. Copy collection: `/copy_collection`
 - Request: 
```json
{ "body": {"userToken": "example_jwt_token_xxx", "collection_id", : "123456789"} }
```
 - Response:
```json
{ "message": "collection created" }
```
3. Edit collection: `/edit_collection`
 - Request: 
```json
{ "body": {"collection_title": "collection title", "userToken": "example_jwt_token_xxx", "collection_icon": "king", "collectio_color": "#ffffff", "collection_id": "123456789"} }
```
 - Response:
```json
{ "message": "edited" }
```
4. Delete collection: `/delete_collection`
 - Request: 
```json
{ "body": {"collection_id" :"123456789"} }
```
 - Response: { message }
5. Get collection by id: `/collection_detail/:collection_id`
 - Request: { params: {collection_id} }
 - Response: { message }
6. List of collection: `/collections`
 - Request: { query: {token} }
 - Response: { message }
7. Get collection: `/collection/:collection_id`
 - Request: { query: {token}, params: {collection_id} }
 - Response: { message }
8. Get collection by kratoo id: `/collection/kratoo/:kratooId`
 - Request: { query: {token}, params: {kratooId} }
 - Response: { message }
9. Add favorite item to collection: `/add_to_collection`
 - Request: { body: {kratoo_id, collection_id} }
 - Response: { message }
10. Update favorite item: `/update_to_collection`
 - Request: { body: {kratoo_ids, collection_ids} }
 - Response: { message }