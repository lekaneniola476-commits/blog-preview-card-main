# Frontend Mentor - Blog preview card solution

This is my solution to the BLOG PREVIEW CARD challenge on Frontend Mentor. This challenge helped me practice building responsive layouts using semantic HTML and CSS while improving my understanding of Flexbox and responsive design. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![screenshot](./screenshoot.png)

### Links

- Solution URL: [solution URL](https://github.com/lekaneniola476-commits/blog-preview-card-main)
- Live Site URL: [live site URL](https://lekaneniola476-commits.github.io/blog-preview-card-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- [Styled Components](https://styled-components.com/) - For styles

### What I learned
This project helped me better understand several important CSS concepts, including:

Parent and child relationships in CSS.
Using Flexbox to center elements horizontally and vertically.
The difference between padding and margin.
Making images responsive using width: 100%.
Using max-width to prevent components from becoming too large.
Creating reusable card layouts with border-radius and box-shadow.

One of the most important things I learned was that the parent container controls the layout of its child elements.

Example:
body{
    font-family:"Figtree", sans-serif;
    background-color: hsl(47, 88%, 63%);
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.card{
    background: hsl(0, 0%, 100%);
    border-radius:10px;
    border:1px solid hsl(0, 0%, 7%);
    width:100%;
    max-width:300px;
    margin: 50px;
    padding: 15px;
    box-shadow: 8px 8px 0px hsl(0,0%,7%);
}

### Continued development

I want to continue improving my skills in:

- CSS Grid
- Responsive layouts
- Media Queries
- Building more Frontend Mentor challenges

### AI Collaboration

i used chatgpt as a learning tool for this project.
How i use them:
- understand HTML structure
- learnt css concepts such as flexbox,padding,margin.

This helped me understand the concepts more deeply while still building the project myself.

## Author

- Website - [ENNY](https://lekaneniola476-commits.github.io/blog-preview-card-main/)
- Frontend Mentor - [@lekaneniola476-commits](https://www.frontendmentor.io/profile/lekaneniola476-commits)
- Twitter - [@rising476](https://x.com/rising476)

