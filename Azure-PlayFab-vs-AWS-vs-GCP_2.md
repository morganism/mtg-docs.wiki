## The 3 Major Cloud Providers


### AWS

AWS comes with the Dedicated Game Server Hosting system [GameLift](https://aws.amazon.com/gamelift/features/) which provides SDK (over the Unity or Unreal Engine) that can communicate with Amazon EKS and let the Engine know better when to scale up or down and other important info about the overall health of your nodes or clusters.

And that's not all - you will get free matchmaking [Flex Match](https://docs.aws.amazon.com/gamelift/latest/developerguide/gamelift-match.html) integrated monitoring and other cool features as on demand mode for these servers.

It is a nice package overall. By using AWS GameLift SDK you will get into a vendor lock-in situation but on the other hand all you need you need to provide them is your game code. AWS takes care of the rest.

### GCP

Google has a different approach. They understand that you are on Kubernetes because you try to avoid vendor lock-in, so they came up with their own, open source solution - [Agones](https://agones.dev/site/). It's a platform for deploying, hosting, scaling, and orchestrating dedicated game servers for large scale multiplayer games.(source: https://agones.dev/site/docs/overview/) And same as Amazon, Google comes with a Matchmaking solution - [OpenMatch](https://openmatch.dev/site/).

Contrary to AWS 'solution where you have some JSON or YAML files for configuration, OpenMatch allows you to write your own code. Thus you have free hands to specify any type of rules and how they will be processed. (source: https://openmatch.dev/site/) From my own experience it is a big advantage. Based on CCU and popularity of your game you can change the algorithm of the player ratings or use 3 or more algorithms depending on time of day/weekdays/season. Correctly and properly working matchmaking is one of the core structures of multiplayer games. (https://agones.dev/site/docs/overview/)

### AKS

Microsoft created its own platform [PlayFab](https://azure.microsoft.com/en-us/services/playfab/) especially for gaming. It provides you with tools and SDKs not only for dedicated Game servers but also with solutions for cross-platform user account sharing (Nintendo Switch, XBox, PS4….). There is built-in user authentication, Matchmaking with its own leaderboards system with match statistics, Integrated chat and analytics plus prevention of DDoS and automated monitoring to identify this type of threads.

Of course all of these tools and features can be built on AWS or GCP but do not underestimate the time and costs needed to develop it on your own and also think about Microsoft's experiences taken from thousands of games running on Xbox platforms. This is definitely not only Microsoft's attempt to get into the Gaming industry but a finely tuned tool set up to work on Xbox and other platforms.

### Thoughts

Apart from containerisation, where you can run most of your Game Backend services on Kubernetes you can now also host your Dedicated Servers on the same network or same Kubernetes Clusters as your other services. This gives you more options in pricing and allows for more flexibility to your end solution. Long gone are the times when you had to host your Dedicated Game server by another provider (like [HostGator](https://www.hostgator.com/) or [BlueHost](https://www.bluehost.com/)) or use third party SDK and monitoring for game services like [Photon](https://www.photonengine.com/en-US/Photon), [GameSparks](https://www.gamesparks.com/product/real-time-multiplayer/) solutions or open sourced [Nakama](https://heroiclabs.com/nakama-opensource/). You can opt to build your Game Backend in one place with a fully managed Game SDK from Azure, AWS or implement a fully open-source solution from GCP.

### Serverless Microservices & Containers

AWS [Elastic BeanStalk](https://aws.amazon.com/elasticbeanstalk/) offers the biggest variety of supported programming languages for development. MS Azure comes up with [App Service](https://azure.microsoft.com/en-us/services/app-service/) which provides managed servers for different programming languages but mainly Windows servers for .NET and .NET Core.
I'd like to highlight here the integration of Visual Studio with tools and GitOps that comes with this service. I think Microsoft did a great job helping developers to automate the deployment process as much as possible.

And finally GCP comes with [AppEngine](https://cloud.google.com/appengine/?utm_source=google&utm_medium=cpc&utm_campaign=emea-emea-all-en-dr-bkws-all-all-trial-e-gcp-1009139&utm_content=text-ad-none-any-DEV_c-CRE_167354304375-ADGP_Hybrid%20%7C%20AW%20SEM%20%7C%20BKWS%20\~%20EXA_1%3A1_EMEA_EN_Compute_App%20Engine_TOP_google%20appengine-KWID_43700053286077011-kwd-8694135363-userloc_1012131&utm_term=KW_google%20appengine-NET_g-PLAC_&&gclid=CjwKCAjwz6_8BRBkEiwA3p02VQr-VYDIYJkFlCadCV6ixLc6g5kOXnl5LSZQT9L7B5-2bzQmkO-26BoCelcQAvD_BwE#section-8) which is the oldest of the three products, but with great SDK integration not only with the serverless functionality, but also with other managed services like Memcache (Managed Redis) and DataStore (Managed NoSQL database).

If you are afraid of vendor lock-in or you are trying to do something that is out of scope of the SDK provided, you can opt for Google AppEngine Flex or [Cloud Run](https://cloud.google.com/run). There is also a similar product in AWS -> Docker with Elastic BeanStalk and AWS [Fargate](https://aws.amazon.com/fargate/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc&fargate-blogs.sort-by=item.additionalFields.createdDate&fargate-blogs.sort-order=desc), with Azure Serverless [Container Instances](https://docs.microsoft.com/en-us/azure/container-instances/container-instances-overview). It might seem as the easiest way to run Containers on your cloud but you have to implement your own way of logging, monitoring or calls to other cloud services.

### Cloud Functions - serverless tooling that that runs in the cloud

Compared to the previous two engines that are here for running the whole application on serverless platforms functions are just simple pieces of code intended to do one task.

They are intended as actions or tasks that are triggered by specific events (HTTP request, DB change, Repository commit, Queue message arrival and so on).

Compared to Serverless engines (AppEngine, Cloud Run) that are usually HTTP request based and as an application it handles several types of request (related to one type of domain), Cloud Functions are focused on handling one action in a specific time-frame (time execution is restricted to max 5 minutes, usually 60 seconds). This is great for connecting different systems/services/parts of your applications without the need to connect to specific API. Events in one application can trigger the function to process data from it and send it to another application/system.

Of course, you can build your whole backend with Cloud Functions (and some developers already did that) but I do not recommend to use this concept for such things. You can fall into the maintenance hell when the number of functions rises to bigger values. There also will be a need for another tool (or hierarchy system) to have an overview of which functions belong to which part of the application. Some PL/SQL developers know what I'm talking about so learn from their mistakes.

Azure comes with its own similar tool/ solution in [Azure Functions](https://azure.microsoft.com/en-us/services/functions/), AWS offers a service with fancier name [AWS Lambda](https://aws.amazon.com/lambda/) and GCP provides [Cloud Functions](https://cloud.google.com/functions/?utm_source=google&utm_medium=cpc&utm_campaign=emea-emea-all-en-dr-bkws-all-all-trial-e-gcp-1009139&utm_content=text-ad-none-any-DEV_c-CRE_253480695972-ADGP_Hybrid%20%7C%20AW%20SEM%20%7C%20BKWS%20\~%20EXA_M%3A1_EMEA_EN_General_Cloud%20Functions_ETL%20Warehouse-KWID_43700053286080188-kwd-289154592193-userloc_1012131&utm_term=KW_google%20cloud%20function-NET_g-PLAC_&ds_rl=1242853&ds_rl=1245734&ds_rl=1242853&ds_rl=1245734&gclid=Cj0KCQjw8rT8BRCbARIsALWiOvTUJS511959YotqTicYlrKPlBTMVjAaK_DrZLWf85Z3v8BVB75G114aAilkEALw_wcB)


### Cloud Storage, DBs, Cache and Queues

Once you have decided which compute system you are going to use, it is time to think about getting data from users, storing them and delivering data to other users.

It will be hard to build Game Backend applications without persistent storage. It's almost impossible to make it respond in real time without cache and you would drown in the pool of asynchronous requests by trying to make all services communicate without proper queues.

Again, I would like to concentrate more on managed services, because I think, here lies the power of the cloud that brings the biggest value to the game developers.

### Cloud Storage

Let's start with the most commonly used service - Storage Service.
It could be used as media content storage and delivery; integrated repository for big data for ML and analytics; or in special cases as a backup and archiving service. And of course, there's way more you can do with it.

It is hard to compare real prices as AWS and Azure provide some services for free or don't count the usage of the Cloud Storage in some services but instead you pay for inbound and outbound traffic. That's why you have to know how to set up CNDs or Cache to use it to its full potential at a minimum cost.

GCP has its own Google [Cloud Storage](https://cloud.google.com/storage/?utm_source=google&utm_medium=cpc&utm_campaign=emea-emea-all-en-dr-bkws-all-all-trial-e-gcp-1009139&utm_content=text-ad-none-any-DEV_c-CRE_253515166715-ADGP_Hybrid%20%7C%20AW%20SEM%20%7C%20BKWS%20\~%20EXA_1%3A1_EMEA_EN_Storage_Storage_TOP_google%20cloud%20storage-KWID_43700053280059166-kwd-11642151515-userloc_1012131&utm_term=KW_google%20cloud%20storage-NET_g-PLAC_&ds_rl=1242853&ds_rl=1245734&ds_rl=1242853&ds_rl=1245734&gclid=Cj0KCQjw28T8BRDbARIsAEOMBcwlrC_aarETMbAa2xrBAW8usljbhAcKrrv_L--pnnMZrDU0TKYdRuYaAsBPEALw_wcB#section-2) where you can optimize the [price](https://cloud.google.com/storage/?utm_source=google&utm_medium=cpc&utm_campaign=emea-emea-all-en-dr-bkws-all-all-trial-e-gcp-1009139&utm_content=text-ad-none-any-DEV_c-CRE_253515166715-ADGP_Hybrid%20%7C%20AW%20SEM%20%7C%20BKWS%20\~%20EXA_1%3A1_EMEA_EN_Storage_Storage_TOP_google%20cloud%20storage-KWID_43700053280059166-kwd-11642151515-userloc_1012131&utm_term=KW_google%20cloud%20storage-NET_g-PLAC_&ds_rl=1242853&ds_rl=1245734&ds_rl=1242853&ds_rl=1245734&gclid=Cj0KCQjw28T8BRDbARIsAEOMBcwlrC_aarETMbAa2xrBAW8usljbhAcKrrv_L--pnnMZrDU0TKYdRuYaAsBPEALw_wcB#section-10) by applying specific rules (date, size, amount, accessibility...) for the best performance to price ratio, based on your BackEnd needs.

AWS has a bit of a different approach, where it offers every type of storage (Object, File, Block Storage, Elastic Backup….) as a standalone service. See the overview [here](https://aws.amazon.com/products/storage/). And again based on the service you use you can get 12 month for free, or totally qualify for a free tier (with limits to the amount of data you can store)

MS Azure has a similar approach to AWS with many of their different services. All storage services are listed [here](https://azure.microsoft.com/en-us/services/storage/).

More or less all providers offer the same services but it is important to know how to use them efficiently.


### Caching -> fast and cheap

If you have to read all your data from DB every time the app requests it, you will either go bankrupt or your service will get unavailable under a heavy load.
To prevent these issues you need a cache. And if you have a multiplayer game architecture you won't only need local cache but also a global one (server scaling + geographical nodes).
If user data is accessed more than once per user session (not only game session), or if your service doesn't store data for more than 15 minutes (Matchmaking, Match Leaderboard...) you should consider using cache. If you use managed DB by your cloud provider you pay not only for reads and writes of data but also for the transfers. This is time and cost ineffective.

AWS offers Amazon [Elastic Cache](https://aws.amazon.com/elasticache/) for this. It offers two managed services - one for [Redis](https://redis.io/) and one for [Memcached](https://memcached.org/). Google comes with the same solution for both Cache engines called [Memorystore](https://cloud.google.com/memorystore). In older versions of AppEngine you were able to use internal [Memcache ](https://cloud.google.com/appengine/docs/standard/java/memcache)for no additional price to AppEngine CPU time, but as it is so cheap and powerful, Google plans to gradually end it, and in a few years replace it with Memorystore.

And finally [Azure Cache for Redis](https://azure.microsoft.com/en-us/services/cache/) is managed by Redis from Microsoft.

In case you will opt for Redis solution you can use it as NoSQL key/value pair DB as it supports persistence. This is handy when you are trying to build e.g. highly responsive leaderboards which will be available during the whole life (several years) of your game.