[Continuous delivery](http://martinfowler.com/bliki/ContinuousDelivery.html) is about the ability to upgrade your application in production at any time shortly after new changes have been committed by the developer.

As a first step you have to think about how you [[operate|Operations]] your service.

As a second step you have to think about a delivery process and how it affects your operations.

Large-scale big data applications should have an automated delivery process. While you have to think yourself about how it fits to your organizational context, we will provide here some deployment scripts written using Puppet to enable automation of your delivery process:

You can deploy them using Puppet on any of your environments. 

More scripts will follow in future releases.