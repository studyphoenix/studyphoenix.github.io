# UI Optimization

We have decided to focus on one of our three modes for the optimization, settling on the Student Mode with its flashcards. 
Realizing that choosing suitable flashcards to learn is in no way trivial, we had the objective to optimize this. 
For us, it was important to optimize the retention of the flashcards but still give the user a good diversity of subtopics, but guaranteeing both isn't always possible,
as having only one subtopic with flashcards that need to be revised will inherently eliminate diversity
and always having a fair diversity typically negatively influences retention.
Thus, we chose an optimization that in ideal situations grants both 
but will ultimately favor retention above diversity. (Detailed information about our optimization can be found [here](https://github.com/studyphoenix/ui-optimization))

We captured this optimization model as an Integer Linear Programing model in Python 
with the ILP solver Gurobi. (ILP model with Gurobi can be seen [here](https://github.com/studyphoenix/ui-optimization))

For our final design we had to add a score system for every flashcard to monitor its importance for the user. 
The importance changes with every answer to the flashcard and also updates when the flashcard wasn't chosen for many rounds. 
This is not directly a part of the ILP but still essential to give an optimal solution to our problem. 
