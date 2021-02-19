############ UI Development Case 1 ################### 

This API allows UI/user to resend. OTP, just after registration to move to customer onboarding state of VALIDATED from state REGISTERED.

fetch("https://tradebullz.in:61987/tb/ui/v1/users/emailotp", {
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
  "body": "{\"cusId\":\"TBPCanmo09696TRA\",\"email\":\"anmoldeep0123@gmail.com\",\"ct\":1}",
  "method": "POST",
  "mode": "cors",
  "credentials": "include"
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
Date: Sat, 06 Feb 2021 13:51:56 GMT
Keep-Alive: timeout=60
Connection: keep-alive

{"redirectTo":null,"status":"SUCCESS","status_message":"Email OTP sent successfully","response":{"cusId":"TBPCanmo09696TRA","email":"anmoldeep0123@gmail.com","ctLeft":true}}

A value of "ctLeft" : false in the response should not allow UI to allow customer to resend OTP. Grey out/ disable the send again button

############ UI Development Case 2 ################### 

In a case where customer fails to validate the OTP sent to his email, the customer has a choice to login again after sometime 
and validate again the OTP sent to his email address.


