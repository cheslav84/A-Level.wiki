## 1. Користувач хоче створити машину з полями - марка, колір, ціна. У відповідь отримує інформацію про створену машину

### request
<pre>
POST /cars HTTP/1.1
Host: localhost:8080
Accept: application/json
Content-Type: application/json
Content-Length: 56

{
  "Model": "AUDI",
  "Color": "RED",
  "Price": 5000
}
</pre>

### response
<pre>
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 251

{
  "Car": {
    "id": "some id",
    "Car type": "CAR",
    "Manufacturer": "AUDI",
    "Engine": {
      "Engine type": "PETROL",
      "Engine power": 500
    },
    "Color": "RED",
    "Passenger seats": 4,
    "Price": 5000,
    "Amount": 1
  }
}
</pre>

## 2. Користувач хоче побачити інформацію про конкретну машину в конкретному магазині

### request
<pre>
GET /cars/e252a7c1-cc6f-4e74-804a-cf7674925484/shops/70f8107c-1320-4938-8652-3f5f546a8927 HTTP/1.1
Host: localhost:8080
Accept: application/json
</pre>

### response
<pre>
HTTP/1.1 200 OK
Content-Type: application/json
Content-Length: 251

{
  "Car": {
    "id": "some id",
    "Car type": "CAR",
    "Manufacturer": "AUDI",
    "Engine": {
      "Engine type": "PETROL",
      "Engine power": 500
    },
    "Color": "RED",
    "Passenger seats": 4,
    "Price": 5000,
    "Amount": 1
  }
}
</pre>

## 3. Користувач хоче оновити інформацію про свій профіль

### request
<pre>

PUT /users/dba7be20-9e65-460f-827a-81d253a1721b HTTP/1.1
Host: localhost:8080
Accept: application/json
Content-Type: application/json
Content-Length: 49

{
"Name": "John",
"Surname": "Smith",
"Age": 28
}
</pre>

### response
<pre>
HTTP/1.1 200 OK
Content-Length: 95
Content-Type: application/json

{
"Id": "dba7be20-9e65-460f-827a-81d253a1721b",
"Name": "John",
"Surname": "Smith",
"Age": 28
}
</pre>

## 4. Користувач хоче видалити конкретну машину з конкретного замовлення

### request
<pre>
DELETE /cars/e252a7c1-cc6f-4e74-804a-cf7674925484/orders/62a4a5d4-daa3-4ebe-a3d2-7a47ea2e34ce HTTP/1.1
Host: localhost:8080
Accept: application/json
</pre>

### response
<pre>
HTTP/1.1 204 No Content

</pre>

## 5. Користувач хоче подивитися всі машини, але отримує помилку сервера

### request
<pre>
GET /cars HTTP/1.1
Host: localhost:8080
Accept: application/json
</pre>

### response
HTTP/1.1 500 Internal Server Error

## 6. Користувач хоче змінити свій профіль але отримує помилку відсутності прав

### request
<pre>

PUT /users/dba7be20-9e65-460f-827a-81d253a1721b HTTP/1.1
Host: localhost:8080
Accept: application/json
Content-Type: application/json
Content-Length: 49

{
"Name": "John",
"Surname": "Smith",
"Age": 28
}
</pre>

### response
<pre>
HTTP/1.1 403 Forbidden
</pre>
