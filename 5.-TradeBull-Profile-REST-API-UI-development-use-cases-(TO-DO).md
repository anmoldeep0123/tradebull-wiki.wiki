POST URI - /tb/ui/v1/actions/users/profile

{fn: "amit", gdr: "M", ln: "AB", dob: 502761600000}

Note : In request body : "fn" means First Name, "ln" means Last Name, "gdr" means Gender (Male, Female, Others are the considered), "dob" means Date of Birth.

@Anmol, please give some clarity on the DOB.

response: {"redirectTo":null,"status":"SUCCESS","status_message":"Profile persisted successfully","response":{"sts":"PROFILE"}}

"sts" is onboarding status(Onboarding Lifecycle Management). Where in it means the Profile information is entered by the User.


-------------------------------- CASE 1 -----------------------------------------
Request -----
POST /tb/ui/v1/actions/users/profile HTTP/1.1
Host: tradebullz.in:61987
Connection: keep-alive
Content-Length: 52
sec-ch-ua: "Chromium";v="88", "Google Chrome";v="88", ";Not A Brand";v="99"
Accept: application/json, text/plain, */*
sec-ch-ua-mobile: ?0
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/88.0.4324.150 Safari/537.36
Content-Type: application/json
Origin: https://tradebullz.in:61987
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://tradebullz.in:61987/
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Cookie: TBSESSIONID=e9df9354-1bf7-4282-b121-b71b02014c81


Response ------

{"redirectTo":null,"status":"SUCCESS","status_message":"Profile persisted successfully","response":{"sts":"PROFILE"}}

Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Connection: keep-alive
Content-Type: application/json
Date: Thu, 18 Feb 2021 11:19:35 GMT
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
----------------------------------------------------------------------------------------------


Validations:
FN and LN support for alphabets and space in-between but not the beginning or end
Gender is Choice
DOB - The age should minimum of 10yrs old for the user, below that and current and future is to be invalidated.