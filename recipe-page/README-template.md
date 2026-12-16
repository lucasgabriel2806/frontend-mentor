# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### Screenshot

![](./../assets/recipe-page.png)



### Links

- Solution URL: [Click here](https://www.frontendmentor.io/solutions/responsive-page-using-max-width-and-media-rule-q-gDTCYnCH)
- Live Site URL: [Click here](https://lucasgabriel2806.github.io/frontend-mentor/recipe-page/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox

### What I learned

I learned how to style a table with underlines.
```css
section.nutrition table tr {
  border-bottom: 1px solid var(--stone-150);
}

section.nutrition table tr:last-child {
  border: none;
}
```
<br> 

I learned that fixed units (px) are best used for text, while relative units (em and rem) are better suited for sizing—such as for div elements, image dimensions, responsiveness, etc.


```css
section.preparation-time {
  background-color: var(--rose-50);      
  font-family: var(--font-outfit);
  padding: 1.875rem;
  border-radius: 0.75rem;
  margin-bottom: 1.875rem;
}
```

### AI Collaboration

I used Claude to convert measurements from px to rem, and also had it explain how to style the table with an underline.

## Author

- Github - [Lucas Gabriel de Paula Pinto](https://github.com/lucasgabriel2806)
- Frontend Mentor - [@lucasgabriel2806](https://www.frontendmentor.io/profile/lucasgabriel2806)
- Instagram - [@lucasgabriel.2006](https://www.instagram.com/lucasgabriel.2006/)
