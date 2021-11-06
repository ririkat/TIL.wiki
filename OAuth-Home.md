## 🔖 INDEX
1. Introduction                                                            <br/>
  1.1. Roles                                                               <br/>
  1.2. Protocol Flow                                                       <br/>
  1.3. Authorization Grant                                                 <br/>
	   1.3.1. Authorization Code                                           <br/>
	   1.3.2. Implicit                                                     <br/>
	   1.3.3. Resource Owner Password Credentials                          <br/>
	   1.3.4. Client Credentials                                           <br/>
  1.4. Access Token                                                        <br/>
  1.5. Refresh Token                                                       <br/>
  1.6. TLS Version                                                         <br/>
  1.7. HTTP Redirections                                                   <br/>
  1.8. Interoperability                                                    <br/>
  1.9. Notational Conventions                                              <br/>
2. Client Registration                                                     <br/>
  2.1. Client Types                                                        <br/>
  2.2. Client Identifier                                                   <br/>
  2.3. Client Authentication                                               <br/>
	   2.3.1. Client Password                                              <br/>
	   2.3.2. Other Authentication Methods                                 <br/>
  2.4. Unregistered Clients                                                <br/>
3. Protocol Endpoints                                                      <br/>
  3.1. Authorization Endpoint                                              <br/>
	   3.1.1. Response Type                                                <br/>
	   3.1.2. Redirection Endpoint                                         <br/>
  3.2. Token Endpoint                                                      <br/>
	   3.2.1. Client Authentication                                        <br/>
  3.3. Access Token Scope                                                  <br/>
4. Obtaining Authorization                                                 <br/>
  4.1. Authorization Code Grant                                            <br/>
	   4.1.1. Authorization Request                                        <br/>
	   4.1.2. Authorization Response                                       <br/>
	   4.1.3. Access Token Request                                         <br/>
	   4.1.4. Access Token Response                                        <br/>
  4.2. Implicit Grant                                                      <br/>
	   4.2.1. Authorization Request                                        <br/>
	   4.2.2. Access Token Response                                        <br/>
  4.3. Resource Owner Password Credentials Grant                           <br/>
	   4.3.1. Authorization Request and Response                           <br/>
	   4.3.2. Access Token Request                                         <br/>
	   4.3.3. Access Token Response                                        <br/>
  4.4. Client Credentials Grant                                            <br/>
	   4.4.1. Authorization Request and Response                           <br/>
	   4.4.2. Access Token Request                                         <br/>
	   4.4.3. Access Token Response                                        <br/>
  4.5. Extension Grants                                                    <br/>
5. Issuing an Access Token .....                                           <br/>
  5.1. Successful Response .....                                           <br/>
  5.2. Error Response ..........                                           <br/>
6. Refreshing an Access Token ..                                           <br/>
7. Accessing Protected Resources                                           <br/>
  7.1. Access Token Types ......                                           <br/>
  7.2. Error Response ..........                                           <br/>
8. Extensibility ...............                                           <br/>
  8.1. Defining Access Token Types .............................           <br/>
  8.2. Defining New Endpoint Parameters ........................           <br/>
  8.3. Defining New Authorization Grant Types ..................           <br/>
  8.4. Defining New Authorization Endpoint Response Types ......           <br/>
  8.5. Defining Additional Error Codes .........................           <br/>
9. Native Applications ......                                              <br/>
10. Security Considerations .                                              <br/>
  10.1. Client Authentication                                              <br/>
  10.2. Client Impersonation                                               <br/>
  10.3. Access Tokens .......                                              <br/>
  10.4. Refresh Tokens ......                                              <br/>
  10.5. Authorization Codes .                                              <br/>
  10.6. Authorization Code Redirection URI Manipulation ........           <br/>
  10.7. Resource Owner Password Credentials                                <br/>
  10.8. Request Confidentiality ............                               <br/>
  10.9. Ensuring Endpoint Authenticity                                     <br/>
  10.10. Credentials-Guessing Attacks .                                    <br/>
  10.11. Phishing Attacks                                                  <br/>
  10.12. Cross-Site Request Forgery                                        <br/>
  10.13. Clickjacking                                                      <br/>
  10.14. Code Injection and Input Validation                               <br/>
  10.15. Open Redirectors                                                  <br/>
  10.16. Misuse of Access Token to Impersonate Resource                    <br/>
		 Owner in Implicit Flow                                            <br/>
11. IANA Considerations                                                    <br/>
  11.1. OAuth Access Token Types Registry                                  <br/>
	   11.1.1. Registration Template                                       <br/>
  11.2. OAuth Parameters Registry                                          <br/>
	   11.2.1. Registration Template                                       <br/>
	   11.2.2. Initial Registry Contents                                   <br/>
  11.3. OAuth Authorization Endpoint Response Types Registry               <br/>
	   11.3.1. Registration Template                                       <br/>
	   11.3.2. Initial Registry Contents                                   <br/>
  11.4. OAuth Extensions Error Registry                                    <br/>
	   11.4.1. Registration Template                                       <br/>
12. References                                                             <br/>
  12.1. Normative References                                               <br/>
  12.2. Informative References                                             <br/>
Appendix A. Augmented Backus-Naur Form (ABNF) Syntax                       <br/>
 A.1.  "client_id" Syntax                                                  <br/>
 A.2.  "client_secret" Syntax                                              <br/>
 A.3.  "response_type" Syntax                                              <br/>
 A.4.  "scope" Syntax                                                      <br/>
 A.5.  "state" Syntax                                                      <br/>
 A.6.  "redirect_uri" Syntax                                               <br/>
 A.7.  "error" Syntax                                                      <br/>
 A.8.  "error_description" Syntax                                          <br/>
 A.9.  "error_uri" Syntax                                                  <br/>
 A.10. "grant_type" Syntax                                                 <br/>
 A.11. "code" Syntax                                                       <br/>
 A.12. "access_token" Syntax                                               <br/>
 A.13. "token_type" Syntax                                                 <br/>
 A.14. "expires_in" Syntax                                                 <br/>
 A.15. "username" Syntax                                                   <br/>
 A.16. "password" Syntax                                                   <br/>
 A.17. "refresh_token" Syntax                                              <br/>
 A.18. Endpoint Parameter Syntax                                           <br/>
Appendix B. Use of application/x-www-form-urlencoded Media Type            <br/>
Appendix C. Acknowledgements                                               <br/>

## 📝 참고 자료
- [OAuth 2.0 rfc document](https://datatracker.ietf.org/doc/html/rfc6749)
- [OAuth 2.0 rfc document 번역 블로그 자료](https://academey.github.io/oauth/2019/09/09/oauth-rfc6749.html)