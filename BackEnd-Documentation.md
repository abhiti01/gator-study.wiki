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


</details>

<details>
    <summary>  Get User </summary>
    <p> <br>
        This API is used to get the current user logged in. 
    </p>
    
<h3>Target URL </h3>
    
localhost:8080/api/User

<h3>Request Type : </h3> <code>Get</code>

  
<h3> Response Example</h3>

```json
{
    "Id": 3,
    "Name": "Naman5",
    "Email": "naman5.bhatia@gmail.com",
    "GroupName": "",
    "UserNotes": "",
    "Avatar": ""
}
```     

</details>


<details>
    <summary>  Logout User </summary>
    <p> <br>
        This API is used to logout the current user logged in. 
    </p>
    
<h3>Target URL </h3>
    
localhost:8080/api/Logout

<h3>Request Type : </h3> <code>Post</code>

  
<h3> Response Example</h3>

```json
{
    "message": "success "
}
```     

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
<details>
    <summary> Create Group </summary>
    <p> <br>
        This API is used to create a new group in the database.
    </p>
    
<h3>Target URL </h3>
    
localhost:8080/api/createGroup

<h3>Request Type : </h3> <code>Post</code>

<h3> Request Header </h3>

```json
{
    "Id":"3",
    "Name":"Algorithms",
    "Description": "This group is made for Algorithms discussion, all chat should be Algorithms related",
    "Moderator": "Naman",
    "Capacity":"20"
}
```

  
<h3> Response Example</h3>

```json
{
    "Id": "3",
    "Name": "Algorithms",
    "Description": "This group is made for Algorithms discussion, all chat should be Algorithms related",
    "Moderator": "Naman",
    "Capacity": "20",
    "ImagePath": ""
}
```     

</details>
<details>
    <summary> AddUserToGroup </summary>
    <p> <br>
        This API is used to add a new/old User to a group.
    </p>
    
<h3>Target URL </h3>
    
localhost:8080/api/addUserToGroup

<h3>Request Type : </h3> <code>Post</code>

<h3> Request Header </h3>

```json
{
    "email" : "naman5.bhatia@gmail.com",
    "groupName" : "Algorithms"
}
```

  
<h3> Response Example</h3>

```json
{
    "Id": 3,
    "Name": "Naman5",
    "Email": "naman5.bhatia@gmail.com",
    "GroupName": "Algorithms",
    "UserNotes": "",
    "Avatar": ""
}
```     
</details>

<details>
    <summary> GetAllGroups </summary>
    <p> <br>
        This API is used get a list of all the groups.
    </p>
    
<h3>Target URL </h3>
    
localhost:8080/api/addUserToGroup

<h3>Request Type : </h3> <code>Get</code>



  
<h3> Response Example</h3>

```json
[
    {
        "Id": "1",
        "Name": "AOA",
        "Description": "This group is made for AOA discussion, all chat should be AOA related",
        "Moderator": "Naman",
        "Capacity": "20",
        "ImagePath": ""
    },
    {
        "Id": "2",
        "Name": "Maths",
        "Description": "This group is made for Maths discussion, all chat should be Maths related",
        "Moderator": "Naman",
        "Capacity": "20",
        "ImagePath": ""
    },
    {
        "Id": "3",
        "Name": "Algorithms",
        "Description": "This group is made for Algorithms discussion, all chat should be Algorithms related",
        "Moderator": "Naman",
        "Capacity": "20",
        "ImagePath": ""
    },
]
```     
</details>


<details>
    <summary> Pusher chat subscribe </summary>
    <p> <br>
        This API is used to subscribe to pusher chat.
    </p>
    
<h3>Target URL </h3>
    
localhost:8080/api/messages

<h3>Request Type : </h3> <code>Post</code>

<h3> Request Header </h3>

```json
{
    "groupname" : "AOA",
    "message" : "hi"
}
```

  
<h3> Response Example</h3>

```json
200 OK
[]
```     
</details>
