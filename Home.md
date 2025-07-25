Welcome to the Frontend wiki!
# 🌐 HTML ↔ JavaScript (AngularJS & Web) Reference Guide

## 🧠 Key Technical Terms

### 1. **Controller** (AngularJS)
- A JavaScript function that connects data (`$scope`) to the view.
- Defined using:
  ```javascript
  app.controller('MyCtrl', function($scope) {
    $scope.message = "Hello!";
  });
  ```

### 2. **Directive**
- A way to create custom HTML behavior (tags, attributes).
- Can manipulate the DOM or inject text.
- Example:
  ```javascript
  app.directive('localizedText', function(TranslationService) {
    return {
      restrict: 'E',
      scope: { key: '@' },
      link: function(scope, element) {
        const value = TranslationService.get(scope.key);
        element.text(value);
      }
    };
  });
  ```

### 3. **Component** (Angular 2+ / Modern Frameworks)
- A self-contained unit with template, logic, and styles.
- Uses `@Component()` decorator:
  ```typescript
  @Component({
    selector: 'localized-text',
    templateUrl: './localized-text.component.html'
  })
  export class LocalizedTextComponent {
    @Input() key: string;
    translation = '';

    constructor(private translationService: TranslationService) {}

    ngOnInit() {
      this.translation = this.translationService.get(this.key);
    }
  }
  ```

---

## 📌 Where is `key` Used?

In custom tags like:
```html
<localized-text key="greeting"></localized-text>
```

- The `key` attribute is passed into a directive/component.
- It is used in the `.js` file to **look up a translation** or **fetch related content**.

### Usage Flow:
1. HTML: `<localized-text key="greeting">`
2. JS: reads `key`, e.g., `scope.key` or `@Input() key`
3. Looks up: `TranslationService.get('greeting')`
4. Displays: `"Hello!"`

---

## 🔄 Mapping HTML and JS

### ✅ Plain HTML + JS:
- HTML links JS via:
  ```html
  <script src="file.js"></script>
  ```

### ✅ AngularJS:
- HTML uses `ng-controller="MainCtrl"` or custom tags.
- JS defines:
  ```javascript
  app.controller('MainCtrl', function($scope) { ... });
  ```

- Directive may specify:
  ```javascript
  templateUrl: 'some-template.html'
  ```

### ✅ Angular (2+):
- Component TS file:
  ```typescript
  @Component({
    selector: 'app-xyz',
    templateUrl: './xyz.component.html'
  })
  ```

- Used in parent HTML:
  ```html
  <app-xyz></app-xyz>
  ```

### ✅ React:
- HTML and JS are combined in `.jsx` files using JSX syntax.

---

## 🧭 How to Trace Corresponding Files

| From          | How to Trace |
|---------------|--------------|
| HTML → JS     | Check `<script>` tags, `ng-controller`, custom tags |
| JS → HTML     | Look for `templateUrl`, selector usage, or DOM manipulation |
| Directive     | Uses HTML template via `templateUrl`, or manipulates element directly |
| Component     | Binds with `templateUrl` (Angular) or inline `template` |
| Controller    | Binds data to HTML via `$scope` (AngularJS) |

---

## 💡 Summary Table

| Term       | Role                                                  | Uses `key` for?                         |
|------------|-------------------------------------------------------|-----------------------------------------|
| Controller | Controls data with `$scope`                           | Sets the value of key dynamically       |
| Directive  | Extends HTML with custom behavior                     | Receives `key` to perform logic         |
| Component  | Encapsulates view + logic                             | Accepts `@Input() key` for translation  |

