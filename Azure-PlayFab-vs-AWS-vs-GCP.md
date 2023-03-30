# Azure PlayFab vs AWS vs GCP

## A comparison of Pros & Cons, Features, Performance and Pricing structure of the Game Development solutions offered by [Azure](https://azure.microsoft.com/en-gb),  [AWS for Games](https://aws.amazon.com/gametech/) and [GCP](https://cloud.google.com/docs/games)

0. Based on the [Canalys reports](https://www.canalys.com/newsroom/worldwide-cloud-infrastructure-services-Q2-2020) AWS is the biggest cloud provider with 31% of the market share, the second is MS Azure with 20% and Google comes third with 6%.

1. Even though AWS has the biggest market share (AWS is also on the market the longest), both MS Azure and GCP are doing their best to catch up. This is definitely great for us as customers.

2. AWS has enormous experience. They offer many robust solutions, with minimum downtime and also have a lot of experienced people (developers/ devOps/ infrastructure guys) on their team. On the other hand MS Azure comes with super easy integration of MS systems. E.g. .NET and Core .NET makes CI/CD pipelines almost seamless integration with Visual Studio and team integration via MS Office 365 and Teams.

3. GCP has its own mix of tools, APIs and Cloud technologies that supports as much OpenSource as possible. It is also known for the world's best Kubernetes Engine, and integration of Google Workspace (formerly G Suite).

4. This continual competition between AWS, Azure and GCP results in better prices for us as customers, improved technologies, tools and better support.

5 An advantage of GCP is its own internal network between some nodes, that will give you less routing hops and can reduce response time greatly.

x. In my opinion, the pricing can be compared accurately only with these services: Virtual Machines (AWS EC2, Azure Cloud Compute and GCP Compute Engine) and Storage services (AWS S3, Azure Storage, Google Cloud Storage). Once we get into Managed Services, Managed Kubernetes or Serverless, prices and what you get for them differ a lot. For example if you compare AWS Lambda and Google Cloud Function, in the same use-cases using Google Cloud comes up 4 times cheaper than AWS. On the other hand AWS offers the possibility to use more programming languages to run AWS functions. Also time, memory and CPU usage restrictions are more attractive on AWS.

## Conclusion

You can save money on subscriptions and some services here and there but real savings and cost effectiveness comes with a good architecture (both infrastructure and the service itself) and understanding of how tools and services work in the cloud. If you know how to use them right you will get more value for your money. I highly recommend having a look on how billing quotas and allerting works on each of the cloud platforms. (You can read more here - [GCP](https://cloud.google.com/docs/quota), [AWS](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/budgets-managing-costs.html) and [Azure](https://docs.microsoft.com/en-us/azure/cost-management-billing/manage/spending-limit)). Personally, I like the way it is done in AWS. GCP is too detailed for me (lots of clicking and scrolling) and Azure is totally confusing.

You might be asking why I put some quotas interface here. The reason is that in the first months (and maybe even the first 1 or 2 years), you'll spend some time setting quotas and alerts in case something went wrong (and it definitely will) so get used to it, get comfortable with it, get the most out of it!

### VMs bruteforce Compute Power

Azure Virtual Machines, Google Compute Engine or AWS EC2 are just aliases for Virtual Servers that you can rent on one of these platforms. From micro servers where you can run internal VPN of your Game Studio or your intranet almost for free to super powerful CPU/GPU 90 core muscle beast. Again, it is hard to provide a general comparison of prices. There are different subscription plans (1 to 3 years).

To get a rough idea you can view the pricing list for [Azure VM](https://azure.microsoft.com/en-us/pricing/details/virtual-machines/linux/), [AWS EC2](https://aws.amazon.com/ec2/pricing/?trkCampaign=acq_paid_search_brand&sc_channel=PS&sc_campaign=acquisition_EMEA&sc_publisher=Google&sc_category=Cloud%20Computing&sc_country=EMEA&sc_geo=EMEA&sc_outcome=acq&sc_detail=aws%20ec2%20pricing&sc_content=%7Bad%20group%7D&sc_matchtype=e&sc_segment=468165254361&sc_medium=ACQ-P%7CPS-GO%7CBrand%7CDesktop%7CSU%7CCloud%20Computing%7CEC2%7CEMEA%7CEN%7CSitelink%7Cxx%7CEU&s_kwcid=AL!4422!3!468165254361!e!!g!!aws%20ec2%20pricing&ef_id=Cj0KCQjwoJX8BRCZARIsAEWBFMKafdwB5uV-qpLAjTfAHZDaWhTZ6KtyJQ5qD9hACpduJ5oHOCl_hgQaAnbOEALw_wcB:G:s&s_kwcid=AL!4422!3!468165254361!e!!g!!aws%20ec2%20pricing), [GCP Compute Engine VM](https://cloud.google.com/compute/vm-instance-pricing). However, there are lots of ways to get even more for your money. You can for example use the option AWS reservations, that allows you to reserve compute power in specific regions in advance (for up to 3 years) at discounted price. [AWS Spot instances](https://aws.amazon.com/ec2/spot/?cards.sort-by=item.additionalFields.startDateTime&cards.sort-order=asc), [Azure Low priority VM](https://www.parkmycloud.com/blog/azure-low-priority-vms/), or Google provides “Preemptible” VMs. It is a VM that you share with others and in some cases, it can be stopped to allow the compute power to be used by another customer. You can save some money, but you have to know how to correctly handle these forced stops.

If you have to use VM try to Dockerize your solutions inside VM to utilize maximum CPU/Memory usage. Google and AWS can monitor these values and encourage you by cost reductions if you utilize your VM for more than 70% during its run time. Both providers know these resources can be used better in managed Kubernetes or Serverless services.


So who is the winner here? AWS leads in best availability and minimum downtime, but you will pay for it with higher prices, MS Azure is somewhere in the middle, and GCP gets points from giving you price discounts if you utilize your VM and recommending more efficient services for your use case they have on offer. As a Game Developer my preference is GCP because I do think the age of VMs in Gaming is already history.

All three major cloud providers support Kubernetes. On top of that, they have their own managed version known as Kubernetes as a Service that provides a simpler way to manage, scale and monitor your Container network. They are:

[GCP Kubernetes Engine](https://cloud.google.com/kubernetes-engine), Kubernetes is open source but it is developed under Google. That's why GCP runs mostly the newest and most tuned version.
[Amazon EKS](https://aws.amazon.com/eks/?whats-new-cards.sort-by=item.additionalFields.postDateTime&whats-new-cards.sort-order=desc&eks-blogs.sort-by=item.additionalFields.createdDate&eks-blogs.sort-order=desc)
Microsoft [AKS](https://docs.microsoft.com/en-us/azure/aks/intro-kubernetes)
These services don't differ all that much. If you crave more detailed info there is a nice article about it [here](https://logz.io/blog/kubernetes-as-a-service-gke-aks-eks/).


More powerful the CLI is, the easier it is for you to create and maintain your solution.



[Azure PlayFab vs AWS vs GCP part 2](Azure-PlayFab-vs-AWS-vs-GCP_2)