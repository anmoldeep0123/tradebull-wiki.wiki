Note : 
In request body : "pt" means planType , "prd" means Period or Duration. Rest fields are self explanatory.
supported "pt" fields are "FREE_TIER" and "BASIC_TIER"  - with "FREE_TIER" , "prd" value should be 15.

In. response body "cusId" is customerId and "sts" is onboarding status(Onboarding Lifecycle Management). Rest fields are self explanatory.
Refer : https://tradebullz.in:61987/ for Real time working.

############ Development Case 0 #############

fetch("https://tradebullz.in:61987/tb/ui/v1/users/register", {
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
  "body": "{\"ref\":\"TRADMIN1234\",\"phnNum\":9632538097,\"email\":\"anmoldeep01234@gmail.com\",\"passwd\":\"aaaaaa\",\"cnfmPasswd\":\"aaaaaa\",\"pt\":\"FREE_TIER\",\"prd\":\"15\"}",
  "method": "POST",
  "mode": "cors",
  "credentials": "omit"
});

Response

HTTP/1.1 200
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
Transfer-Encoding: chunked
Date: Fri, 05 Feb 2021 05:52:59 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{"redirectTo":null,"status":"SUCCESS","status_message":"Customer Onboarded successfully","response":{"cusId":"TBPCanmo09697TRA","sts":"REGISTERED","email":"anmoldeep01234@gmail.com"}}

############ Development Case 1 #############

fetch("https://tradebullz.in:61987/tb/ui/v1/users/register", {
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
  "body": "{\"ref\":\"ASDF123\",\"phnNum\":9999999999,\"email\":\"com@s.xom\",\"passwd\":\"qqqqqq\",\"cnfmPasswd\":\"qqqqqq\",\"pt\":\"FREE_TIER\",\"prd\":\"15\"}",
  "method": "POST",
  "mode": "cors",
  "credentials": "omit"
});

Response : 

{"redirectTo":null,"status":"ERROR","status_message":"Invalid Email Address"}

HTTP/1.1 400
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
Transfer-Encoding: chunked
Date: Fri, 05 Feb 2021 05:44:54 GMT
Connection: close

############ Development Case 2 #############

fetch("https://tradebullz.in:61987/tb/ui/v1/users/register", {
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
  "body": "{\"ref\":\"ASDF123\",\"phnNum\":9999999999,\"email\":\"deepanmol@gmail.com\",\"passwd\":\"aaaaaa\",\"cnfmPasswd\":\"aaaaaa\",\"pt\":\"FREE_TIER\",\"prd\":\"15\"}",
  "method": "POST",
  "mode": "cors",
  "credentials": "omit"
});

Response : 

HTTP/1.1 200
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
Transfer-Encoding: chunked
Date: Fri, 05 Feb 2021 05:48:08 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{"redirectTo":null,"status":"ERROR","status_message":"Invalid Referral Code.","response":null}

############ Development Case 3 #############

fetch("https://tradebullz.in:61987/tb/ui/v1/users/register", {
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
  "body": "{\"ref\":\"TRADMIN1234\",\"phnNum\":9632538096,\"email\":\"anmoldeep0123@gmail.com\",\"passwd\":\"aaaaaa\",\"cnfmPasswd\":\"aaaaaa\",\"pt\":\"FREE_TIER\",\"prd\":\"15\"}",
  "method": "POST",
  "mode": "cors",
  "credentials": "omit"
});

Response

HTTP/1.1 200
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
Transfer-Encoding: chunked
Date: Fri, 05 Feb 2021 05:49:46 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{"redirectTo":null,"status":"ERROR","status_message":"User with Email Address anmoldeep0123@gmail.com already exists.","response":null}

############ Development Case 4 #############

fetch("https://tradebullz.in:61987/tb/ui/v1/users/register", {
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
  "body": "{\"ref\":\"TRADMIN1234\",\"phnNum\":9632538096,\"email\":\"anmoldeep01234@gmail.com\",\"passwd\":\"aaaaaa\",\"cnfmPasswd\":\"aaaaaa\",\"pt\":\"FREE_TIER\",\"prd\":\"15\"}",
  "method": "POST",
  "mode": "cors",
  "credentials": "omit"
});

Response

HTTP/1.1 200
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
Transfer-Encoding: chunked
Date: Fri, 05 Feb 2021 05:51:25 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{"redirectTo":null,"status":"ERROR","status_message":"User with Phone Number 9632538096 already exists.","response":null}







