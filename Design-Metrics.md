* [Sufficiency](#sufficiency)
* [Space Efficiency](#space-efficiency)
* [Understandability](#understandability)

##Sufficiency
###How we are defining it
We define Sufficiency as how many requirements are covered in the design documents.

###How we are measuring it
Every time a design document is created/modified, we as a team examine the document and record a count of the requirements that are met by the design document.

###How we are using it
Our goal is to have every requirement met across all design documents.

##Space Efficiency
###How we are defining it
We define space efficiency as the size of our database and models on disk.

###How we are measuring it
We are using MongoDB's statistics reporting to determine the size of the models on disk. These reports tell us how many bytes each entity in a model use. For example, in a model of users, the statistics will show how many bytes each user takes on disk.

###How we are using it
Given the small size of the project, it is difficult to have a threshold for space efficiency. However, we will aim to minimize the amount of memory needed for our database and database objects. 

##Understandability
###How we are defining it
Similar to how we defined this in the Requirements section, we see Understandability in design as how well humans know what our software does.

###How we are measuring it
We are measuring understandability in design by having each member of the team examine every design document when it is modified. Each member gives a % value indicating how well they think the design document describes our application. For each document we average the % value given. This will be the understandability score.

Understandability = (sum % value for that design / # of project members) * 100

This can also be extended to people outside of the team for fresh eyes.

###How we are using it
The hope is that every human can understand, so we set a relatively high minimum of 80% understandability for each document. If a document does not meet this level, then we must re-design the part of the system in question.