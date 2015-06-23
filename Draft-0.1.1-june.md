# fradget

## Basic usage

### Create simple widget

```html
<!-- index.html -->
<body>
  <div data-fg="widget-name">
    <h1></h1>
    <div class="content"></div>
  </div>
</body>
```

```javascript
var widget = new Fg('widget-name', {
  data: {
    'h1': 'My Title',
    'div.content': 'Lorem hipsum...'
  }
});
```

```html
<!-- generated output -->
<body>
  <div>
    <h1>My Title</h1>
    <div class="content">Lorem hipsum...</div>
  </div>
</body>
```

### Same widget in different places

```javascript
document.body.appendChild(widget);
```

```html
<body>
  <div>
    <h1>My Title</h1>
    <div class="content">Lorem hipsum...</div>
  </div>
  <div>
    <h1>My Title</h1>
    <div class="content">Lorem hipsum...</div>
  </div>
</body>
```

### Data Bingings
```javascript

widget.data.h1 = 'New Title';
```
```html
<body>
  <div>
    <h1>New Title</h1>
    <div class="content">Lorem hipsum...</div>
  </div>
  <div>
    <h1>New Title</h1>
    <div class="content">Lorem hipsum...</div>
  </div>
</body>
```