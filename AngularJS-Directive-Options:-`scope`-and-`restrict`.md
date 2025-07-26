### 📘 AngularJS Directive Options: `scope` and `restrict`

---

### 🔹 `scope: { key: '@' }`

This defines an **isolated scope** for a directive with a **string binding** from the HTML attribute.

#### What `'@'` Means:
- One-way **string binding** from an HTML attribute to the directive’s scope.
- Commonly used for **passing in static text or interpolated values**.
- The value of the attribute becomes available in the directive’s isolated scope.

#### ✅ Example:

**Directive definition:**

```js
app.directive('myDirective', function() {
  return {
    scope: {
      label: '@'  // Binds to attribute 'label'
    },
    template: '<div>{{ label }}</div>'
  };
});
```

**HTML usage:**

```html
<my-directive label="Hello World"></my-directive>
<!-- Renders: <div>Hello World</div> -->
```

Or with interpolation:

```html
<my-directive label="{{someVar}}"></my-directive>
<!-- If someVar = "AngularJS", renders: <div>AngularJS</div> -->
```

#### Other scope binding types for reference:

| Symbol | Binding Type     | Description                            |
|--------|------------------|----------------------------------------|
| `'@'`  | String            | One-way string binding from attribute  |
| `'='`  | Two-way binding   | Two-way data binding                   |
| `'&'`  | Method binding    | Executes an expression (e.g. a function) |

---

### 🔹 `restrict: 'E'`

Defines **how** a directive can be used in HTML.

#### What `'E'` Means:
- The directive can **only be used as an HTML element** (custom tag).
- `'E'` stands for **Element**.

#### ✅ Example:

**Directive definition:**

```js
app.directive('myDirective', function() {
  return {
    restrict: 'E',
    template: '<div>Hello from myDirective!</div>'
  };
});
```

**HTML usage:**

```html
<my-directive></my-directive>
```

✔️ Valid usage (will render correctly)

#### ❌ Invalid usages (with `restrict: 'E'` only):

```html
<div my-directive></div>         <!-- Won’t work -->
<span class="my-directive"></span> <!-- Won’t work -->
```

#### Other `restrict` options:

| Value | Meaning   | Example Usage                      |
|--------|-----------|------------------------------------|
| `'E'`  | Element   | `<my-directive></my-directive>`    |
| `'A'`  | Attribute | `<div my-directive></div>`         |
| `'C'`  | Class     | `<div class="my-directive"></div>` |
| `'M'`  | Comment   | `<!-- directive: my-directive -->` |

You can **combine** options, like `'EA'`, to allow both element and attribute usage.

---

### 🧠 Summary

- `scope: { key: '@' }`: Binds an attribute value as a string into an isolated directive scope.
- `restrict: 'E'`: Allows the directive to be used **only as a custom HTML element**.

These are foundational concepts when building reusable components in AngularJS (1.x).
