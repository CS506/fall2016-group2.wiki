* [Understandability](#understandability)
* [Prioritization](#prioritization)
* [Testability](#testability)


##Understandability
###How we are defining it
We are defining understandability as the level of education necessary for an individual to comprehend sentences and phrases as well as the ease with which an individual can scan through the requirements specification.

###How we are measuring it
We are measuring understandability in requirements with two separate scores. The first, is the "Average Grade Score" which illustrates the level of education necessary for comprehend the requirements. The second score is, "Flesch-Kincaid Reading Ease" which indicates how difficult a sentence or passage is to understand.

###How we are using it
If our Average Grade Score is lower than grade 8, then the requirements understandability is sufficient. We try to maintain this level because the average reading of Americans is grade 8-9. See this article for more detail https://sunlightfoundation.com/blog/2012/05/21/grade-level-congress/

For the Flesch-Kincaid Reading Ease, we try to keep the score between 60.0-70.0 because that is the range for 8th-9th grade reading level. See https://en.wikipedia.org/wiki/Flesch%E2%80%93Kincaid_readability_tests#Flesch_Reading_Ease for details.

##Prioritization
###How we are defining it
We defined prioritization depending on the distribution of high priority, medium, and low priority requirements. The closer the counts for high, medium, and low requirements are to each other, the better our requirements are prioritized.

###How we are measuring it
We're measuring prioritization with the following formula:
T = total # of requirements

Prioritization = (T - [|T/3 - # of high| + |T/3 - # of medium| + |T/3 - # of low|]) / T

###How we are using it
We want to get prioritization as close to 1.00 (or 100%) as possible as this occurs when the requirements are evenly balanced (the # of high = # of medium = # of low). We believe keeping prioritization of at least 80% represents a well balanced set of priorities.


##Testability
###How we are defining it
We first look at all our requirements and see which ones are testable. A testable requirement has some aspect that can be quantified.

###How we are measuring it
We have a percentage from the the number of testable requirements over the total requirements. 
Testability score = (# of testable / # of total requirements) * 100

###How we are using it
We are using the score to determine when we need to break requirements into smaller testable pieces. We believe maintaining a Testability score of 80% or greater is good enough for a small project. So, whenever the Testability score is below 80% we must break some requirements down.