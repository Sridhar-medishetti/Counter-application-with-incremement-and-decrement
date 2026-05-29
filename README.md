In this project, let's fix the **Counter**

### Refer to the image below:

<br/>
<div style="text-align: center;">
    <img src="https://assets.ccbp.in/frontend/content/react-js/counter-output.gif" alt="counter-output" style="max-width:70%;box-shadow:0 2.8px 2.2px rgba(0, 0, 0, 0.12)">
</div>
<br/>

# React Counter Application (Debugged)

A simple, test-driven React counter application focused on resolving core bugs, including proper class component structure, avoiding direct state mutations, handling proper event listener references, and ensuring precise UI text formatting.

## 🛠️ Tech Stack

* **Frontend Library:** React.js (Class Components)
* **Styling:** CSS3
* **Testing Suite:** Jest & React Testing Library (via NxtWave CCBP IDE)
* **Version Control:** Git & GitHub

---

## 🔧 Fixes Implemented

The following critical bugs were identified and successfully resolved to meet all test case specifications:

### 1. Component Export and Named Imports
* **Issue:** The `Component` class was imported as a default export instead of a named export, leading to breaking errors.
* **Fix:** Wrapped `Component` in curly braces: `import { Component } from 'react'`.

### 2. Class Extension
* **Issue:** The `Counter` component was declared as a plain JavaScript class (`class Counter {`), preventing it from accessing React's component lifecycle and state methods.
* **Fix:** Extended the React base class: `class Counter extends Component {`.

### 3. State Mutation Restrictions
* **Issue:** State was being modified directly using `this.state.count = ...`, which prevents React from tracking changes and triggers no UI re-renders.
* **Fix:** Updated both event handlers to use the proper updater function form of `this.setState()`:
    ```javascript
    this.setState(prevState => ({ count: prevState.count + 1 }))
    ```

### 4. Direct Invocation in Event Handlers
* **Issue:** The `onClick` attributes were invoking the handler functions immediately on render (e.g., `onClick={this.onDecrement()}`), causing an infinite render loop.
* **Fix:** Passed the function references without parentheses: `onClick={this.onIncrement}` and `onClick={this.onDecrement}`.

### 5. Swapped Button Functionality
* **Issue:** The "Increase" button text was mapped to the decrement function, and vice versa.
* **Fix:** Correctly mapped the `onIncrement` handler to the Increase button and `onDecrement` to the Decrease button.

### 6. Strict Text Matching
* **Issue:** Test cases failed due to minor string discrepancies (e.g., adding an unintended colon like `Count: 0`).
* **Fix:** Formatted the header string to exactly match the test expectations: `<h1 className="count">Count {count}</h1>`.
