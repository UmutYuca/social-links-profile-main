# Frontend Mentor - Social links profile solution

This is my solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help improve front-end development skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [AI collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive social links profile featuring a profile picture, personal information and a list of social media links. The layout adapts to different screen sizes, with interactive hover and keyboard focus states for the links.

### The challenge

Users should be able to:

- View the profile layout on different screen sizes.
- See hover and focus states for all interactive elements.

### Screenshot

![Social links profile](./screenshot.jpg)

### Links

- Repository URL: [GitHub Repository](https://github.com/UmutYuca/social-links-profile-main)
- Live Site URL: [Live Demo](https://social-links-profile-main-mu-blue.vercel.app/)

## My process

I started by building the HTML structure and then moved on to styling the profile card with CSS. I followed a mobile-first approach and used a media query to adjust the card's spacing for larger screens.

### Built with

- Semantic HTML5 markup
- CSS custom properties for the color palette
- Flexbox for layout and alignment
- Mobile-first workflow
- CSS media queries
- Relative units (`rem`) for sizing and spacing
- CSS transitions for interactive states
- Google Fonts (Inter)

### What I learned

**Adding smooth transitions with CSS**

I learned how to use the `transition` property to create smoother visual changes when users interact with elements. In this project, I used it to smoothly change the background and text colors of the social links on hover and focus.

```css
.user-medias a {
  transition:
    background-color 0.3s ease,
    color 0.3s ease;
}
```

### What tripped me up

**Choosing responsive measurements.**

One of the challenges was deciding which measurements should change between mobile and desktop layouts. I compared the design references and experimented with font sizes, image dimensions, card width and spacing.

I realized that not every element needs to become larger on desktop. Some measurements can remain the same, while only the necessary properties are adjusted through media queries.

### Continued development

- Improve my understanding of responsive design and CSS layout techniques.
- Become more confident with spacing, typography and sizing decisions.
- Keep improving accessibility, especially keyboard navigation and focus states.
- Practice writing cleaner and more maintainable CSS.

### AI collaboration

I used ChatGPT as a learning and review partner during this project.

- I used the feedback to understand my mistakes and make adjustments rather than simply copying a complete solution.

## Author

- Frontend Mentor - [@UmutYuca](https://www.frontendmentor.io/profile/UmutYuca)
- GitHub - [@UmutYuca](https://github.com/UmutYuca)
