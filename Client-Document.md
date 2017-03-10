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

## Messaging
This is a Messaging system that is only available through an asset. It will be used for the sole purpose of inquires into a specific post. To send a message, you must be logged in.  
### Quick Message 
When you are viewing the details of a specific asset, there is a section available for you to send a message to the poster.  
### Message List
Once an initial message has been sent, you can go to MyMessages on your profile page and continue sending messages back and forth from there. 

# Administrator Manual

The website is split into a MVC model, below will show all corresponding model and their usage.

AccountViewModel - User registration, login, log out, reset password, user confirmation 

AssetViewModel - Asset related developments

Context – Context for Asset and manage for testings

IRepository – Interface for asset model logic development

ManageViewModels – Profile related developments

MessageViewModels – Message related model logic

Repository – Implemented model logic based off IRepository

