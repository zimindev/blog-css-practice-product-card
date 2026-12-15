# CSS Practice: A Product Card for an Online Store 🛍️

![CSS Practice: A Product Card for an Online Store](cover.png)

> A product card step by step: equal heights, a sale badge, image zoom on hover, old and new price, a fully clickable card.

📖 Read on the blog: [blog.zimin.dev/css-practice-product-card](https://blog.zimin.dev/css-practice-product-card/)

▶️ Live demo: [zimindev.github.io/blog-css-practice-product-card](https://zimindev.github.io/blog-css-practice-product-card/)

Hi, friends! A product card looks simple, but it has plenty of details: names of different length, a badge, a button that must stay at the bottom. Let's build one.

## HTML

```html
<div class="products">
  <article class="product">
    <span class="product__badge">-20%</span>
    <div class="product__image"><span>👟</span></div>
    <h3 class="product__title"><a href="#">Running shoes</a></h3>
    <p class="product__price"><del>$100</del> <strong>$80</strong></p>
    <button class="product__button" type="button">Add to cart</button>
  </article>

  <article class="product">
    <div class="product__image"><span>🎧</span></div>
    <h3 class="product__title"><a href="#">Wireless headphones with a very long product name</a></h3>
    <p class="product__price"><strong>$59</strong></p>
    <button class="product__button" type="button">Add to cart</button>
  </article>

  <article class="product">
    <div class="product__image"><span>🎒</span></div>
    <h3 class="product__title"><a href="#">City backpack</a></h3>
    <p class="product__price"><strong>$45</strong></p>
    <button class="product__button" type="button">Add to cart</button>
  </article>
</div>
```

## The grid and equal heights

Grid makes the cards in a row equal in height. Inside, the card is a flex column, and `margin-top: auto` pushes the price and the button to the bottom.

```css
.products {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.product {
  position: relative;
  display: flex;
  flex-direction: column;
  padding: 16px;
  color: #24292f;
  background: #fff;
  border-radius: 16px;
  transition: box-shadow 0.2s;
}

.product:hover { box-shadow: 0 12px 32px rgb(0 0 0 / 35%); }

.product__title { margin: 16px 0 8px; font-size: 1.05rem; }
.product__price { margin: auto 0 12px; }
.product__price del { color: #6e7781; }
.product__price strong { font-size: 1.3rem; }
```

## Image with a zoom

```css
.product__image {
  display: grid;
  place-items: center;
  aspect-ratio: 1;
  overflow: hidden; /* the zoom stays inside */
  font-size: 90px;
  background: #eef2f6;
  border-radius: 12px;
}

.product__image > * { transition: transform 0.3s; }
.product:hover .product__image > * { transform: scale(1.12); }
```

## Badge and button

```css
.product__badge {
  position: absolute;
  top: 24px;
  left: 24px;
  z-index: 1;
  padding: 4px 10px;
  font-weight: 700;
  color: #fff;
  background: #cf222e;
  border-radius: 20px;
}

.product__button {
  position: relative; /* above the stretched link */
  z-index: 1;
  padding: 12px;
  font: inherit;
  font-weight: 600;
  color: #fff;
  background: #1f6feb;
  border: 0;
  border-radius: 10px;
  cursor: pointer;
}

.product__button:hover { background: #1158c7; }
```

## The whole card is clickable

Do not wrap the card in a link: a button inside a link is invalid HTML. Stretch the link of the title over the card instead:

```css
.product__title a { color: inherit; text-decoration: none; }

.product__title a::after {
  content: "";
  position: absolute;
  inset: 0;
}
```

The button has a higher `z-index`, so it works separately. In a real shop replace the emoji with `<img>` and `object-fit: cover`.

## Code examples

The demo is in `index.html` and `style.css`. All snippets from the article as separate files:

- [01-html.html](examples/01-html.html)
- [02-the-grid-and-equal-heights.css](examples/02-the-grid-and-equal-heights.css)
- [03-image-with-a-zoom.css](examples/03-image-with-a-zoom.css)
- [04-badge-and-button.css](examples/04-badge-and-button.css)
- [05-the-whole-card-is-clickable.css](examples/05-the-whole-card-is-clickable.css)

---

Author: [Sasha Zimin](https://zimin.dev) · Blog: [blog.zimin.dev](https://blog.zimin.dev)
