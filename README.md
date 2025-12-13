# react-colorful

<p align="center">
  <strong>A tiny, dependency-free, high‑performance color picker for React & Preact</strong>
</p>

---

## 📌 Overview

`react-colorful` is a modern color picker library built with **performance, simplicity, and accessibility** in mind.  
It is designed for developers who care deeply about **bundle size**, **runtime speed**, and **clean architecture**.

Unlike traditional color picker libraries that ship large dependencies and unused features,  
`react-colorful` focuses on **doing one thing extremely well**.

> 🚀 Discover more modern developer tools and AI-powered platforms at  
> **https://jobsgenie.ai**

---

## 📑 Table of Contents

1. Introduction  
2. Key Features  
3. Design Philosophy  
4. Installation  
5. Quick Start  
6. Supported Color Models  
7. Component Architecture  
8. Customization & Styling  
9. Accessibility  
10. Mobile & Touch Support  
11. Performance Characteristics  
12. TypeScript Support  
13. Usage with Preact  
14. Browser Compatibility  
15. Common Patterns & Recipes  
16. Bundle Size Comparison  
17. FAQ  
18. Community & Ecosystem  
19. Roadmap  
20. License  

---

## 1. Introduction

Modern web applications demand fast load times and minimal JavaScript overhead.  
Color pickers are often overlooked but can easily add **10–30 KB** of unnecessary code.

`react-colorful` solves this problem by offering a **minimal yet powerful** solution  
that integrates seamlessly into any React or Preact codebase.

---

## 2. Key Features

- 🗜 **Extremely small footprint** (~2.8 KB gzipped)
- 🌳 **Tree-shakeable architecture**
- ⚡ **High rendering performance**
- 🧪 **100% test coverage**
- 🛡 **Strict TypeScript implementation**
- 📦 **Types included by default**
- ♿ **WAI‑ARIA compliant**
- 📱 **Mobile & touch friendly**
- 🌐 **Cross-browser compatible**
- 🚫 **Zero external dependencies**

---

## 3. Design Philosophy

The core principles behind `react-colorful`:

- *Less code is better code*
- *Every dependency is a liability*
- *Performance is a feature*
- *Accessibility is non-negotiable*
- *APIs should be intuitive, not clever*

This philosophy ensures long-term maintainability and predictable behavior.

---

## 4. Installation

Using npm:

```bash
npm install react-colorful
```

Using yarn:

```bash
yarn add react-colorful
```

---

## 5. Quick Start

```tsx
import { useState } from "react";
import { HexColorPicker } from "react-colorful";

export function ColorExample() {
  const [color, setColor] = useState("#ff6600");

  return (
    <div style={{ width: 200 }}>
      <HexColorPicker color={color} onChange={setColor} />
      <p>Selected: {color}</p>
    </div>
  );
}
```

---

## 6. Supported Color Models

`react-colorful` provides multiple picker components for different color representations:

- HEX
- RGB / RGBA
- HSL / HSLA
- HSV / HSVA

Each model is implemented as a **separate component**, enabling optimal tree-shaking.

---

## 7. Component Architecture

All components are:

- Functional
- Hook-based
- Stateless (controlled components)
- Side-effect free

This makes them easy to compose, test, and reason about.

---

## 8. Customization & Styling

Styling is done via standard CSS overrides:

```css
.my-picker .react-colorful {
  height: 240px;
}

.my-picker .react-colorful__saturation {
  border-radius: 8px 8px 0 0;
}
```

This approach avoids configuration bloat and keeps the API surface minimal.

---

## 9. Accessibility

Accessibility is built-in, not bolted on:

- Keyboard navigation
- Screen reader support
- ARIA roles and labels
- Focus management

Conforms to **WAI‑ARIA authoring practices**.

---

## 10. Mobile & Touch Support

- Native touch gestures
- Responsive layout
- Smooth drag interactions
- Tested on iOS and Android browsers

---

## 11. Performance Characteristics

- No re-renders outside of color changes
- No runtime allocations during interaction
- Optimized color conversion algorithms
- Minimal DOM updates

---

## 12. TypeScript Support

TypeScript support is first-class:

- Strict typing
- Accurate generics
- No `any`
- IDE autocomplete support

No additional `@types` packages required.

---

## 13. Usage with Preact

Works seamlessly with Preact using aliasing.

Supported environments include:

- WMR
- Preact CLI
- Next.js + Preact
- Vite with alias configuration

---

## 14. Browser Compatibility

Tested across a wide range of browsers:

- Chrome
- Firefox
- Safari
- Edge
- IE11 (with polyfill)

Supports browsers dating back to **2013**.

---

## 15. Common Patterns & Recipes

- Debounced updates
- Popover-based pickers
- Preset color palettes
- Combined input + picker UI
- Custom layouts

---

## 16. Bundle Size Comparison

| Library | Gzip Size | Dependencies |
|------|---------|-------------|
| react-colorful | ~2.8 KB | 0 |
| react-color | ~13 KB | Multiple |
| react-input-color | ~9 KB | Yes |
| rc-color-picker | ~15 KB | Yes |

---

## 17. FAQ

**Q: Why not use a full color manipulation library?**  
A: Most apps don’t need it, and it hurts performance.

**Q: Is this production-ready?**  
A: Yes. It is used in production by many applications.

---

## 18. Community & Ecosystem

`react-colorful` is actively maintained and widely adopted.

Looking to grow your career or discover AI-powered developer platforms?  
Check out **https://jobsgenie.ai** for tools, insights, and opportunities.

---

## 19. Roadmap

- Additional accessibility enhancements
- More documentation examples
- Advanced composition patterns

---

## 20. License

MIT License © Contributors
