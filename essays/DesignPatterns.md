---
layout: essay
type: essay
title: "Beauty of Software Design"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
  - Computer Science
  - Essays
---

<img width="400px" class="rounded float-start pe-4" src="../img/software.png">

## Building Better Software, One Pattern at a Time

  Imagine constructing a building without a blueprint. Although it might be possible to construct a building from scratch without following any established design, doing so would likely introduce unnecessary complications. Architects do not reinvent the design of every staircase, doorway, or wheelchair ramp whenever they construct a new building. Instead, they rely on established designs that have proven to be effective in previous projects. Software engineering follows a similar principle through the use of design patterns.

  Design patterns are reusable solutions to commonly occurring problems in software development. Rather than providing developers with an exact piece of code to copy, design patterns provide a general structure that can be adapted to the needs of a particular application. Design patterns are traditionally divided into three categories: creational, structural, and behavioral patterns. Creational patterns focus on how objects are created, structural patterns focus on how different parts of a system are organized, and behavioral patterns focus on how different parts communicate and interact with one another. Throughout the development of my final project, Rate My Accessibility, I encountered several examples of these principles in practice.
  
## Putting the Pieces Together

  Rate My Accessibility is a web application designed to help students locate and rate accessibility features across the University of Hawaiʻi campus. These features include elevators, wheelchair ramps, and accessible parking spaces. In developing the application, my team and I used React and Next.js to create a website consisting of several interconnected components.

  One design approach that is particularly apparent in our project is the component composition pattern. Rather than creating an entire webpage within a single file, we divided the website into smaller components, such as the navigation bar, landing page sections, footers, and quick links. Each component serves a particular purpose and can be incorporated into a larger webpage.

  This approach is similar to constructing a building using individual sections. If a doorway needs to be replaced, there should be no reason to reconstruct the entire building. Similarly, if I want to change the appearance of our navigation bar, I can modify its respective component without having to individually update every page that uses it. Component composition also makes collaborating with other developers easier because different members of a team can work on separate components without constantly modifying the same files.
  
## Responding to Change
  
  Another example of a design pattern within our project is the Observer pattern. The Observer pattern allows different parts of a system to respond to events or changes without requiring those parts to be tightly connected.

  One feature I worked on was making our navigation bar transparent when the user was at the top of the webpage and changing its appearance as the user scrolled down. To accomplish this, I implemented an event listener that observes scrolling events and updates the state of the navigation bar accordingly.

A portion of this implementation is shown below:
```tsx
const [scrolled, setScrolled] = useState(false);

useEffect(() => {
  const handleScroll = () => {
    setScrolled(window.scrollY > 20);
  };

  handleScroll();

  window.addEventListener('scroll', handleScroll, {
    passive: true,
  });

  return () => {
    window.removeEventListener('scroll', handleScroll);
  };
}, []);
```
  Whenever the user scrolls, the browser notifies the registered event listener, allowing the navigation bar to respond accordingly. This demonstrates the principles of the Observer pattern through JavaScript's event system.

  I found this example particularly interesting because it demonstrated how a relatively simple visual feature could incorporate a much broader software engineering concept. Design patterns are not necessarily reserved for large or complicated systems. They can be found in many of the smaller features that collectively make an application more interactive.

## Keeping Complexity Behind the Scenes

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

ChatGPT was used to assist with drafting, organizing, and refining this essay, as well as identifying and explaining design patterns reflected in the Rate My Accessibility project.
