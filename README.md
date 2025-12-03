1) Setting Up "Spring Authorization Server"										  
-> 

https://app.pluralsight.com/ilx/video-courses/1df8101f-4662-460b-9df1-69c540d93e98/7acdde54-6bd9-4ba3-89ed-e30e9d5493ed/ecba9a7c-fd93-42f9-a5f3-fe22fb4a0812


	- OAuth2 resource server
	
	- OAuth2 Authorization server
	
	- Spring Web
	
	
URL -> http://localhost:8090/.well-known/openid-configuration	

	
    "authorization_endpoint": "http://localhost:8090/oauth2/authorize",
    "token_endpoint": "http://localhost:8090/oauth2/token",	

Token -> 
Check here Token -> https://www.jwt.io/


PostMan Setting -> Authorization -> OAuth2.0 -> 

											Callback URL ->  	https://oauth.pstmn.io/v1/browser-callback
											
											Auth URL -> 		http://localhost:8090/oauth2/authorize
											
											Access Token URL -> http://localhost:8090/oauth2/token
											
											Client ID -> 		portfolio-client
											
											Client Secret -> 	secret
											
											Scope -> 			openid profile