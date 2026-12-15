# SlugBook: a campus community app

SlugBook was my UC Santa Cruz web-development mini-project. I wanted a simple place for students to find groups, join conversations, and keep track of posts across phone and desktop screens.

## How it worked

A React and Material UI frontend talked to a Node.js and Express API backed by PostgreSQL. OpenAPI documented the API contract. The app supported a feed, groups, and common interactions such as commenting on or saving a post.

I worked on sign-out and its test and iterated on the API schema. Sign-out is easy to describe as one button, but the behavior matters on both sides: the interface has to leave its signed-in state, and the API has to respect the authentication boundary. That made it a useful feature to test rather than judge by the screen alone.

## What I verified

The final local audit recorded **106 passing tests** and **13 of 13 supplemental scenarios passing** in the course environment. Those are historical test results, not a current build or an official grade.

This is a case study, not a runnable repository. It contains no course code, assignment materials, test fixtures, or screenshots.
