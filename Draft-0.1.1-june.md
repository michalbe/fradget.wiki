# fradget

## Basic usage

```html
<!-- index.html -->
<body>
  <div data-f="widget">
    <h1></h1>
    <div class="content"></div>
  </div>
</body>
```

```javascript
var widget = new F('widget', {
  data: {
    'h1': 'My Title',
    'div.content': 'Lorem hipsum...'
  }
});
```

```html
<!-- generated output -->
<body>
  <div class="container">
    <h1>My Title</h1>
    <div>Lorem hipsum...</div>
  </div>
</body>
```