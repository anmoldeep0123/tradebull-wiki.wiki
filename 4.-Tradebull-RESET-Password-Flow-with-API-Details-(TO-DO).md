Reset Password

## 1. When we click on Forgot Password in the Login Page we are redirected to Reset Password Page where we take Email in this page

General

### Request URL: https://tradebullz.in:61987/tb/ui/v1/users/reset
Request Method: POST
Status Code: 200 
Remote Address: 35.187.245.85:61987
Referrer Policy: strict-origin-when-cross-origin

Request Headers
Accept: application/json, text/plain, */*
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
Content-Length: 31
Content-Type: application/json
Host: tradebullz.in:61987
Origin: https://tradebullz.in:61987
Referer: https://tradebullz.in:61987/
sec-ch-ua: "Chromium";v="88", "Google Chrome";v="88", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/88.0.4324.182 Safari/537.36

### Request API Payload : {"email":"bevanamit@gmail.com"}

Response Headers

Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Connection: keep-alive
Content-Type: application/json
Date: Fri, 19 Feb 2021 06:10:10 GMT
Expires: 0
Keep-Alive: timeout=60
Pragma: no-cache
Strict-Transport-Security: max-age=31536000 ; includeSubDomains
Transfer-Encoding: chunked
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block

### response payload: {"redirectTo":null,"status":"SUCCESS","status_message":"Reset Password Email Sent successfully","response":null}



## 2. Once the email is entered and the button is clicked, it is taken to Verify OTP page for resetting the password using OTP

General
### Request URL: https://tradebullz.in:61987/tb/ui/v1/users/verify
Request Method: POST
Status Code: 200 
Remote Address: 35.187.245.85:61987
Referrer Policy: strict-origin-when-cross-origin

Request Headers
Accept: application/json, text/plain, */*
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
Content-Length: 50
Content-Type: application/json
Host: tradebullz.in:61987
Origin: https://tradebullz.in:61987
Referer: https://tradebullz.in:61987/
sec-ch-ua: "Chromium";v="88", "Google Chrome";v="88", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/88.0.4324.182 Safari/537.36

### Request API Payload: {email: "bevanamit@gmail.com", e_otp: "gfgpk2d4"}

Response Headers

Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Connection: keep-alive
Content-Type: application/json
Date: Fri, 19 Feb 2021 06:14:05 GMT
Expires: 0
Keep-Alive: timeout=60
Pragma: no-cache
Strict-Transport-Security: max-age=31536000 ; includeSubDomains
Transfer-Encoding: chunked
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block

### Response Payload: {"redirectTo":null,"status":"SUCCESS","status_message":"Code verified successfully."} 


## 3. Once the OTP is entered and verify is clicked, it is then taken to Password reset page where we take Password and Confirm Password

General
### Request URL: https://tradebullz.in:61987/tb/ui/v1/users/passwd
Request Method: POST
Status Code: 200 
Remote Address: 35.187.245.85:61987
Referrer Policy: strict-origin-when-cross-origin

Request Headers
Accept: application/json, text/plain, */*
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
Content-Length: 65
Content-Type: application/json
Host: tradebullz.in:61987
Origin: https://tradebullz.in:61987
Referer: https://tradebullz.in:61987/
sec-ch-ua: "Chromium";v="88", "Google Chrome";v="88", ";Not A Brand";v="99"
sec-ch-ua-mobile: ?0
Sec-Fetch-Dest: empty
Sec-Fetch-Mode: cors
Sec-Fetch-Site: same-origin
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/88.0.4324.182 Safari/537.36

### Request API Payload: {email: "bevanamit@gmail.com", pass: "manage", c_pass: "manage"}


Response Headers
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Connection: keep-alive
Content-Type: application/json
Date: Fri, 19 Feb 2021 06:17:51 GMT
Expires: 0
Keep-Alive: timeout=60
Pragma: no-cache
Strict-Transport-Security: max-age=31536000 ; includeSubDomains
Transfer-Encoding: chunked
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block

### Response payload: {"redirectTo":null,"status":"SUCCESS","status_message":"Password updated successfully."}


## 4. After password reset is successfull the User is redirected to LOGIN Page## 