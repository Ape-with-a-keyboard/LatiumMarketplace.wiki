This document is meant to help guide users, buyer and seller (renters & owners) through the simple and intuitive processes of how to use the website. We Will give a run through of all the scenarios users may face in order to avoid complications and problems. As well the second part of this document is meant for administrators of the system who will be maintaining this website. This will guide you through the methods used in development and how the implementation was done. 

# User Manual

## Introduction to the new website
LatiumMarketplace is a Market Place designed for Individuals and Companies to buy, sell and rent commercial products. This was designed with the purpose of maximizing the use of all resources that would otherwise be siting idle. 

This manual explains the many ways in which to use the site in order to get the most out of our resource. 


## Searching
Latium Market Place offers two search functions, the Quick and the Advanced search 

### Quick Search
This is a 'Google' type search using keywords that will retrieve results containing one or more of the keywords you enter into the Search field. The result will be sorted by the date added. For example, a search using key words "Semi truck" first will retrieve results containing all three words. 

You can change this option and organize your search results by "most recent".

### Advanced Search
The Advanced Search allows you to narrow the focus of the search by including details such as 
* Location (using keywords)
* Type ie Asset or Request

## Messaging
This is a Messaging system that is only available through an asset. It will be used for the sole purpose of inquires into a specific post. To send a message, you must be logged in.  
### Quick Message 
When you are viewing the details of a specific asset, there is a section available for you to send a message to the poster.  
### Message List
Once an initial message has been sent, you can go to MyMessages on your profile page and continue sending messages back and forth from there. 

## Bidding
The bidding process is available through each individual posting. The type of bid will depend on the type of post. To bid you must be logged in. Once you have placed your bid, the second party will have a list of bids to choose from. You will be notified if your bid has been accepted or denied. 
### Bidding as a renter
When bidding as a renter, the asset you wish you rent will have 3 available payment options: daily, weekly and monthly. You will pick the dates that you need the asset for and the total will be calculated for you. 
### Bidding as a owner
When bidding as an asset owner on a requesting post, you place a bid - which is the price you are willing to receive. Then based on the time duration that they are asking for, you will set the start and end dates for your assets use. Once you submit your bid, the other party will have a list of bids to choose from, based on price and the dates given. You will be notified if your bid has been accepted or denied.

## Purchasing
An alternative to renting out your asset would be to sell it. We give you this option where you can outright sell your asset. For another to place a bid on your asset for sale, they would simple submit their name, and you would have a list of buyer to look through and choose.

# Administrator Manual

The website is split into a MVC model. We are using the Entity Core framework. You need not download any software in order to run and maintain this site. Documentation can be found in the Docs/LanguageDocs Folder, that is written in a HTML extension. 

## Administrator Account
The administrator account will be there to control the flow of the system and allow you to send out mass messages/emails to your clients. It will also enable you to control who is allowed access to the site, you can band certain users that do not comply with your protocol. 

## Models
Below will show all corresponding model and their usage.

AccountViewModel - User registration, login, log out, reset password, user confirmation 

AssetViewModel - Asset related developments

BidViewModel - Bid related development

Context – Context for Asset and manage for testings

IRepository – Interface for asset model logic development

ManageViewModels – Profile related developments

MessageViewModels – Message related model development

Repository – Implemented model logic based off IRepository

TransactionViewModel - Transaction related model development

Notifications - Notification model development

## Controllers 
Each of the above models have a corresponding controller, controllerAPI and Views of the same name. The Controllers handle the logic of the system, while the respective APIcontrollers return objects to the controller to perform certain types of objects. This is done so as to have a RESTful API and website. Should you wish to make any changes, the names of the files are quite indicative what you can expect to find. Helpful hints, the searching and sorting is done in the asset controller.


