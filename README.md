# Frontend Mentor - E-commerce product page solution

This is a solution to the [E-commerce product page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/ecommerce-product-page-UPsZ9MJp6). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

- View the optimal layout for the site depending on their device's screen size
- See hover states for all interactive elements on the page
- Open a lightbox gallery by clicking on the large product image
- Switch the large product image by clicking on the small thumbnail images
- Add items to the cart
- View the cart and remove items from it

### Screenshot

#### Desktop

![Desktop layout](./screenshot-desktop.jpg)

#### Cart

![Cart dropdown with two items](./screenshot-cart.jpg)

#### Lightbox gallery

![Lightbox gallery](./screenshot-lightbox.jpg)

#### Mobile

<img src="./screenshot-mobile.jpg" alt="Mobile layout" width="300">

### Links

- Solution URL: [GitHub repository](https://github.com/Bisman141/e-commerce-product-page)
- Live Site URL: [Live site](https://bisman141.github.io/e-commerce-product-page/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- Vanilla JavaScript
- Native `<dialog>` element for the lightbox and mobile menu

### What I learned

The native `<dialog>` element handles the lightbox overlay and closes with the Escape key:

```js
$('#openLightbox').addEventListener('click', () => {
  if (desktop.matches) lightbox.showModal();
});
```

The remainder operator lets the gallery loop from the last image back to the first:

```js
current = (index + TOTAL) % TOTAL;
```

### Continued development

- Matching spacing and font sizes more closely to the design
- Keeping the cart after a page reload
- Practising accessibility with screen readers

### AI Collaboration

I used Claude to write the HTML, CSS and JavaScript for this solution and to draft this README.

## Author

- GitHub - [@Bisman141](https://github.com/Bisman141)
