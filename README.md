# Frontend Mentor - QR code component

This is my solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### Screenshot

![](./images/screenshot.png)

### Links

- [Solution URL](https://github.com/Drack0r/Frontend_Mentor-QR_code_component)
- [Live Site URL](https://drack0r.github.io/Frontend_Mentor-QR_code_component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Desktop-first workflow

### What I learned

Through this QR code component challenge, I reinforced several key frontend development concepts:

#### CSS Custom Properties (Variables)

I organized my styles using CSS custom properties to maintain consistency and make the code more maintainable:

```css
:root {
  --font-family-primary: "Outfit", sans-serif;
  --slate-300: #d5e1ef;
  --slate-500: #68778d;
  --spacing-md: 24px;
  --box-shadow-primary: 0 25px 25px rgba(0, 0, 0, 0.0477);
}
```

#### Semantic HTML Structure

I used semantic HTML elements like `<main>`, `<article>`, and proper heading hierarchy to improve accessibility and SEO.

#### Flexbox for Centering

I applied flexbox to center the card both horizontally and vertically:

```css
.container {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: calc(100vh - 40px);
}
```

#### Responsive Design Considerations

I implemented a media query to handle edge cases with smaller viewport heights:

```css
@media screen and (max-height: 555px) {
  .container {
    padding-bottom: 10px;
  }
}
```

#### Box Shadow and Border Radius

I learned to apply subtle shadows and rounded corners to create a modern, card-like appearance that matches the design specifications.

### Continued development

In future projects, I want to focus on several areas to further improve my frontend development skills:

#### CSS Grid Layout

While I used Flexbox effectively for this project, I want to explore CSS Grid more deeply for complex layouts and understand when to use Grid vs Flexbox for different design patterns.

#### Advanced Responsive Design

I implemented basic responsive considerations, but I'd like to dive deeper into:

- Container queries for component-based responsive design
- Advanced media query strategies
- Fluid typography and spacing systems

#### Accessibility Improvements

Although I used semantic HTML, I want to enhance my knowledge of:

- ARIA attributes for better screen reader support
- Focus management and keyboard navigation
- Color contrast optimization
- Alternative text best practices for images

#### CSS Architecture and Methodology

I organized my CSS with custom properties, but I want to explore:

- BEM methodology for larger projects
- CSS-in-JS solutions
- Component-driven CSS architecture
- CSS logical properties for better internationalization

#### Performance Optimization

Areas I'd like to explore include:

- Critical CSS extraction
- Image optimization techniques
- Font loading strategies
- CSS and HTML minification

These concepts will help me build more robust, accessible, and maintainable web components in future challenges.

### Useful resources

- [CSS Custom Properties (MDN)](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) - This comprehensive guide helped me understand how to effectively organize and use CSS variables for maintainable styling.

- [A Complete Guide to Flexbox (CSS-Tricks)](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - An excellent visual reference for flexbox properties. The centering techniques were particularly useful for positioning the QR card.

- [Google Fonts](https://fonts.google.com/specimen/Outfit) - The Outfit font family documentation helped me implement proper font loading and weights for the project typography.

- [Box Shadow Generator (CSS-Tricks)](https://css-tricks.com/almanac/properties/b/box-shadow/) - This resource helped me understand box-shadow values and create the subtle shadow effect that matches the design specifications.

- [CSS Reset vs Normalize](https://elad2412.github.io/the-new-css-reset/) - Understanding different approaches to CSS resets helped me choose the right base styles for cross-browser consistency.

- [Semantic HTML Guide (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTML/Element) - This reference was invaluable for choosing appropriate semantic elements like `<main>` and `<article>` to improve accessibility.

## Author

- GitHub: [Drack0r](https://github.com/Drack0r)
- Frontend Mentor: [Drack0r](https://www.frontendmentor.io/profile/Drack0r)

## Acknowledgments

Special thanks to the Frontend Mentor community for providing this well-structured challenge that helped me practice fundamental CSS concepts in a practical context.

I also want to acknowledge the excellent documentation and resources from MDN Web Docs and CSS-Tricks, which were instrumental in understanding CSS custom properties, flexbox centering techniques, and semantic HTML best practices.

The design specifications provided by Frontend Mentor were clear and detailed, making it easier to focus on the implementation rather than design decisions, which was perfect for reinforcing my CSS skills.
