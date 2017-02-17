![](https://github.com/mmcote/LatiumMarketplace/blob/master/docs/Design/Component-diagram/componentDiagram.png)  

To view larger click 
[here](https://github.com/mmcote/LatiumMarketplace/blob/master/docs/Design/Component-diagram/componentDiagram.png)

**Component Diagram Description Latium Website:**  
To the left are the view components that will interact with the glue logic components (Middle) that are made up of controllers/interfaces to communicate with the server components to the right.  

**User Subsystem:**  
The subsystem users is composed of users and searches, for the solo reason that searches are only made by a specific user. This subsystem allows us to track a users search history, in order to calculate recommendations and relate other users.  

**Users**  
The Users component will provide a Users Interface.  
The Users component will provide a Data Access Interface.  
Authentication UI uses the Users Interface provided by the Users component.  
Profile Management UI uses the Users Interface provided by the Users component.  

**Searches**  
The Searches component will provide a Searches Interface.  
The Searches component will provide a Data Access Interface.  
Search Customization UI uses the Searches Interface.  

**Purchasing Subsystem:**  
The purchasing subsystem is comprised of the assets, which are the items being purchased, purchased/rented by a winning bid, and stored as either a purchase/rental record. This subsystem will be utilized to provide details on assets and complete a transaction.  

**Bid**  
The Bid component will provide a Bid Interface.  
The Bid component will provide a Data Access Interface.  
Asset Detail UI uses the Bid Interface.  

**Rental Records**  
The Rental Records component will provide a Rental Records Interface.  
The Rental Records component will provide a Data Access Interface.  
Asset Detail UI uses the Rental Records Interface.  

**Purchase Records**  
The Purchase Records component will provide a Purchase Records Interface.  
The Purchase Records component will provide a Data Access Interface.  
Asset Detail UI uses the Purchase Records Interface.  

**Assets**  
The Assets component will provide a Assets Interface.  
The Assets component will provide a Data Access Interface.  
Asset Detail UI uses the Assets Interface.  
Search Customization UI uses the Assets Interface.  
Results UI uses the Assets Interface.  

**Messaging Subsystem:**  
The messaging subsystem is a separate system in itself as messages are purely an accessory to many different functions of the web store. Such as messaging between users and messaging through an asset.  

The Messages component will provide a Messages Interface.  
The Messages component will provide a Data Access Interface.  
Assets UI uses the Messages Interface.  

**Security Infrastructure:**  
With the authentication libraries to handle a form based authentication and social media authentication this infrastructure will provide the access control to the innards of the web application.  

**Forms Authentication Provider**  
The Forms Authentication Provider will provide authentication to our application, in terms of the parameters provided. Eg. email and password. Therefore providing an authentication and encryption interface to our application.  

**Secret Manager:**  
The Secret Manager allows us to gain information on users accessing our application through social networks by saving the social media tokens. Thus providing another interface for authentication to the application.  

**Entity Framework Infrastructure:**  
**Entity Framework**  
Entity Framework (EF) is an object-relational mapper that will communicate back to our SQL server.  

**Social Media Providers:**
All social media providers are used to authenticate a user without having to provide a password and rather sign in using the social media provider allowing quick access.
  
**MailKit**
Used to send confirmation emails to the newly registered users to validate their accounts.
  