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

### HTML attributes

```html
<!-- index.html -->
<body>
  <div data-fg="widget-name">
    <input type="checkbox" class="agreed"></input>
  </div>
</body>
```

```javascript
var widget = new Fg('widget-name', {
  data: {
    'input[type=checkbox]': 'My Checkbox',
    'input|checked': false
  }
});
```

```html
<!-- generated output -->
<body>
  <div>
    <input type="checkbox" class="agreed" checked="false">My Checkbox</input>
  </div>
</body>
```

```javascript
// data binding with attributes
widget.data['input|checked'] = true;
```

```html
<!-- generated output -->
<body>
  <div>
    <h1>My Title</h1>
    <input type="checkbox" class="agreed" checked="true">My Checkbox</input>
  </div>
</body>
```