# Automated Testing:  
## Xunit.NET  
A free, open source, community-focused unit testing tool for the .NET Framework. Written by the original inventor of NUnit v2, xUnit.net is the latest technology for unit testing C#. It is part of the .NET Foundation, and operates under their code of conduct. It is licensed under Apache 2 (an OSI approved license). As a result of Xunit being written to improve the prior NUnit test suite this is now the recommended test suite by Microsoft.
  
## Key uses of Xunit  
In the Latium Marketplace web application Xunit testing was used to test two separate components of the application.  

## Structure of testing  
All tests, both model logic and API testing were done in a separate project within the overall Latium Marketplace project, adjacent to the src folder. All of the tests are then separated by the model they are targeting to tests (eg. AssetTest, MessageTest, etc).  

## Structure of a Xunit test  
* First a new database context (DBContext) is created. We create a new database context to ensure that data is not being retrieved from any existing database or modifying any existing database. That being said it, the main intention is to create a fresh database.  
** DbContext corresponds to your database (or a collection of tables and views in your database).  
** This is created by the options passed to the context builder.  
* Within controlled blocks of the context we test whatever need be. This ensures that the change is persistent across when different users access the database.  
* Asset that we have gotten what we have expected.  
Below is the code for testing the messagesAPI, post procedure, or more intuitively know to create messages.  
## User Stories covered by automated testing
* Read Messages
* Reply to Messages	
* Send a message regarding a posting
* Add Asset 
* See an Asset I added
* See a Request that I added
* Delete Asset  

## Example of a XUnit Test  
    
    [Fact]
    public void testPost()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
                        .UseInMemoryDatabase(databaseName: "API_Post_Database")
                        .Options;

        using (var context = new ApplicationDbContext(options))
        {
            IMessageThreadRepository messageThreadRepo = new MessageThreadRepository(context);
            IMessageRepository messageRepo = new MessageRepository(context);
            var controller = new MessagesAPIController(messageRepo,messageThreadRepo);
            OkObjectResult getResult = (OkObjectResult)controller.Get();
            List<Message> messageList = (List<Message>)getResult.Value;
            Assert.True(messageList.Count == 0);
        }

        MessageThread messageThread = new MessageThread();
        messageThread.id = Guid.NewGuid();

        using (var context = new ApplicationDbContext(options))
        {
            IMessageThreadRepository messageThreadRepo = new MessageThreadRepository(context);
            IMessageRepository messageRepo = new MessageRepository(context);
            var controller = new MessagesAPIController(messageRepo, messageThreadRepo);
            context.MessageThread.Add(messageThread);
            context.SaveChanges();

            string subject = "This is a test subject.";
            string body = "This is a test body";

            MessageDTO messageDTO = new MessageDTO(subject, body, messageThread.id.ToString());
            controller.Post(messageDTO);
        }

        using (var context = new ApplicationDbContext(options))
        {
            IMessageThreadRepository messageThreadRepo = new MessageThreadRepository(context);
            IMessageRepository messageRepo = new MessageRepository(context);
            var controller = new MessagesAPIController(messageRepo, messageThreadRepo);

            OkObjectResult getResult = (OkObjectResult)controller.Get();
            List<Message> messageList = (List<Message>)getResult.Value;
            Assert.True(messageList.Count == 1);
        }
    }

# Messages API Unit Tests:  
The messages API tests all necessary functions needed of the messages. To respond to messages the messages API post method is tested. To get an individual message the messages API get by id method is tested. Even though not used in the application the messages API delete method is tested. (Please refer to messageTest.cs, and messageAPITest.cs)  
# MessageThreads API Unit Tests:  
The messageThreads API tests all necessary functions needed to have a conversation. To start a new messageThread the messageThreads API post method is tested. To get all message threads a user participates in, such as for an inbox, the messageThreads API get method is tested. Then to delete a conversation the messageThreads API delete method is tested.  
# Assets API Unit Tests:  
The assets API tests all necessary functions needed to properly define a rentable or sellable vehicle. To add a new asset the asset API post method is tested. To get all assets the Assets API get method is tested. Then to get a specific asset to present the assets API get by id method is tested.  
# Bids API Unit Tests:  
The bids API tests all necessary functions needed to properly define a bidding system with the proper assets given above. To add a new bid the bid API post method is tested. To get all bids, the bids API get method is tested.  