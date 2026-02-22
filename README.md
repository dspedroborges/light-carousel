# @light-carousel.js

This is literally just a carousel. All you gotta do is add the `carousel` attribute to your container element with the desired configuration. That's it.

## Installation

```html
<script src="light-carousel.min.js"></script>
```

## Size

- **minified:** ~2.5KB
- **compressed (tar.gz):** ~1KB

That's it. That's the whole library.

## Quick Start

```html
<div carousel="3;auto=3000;bullets-carets">
  <div>Slide 1</div>
  <div>Slide 2</div>
  <div>Slide 3</div>
  <div>Slide 4</div>
  <div>Slide 5</div>
</div>

<script src="light-carousel.min.js"></script>
```

## Configuration

The `carousel` attribute accepts a semicolon-separated configuration:

```
carousel="visible;auto=delay;controls"
```

| Part | Description | Example |
|------|-------------|---------|
| `visible` | Number of visible items on desktop | `1`, `3`, `4` |
| `auto` | Autoplay interval in milliseconds | `auto=2000` |
| `controls` | Navigation style | `bullets`, `carets`, `bullets-carets` |

### Examples

```html
<!-- Basic carousel, 1 item visible -->
<div carousel="1">
  <div>Slide 1</div>
  <div>Slide 2</div>
  <div>Slide 3</div>
</div>

<!-- 3 items visible, autoplay every 2 seconds -->
<div carousel="3;auto=2000">
  <div>Slide 1</div>
  <div>Slide 2</div>
  <div>Slide 3</div>
  <div>Slide 4</div>
  <div>Slide 5</div>
  <div>Slide 6</div>
</div>

<!-- With bullet navigation -->
<div carousel="3;bullets">
  <!-- slides -->
</div>

<!-- With arrow navigation -->
<div carousel="3;carets">
  <!-- slides -->
</div>

<!-- With both bullets and arrows -->
<div carousel="3;bullets-carets">
  <!-- slides -->
</div>

<!-- Full configuration -->
<div carousel="4;auto=2000;bullets-carets">
  <!-- slides -->
</div>
```

---

## Responsive Behavior

- **Desktop:** Shows the configured number of visible items
- **Mobile (<=768px):** Always shows 1 item regardless of configuration

---

## Styling

The library applies minimal inline styles. You can override them with your own CSS:

```css
[carousel] {
  /* your container styles */
}

[carousel] [style*="background"] {
  /* slide styles */
}
```

---

## Complete Examples

### Basic Carousel

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    * { box-sizing: border-box }
    [carousel] {
      max-width: 900px;
      margin: 0 auto;
    }
    [carousel] > div {
      height: 300px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 48px;
      color: white;
    }
  </style>
</head>
<body>
  <div carousel="3;auto=2000;bullets-carets">
    <div style="background:#ff6b6b;">1</div>
    <div style="background:#4ecdc4;">2</div>
    <div style="background:#1a535c;">3</div>
    <div style="background:#ffa600;">4</div>
    <div style="background:#6a4c93;">5</div>
  </div>

  <script src="light-carousel.min.js"></script>
</body>
</html>
```

### Product Gallery

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    * { box-sizing: border-box }
    .product-carousel {
      max-width: 1000px;
      margin: 0 auto;
    }
    .product-carousel > div {
      height: 250px;
      background: #f5f5f5;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
    }
    .product-carousel img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }
  </style>
</head>
<body>
  <div class="product-carousel" carousel="4;auto=3000;bullets-carets">
    <div><img src="product1.jpg" alt="Product 1"></div>
    <div><img src="product2.jpg" alt="Product 2"></div>
    <div><img src="product3.jpg" alt="Product 3"></div>
    <div><img src="product4.jpg" alt="Product 4"></div>
    <div><img src="product5.jpg" alt="Product 5"></div>
    <div><img src="product6.jpg" alt="Product 6"></div>
  </div>

  <script src="light-carousel.min.js"></script>
</body>
</html>
```

### Testimonials

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    * { box-sizing: border-box; }

    .testimonials {
      width: 800px;
      margin: 0 auto;
      box-shadow: 0 4px 8px 0 rgba(0, 0, 0, 0.2);
      padding: 10px;
    }
    .testimonial {
      background: white;
      text-align: center;
      display: flex;
      justify-content: center;
      flex-direction: column;
      align-items: center;
      padding: 50px;
    }

    .testimonial h3 {
      margin: 0 0 25px;
    }
    .testimonial p {
      color: #666;
      font-style: italic;
    }
  </style>
</head>
<body>
  <div class="testimonials" carousel="1;auto=5000;bullets-carets">
    <div class="testimonial">
      <h3>Great Product!</h3>
      <p>"This changed my life. Highly recommended!"</p>
    </div>
    <div class="testimonial">
      <h3>Amazing Service</h3>
      <p>"The best experience I've ever had."</p>
    </div>
    <div class="testimonial">
      <h3>Worth Every Penny</h3>
      <p>"Simple, elegant, and effective."</p>
    </div>
  </div>

  <script src="light-carousel.min.js"></script>
</body>
</html>
```

---

## Browser Support

Chrome, Firefox, Safari, Edge - any modern browser with CSS transform and transition support.

## License

MIT
