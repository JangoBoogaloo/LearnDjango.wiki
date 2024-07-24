## Sample Request
```HTTP
GET / HTTP/1.1
Host: developer.mozilla.org
Accept-Language: en
```

* Method: `GET`
* Path: `/`
* Headers
```HTTP
Host: developer.mozilla.org
Accept-Language: en
```

## Sample Response
```HTTP
HTTP/1.1 200 OK
Date: xxxxx
Server: Apache
Last-Modified: yyyyy
ETag: "xlkdaslfkjalsdfkl"
Accept-Ranges: bytes
Content-Length: 29769
Content-Type: text/html
```

* Status Code: 200, Status Message: OK

### Status Code Range
![image](https://github.com/user-attachments/assets/567d9709-9658-4e00-af22-f0cd3324161b)


#### Redirection
![image](https://github.com/user-attachments/assets/9c987891-4a9f-4277-9f1d-cd89d6da4718)

* 302: Temporary Redirect
* 301: Permanently

Web browser will automatically make another request to the redirect path

#### Client Error
* 400 Bad request
* 401 Unauthorized
* 403 Forbidden
* 404 Not Found
