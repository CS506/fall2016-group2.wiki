* [Understandability](#understandability)
* [Prioritization](#prioritization)
* [Testability](#testability)


##Understandability
###How we are defining it
We define understandability as the amount of education needed for someone to grasp what our app does.

###How we are measuring it
We measure understandability in requirements with two separate scores. The first, is the "Average Grade Score" that shows the amount of education necessary to read the requirements. The second score is, "Flesch-Kincaid Reading Ease" which indicates how difficult a sentence or passage is to understand.

###How we are using it
If our Average Grade Score is lower than grade 8, then the requirements understandability is sufficient. We try to maintain this level because the average reading level of Americans is grade 8-9. See this article for more detail https://sunlightfoundation.com/blog/2012/05/21/grade-level-congress/

For the Flesch-Kincaid Reading Ease, we try to keep the score between 60.0-70.0 because that is the range for 8th-9th grade reading level. See this article for details. https://en.wikipedia.org/wiki/Flesch%E2%80%93Kincaid_readability_tests#Flesch_Reading_Ease

##Prioritization
###How we are defining it
We define prioritization depending on a distribution of high priority, medium, and low priority requirements. Requirements that are essential for the project to be complete are high priority, desired features tend to be medium priority, optional features are low priority.

###How we are measuring it
We're measuring prioritization with the following formula:
T = total # of requirements

Prioritization = (T - [|T/3 - # of high| + |T/3 - # of medium| + |T/3 - # of low|]) / T

###How we are using it
We want to keep a prioritization score of 80% or greater. Many believe that 20% of the requirements are responsible for most of the benefits in an application. Assuming that the requirements were properly classified with priorities, these 20% requirements should be those labeled as high priority (Page 301 in Braude & Bernstein textbook). This 20% is achieved with a prioritization score of 80% or greater.


##Testability
###How we are defining it
We see testability as a number to show how much effort will be needed to test the system. We say a requirement is testable if it has some real number associated with it. This number should express how a requirement is quantified to some degree.

See https://en.wikipedia.org/wiki/Software_testability for more detail.

###How we are measuring it
We have a percentage from the the number of testable requirements over the total requirements. 
Testability score = (# of testable / # of total requirements) * 100

###How we are using it
We are using the score to determine when we need to break requirements into smaller testable requirements because the smaller something is, the easier (less effort) it will be to test. We believe maintaining a Testability score of 80% or greater is good enough for a small project and depicts how much effort is needed for testing. So, whenever the Testability score is below 80% we must break some requirements down.