## Assests API: 

### GET: api/AssetsAPI

* Return list of all Assets/Requests
* Example Request: <br>
`api/AssetsAPI`
* Example Response: <br>
`[{"assetID":1,"name":"Dirt digger","description":"Only average at removing dirt","addDate":"2017-03-08T13:59:21.5191808","price":5.00,"priceDaily":0.00,"priceWeekly":0.00,"priceMonthly":0.00,"ownerID":"44bf53e7-98ca-424d-b0c8-5a8bd100d9be","location":"Edmonton","request":false,"messageThreads":null}`

### GET: api/AssetsAPI/<assetID>

* Returns Assets/Request of specific ID
* Example Request: <br>
`api/AssetsAPI/2004`
* Example Response: <br>
`{"assetID":2004,"name":"Car","description":"Red","addDate":"2017-03-08T19:00:09.5839894","price":5.00,"priceDaily":0.00,"priceWeekly":0.00,"priceMonthly":0.00,"ownerID":"44bf53e7-98ca-424d-b0c8-5a8bd100d9be","location":"Jasper","request":false,"messageThreads":null}`

### PUT: api/AssetsAPI/<assetID>

* Updates Assets/Request of specific ID
* Example Request: <br>
`api/AssetsAPI/2004`

### POST: api/AssetsAPI

* Creates Asset/Request

### DELETE: api/AssetsAPI/<assetID>

* Remove Asset/Request

## Messages API: 

### GET: api/MessagesAPI

* Return all messages
* This will return all messages regardless of which thread they are from. This feature is only to be used by the admin if need be but currently not implemented in the design to keep user messages private.

    [  
	  {  
	    "id": "2f476175-6dd7-475a-da71-08d467d5ba1d",  
	    "subject": "I want your tow truck.",  
	    "sendDate": "2017-03-10T09:51:41.3986202",  
	    "body": "Your tow truck is nice. Can I rent it for a few days?",  
	    "messageThread": 07449ee4-9c9a-4bf4-8556-958d193fa3f5  
	  },  
	  {  
	    "id": "751e2c2d-4e13-4b80-47fe-08d467d9af4c",  
	    "subject": "February 12th",  
	    "sendDate": "2017-03-10T10:20:01.2206377",  
	    "body": "I'd like to rent for the day! $100 rate cap.",  
	    "messageThread": 700edd1b-2c2e-46f4-b2f8-74fb72485a1a  
	  }  
    ]  
  
### GET: api/MessagesAPI/<messageID>

* Return message with specific messageID 
* This api call is used to retreive a specific message in a thread. Although this is currently not used as a user is not able to edit/delete a message so a group view of messages is desired.

    {  
        "id": "2f476175-6dd7-475a-da71-08d467d5ba1d",  
        "subject": "I want your tow truck.",  
        "sendDate": "2017-03-10T09:51:41.3986202",  
        "body": "Your tow truck is nice. Can I rent it for a few days?",  
        "messageThread": 07449ee4-9c9a-4bf4-8556-958d193fa3f5  
    }  

### GET: api/MessagesAPI/<threadID>

* Return all message within specific threadID
* This API call returns all the messages associated with a thread. Or more intuitively the messages associated with the asset. As each thread is made off an asset.  
    [  
      {  
        "id": "2f476175-6dd7-475a-da71-08d467d5ba1d",  
        "subject": "I want your tow truck.",  
        "sendDate": "2017-03-10T09:51:41.3986202",  
        "body": "Your tow truck is nice. Can I rent it for a few days?",  
        "messageThread": 07449ee4-9c9a-4bf4-8556-958d193fa3f5  
      },  
      {  
        "id": "5a2ae65c-b770-482b-a0dd-367367660512",  
        "subject": "No it is not enough",  
        "sendDate": "2017-03-10T09:55:48.0505209",  
        "body": "No",  
        "messageThread": 07449ee4-9c9a-4bf4-8556-958d193fa3f5  
      },  
      {  
        "id": "995bd5e6-0ea6-461e-9362-39d90e96d8a8",  
        "subject": "Ok",  
        "sendDate": "2017-03-10T10:05:37.9101648",  
        "body": "Come pick it up",  
        "messageThread": 07449ee4-9c9a-4bf4-8556-958d193fa3f5  
      },  
      {  
        "id": "76e44ff4-8a6c-444b-915b-418e8601da1e",  
        "subject": "How much you wanna pay?",  
        "sendDate": "2017-03-10T09:52:05.3190419",  
        "body": "Ok how much?",  
        "messageThread": 07449ee4-9c9a-4bf4-8556-958d193fa3f5  
      },  
      {  
        "id": "700edd1b-2c2e-46f4-b2f8-74fb72485a1a",  
        "subject": "I will pay whatever",  
        "sendDate": "2017-03-10T09:58:44.3124744",  
        "body": "Ok ",  
        "messageThread": 07449ee4-9c9a-4bf4-8556-958d193fa3f5  
      },  
      {  
        "id": "4386cd22-06c0-48fa-b5b9-cb71ebfcaa83",  
        "subject": "Is that enough?",  
        "sendDate": "2017-03-10T09:53:30.2530448",  
        "body": "Well I got 10 bucks.",  
        "messageThread": 07449ee4-9c9a-4bf4-8556-958d193fa3f5  
      }  
    ]  

### POST: api/MessagesAPI

* Create a message
* It should be noted that to insert a message using the API you must know the threadId.
Response:
200: Ok if the message was successfully added.
400: Bad Request, if there was an error, eg. invalid messageThreadId.

### DELETE: api/ApiWithActions/<messageID>

* Delete message with specific messageID
Response:
200: Ok if the message was successfully deleted.
400: Bad Request, if there was an error, eg. invalid messageThreadId.

## Bids API :

### GET: api/BidsAPI/<assetID>

* Return all bid within specific foreign key - assetID
* This API call returns all the bids associated with an asset. 


### GETAll : api/BidsAPI

* Return all bids in the system

### GETMine: api/BidsAPI/<id>

* Return all bids for a specific userid
* This API call returns all the bids associated with the current user

### GETOTHERS : api/BidsAPI/<id>

* Return all bids for the current users assets
* This API call returns all the bids associated with all the assets of the current user

### POST: api/BidsAPI

* Create a bid
* It should be noted that to insert a bid using the API you must know the assetId.
Response:
200: Ok if the bid was successfully added.
400: Bad Request, if there was an error, eg. invalid assetID.

### DELETE: api/BidsAPI/<bidId>

* Delete message with specific bidId
Response:
200: Ok if the bid was successfully deleted.
400: Bad Request, if there was an error, eg. invalid bidId.




