---
layout: project
type: project
image: img/ICS314_FinalProject/ICS314_ProjectPic.png
title: "Rate My Accessibility"
date: 2026
published: true
labels:
  - Typescript
  - Next.js
  - PostgreSQL
  - Playwright
summary: "Our team created an accessibility feature rating application for the UH Manoa Community. "
---
[Try Rate My Accessibility](https://rate-my-accessibility-application.vercel.app/) <strong>·</strong> [Access the Source Code](https://github.com/Rate-My-Accessibility/Rate-My-Accessibility-Application) <strong>·</strong> [Read More About the Project](https://rate-my-accessibility.github.io/)

In all honesty, some of the elevators on campus definitely need a facelift. Not only are they not a pretty sight, but they could potentially be safety hazards. Our web application, [Rate My Accessibility](https://rate-my-accessibility-application.vercel.app/), is dedicated to shedding light on accessibility features on campus that are not widely known, poorly maintained, or could use some improvement.  


<div class="text-center p-4">
  <img width="500px" src="../img/ICS314_FinalProject/M3-1_LandingPage.png" >
</div>

Rate My Accessibility aims to address campus issues by providing an interactive accessibility rating map that allows students and faculty to locate, review, and rate accessibility features throughout the UH Manoa campus. Having a common place to share their experiences, users can help others identify reliable accessibility options while also highlighting areas that need improvement. I built this app alongside Nathan Leung, Maximo Vicente, Mace Mori, and Donovan Tapper for Software Engineering I (ICS 314) at UH Manoa. 

## My Contributions 

My main contributions to this project are what the users see and interact with on the application itself. This includes the landing page layout and theme, button designs, carousel motion, and most importantly, the feature filters for both the reviews and map page. Having working feature filters greatly increase a user's experience with the application and allows for easy lookup on our site with lots of data. 

## An Original Idea

For our first milestone, I designed the general landing page design for the application. It was a very rough mockup consisting of a basic navigation bar, single-colored background, striking white title, and a hand-drawn logo (which we eventually stuck with s/o Donovan!). I'm not exaggerating when I say it was very bare-bones. However, it was just the start, and my other teammates bore the brunt of the backend work developing the database and an email verification system. Our goal was to create this project from the bottom-up.

## Refining Our Application 

In the next milestone, I helped complete two important tasks: Creating feature filters on the feature listing page and map page. I used coding patterns taught throughout the course, such as implementing the .filter() and .findMany() Typescript methods to browse through all the seeded data. Users are able to refine their search by building, location, and specific accessibility feature. They are also allowed to clear all search filters. 

<div class="text-center p-4">
  <img width="500px" src="../img/ICS314_FinalProject/M3FeaturesPage.png" >
</div>

On top of these tasks, I also continued to update the UI of all the pages. With AI assistance, one of the most striking improvements to our page was the inclusion of component motion. Timed-scrolling carousels, color transitions, and other visual enhancements were created. One of my proudest contributions to this project was the color transition and design for the navigation bar. Whenever a user scrolls below a page, the navigation bar remains within view allowing users to conveniently click on links when they are ready. 

## Team Effort 

<strong>Documentation</strong>: Our entire team contributed to the documentation of our project progress using a dedicated github.io organization page. 

<strong>Deployment</strong>: We deployed our application via a Vercel cloud-based server. Deployment on this site was probably our team's biggest challenge because we were all unfamiliar with the platform.

<strong>Testing</strong>: Playwright testing was done by Nathan Leung. He made sure that our CI for our project was passing at all times. 

## Reflection 

Creating Rate My Accessibility gave me a lot of insight into the daily tasks of a software engineer. Getting involved with a team to put something together is both tedious and rewarding. I've realized that good communication is an integral part in getting something done. Throughout our project, there were a few times where we miscommunicated on the order of tasks needed to be done, which led to confusion. However, we resolved this by developing a more concrete and organized plan along with frequent check-ins on what our priorities for the project were. 

In terms of learning more about software engineering tools, I was exposed to Vercel deployment, Playwright testing, new react/next.js techniques, and more github shortcuts just to name a few. I also learned how to better use AI to my advantage. When drafting new ideas, learning about new design patterns, and fixing issues, AI was my go-to. 

Ultimately, building this application gave me newfound understanding about the intricaces of software development and implementation. Taking an idea and turning it into a working model that the public can use is definitely a great feeling. I'd like to thank my teammates for the great work they have done. Check out Rate My Accessibility!
  
