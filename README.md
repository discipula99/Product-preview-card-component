# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)


## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![](./assets/images/Screenshot-product-card-component.png)

### Links

- Solution URL: [Solution](https://your-solution-url.com)
- Live Site URL: [GitHub Pages](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow


### What I learned

#### CSS

```css
body {
  display: grid;
  place-content: center;
}
```

In this snippet it showed how 'place-content: center' is used to center the entire body, and another way to centralize an element. This tag is used as a shorthand for the properties of align-content and justify-content.

```css
.product-card {
  border-radius: 20px;
  overflow: hidden;
}
```
In this snipped the selector indicates how the element itself needs a border-radius but with the img and button element they cover the corner of it, so one way to resolve it is to write the overflow element set to 'hidden' and  everything that is out of the border of the element disappears.

```html
  <picture>
    <source srcset="assets/images/image-product-desktop.jpg" media="(min-width: 600px)">
    <img src="assets/images/image-product-mobile.jpg" alt="profume, brand CHANEL" class="product">
  </picture>
```
This is a picture element, used for the first time and I learned it is very practical when you have different size of image and based on the screen size a picture is chosen. i still need to learn about it but for now is useful


### Continued development

I would like to continue to do first a mobile workflow and then change to the other screen size.

## Author

- Frontend Mentor - [@discipula99](https://www.frontendmentor.io/profile/discipula99)





