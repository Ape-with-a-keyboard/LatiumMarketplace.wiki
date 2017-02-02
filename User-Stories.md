Entities
- Visitor: Anyone who is not a member of the site
- Member: Anyone who has successfully completed the register progress
- Owner: Anyone who is a member and an owner of assets
- Renter: Anyone who is a member and looking for assets
- Admin: Anyone who is given full access to the web application 

Objects:
- Assets: Anything belonging to an owner
- Requests: Asset acquisition 
- Item: An Asset or a request

User Stories: Login/Logout/Registration
- As a Visitor, register to the site with a unique email and information to become a member
    - Description/Details: If I provide my email myself, I need to confirm that it is mine by clicking on the link which is sent to it.
- As a Visitor, register to the site with social media login to become a member
    - Description/Details: If the system cannot retrieve an email address from these accounts, I am asked to provide it manually.
- As a Member, login in with my email and password
    - Description/Details: If my information is incorrect, I will be notified.
- As a Member, logout
    - Description/Details: Account activity will be saved and I will be redirected to the home page. I must login again to continue my account activity.
- As a Member, reinitialize my password
    - Description/Details: I will be redirected to reinitialize my password, and my old password will be changed.

User Stories: User profile
- As a Member, view my own profile 
    - Description/Details: I will be redirected to my profile page.
- As a Member, view other Member's profile
    - Description/Details: I will be redirected to the member's profile page.
- As a Member, edit my profile information
    - Description/Details: I will redirected to a profile form. I will enter information into the edit form. My previous information will be replaced by my current input.
- As a Member, view list of assets that a member has listed
    - Description/Details: I request a list of the assets belonging to a specific member. The listing will show assets belonging to a specific member. If the specific member has no assets then the listing will display a message.
- As a Member, read reviews about the member on their profile page
    - Description/Details: I request to view the reviews of a specific member. I will be redirected to the review section of their profile page. If the member has no reviews then I will be redirected to the review section of their profile page and a message will be displayed.
- As a Member, write reviews about the member on their profile page
    - Description/Details: I will write a review of a specific member and the review will be saved in the review section of their profile page. 
- As a Member, send message to another member
    - Description/Details: I will write a message to a specific member and the message will be saved in their inbox. 
- As a Member, read messages
    - Description/Details: I request to read a message from my inbox. I will be redirected to the message.
- As an Admin, send a message to all users
    - Description/Details: I will write a message to member(s) and the message will be saved in their inbox. 
- As an Admin, ban a particular member from the site
    - Description/Details: I will remove all permissions a member has been granted, their accessibility to the site will be revoked. 

User Stories: Assets/Requests
- As an Owner, add an asset
    - Description/Details: I will add an asset, and it will be saved within my listing. A correlating asset page will be created. 
- As an Owner, write/edit/read description on my assets that I added
    - Description/Details: I will be redirected to an asset form, previous information regarding the asset will be replaced once I save my current input into the form. 
- As an Owner, see an asset that I added
    - Description/Details: My listing will display the assets that I have added. If I click on an asset I will be redirected to the asset page of that specific asset.
- As an Owner, delete an asset that I added
    - Description/Details: I will remove an asset that I have added. The asset will no longer be displayed in any listings and their corresponding asset page will also be removed.
- As an Owner, define specific attributes for my assets
    - Description/Details: I will add specific attributes such as category, size, accessory etc. to my asset. The attributes defined will appear in the asset page correlating to the specific asset.
- As an Owner, upload photo to an asset that I added
    - Description/Details: I will add an image to an asset. The image will correlate with the asset and appear in any listings and the correlating asset page. If I do not add an image, then my asset will be displayed without an image.
- As an Owner, get notifications regarding bids placed on my assets
    - Description/Details: I will receive a notification once a member has placed a bid on any of my assets. 
- As an Owner, see bids placed on my assets
    - Description/Details: I will be redirected to the asset page and I will be able to see a list of all the bids placed and their corresponding member.
- As an Owner, accept/decline bids placed on my assets
    - Description/Details: I will select to accept or decline a bid placed on my assets. If I accept a bid then the corresponding member will be notified and my asset status will be changed to rented. If I declined, then the bid will be removed from the bid section of the asset page and the renter will be notified. 
- As an Owner, place bids on a request from a renter
    - Description/Details: I will place a bid regarding a request and when I confirm the placement of the bid the corresponding member will be notified. 
- As an Owner, bids I placed is only visible to the renter of the request and I
    - Description/Details: No one other than myself and the correlating renter can see my bid.
- As an Owner, get notifications regarding bid I placed on requests
    - Description/Details: I will receive a notification when someone accept or decline my bids.
- As a Renter, add a request 
    - Description/Details: I will create a request. The request will appear in my listing and a correlating request page will be created.
- As a Renter, write/edit/read description on my request that I added
    - Description/Details: I will be redirected to a request form, previous information regarding the specific request will be replaced with input from the form once I save the form.
- As a Renter, see a request that I added
    - Description/Details: My listings will display my request. If I click on the request in the listing I will be redirected to the corresponding request page. 
- As a Renter, delete a request that I added
    - Description/Details: Request will no longer appear in any listings and the corresponding request page will be removed. 
- As a Renter, get notifications regarding bids placed on my requests
    - Description/Details: receive a notification when someone place a bid on my requests. 
- As a Renter, see bids placed on my requests
    - Description/Details: I am on the request page of the specific request I will be able to see the bids placed on my request. If there are no bids placed than the bids section of the page will display a message.
- As a Renter, accept/decline bids placed on my requests
    - Description/Details: If I accept a bid placed on my request, then my request will be removed from all listings and the corresponding request page will be removed. If the asset provided by the owner is within their inventory listing then the status of the asset will be set to rented. If I decline the bid then the bid will be removed from the bids section of the request page. A notification will be sent to the owner in both cases. 
- As a Renter, place a bid on an asset
    - Description/Details: I will place a bid on a specific asset. The bid will appear in the bid section of that specific asset page.
- As a Renter, bids I placed is only visible to the owner of the asset and I
    - Description/Details: Only the owner and I will be able to see the bid I placed.

User stories: [Searching/Browsing/Sorting]
- As a Visitor/Member, search listing by keywords/term
    - Description/Details: The listing will display all items containing the keywords/term I enter. If there are no items as such, then the listing will display a message. If I click on the item then I will be redirected to the item page. 
- As a Visitor/Member, search listing by specific member
    - Description/Details: The listing will display all items correlating the member I enter. If there are no items as such, then the listing will display a message. If I click on the item then I will be redirected to the item page. 
- As a Visitor/Member, search for a specific member
    - Description/Details: The listing will display the member I enter. If there are no members with the member name entered, then the listing will display a message. If I click on the member in the listing then I will be redirected to their profile page.
- As a Visitor/Member, sort by request
    - Description/Details: I activate sort by request. The listing will only display items correlating a request. If there are no requests then the listing will display a message.
- As a Visitor/Member, sort by asset
    - Description/Details: I activate sort by asset. The listing will only display items correlating an asset. If there are no assets then the listing will display a message.
- As a Visitor/Member, sort by location
    - Description/Details: When I active sort by location I will be prompt with a list of cities. The listing will only display items with that city set as an attribute. 
- As a Visitor/Member, sort by attribute
    - Description/Details: I activate sort by attribute. The listing will only display items with that specific attribute. 
- As a Visitor/Member, sort by most recent
    - Description/Details: I activate sort by most recent. The listing will only display items that has been added most recently.


 