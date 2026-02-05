# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:**
A flex container is the parent element that has display: flex applied to it, and it controls the layout of its children. Flex items are the direct children inside that container and are affected by Flexbox properties. You make an element a flex container by adding display: flex to its CSS.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:**
The main axis is the primary direction items are laid out in Flexbox, which is row by default, and the cross axis runs perpendicular to it. The justify-content property aligns items along the main axis, while align-items aligns items along the cross axis. Changing flex-direction changes which axis is considered the main axis.
## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:**
Flexbox is best used for one-dimensional layouts, either a row or a column, like a navigation bar or header. CSS Grid is better for two-dimensional layouts that need rows and columns, such as a product grid or gallery. For example, a header uses Flexbox, while a product listing page uses Grid.
## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.
The fr unit represents a fraction of the available space in a CSS Grid container. grid-template-columns: 1fr 2fr 1fr creates three columns where the middle column is twice as wide as the two side columns. This makes layouts flexible without using fixed widths.

**Your Answer:**

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:**
A media query allows you to apply CSS styles based on screen size or device characteristics. They are important for responsive web design because they help layouts adapt to different screen sizes. 

Example:
```css
@media (min-width: 768px) {
  .container {
    grid-template-columns: repeat(2, 1fr);
  }
}
```

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:**
Mobile-first design means designing for small screens first and then adding styles for larger screens using media queries. This approach improves performance and ensures content works well on all devices. It also makes layouts more scalable and easier to maintain.