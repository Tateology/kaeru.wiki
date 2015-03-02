This page serves to collect requirements and goals of the project.

## Overall

We are aiming to create an educational website that teaches people how to program by programmatically creating a website.
They should be able to do this just using a (reasonably modern) browser, on any computer (which means no locally saved data except maybe cookies for session handling).

## Back end
The back end is the part of the program that runs on the server.
For our project, there are two big separate parts of it, explained below.

### Administrative Back End
This part of the project serves the actual website.
It keeps track of user accounts, their programs, their progress in an eventual lesson plan, etc.

### User-Program Back End
This part of the project stores and serves the data of our user's programs.
Users need to have some (programmatic) way of specifying a data model for their programs, and then use http requests to store and retrieve that data.

## Front End - UI/UX Design
The big design question here is how to get a UI for learning how to program that is both simple, engaging and powerful enough.
Aside from the general website forms and the IDE, the big technical question here (which is very intertwined with the backend) is about workflow: can the user watch the website change as they type in changes to their program, or is it rather a "change and hit compile"-model? 
Are the editor and the website in different tabs? 
If so, how do we keep up the link between them?

### APIs, Libraries
For the moment, assume that our users are writing their websites using a subset of JavaScript. 
What would that subset look like?
What limitations do we need to impose to prevent people from using our site to spread malicious code?
What limitations do we need to prevent people from shooting themselves in the foot?
How should the interaction with the data backend work?

## Education
The idea is to start beginners off with writing small programs that are integrated into bigger code.
How would that look like?
How would a potential lesson plan look like, along which examples, programming language features and IDE complexity evolve?

## Quality Assurance
The above components should be thoroughly tested. 
Example testing areas are unit tests for back end and API functionality, and UI tests for the front end.