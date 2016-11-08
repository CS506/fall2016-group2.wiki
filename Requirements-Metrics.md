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
We defined prioritization depending on the distribution of high priority, medium, and low priority requirements where each priority has a weight associated with it.

###How we are measuring it
We're measuring prioritization with the following formula:
HP = Total # of High Priority Requirements
MP = Total # of Medium Priority Requirements
LP = Total # of Low Priority Requirements

The weight for HP is 1.0, weight for MP is 0.4, weight for LP is 0.1

Prioritization Score = [(HP*0.9) + (MP*0.4) + (LP*0.1)] / Total # of Requirements

The closer the score is to 0, means the requirements document has a higher LP.
The closer the score is to 0.5, means the requirements document has a higher MP.
The closer the score is to 1, means the requirements document has a higher HP.

This way to measure prioritization was inspired by Thillaikarasi Muthusamy and Seetharaman.K, PhD at Annamalai University.
See http://airccj.org/CSCP/vol4/csit42805.pdf for reference.

###How we are using it
We see that the weights for MP and LP are relatively close and the weight for HP is much farther from the other two. So, achieving a prioritization score between 0.5 and 1 means the requirements document has a good balance of high, medium, and low priority requirements.


##Testability
###How we are defining it
We first look at all our requirements and see which ones are testable. A testable requirement has some aspect that can be quantified.

###How we are measuring it
We have a percentage from the the number of testable requirements over the total requirements. 
Testability score = (# of testable / # of total requirements) * 100

###How we are using it
We are using the score to determine when we need to break requirements into smaller testable pieces.