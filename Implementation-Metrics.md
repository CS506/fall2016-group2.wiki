* [Efficiency](#efficiency)
* [Reliability](#reliability)
* [Security](#security)

##Efficiency
###How we are defining it
Our app uses a client-server model. We are defining efficiency as network efficiency.

###How we are measuring it
We are analyzing our code to determine how many database accesses are needed for various actions. We can also measure the amount of data transferred.

###How we are using it
We want to minimize network traffic. We will analyze our data models and code to minimize the number of database accesses and data transfer for various actions.

##Reliability
###How we are defining it
We are defining reliability as mean time to failure.

###How we are measuring it
Allow the application to run with a simulated load, and determine how long it takes the application to fail.

###How we are using it
As we find failure points, we will determine the source and fix the problem. Our goal is to minimize mean time to failure.

##Security
###How we are defining it
Security is defined by the potential for users (or others) to access data they are not authorized to access.

###How we are measuring it
Codacy provides a metric of potential security issues with our code. We will analyze our code for potential security failures, and rate how likely those failures are.

###How we are using it
When security issues are located, we will fix the issue and reanalyze our code.