---
layout: essay
type: essay
title: "The Use of AI"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
  - Computer Science
  - Essays
---

<img width="400px" class="rounded float-start pe-4" src="../img/Landingpage.png">

<h1>Introduction</h1>

## Artificial Intelligence: The Second Pair of Eyes For My Work

Artificial intelligence has become an increasingly important tool in education, especially in fields such as computer science and software engineering. As programming languages, frameworks, and development tools continue to evolve, AI provides students with an additional resource for understanding unfamiliar concepts and solving complex problems. However, while AI can make software development more efficient, it is important to understand the difference between using AI to learn and relying on AI to do the learning for you.

Throughout the course, the primary AI tool I used was ChatGPT. I used it for a variety of purposes, including debugging code, understanding software engineering concepts, improving technical essays, generating coding examples, and drafting my final project. Before taking this course, I primarily viewed AI as a tool for answering questions. However, throughout the semester, I began to see its potential as a collaborative programming tool that could provide suggestions, identify mistakes, and introduce me to alternative approaches.

<h1>Personal Experience with AI</h1>

## Experience Quizzes

For experience quizzes, I generally preferred to work through the course material independently before consulting AI. Since many of these exercises were designed to reinforce concepts through hands-on learning, I felt that immediately asking AI for an answer would defeat their purpose.

The benefitof completing these exercises independently was that I became more comfortable reading documentation and identifying solutions on my own. Although using AI could have saved time, working through the problems myself helped me develop a better understanding of the material and be prepared for in-class quizzes. 

## Practice Quizes

Again, I generally approached practice quizzes as an opportunity to evaluate my understanding of the course material. Rather than immediately consulting ChatGPT, I preferred to attempt the questions independently.

Practice quizzes are particularly valuable because they identify areas where I need additional studying. If AI were to provide the answers before I attempted the questions, it would become difficult to distinguish what I actually understood from what AI understood. However, I think AI can be particularly useful after completing a practice quiz by providing additional explanations or generating similar practice problems.
  
## Quizzes 
  
For graded quizzes, I again preferred to rely on my own knowledge and the resources permitted by the course. Since there was alot more pressure to do well on the quizzes since they were graded as all or nothing, I did check my work with AI after I had attempted the quiz myself first. Quizzes provide an opportunity to demonstrate my understanding of software engineering concepts, and relying on AI too much would make it difficult to accurately assess my progress. Although AI could potentially answer many of the questions, I believe that the ability to independently recall and apply programming concepts is an important skill that should not be replaced by AI.


## Essays

  A third design pattern reflected in our application is the Facade pattern. The purpose of this pattern is to provide a simpler interface for interacting with a more complicated system.

  In Rate My Accessibility, we use NextAuth to manage user authentication. Authentication involves several different processes, including managing sessions and determining whether a user is signed in. Instead of directly handling all of these processes within our navigation bar, we can retrieve the necessary session information using a hook.

```tsx
const { data: session, status } = useSession();

const currentUser = session?.user?.email;
const role = session?.user?.role;
```
  This interface allows us to determine which navigation options should be displayed depending on whether a user is signed in and what role they have. Although the underlying authentication system is considerably more complicated, our navigation bar only needs to interact with a simplified interface.

  NextAuth's session hook demonstrates the principle behind the Facade pattern by allowing developers to interact with authentication functionality without needing to understand every aspect of its internal implementation.

## More Than Just Writing Code

Before learning about design patterns, I primarily viewed programming as the process of finding solutions that worked. However, there is a significant difference between writing code that works and writing code that is easy to understand, maintain, and expand upon.

Reflecting on the development of Rate My Accessibility has allowed me to recognize that several design patterns were already present in our application, even when I was not consciously thinking about them. Component composition helped organize our website, the Observer pattern allowed our interface to respond to user interactions, and the principles of the Facade pattern simplified our interaction with authentication.

Moving forward, I believe that understanding design patterns will help me become a more effective software engineer. However, I also recognize that using a design pattern simply for the sake of using one can introduce unnecessary complexity. Much like constructing a building, the goal is not to incorporate as many architectural designs as possible, but to select the designs that best serve the people who will use and maintain it.

ChatGPT was used to assist with refining this essay, as well as identifying and explaining design patterns reflected in the Rate My Accessibility project.
