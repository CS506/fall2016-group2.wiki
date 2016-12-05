* [Efficiency](#efficiency)
* [Reliability](#reliability)
* [Robustness](#robustness)

##Efficiency
###How we are defining it
Our app uses a client-server model. So we define efficiency as how well the client and server exchange information.

###How we are measuring it
We measure efficiency as a ratio between total requests and data (measured in bytes) received.
This data is automatically measured in browsers such as Google Chrome. Therefore, we can measure efficiency
for each web page.

To calculate an efficiency score:
Efficiency = Total # requests / Total # Bytes

We can also use this ratio to approximate how many bytes travel with each request: request / Bytes

###How we are using it
We want to minimize network traffic to ensure our users fast load times. There is no standard threshold for good network efficiency. Yet, we think it is reasonable to keep our web pages sending no more than 1024 Bytes of data no matter the number of requests. The 1024 Byte threshold was determined based on the small size of our application and information found here http://gamedev.stackexchange.com/questions/101200/packet-size-vs-packet-frequency

Recognizing that this application is intended for large number of users, it would be unreasonable to try to meet the 1024 Byte threshold for some of our webpages such as the user dashboard or site home page since a lot of data will be transferred for those pages. In these scenarios, we believe not crossing 121 KiloBytes of data is a good threshold as this is how much data is sent at the twitter.com homepage.

##Reliability
###How we are defining it
We are defining reliability as mean time to failure.

###How we are measuring it
Travis CI records the build history for the tests it runs. We will average the time (in seconds) for failed builds.
We will calculate our systems Mean Time to Failure at the end of every Friday.

###How we are using it
As we find failure points, we will determine the source and fix the problem. Our goal is to minimize mean time to failure.

##Robustness
###How we are defining it
We look at robustness as a systems ability to prevent errors from occurring.

###How we are measuring it
Through code climate we're using a third party software, ESLint, to evaluate Robustness. ESLint reports on the number of potential errors, style issues, and other problems in Javascript systems. Among these is number on Bug Risks. The level of Bug Risks can show how prone the system will be to errors.

So, we score Robustness as:
Robustness Score = (# of Bug Risks / Total # of Issues) * 100

Our method for calculating robustness is the same as the Codacy method for calculating their Error Prone metric.

###How we are using it
With this metric, the lower the # of Bug Risks, the less likely an error will occur. We want to ensure that our users have the best quality of service experience possible. So, we will aim too keep the robustness score below 50%.