REST API DOC
=======

USERS
-------
Module "users" will contact any other module available that handles a user database, and manages its own database

  - Add a new user:

  **POST** `/api/users`    HTTP/1.1

  `Content-Type: application/json` 

  ```json
  { 		
     "Name": "joe",    
     "Email": "joe@mail.com",
     "Password": "Nanocloud123+",
     "Activated":"true"  
  }
  ```

  Response:
  
  HTTP/1.1 **202 Accepted**  
  `Content-Type: text/html; charset=UTF-8`  


----------


 - List all users:

  **GET** `/api/users`  HTTP/1.1

  Response:  

  HTTP/1.1 **200 OK**   
  `Content-Type: application/json; charset=UTF-8`
 ```json  
 {
    "Name": "joe",
    "Email": "joe@mail.com",
    "Password": "Nanocloud123+",
    "Activated": "true",
    "Sam": ""
 }
 ```

----------


- Get infos on one user:

 **GET** `/api/users/joe@mail.com`  HTTP/1.1

 Response:

 HTTP/1.1 **200 OK**  
 `Content-Type: application/json; charset=UTF-8`
 ```json
 {
    "Name": "joe",
    "Email": "joe@mail.com",
    "Password": "Nanocloud123+",
    "Activated": "true",
    "Sam": ""
 }
 ```
----------


- Modify a password:

 **PUT** `/api/users/joe@mail.com`   HTTP/1.1   
 `Content-Type: application/json; charset=UTF-8`   
 ```json    
 {
    "Password": "NewPassword111+"
 }
 ```

 Response:

 HTTP/1.1 **202 Accepted**   
 `Content-Type: text/html; charset=UTF-8`


----------


- Delete a user:

 **DELETE** `/api/users/joe@mail.com`  HTTP/1.1

 Response:  
 
 HTTP/1.1 **202 Accepted**   
 `Content-Type: text/html; charset=UTF-8`

----------
 

- Disable an account:

 **POST** `/api/users/joe@mail.com/disable`  HTTP/1.1

 Response: 
 
 HTTP/1.1 **202 Accepted**   
 `Content-Type: text/html; charset=UTF-8`


OWNCLOUD
-------

- Add a new user:

 **POST** `/api/owncloud/users` HTTP/1.1  
 `Content-Type: application/json; charset=UTF-8` 
 ```json
 {
    "Email": "joe@mail.com",
    "Password": "Hellow123+",
 }
 ```

 Response:

 HTTP/1.1 **201 Created**   
 `Content-Type: text/html; charset=UTF-8`  

----------


- Delete a user:

 **DELETE** `/api/owncloud/users/joe@mail.com` HTTP/1.1  

 Response:

 HTTP/1.1 **204 No Content**    
 `Content-Type: text/html; charset=UTF-8` 

----------


- Modify a password:

 **PUT** `/api/owncloud/users/joe@mail.com` HTTP/1.1  
 `Content-Type: application/json; charset=UTF-8` 
 ```json
 {
    "Password": "NewPassword111+"
 }
 ```

 Response:

 HTTP/1.1 **204 No Content**     
 `Content-Type: text/html; charset=UTF-8`

## LDAP ##

- Add a new user:

 **POST** `/api/ldap/users` HTTP/1.1    
 `Content-Type: application/json; charset=UTF-8`     
 ```json
 { 		
    "UserEmail": "joe@mail.com",
    "password": "Bonjour123+"
 }
 ```

 Response:

 HTTP/1.1 **201 Created**   
 `Content-Type: text/html; charset=UTF-8`

----------


- List all users:

 **GET** `/api/ldap/users` HTTP/1.1   

 Response:

 Http/1.1 **200 OK**  
 `Content-Type: application/json; charset=UTF-8`  
 ```json
 {
  "Count": 1,
  "Users": [
    {
      "cn": "1",
      "dn": "CN=1,OU=NanocloudUsers,DC=intra,DC=localdomain,DC=com",
      "mail": "joe@mail.com",
      "samaccountname": "$841000-52NDR725J794",
      "status": "Enabled",
      "useraccountcontrol": "512"
    }
  ]
 }
 ```

----------


 - Modify a password:

 **PUT** `/api/ldap/users/joe@mail.com`  
 `Content-Type: application/json; charset=UTF-8`    
 ```json
 {
     "password": "Hello123+"
 }
 ```

 Response:

 HTTP/1.1 **202 Accepted**  
 `Content-Type: text/html; charset=UTF-8`  

----------



  - Disable an account:  

 **POST** `/api/ldap/users/joe@mail.com/disable` HTTP/1.1   
 `Content-Type: text/html; charset=UTF-8`

 Response:  

 HTTP/1.1 **202 Accepted**  
 `Content-Type: text/html; charset=UTF-8`


## HISTORY ##

 - Add an entry:

 **POST** `/api/history` HTTP/1.1  
 `Content-Type: application/json; charset=UTF-8`  
 ```json
 {
  "UserId": "4598",
  "ConnectionId": "dqzd45-4qdc12",
  "StartDate": "Mon Jan _2 15:04:05 2006",
  "EndDate": "Mon Jan _2 15:21:05 2006"
 }
 ```  

 Response:  

 HTTP/1.1 **202 Accepted**  
 `Content-Type: text/html; charset=UTF-8`  

----------

 - List entries:  

 **GET** `/api/history` HTTP/1.1  
 `Content-Type: text/html; charset=UTF-8`  

 Response: 

 HTTP/1.1 **200 OK**  
 `Content-Type: application/json; charset=UTF-8`
 ```json
 [
  {
    "UserId": "4598",
    "ConnectionId": "dqzd45-4qdc12",
    "StartDate": "Mon Jan _2 15:04:05 2006",
    "EndDate": "Mon Jan _2 15:21:05 2006"
  }
 ]
```
 

## IAAS ##

 - Download a virtual machine:   

 **POST** `/api/iaas/esi_licence-femto-free_use-10.178.28.40-linux-centos-6.6-x86_64/download` HTTP/1.1  
 `Content-Type: text/html; charset=UTF-8` 

 Response:    

  HTTP/1.1 **202 Accepted**    
 `Content-Type: application/json; charset=UTF-8`  
 ```json
{
  "result": {
    "Success": true
  },
  "error": null,
  "id": 1
}
```

----------

 - List Running Virtual Machines:  

 **GET** `/api/iaas` HTTP/1.1   
 `Content-Type: text/html; charset=UTF-8`   

 Reponse:  

 HTTP/1.1 **200 OK**   
 `Content-Type: application/json; charset=UTF-8`
 ```json   
 [
   {
    "Ico": "vpn_lock",
    "Name": "esi_licence-femto-free_use-10.178.28.40-linux-centos-6.6-x86_64",
    "DisplayName": "Windows Licence service",
    "Status": "running",
    "Locked": false
   }
 ]
```  
----------

 - Start a virtual machine:  

 **POST** `/api/iaas/esi_licence-femto-free_use-10.178.28.40-linux-centos-6.6-x86_64/start` HTTP/1.1   
 `Content-Type: text/html; charset=UTF-8`     

 Response:  

 HTTP/1.1 **202 Accepted**    
 `Content-Type: application/json; charset=UTF-8`  
 ```json
{
  "result": {
    "Success": true
  },
  "error": null,
  "id": 1
}
```

----------

  - Stop a virtual machine:  

 **POST** `/api/iaas/esi_licence-femto-free_use-10.178.28.40-linux-centos-6.6-x86_64/stop` HTTP/1.1   
 `Content-Type: text/html; charset=UTF-8`     

 Response:  

 HTTP/1.1 **202 Accepted**    
 `Content-Type: application/json; charset=UTF-8`  
 ```json
{
  "result": {
    "Success": true
  },
  "error": null,
  "id": 1
}
```