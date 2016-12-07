* [Efficiency](#efficiency)
* [Reliability](#reliability)
* [Robustness](#robustness)

##Efficiency
###How we are defining it
We see efficiency as how much data is exchanged between the client and server.

###How we are measuring it
We measure efficiency as a ratio between total requests the client sends and total data returned to the client (measured in bytes).

This data is automatically measured in browsers such as Google Chrome. Therefore, we can measure efficiency
for each web page.

To calculate an efficiency score:
Efficiency = Total # requests / Total # Bytes

We can also use this ratio to approximate how many bytes travel with each request: request / Bytes

###How we are using it
We want to minimize network traffic to ensure our users fast load times. There is no standard threshold for good network efficiency. Yet, we think it is reasonable to keep our web pages sending no more than 121 KiloBytes of data as this is how much data is sent at the twitter.com homepage.

##Reliability
###How we are defining it
We are defining reliability as mean time to failure.

###How we are measuring it
Travis CI records the build history for the tests it runs. We will average the time (in seconds) for failed builds.

###How we are using it
As we find failure points, we will determine the source and fix the problem. Our goal is to minimize mean time to failure.

##Robustness
###How we are defining it
We look at robustness as the systems ability to prevent errors from occurring.

###How we are measuring it
Through code climate we're using third party software to evaluate Robustness. One of the things Codeclimate reports on is the number of potential errors, called Bug Risks. The number of Bug Risks can show how error prone the system is.

So, we score Robustness as:
Robustness Score = (# of Bug Risks / Total # of Issues) * 100

Our method for calculating robustness is the same as the Codacy method for calculating their Error Prone metric.

###How we are using it
With this metric, the lower the # of Bug Risks, the less likely an error will occur. We want to ensure that our users have the best quality of service experience possible. So, we will aim too keep the robustness score below 50%. When 50% is exceeded, we remove as many Bug Risk code that does not require a major change to the application.