* [Sufficiency](#sufficiency)
* [Space Efficiency](#space-efficiency)
* [Understandability](#understandability)

##Sufficiency
###How we are defining it
Sufficiency is defined as how many requirements are covered in the design documents.

###How we are measuring it
Every time a design document is created/modified, we as a team examine the document and record a count of the requirements that are met by the design document.

###How we are using it
Our goal is to have every requirement met by at least one of the design documents.

##Space Efficiency
###How we are defining it
The size our database and database objects on disk.

###How we are measuring it
We are using MongoDB's status reporting to determine the size of the database on disk.

###How we are using it
The largest part of our application will be the User and Post databases. We will strive to minimize the size of our database and database objects. We will balance this with performance.

##Understandability
###How we are defining it
Understandability is defined as how well humans comprehend our software product when examining our design document(s).

###How we are measuring it
We are measuring understandability by having each member of the team examine every design document when it is modified and recording the number of team members that say "yes, I understand this document" and the number that say "no, I do not understand this document and here is why."

so the score will be: score = (# that say yes / total # asked) * 100

This can also be extended to people outside of the team for fresh eyes.

###How we are using it
The hope is to have every human we encounter comprehend our software but have set a threshold of 80% understandability for each document (meaning only 1 of our team members doesn't understand a document).