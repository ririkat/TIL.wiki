## 🔖 INDEX
[1. Introduction]()
  1.1. Roles
  1.2. Protocol Flow 
  1.3. Authorization Grant 
	   1.3.1. Authorization Code 
	   1.3.2. Implicit
	   1.3.3. Resource Owner Password Credentials
	   1.3.4. Client Credentials
  1.4. Access Token 
  1.5. Refresh Token 
  1.6. TLS Version 
  1.7. HTTP Redirections
  1.8. Interoperability 
  1.9. Notational Conventions
2. Client Registration
  2.1. Client Types
  2.2. Client Identifier 
  2.3. Client Authentication 
	   2.3.1. Client Password
	   2.3.2. Other Authentication Methods
  2.4. Unregistered Clients 
3. Protocol Endpoints 
  3.1. Authorization Endpoint 
	   3.1.1. Response Type
	   3.1.2. Redirection Endpoint 
  3.2. Token Endpoint 
	   3.2.1. Client Authentication 
  3.3. Access Token Scope
4. Obtaining Authorization
  4.1. Authorization Code Grant 
	   4.1.1. Authorization Request 
	   4.1.2. Authorization Response
	   4.1.3. Access Token Request
	   4.1.4. Access Token Response 
  4.2. Implicit Grant 
	   4.2.1. Authorization Request 
	   4.2.2. Access Token Response 
  4.3. Resource Owner Password Credentials Grant 
	   4.3.1. Authorization Request and Response 
	   4.3.2. Access Token Request
	   4.3.3. Access Token Response 
  4.4. Client Credentials Grant
	   4.4.1. Authorization Request and Response 
	   4.4.2. Access Token Request 
	   4.4.3. Access Token Response
  4.5. Extension Grants
5. Issuing an Access Token .....
  5.1. Successful Response .....
  5.2. Error Response ..........
6. Refreshing an Access Token ..
7. Accessing Protected Resources
  7.1. Access Token Types ......
  7.2. Error Response ..........
8. Extensibility ...............
  8.1. Defining Access Token Types .............................
  8.2. Defining New Endpoint Parameters ........................
  8.3. Defining New Authorization Grant Types ..................
  8.4. Defining New Authorization Endpoint Response Types ......
  8.5. Defining Additional Error Codes .........................
9. Native Applications ......
10. Security Considerations .
  10.1. Client Authentication
  10.2. Client Impersonation 
  10.3. Access Tokens .......
  10.4. Refresh Tokens ......
  10.5. Authorization Codes .
  10.6. Authorization Code Redirection URI Manipulation ........
  10.7. Resource Owner Password Credentials 
  10.8. Request Confidentiality ............
  10.9. Ensuring Endpoint Authenticity 
  10.10. Credentials-Guessing Attacks .
  10.11. Phishing Attacks 
  10.12. Cross-Site Request Forgery 
  10.13. Clickjacking 
  10.14. Code Injection and Input Validation
  10.15. Open Redirectors 
  10.16. Misuse of Access Token to Impersonate Resource
		 Owner in Implicit Flow 
11. IANA Considerations
  11.1. OAuth Access Token Types Registry 
	   11.1.1. Registration Template
  11.2. OAuth Parameters Registry 
	   11.2.1. Registration Template
	   11.2.2. Initial Registry Contents
  11.3. OAuth Authorization Endpoint Response Types Registry
	   11.3.1. Registration Template 
	   11.3.2. Initial Registry Contents
  11.4. OAuth Extensions Error Registry 
	   11.4.1. Registration Template 
12. References 
  12.1. Normative References
  12.2. Informative References 
Appendix A. Augmented Backus-Naur Form (ABNF) Syntax 
 A.1.  "client_id" Syntax 
 A.2.  "client_secret" Syntax
 A.3.  "response_type" Syntax
 A.4.  "scope" Syntax 
 A.5.  "state" Syntax 
 A.6.  "redirect_uri" Syntax 
 A.7.  "error" Syntax
 A.8.  "error_description" Syntax
 A.9.  "error_uri" Syntax 
 A.10. "grant_type" Syntax
 A.11. "code" Syntax 
 A.12. "access_token" Syntax
 A.13. "token_type" Syntax 
 A.14. "expires_in" Syntax 
 A.15. "username" Syntax
 A.16. "password" Syntax
 A.17. "refresh_token" Syntax
 A.18. Endpoint Parameter Syntax 
Appendix B. Use of application/x-www-form-urlencoded Media Type 
Appendix C. Acknowledgements

## 📝 참고 자료
- [OAuth 2.0 rfc document](https://datatracker.ietf.org/doc/html/rfc6749)
- [OAuth 2.0 rfc document 번역 블로그 자료](https://academey.github.io/oauth/2019/09/09/oauth-rfc6749.html)