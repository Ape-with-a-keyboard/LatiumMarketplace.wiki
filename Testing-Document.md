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
* Add Bid
* Delete Bid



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

# Automated Testing 

## Login/Logout/Registration 

### As a Visitor, register to the site with a unique email and information to become a member
### As a Member, login in with my email and password

![screen shot 2017-03-10 at 8 09 47 am](https://cloud.githubusercontent.com/assets/20830815/23800497/7830fc1a-0561-11e7-8d39-902f1fba96b9.png)

When you click the register button go check your email, and open up the email from Latium

![screen shot 2017-03-10 at 8 11 10 am](https://cloud.githubusercontent.com/assets/20830815/23800499/7b6222b0-0561-11e7-97ec-9e1dfb968d0b.png)

![screen shot 2017-03-10 at 8 11 29 am](https://cloud.githubusercontent.com/assets/20830815/23800504/7e67de00-0561-11e7-9982-fd3e0e9807f7.png)

![screen shot 2017-03-10 at 8 11 49 am](https://cloud.githubusercontent.com/assets/20830815/23800513/8338bd82-0561-11e7-90a1-eee843520844.png)

![screen shot 2017-03-10 at 8 12 03 am](https://cloud.githubusercontent.com/assets/20830815/23800520/88005096-0561-11e7-9f67-2899e7eb2b1b.png)

### As a Visitor, register to the site with social media login to become a member

![screen shot 2017-03-10 at 7 45 57 am](https://cloud.githubusercontent.com/assets/20830815/23799978/60308f1a-055f-11e7-90a0-d9270811dc1e.png)

![screen shot 2017-03-10 at 7 48 32 am](https://cloud.githubusercontent.com/assets/20830815/23799985/63b356ea-055f-11e7-8560-8324f4fa396d.png)

![screen shot 2017-03-10 at 7 48 52 am](https://cloud.githubusercontent.com/assets/20830815/23799988/6615e8bc-055f-11e7-81ef-bf558bfcf296.png)

![screen shot 2017-03-10 at 7 49 02 am](https://cloud.githubusercontent.com/assets/20830815/23799991/689696b8-055f-11e7-8324-4a05c1e0c55b.png)

![screen shot 2017-03-10 at 7 49 16 am](https://cloud.githubusercontent.com/assets/20830815/23799995/6aa92c2c-055f-11e7-9dff-7f06b2c96502.png)

### As a Member, logout

![screen shot 2017-03-10 at 8 24 49 am](https://cloud.githubusercontent.com/assets/20830815/23800972/3017e9f0-0563-11e7-9e08-6c723772a3e6.png)

![screen shot 2017-03-10 at 8 25 14 am](https://cloud.githubusercontent.com/assets/20830815/23800976/350fd03a-0563-11e7-8ce1-a944060ee2d9.png)

## Profile
### As a Member, reinitialize my password

If you tried to log in, but did so incorrectly, you can click on forgot my password
![screen shot 2017-03-10 at 8 32 25 am](https://cloud.githubusercontent.com/assets/20830815/23801482/27e4dd86-0565-11e7-8fcf-8286c43eb60d.png)

![screen shot 2017-03-10 at 8 33 21 am](https://cloud.githubusercontent.com/assets/20830815/23801488/2b28291c-0565-11e7-8e11-bbbeb259e8a1.png)

![screen shot 2017-03-10 at 8 33 37 am](https://cloud.githubusercontent.com/assets/20830815/23801496/31ad1db0-0565-11e7-8f4d-14b3d98c5a50.png)

![screen shot 2017-03-10 at 8 34 19 am](https://cloud.githubusercontent.com/assets/20830815/23801497/33839cd6-0565-11e7-98fe-b6908fbd859b.png)

![screen shot 2017-03-10 at 8 34 50 am](https://cloud.githubusercontent.com/assets/20830815/23801501/36a2851c-0565-11e7-8db5-2dbec1a50ff7.png)

![screen shot 2017-03-10 at 8 35 03 am](https://cloud.githubusercontent.com/assets/20830815/23801504/38c848d6-0565-11e7-90e5-f190300bcde2.png)


### As a Member, edit my profile information

![screen shot 2017-03-10 at 8 52 15 am](https://cloud.githubusercontent.com/assets/20830815/23802234/8bb5ca4e-0567-11e7-8fc7-74c58dfea243.png)

![screen shot 2017-03-10 at 8 52 29 am](https://cloud.githubusercontent.com/assets/20830815/23802239/8e76ddea-0567-11e7-93f1-b3982507ac1c.png)

![screen shot 2017-03-10 at 8 53 00 am](https://cloud.githubusercontent.com/assets/20830815/23802245/91516fda-0567-11e7-940b-64af0e487dd8.png)

![screen shot 2017-03-10 at 8 53 11 am](https://cloud.githubusercontent.com/assets/20830815/23802249/93f03c9e-0567-11e7-80ae-df9fab7541a4.png)


## Marketplace
### As a Visitor/Member, search listing by keywords/term
![](https://github.com/mmcote/LatiumMarketplace/blob/master/docs/Screen%20Shot%202017-03-10%20at%209.23.32%20AM.png)  
Enter the keyword you wish to search by.
![](https://github.com/mmcote/LatiumMarketplace/blob/master/docs/Screen%20Shot%202017-03-10%20at%209.24.24%20AM.png)  
Press enter or the magnifying glass to submit request.
![](https://github.com/mmcote/LatiumMarketplace/blob/master/docs/Screen%20Shot%202017-03-10%20at%209.25.37%20AM.png)  
You will see all valid search results in the top right table.


### As a Visitor/Member, sort by location

![screen shot 2017-03-10 at 9 42 36 am](https://cloud.githubusercontent.com/assets/20830815/23804321/5117bbfc-056e-11e7-8cb4-acc05b2cafec.png)

You can click on the image or hover your mouse over it and it will show you the details 

![screen shot 2017-03-10 at 9 43 53 am](https://cloud.githubusercontent.com/assets/20830815/23804325/540519b8-056e-11e7-8ed7-417251d1d629.png)

![screen shot 2017-03-10 at 9 44 28 am](https://cloud.githubusercontent.com/assets/20830815/23804328/563624ca-056e-11e7-9043-078b93962cbe.png)


### What we did not test for Marketplace
* Sort by Request, Asset, Most recent, as the process will be the same as the others sorts, just different outputs, only makes sense to display it if you know the expected output. 



