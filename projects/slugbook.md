# SlugBook: a campus community app

SlugBook was a full-stack project I worked on. I wanted a simple place for students to find groups, join conversations, and keep track of posts across phone and desktop screens.

## How it worked

A React and Material UI frontend talked to a Node.js and Express API backed by PostgreSQL. OpenAPI documented the API contract. The app supported a feed, groups, and common interactions such as commenting on or saving a post.

I worked on sign-out and its test and iterated on the API schema. Sign-out is easy to describe as one button, but the behavior matters on both sides: the interface has to leave its signed-in state, and the API has to respect the authentication boundary. That made it a useful feature to test rather than judge by the screen alone.

## What I verified

The final local audit recorded **106 passing tests** and **13 of 13 supplemental scenarios passing** for the original implementation. Those are historical results, not results for the standalone version.

This write-up covers the original design and my contributions. The standalone demo uses its own implementation and sample data.
