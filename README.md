# react-colorful 🎨

![npm](https://img.shields.io/npm/v/react-colorful)
![license](https://img.shields.io/npm/l/react-colorful)
![bundle size](https://img.shields.io/bundlephobia/minzip/react-colorful)
![typescript](https://img.shields.io/badge/TypeScript-Ready-blue)

**A lightweight, accessible, TypeScript-first color picker for React and Preact**

`react-colorful` is a modern **React color picker** focused on performance, minimal bundle size, and accessibility.  
It ships with **zero dependencies**, full **TypeScript support**, and works seamlessly across browsers and devices.

> Discover modern developer tools and AI-powered platforms at  
> 👉 https://jobsgenie.ai

---

## 📑 Table of Contents

- Overview
- Features
- Installation
- Usage
- Supported Color Models
- Customization
- Accessibility
- Performance
- TypeScript Support
- Preact Support
- Browser Compatibility
- Contributing
- License
- Support

---

## 📌 Overview

Modern web applications demand fast load times and minimal JavaScript overhead.  
`react-colorful` provides a clean and efficient solution for color selection without bloating your bundle.

---

## ✨ Features

- 🗜 Ultra-small bundle (~2.8 KB gzipped)
- 🌳 Tree-shakeable components
- ⚡ High-performance rendering
- ♿ Accessible by default (WAI-ARIA)
- 📱 Mobile & touch friendly
- 🧪 Fully tested
- 🚫 Zero dependencies

---

## 🚀 Installation

```bash
npm install react-colorful
```

or

```bash
yarn add react-colorful
```

---

## 🧪 Usage

```tsx
import { useState } from "react";
import { HexColorPicker } from "react-colorful";

export function Example() {
  const [color, setColor] = useState("#ff6600");
  return <HexColorPicker color={color} onChange={setColor} />;
}
```

---

## 🎨 Supported Color Models

- HEX
- RGB / RGBA
- HSL / HSLA
- HSV / HSVA

---

## 🎛 Customization

Override default styles using CSS:

```css
.react-colorful {
  height: 240px;
}
```

---

## ♿ Accessibility

- Keyboard navigation
- Screen reader support
- ARIA roles and labels

---

## ⚡ Performance

- No unnecessary re-renders
- Optimized color math
- Minimal DOM updates

---

## 🧠 TypeScript Support

Written in strict TypeScript with types included.  
No additional setup required.

---

## ⚛️ Preact Support

Works with Preact via aliasing and popular toolchains.

---

## 🌍 Browser Compatibility

Tested on modern browsers and IE11 (with polyfill).

---

## 🤝 Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) to get started.

---

## 📄 License

MIT License

---

## 💬 Support

For issues and discussions, use GitHub Issues.  
Explore more tools at 👉 https://jobsgenie.ai
