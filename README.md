# 🧩 Angular Custom Directives Demo

This project demonstrates how to build and use custom Angular directives to enhance interactivity and accessibility. It includes four reusable directives that showcase common UI behaviors such as hover highlights, text transformation, outside click detection, and auto-focus.

---

## 🎯 What I Built

I developed the following reusable custom directives:

* ✅ `HoverHighlightDirective`: Changes background color on hover
* ✅ `TextTransformDirective`: Transforms text to upper or lowercase
* ✅ `ClickOutsideDirective`: Detects clicks outside an element
* ✅ `FocusOnDirective`: Automatically focuses an input element on load

These directives are applied to simple HTML elements within a single component to illustrate their effect clearly and concisely.

---

## 💡 Key Features

* Reusable directive selectors
* Declarative and readable usage in templates
* DOM manipulation via Angular's `Renderer2` and `ElementRef`
* Clean separation of concerns
* Fully typed with TypeScript

---

## 🧱 Technologies Used

* Angular 19 (standalone component architecture)
* TypeScript
* Renderer2 & HostListener APIs
* SCSS for styling

---

## 📸 Screenshot

![Directive Demo Screenshot](public/screenshot.png)

---

## 📁 Project Structure

```
src/
└── app/
    ├── directives/
    │   ├── hover-lighlight.directive.ts     # Highlight on hover
    │   ├── text-transform.directive.ts      # Text casing transformation
    │   ├── click-outside.directive.ts       # Detect clicks outside
    │   └── focus-on.directive.ts            # Autofocus on init
    ├── app.component.ts                    # Main component
    ├── app.component.html                  # Directive usage example
    └── app.component.scss                  # Clean layout styling
```

---

## 🚀 Running the Project

Install Angular CLI if you haven't:

```bash
npm install -g @angular/cli
```

Install dependencies and serve:

```bash
npm install
ng serve
```

Visit `http://localhost:4200` to see the custom directives in action.

---

## 🧪 Want to Extend?

You can extend this project with:

* Input/output binding for directive communication
* Directive unit tests
* Directive usage inside feature components or lazy-loaded modules

---

Happy coding! 🚀
