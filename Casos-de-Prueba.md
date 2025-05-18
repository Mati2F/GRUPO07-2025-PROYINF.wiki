## Endpoint 1: 
#### **Tipo: Post**
#### **De: Login**
#### Escenario: Usuarios quieren entrar a sus respectivas cuentas sin problemas.

### Caso de Prueba 1:

| Input | Salida Esperada | Contexto de Ejecución|
| ------------- | ------------- | ------------- |
| ```'{"email":"user@example.com", "password":"12345"}'``` | ```'{"message":"Login successfully"}'``` | Dado que una persona quiere entrar a su usuario con su contraseña, si estos valores se encuentran correctos, entonces la solicitud se hará correctamente y mostrará el mensaje correspondiente en la Salida esperada. |

### Caso de Prueba 2:

| Input | Salida Esperada | Contexto de Ejecución|
| ------------- | ------------- | ------------- |
| ```{"email":"user@usm.cl", "password":"12345"}``` | ```'{"detail":"No record found. Please check your email"}'``` | Si una persona intenta entrar a un correo que no existe, este debería mandar un mensaje de confirmar si el email es valido. |

### Caso de Prueba 3:

| Input | Salida Esperada | Contexto de Ejecución|
| ------------- | ------------- | ------------- |
| ```{"email":"user@example.com", "password":"perro"}``` | ```'{"detail":"Invalid password."}'``` | Si se intenta ingresar a la cuenta con una contraseña no valida, esta no debería dejar entrar a la cuenta, mostrando un mensaje de Contraseña invalida como se muestra en la Salida esperada. |


## Endpoint 2: 
#### **Tipo: Get**
#### **De: Draft/:id**
#### Escenario: Se obtienen los borradores específicos para administrarlos unitariamente.

### Caso de Prueba 1:

| Input | Salida Esperada | Contexto de Ejecución|
| ------------- | ------------- | ------------- |
| 7 | True | Dado que se quiere buscar un borrador en la base de datos, si este se encuentra en la base de datos su Estado será 200, marcando que la request se realizo bien y retornando un True. |

### Caso de Prueba 2:

| Input | Salida Esperada | Contexto de Ejecución|
| ------------- | ------------- | ------------- |
| 120 | False | Si en la base de datos no se encuentra el borrador pedido, que hará una bad request, retornando el valor de False que implica que no se encuentra en la base de datos. |