# ✅ Common AngularJS `ng-` Directives with Examples

---

## 🔹 1. `ng-model`
**Binds input values** to a variable in your scope.
```html
<input ng-model="name" placeholder="Enter your name">
<p>Hello {{name}}</p>
```
➡️ As you type in the input box, `name` updates and the paragraph shows live output.

---

## 🔹 2. `ng-bind`
**Binds data** like `{{ }}`, but safer for HTML.
```html
<p ng-bind="name"></p>
```
➡️ Similar to `{{name}}`, but prevents flicker (good for dynamic content).

---

## 🔹 3. `ng-click`
**Runs a function** when an element is clicked.
```html
<button ng-click="count = count + 1">Add</button>
<p>Count: {{count}}</p>
```
➡️ Every click increases the `count`.

---

## 🔹 4. `ng-init`
**Initializes variables** in scope.
```html
<div ng-init="name='Pavan'; count=0">
  <p>{{name}} - Count: {{count}}</p>
</div>
```
➡️ Useful for quick examples, not recommended for production.

---

## 🔹 5. `ng-repeat`
**Loops through a list**, like a `for` loop.
```html
<ul>
  <li ng-repeat="fruit in fruits">{{fruit}}</li>
</ul>
```
```js
$scope.fruits = ['Apple', 'Banana', 'Mango'];
```
➡️ Shows a list of fruits.

---

## 🔹 6. `ng-disabled`
**Disables a control** based on condition.
```html
<input type="text" ng-model="name">
<button ng-disabled="!name">Submit</button>
```
➡️ Button is disabled until you enter a name.

---

## 🔹 7. `ng-show` / `ng-hide`
**Show or hide** elements using CSS.

### `ng-show` Example:
```html
<div ng-show="showBox">Visible when showBox is true</div>
```

### `ng-hide` Example:
```html
<div ng-hide="hideBox">Hidden when hideBox is true</div>
```

➡️ Element is always present in the DOM but may be hidden via CSS.

---

## 🔹 8. `ng-if`
**Adds/removes the element** from the DOM.
```html
<div ng-if="showBox">Only exists when showBox is true</div>
```
➡️ Element is completely removed from the DOM if the condition is false.

---

## 🔹 9. `ng-class`
**Dynamically add/remove CSS classes**.
```html
<p ng-class="{'highlight': isActive}">Toggle me!</p>
<button ng-click="isActive = !isActive">Toggle Class</button>
```

---

## 🔹 10. `ng-change`
**Runs when input value changes**.
```html
<input ng-model="name" ng-change="onNameChange()">
```
```js
$scope.onNameChange = function() {
  alert("Name changed to: " + $scope.name);
};
```

---

## 📌 Bonus: `ng-if` vs `ng-show` vs `ng-hide`

| Directive | Element in DOM? | Hides visually? | Condition True → |
|----------|------------------|----------------|------------------|
| `ng-if`  | ❌ No             | ❌ Not shown    | ✅ Element exists |
| `ng-show`| ✅ Yes            | ✅ CSS visible  | ✅ Shown          |
| `ng-hide`| ✅ Yes            | ✅ CSS hidden   | ❌ Hidden         |

---

## 🎯 Demo Example
```html
<div ng-controller="MyCtrl">
  <button ng-click="toggle()">Toggle</button>

  <div ng-if="flag">[ng-if] I appear only when flag is true</div>
  <div ng-show="flag">[ng-show] I am visible when flag is true</div>
  <div ng-hide="flag">[ng-hide] I am hidden when flag is true</div>
</div>
```

```js
app.controller('MyCtrl', function($scope) {
  $scope.flag = true;
  $scope.toggle = function() {
    $scope.flag = !$scope.flag;
  };
});
```

---
