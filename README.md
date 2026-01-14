# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

  - [The challenge](#the-challenge)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)


### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size


### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)


### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- [React](https://reactjs.org/) - JS library
- [Styled Components](https://styled-components.com/) - For styles


### What I learned

In this project, I learned how to create a responsive four-card feature section using CSS Grid and Flexbox. I practiced implementing a mobile-first design approach and using CSS custom properties for consistent styling.

Here are some code snippets I'm proud of:

```html
<div class="container">
  <div class="cyon">
    <h2>Supervisor</h2>
    <p>Monitors activity to identify project roadblocks</p>
    <img src="./images/icon-supervisor.svg" alt="">
  </div>
  <!-- Other cards -->
</div>
```

```css
@media (min-width: 769px) {
  .container {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-rows: auto auto;
    gap: 20px;
  }
}
```

### Continued development

In future projects, I want to continue improving my skills in CSS Grid and Flexbox for complex layouts. I also plan to explore more advanced CSS techniques like animations and transitions to enhance user experience.

### Useful resources

- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/) - This comprehensive guide helped me understand CSS Grid layout for the desktop version.
- [Flexbox Froggy](https://flexboxfroggy.com/) - A fun game that reinforced my understanding of Flexbox properties.
- [Frontend Mentor](https://www.frontendmentor.io/) - The platform that provided this challenge and helped improve my coding skills.

## Author

- Website - [Add your name here](https://www.your-site.com)
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- Twitter - [@yourusername](https://www.twitter.com/yourusername)

**Note: Delete this note and add/remove/edit lines above based on what links you'd like to share.**

## Acknowledgments

Thanks to Frontend Mentor for providing this challenge and to the community for inspiration and feedback.
