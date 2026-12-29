# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Frontend Mentor - Product preview card component solution](#frontend-mentor---product-preview-card-component-solution)
  - [Table of contents](#table-of-contents)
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

perfume preview card with description, price, and an "add to cart" button

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![Screenshot of the solution](./images/screenshot.png)

### Links

- Solution URL: [GitHub repository](https://github.com/kevinfern225-dot/5.-Componente-de-vista-previa-del-producto)
- Live Site URL: [Solution website](https://kevinfern225-dot.github.io/5.-Componente-de-vista-previa-del-producto/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

In this project I learned:

- Change images based on screen width.

```html
<picture class="product-image">
    <source media="(min-width: 768px)" srcset="./images/image-product-desktop.jpg">
    <img src="./images/image-product-mobile.jpg" alt="Bottle of Gabrielle Essence Eau De Parfum surrounded by green leaves">
</picture>
```

- How to implement buttons.

```html
<button type="button" class="btn-cart">
    <img src="./images/icon-cart.svg" alt="" aria-hidden="true">
    Add to Cart
</button>
```

- Clip content that extends outside a container.

```css
.product-card {
    overflow: hidden;
}
```

- How to arrange and position images within a container.

```css
.product-image img {
    object-fit: cover;
    object-position: center 90%;
}
```

- More about CSS Grid.

```css
.product-card {
    display: grid;
    grid-template-columns: 1fr 1fr;
    max-width: 600px;
}
```

### Continued development

For my future projects, I want to create more complex designs using CSS Flexbox, more about CSS Grid and responsive design using media queries, more about accesibility. Implement interactivity with JavaScript and other technologies.

### AI Collaboration

The artificial intelligence Gemini was used as a guide and tutor to address issues related to HTML semantic tags, accessibility techniques, responsive design using media queries, and error detection.

## Author

- GitHub - [kevinfern225-dot](https://github.com/kevinfern225-dot)
- Frontend Mentor - [@kevinfern225-dot](https://www.frontendmentor.io/profile/kevinfern225-dot)