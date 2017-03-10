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

### GET: api/MessagesAPI/<messageID>

* Return message with specific messageID 

### GET: api/MessagesAPI/<threadID>

* Return all message within specific threadID

### POST: api/MessagesAPI

* Create a message

### PUT: api/MessagesAPI/<messageID>

* Not implemented

### DELETE: api/ApiWithActions/<messageID>

* Delete message with specific messageID