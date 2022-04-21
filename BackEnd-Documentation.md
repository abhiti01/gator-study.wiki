# API Documentation

<details>
    <summary>  Register User </summary>
    <p> <br>
        This API is used to register a new User in the database. This API contains three parameters which are compulsory:
        <ol>
           <li> First Name
           <li> Email Address
           <li> Password
        </ol>
    </p>
    
<h3>Target URL </h3>
    
localhost:8080/api/register

<h3>Request Type : </h3> <code>Post</code>

<h3> Request Header </h3>

```json
{
    "firstName" : "Akshat",
    "email" : "Akshat@gmail.com",
    "password" : "1234@akshat"
}
```
<h3> Request Fields </h3>

| Field Name  | Description |  Datatype | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| FirstName  | The first name of the user  | string | |
| Email Address  | The email address of the user  | string | Email address should be unique |
| Password | The first name of the user  | string | Password is encrypted and then stored |
  
<h3> Response Example</h3>

```json
{
    "data": {
        "ID": 0,
        "FirstName": "Akshat",
        "Email": "Akshat@gmail.com",
        "Password": "JDJhJDEyJDJkL2lzRzBxVXYza2dXeE9mQ0tzU3VwREZDTjk5bHhmRDRIdjZ0bG1HeWgvMElwOWM5bm0y"
    },
    "rows_affected": 1
}
```     

</details>
<details>
    <summary> Login User </summary>
    <p> <br>
        This API is used to login a User that has previously registered in the database. This API accepts two parameters:
        <ol>
           <li> Email Address
           <li> Password
        </ol>
    </p>
    
<h3>Target URL </h3>
    
localhost:8080/api/login

<h3>Request Type : </h3> <code>Post</code>

<h3> Request Header </h3>

```json
{
    "email" : "Akshat@gmail.com",
    "password" : "1234@akshat"
}
```
<h3> Request Fields </h3>

| Field Name  | Description |  Datatype |
| ------------- | ------------- | ------------- | 
| Email Address  | The email address of the user  | string |
| Password | The password stored in the database as hashed encryption  | string | 
  
<h3> Response Examples </h3>
<h4> Case #1 - User Validated Successfully </h4>

> ```json
> {
>     "data": {
>         "ID": 7,
>         "FirstName": "Akshat",
>         "Email": "Akshat@gmail.com",
>         "Password": "JDJhJDEyJDJkL2lzRzBxVXYza2dXeE9mQ0tzU3VwREZDTjk5bHhmRDRIdjZ0bG1HeWgvMElwOWM5bm0y"
>     },
>     "message": "User Validated",
>     "status": 200
> }
> ```     

<h4> Case #2 - Email Address not found </h4>

> ```json
> {
>     "message": "Email address not found",
>     "error": "Not Found",
>     "status": 404
> }
> ``` 

<h4> Case #3 - Invalid Password </h4>

> ```json
> {
>     "message": "Incorrect password, user is unauthorized",
>     "error": "Unauthorized",
>     "status": 401
> }
> ``` 

<h3> Response Fields </h3>

| Field Name  | Description |  Datatype | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| data | Consists the data entries retrieved from the database | json | If the status is 200 |
| error | Returns if any error caused while registering | error | Null, if no error is raised | 
| message | Returns an error message/ status message | string | Null, if no error is raised | 
| status | Status Code  | int | 200/401/404 | 
</details>


<details>
    <summary>  Add Notes  </summary>
    <p> <br>
        This API is used to add personal notes of a User in the database. This API contains two parameters which are compulsory:
        <ol>
           <li> Email Address
           <li> notes
        </ol>
    </p>
    
<h3>Target URL </h3>
    
localhost:8080/api/addNotes

<h3>Request Type : </h3> <code>Post</code>

<h3> Request Header </h3>

```json
{
    "email": "naman5.bhatia@gmail.com",
    "notes": "Doubts: Homework 1, question 2"
}
```
<h3> Request Fields </h3>

| Field Name  | Description |  Datatype | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| email  | The email address of the user  | string | |
| notes  | The notes to be saved | string | string |
  
<h3> Response Example</h3>

```json
{
    "Id": 2,
    "Name": "Naman5",
    "Email": "naman5.bhatia@gmail.com",
    "GroupName": "Physics",
    "UserNotes": "Doubts: Homework 1, question 2"
}
```     

</details>

