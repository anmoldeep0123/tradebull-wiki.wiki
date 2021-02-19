############ Development Use Case 0 #####################

fetch("https://tradebullz.in:61987/tb/ui/v1/users/login", {
  "headers": {
    "accept": "application/json, text/plain, */*",
    "accept-language": "en-US,en;q=0.9,zh-CN;q=0.8,zh;q=0.7",
    "content-type": "application/json",
    "sec-ch-ua": "\"Chromium\";v=\"88\", \"Google Chrome\";v=\"88\", \";Not A Brand\";v=\"99\"",
    "sec-ch-ua-mobile": "?0",
    "sec-fetch-dest": "empty",
    "sec-fetch-mode": "cors",
    "sec-fetch-site": "same-origin"
  },
  "referrer": "https://tradebullz.in:61987/",
  "referrerPolicy": "strict-origin-when-cross-origin",
  "body": "{\"username\":\"anmoldeep0123@gmail.com\",\"password\":\"manage\"}",
  "method": "POST",
  "mode": "cors",
  "credentials": "omit"
});

Response

HTTP/1.1 200
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
Set-Cookie: TBSESSIONID=c6d8c9e8-de59-4a38-a161-90ff828b8b1b; Max-Age=21600; Expires=Sat, 06-Feb-2021 19:36:46 GMT; Path=/; Secure; HttpOnly; SameSite=Lax
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
Strict-Transport-Security: max-age=31536000 ; includeSubDomains
Content-Type: application/json
Transfer-Encoding: chunked
Date: Sat, 06 Feb 2021 13:36:46 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{"redirectTo":"TradeBull-Dashboard","status":"SUCCESS","status_message":"redirectTo","response":{"cusId":"TBPCanmo09696TRA","email":"anmoldeep0123@gmail.com","sts":"VALIDATED","pt":"FREE_TIER","exp":1613914486176}}

Note:

Based on Tier : "pt" : UI should be driven selectively. 
"exp" is the expiry of FREE_TIER. UI should be driven acccordingly and notifications should be sent.
"sts" is the customer onboarding status (Onboarding Lifecycle Management) : Valid states are : REGISTERED ,VALIDATED ,PROFILE , BROKER, TB_ADMIN.
Based on the "sts" UI should be driven to show different pages.

############ Development Use Case 1 #####################

fetch("https://tradebullz.in:61987/tb/ui/v1/users/login", {
  "headers": {
    "accept": "application/json, text/plain, */*",
    "accept-language": "en-US,en;q=0.9,zh-CN;q=0.8,zh;q=0.7",
    "content-type": "application/json",
    "sec-ch-ua": "\"Chromium\";v=\"88\", \"Google Chrome\";v=\"88\", \";Not A Brand\";v=\"99\"",
    "sec-ch-ua-mobile": "?0",
    "sec-fetch-dest": "empty",
    "sec-fetch-mode": "cors",
    "sec-fetch-site": "same-origin"
  },
  "referrer": "https://tradebullz.in:61987/",
  "referrerPolicy": "strict-origin-when-cross-origin",
  "body": "{\"username\":\"asasas@sdsd.com\",\"password\":\"qwer\"}",
  "method": "POST",
  "mode": "cors",
  "credentials": "omit"
});

Response: 

HTTP/1.1 401
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
Strict-Transport-Security: max-age=31536000 ; includeSubDomains
Content-Type: application/json
Content-Length: 159
Date: Sat, 06 Feb 2021 13:26:25 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{"redirectTo":null,"status":"ERROR","status_message":"The email address / phone number that you've entered doesn't match any account. Sign up for an account."}

############ Development Use Case 2 #####################

fetch("https://tradebullz.in:61987/tb/ui/v1/users/login", {
  "headers": {
    "accept": "application/json, text/plain, */*",
    "accept-language": "en-US,en;q=0.9,zh-CN;q=0.8,zh;q=0.7",
    "content-type": "application/json",
    "sec-ch-ua": "\"Chromium\";v=\"88\", \"Google Chrome\";v=\"88\", \";Not A Brand\";v=\"99\"",
    "sec-ch-ua-mobile": "?0",
    "sec-fetch-dest": "empty",
    "sec-fetch-mode": "cors",
    "sec-fetch-site": "same-origin"
  },
  "referrer": "https://tradebullz.in:61987/",
  "referrerPolicy": "strict-origin-when-cross-origin",
  "body": "{\"username\":\"anmoldeep0123@gmail.com\",\"password\":\"manage1\"}",
  "method": "POST",
  "mode": "cors",
  "credentials": "omit"
});

Response: 

HTTP/1.1 401
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
Strict-Transport-Security: max-age=31536000 ; includeSubDomains
Content-Type: application/json
Content-Length: 102
Date: Sat, 06 Feb 2021 13:35:30 GMT
Keep-Alive: timeout=60
Connection: keep-alive


{"redirectTo":null,"status":"ERROR","status_message":"The password that you've entered is incorrect."}
