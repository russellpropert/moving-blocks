# Moving Blocks

**Live Demo:** [https://moving-blocks.vercel.app/](https://moving-blocks.vercel.app/)

## Description
Four colored blocks travel the screen in a rectangular pattern, easing in and out at each corner. The blocks share one `@keyframes` rule, each having its own `animation-delay` value, so they start in their respective corners of the pattern.

![Screenshot of the moving-blocks page.](https://d239iudnqz2nm2.cloudfront.net/github/moving-blocks/readme/moving-blocks-screenshot.png)

## Built With
- HTML
- CSS

## Technical Highlight
**Reuse of the @keyframes rule** – Since each block travels the same path, one animation is shared. Each block is given its own `animation-delay`. Blocks 2 to 4 get `--offset` values 1 to 3 and block 1 gets a default of 0. The offsets are used to multiply the value of the `--duration` variable. The result is then divided by -4.

```css
animation-delay: calc(var(--duration) * var(--offset, 0) / -4);
```

Multiplying duration by the offset and dividing by -4 gives each of the blocks a negative quarter-cycle difference in their start times. The negative value ensures the blocks will start moving as soon as the page loads instead of being stacked on top of each other, waiting for the positive delay time.

## How to Run
Open the `index.html` file in a web browser. No server required.

## License
MIT. See [LICENSE](LICENSE).
