# High-fidelity prototype
Ever since the mid-fidelity prototype was done we've continued to work on the project. We enhanced the flashcard sorting order by applying ILP Optimization from our previous milestone. Then, to further improve the application we've designed 2 different iterations of the same UI element and A/B tested it. There were some problems with AI integration and browser caching, but in the end it worked out.

## Interaction Flow
The first thing you see when you start our prototype is a nice "welcome" page with the login window as well as a short demonstration of the prototype's main features.
![Login Window](/assets/ms4/loginscreen.png)
![Study Modes](/assets/ms4/studymodes.png)
After you log in, you are met with 2 main options: 
- Open the asset manager to upload scripts, exercises, solutions and slides
- Open the subject list, choose a subject and get right into studying
![Welcome Page](/assets/ms4/welcomepage.png)
When you navigate to one of the subjects, you will be sent to a tech tree overview of it. Or, if you haven't generated it yet, you will see an empty page and a button to change that. The generation will only properly work if you have uploaded and associated a script for the subject or something similar.
![Tech Tree](/assets/ms4/techtree.png)
You can then Select a Subtopic (a Node in the Techtree) and start a new chat or open an existing one in one of the 3 study modes. Here is a quick overview of what each study mode is intended for and what functionality it has:
![Professor Mode](/assets/ms4/professor.png)
Professor mode is intended for learning new things with the help of the AI agent and the script. The agent will periodically make sure that you are closely studying the topic by asking you relevant questions that test whether you are still keeping up with its explanation. There are also conveniently placed shortcut buttons to quicken your interaction.
![Student Mode](/assets/ms4/student.png)
Student mode allows you to repeat the things you have learned with the professor mode by generating flashcards based on them. If you can't answer correctly, you have the opportunity to discuss the content of the flashcard with an AI agent to make sure that you understand why your answer was wrong and what the right answer was, before you proceed to the next flashcard.
![Detective Mode](/assets/ms4/detective.png)
Detective mode is made for solving exercises. You should try and solve them yourself and can use the AI to correct you solutions. If you're unsure on how to proceed, you can always ask the AI agent for a hint (which can also be done by a built-in button), explanation of a specific concept, etc. There is also the "source only" toggle, which makes it so that all the answers from the AI are purely based on the materials you uploaded and linked to the subject. Very useful if you don't want the agent to make assumptions based on what it was trained on.

When a new week comes and you get new slides, and maybe an updated script, you can add those new materials and update the tech tree to be up-to-date with the materials. And then the loop goes on: you study new things with the professor, solve exercises with the detective, and repeat known things with the student. 
That's how StudyPhoenix works.
![StudyPhoenix.exe](/assets/ms4/thatshowstudyphoenixworks.jpg)

## What worked well
In the end, our the vast majority of our features worked as intended, even if there were some bugs and edge cases here and there. A/B testing worked somewhat well and confirmed our hypothesis about which user interface is better. 

## What could be improved / What didn't work / What we would do differently
Our biggest issue was that we put too much work and effort into the overcomplicated implementation of our project, and not the actual HCI related topics. We ended up spending too much time fixing countless bugs, which could have been avoided if we chose to make the app more of a prototype and less of a finished product. Furthermore, we chose quantity over quality in the sense that we have a lot of features, but also a lot of bugs and unfinished stuff.
Another problem that should be addressed is that we ended up expecting too much of users in the A/B study. Many testers were confused because of the sparse explanations. We made too many assumptions about the users' prior knowledge and skills when it comes to interaction with computer interfaces. Despite this, our study results turned out to be quite insightful. We also did everything to ensure little to no bias in the study. Some critical bugs (fortunately, now fixed) has skewed some results, but since it affected both versions, It did not have a very big impact on the data (But still, we would have liked to avoid that).
We struggled quite a bit with work distribution, some members of the team wanted to get things done quickly, whereas others took a more relaxed approach, and underestimated the amount of work that is required to complete a project due to a lack of much prior experience in working on (group)-projects.

## What Questions remain about User Studies and Hi-Fi Prototypes
Nailing task descriptions is very challenging, because for one, we want to keep them as brief as possible, such that users actually read them, but also detailed enough for them to understand them.
It would have thus been nice if there had been (parts of) a lecture that covered writing instructions, because the success of an experiment hinges on getting it right.
Furthermore, what data to track in a user study is not always straight forward either. We opted for the "more = better" approach and logged a LOT of parameters, including mouse movement.

## How User Centered Design affected our Result
It is difficult to exactly measure wether User Centered Design had a positive influence or not, as we don't know how our project would have turned out without it. However, we speculate, that it was indeed a good paradigm to follow for our purposes. In the first low-fidelity prototype we had expected something completely different from what turned out to be what the users wanted. However, our A/B testing hypothesis turned out to be true. We have found User Centered Design to be like a good sanity check that keeps us from derailing and making something that no one actually needs.

## Real World Application of what we have learned
We have gained a lot of useful experience while working on this project, both when it comes to web development as well as the more social competences, such as surveys, interviews, A/B tests, and the psychology behind the user. There is no doubt that this experience will be useful to every single one of us in our future projects.
Furthermore, for those of us that have not previously worked on a larger (group) project, this was a good learning experience as to what *not* to do in a group project and also, in many instances, what *to do*.

## Limitations of the User Centered Design Workflow
As we have learned, and as it was proven in our case, sometimes the users don't know what they actually want. Our needfinding process yielded some very general results, that leave much room for open interpretation, with user needs being things like efficiency, convenience, ease of interaction, and so on. Of course, these aren't very specific and clear needs, so we had to try and interpret them and derive an implmentation for them, which wasn't easy. 
Also, on a more personal note, we think that in some cases it is the user that has to change their ways and habits to fit the system, instead of the system being shaped to fit the user. The reason for that is the diversity of the human species. People can have very different views on how things should be structured, organized, interpreted, handled, etc. Thus, there is no system to perfectly fit everyone's needs. So if the users were more open-minded to trying out new approaches of interaction, It would be much easier to reach a system that makes everyone happy. After all, the best scenario would be a highly configurable system located at an average that satisfies most people's needs and the users who slightly tweak their ways and make small configurations in order to fit the system and make the system fit them.
