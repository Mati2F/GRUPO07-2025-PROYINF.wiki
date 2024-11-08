* API: UserManagementAPI
* Base URL: localhost:/8081/admin
* Endpoints

## Endpoints

### 1. Get Users
- **Method**: `GET`
- **URL**: `/admin`
- **Description**: Retrieves a list of all users.
- **Response**:
  - **Status 200**: Successful retrieval.
  - **Response Body**:
    ```json
    [{"UserID":1,"Rol":0,"Correo":"abc@gmail.com","Pwd":"a","Nombre":"Alberto","Apellidos":"Lobos"},{"UserID":3,"Rol":1,"Correo":"maria@gmail.com","Pwd":"c","Nombre":"María","Apellidos":"Gómez"},{"UserID":8,"Rol":1,"Correo":"quispe@peru.pe","Pwd":null,"Nombre":"Dani","Apellidos":"Quiste"},{"UserID":9,"Rol":1,"Correo":"fujo@usm.cl","Pwd":null,"Nombre":"francisca","Apellidos":"valenzuela"},{"UserID":11,"Rol":1,"Correo":"matigol@pinga.cl","Pwd":"lololol","Nombre":"Matias","Apellidos":"Gol"},{"UserID":12,"Rol":0,"Correo":"tonto@tontin.cl","Pwd":null,"Nombre":"Pajon","Apellidos":"Sapo Brujo"},{"UserID":13,"Rol":1,"Correo":"malva@nonada.com","Pwd":"pinga","Nombre":"malva","Apellidos":"sapo"}]
    ```
  - **Status 500**: Error occurred on the server.
  - **Response Body**:
    ```json
    "Error"
    ```

### 2. Create User
- **Method**: `POST`
- **URL**: `/admin/create`
- **Description**: Creates a new user.
- **Request Body**:
  ```json
  {
    "rol": "user",
    "email": "newuser@example.com",
    "name": "New",
    "apellidos": "User"
  }
- **Response**:
  - **Status 201**: User created successfully.
  - **Response Body**:
    ```json
    {"insertId": 3}
    ```
  - **Status 500**: Error occurred on the server.
  - **Response Body**:
    ```json
    "Error"
    ```

### 3. Update User
- **Method**: `PUT`
- **URL**: `/admin/update/:id`
- **Description**: Updates an existing user by ID.
- **Request Body**:
  ```json
  {
  "rol": "admin",
  "email": "updated@example.com",
  "pwd": "newpassword",
  "name": "Updated Name",
  "apellidos": "Updated Lastname"
}
- **Response**:
  - **Status 200**: User updated successfully.
  - **Response Body**:
    ```json
    {"affectedRows": 1}
    ```
  - **Status 500**: Error occurred on the server.
  - **Response Body**:
    ```json
    "Error"
    ```

### 4. Delete User
- **Method**: `DELETE`
- **URL**: `/admin/:id`
- **Description**: Deletes an user by ID.
- **Response**:
  - **Status 204**: User deleted successfully
  - **Status 500**: Error occurred on the server.


