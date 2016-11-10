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
Travis CI records the build history for the tests it runs. We will average the time (in seconds) for failed builds.
We will calculate our systems Mean Time to Failure at the end of every Friday.

###How we are using it
As we find failure points, we will determine the source and fix the problem. Our goal is to minimize mean time to failure.

##Robustness
###How we are defining it
We define Robustness as an applications ability to handle unexpected errors.

###How we are measuring it
Through code climate we're using a third party software, ESLint, to evaluate Robustness. ESLint reports on the number of potential errors, style issues, and other problems in Javascript systems. Among these is number on Bug Risks.

So, we score Robustness as:
Robustness Score = (# of Bug Risks / Total # of Issues) * 100

###How we are using it
We want to ensure that our users have the best quality of service experience possible. So, we will aim for as low of a Robustness Score as possible.