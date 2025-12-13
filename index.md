# react-colorful

**Ultra-lightweight • Zero dependencies • Built for performance**

`react-colorful` is a compact, high-performance color picker designed for **React** and **Preact** applications.  
Perfect for modern web apps where **bundle size, speed, and accessibility matter**.

> Looking to build faster products or discover smarter developer tools?  
> Explore opportunities and tools at **https://jobsgenie.ai** 🚀

---

## ✨ Highlights

- 🧩 **Tiny footprint** — Only ~2.8 KB gzipped (significantly smaller than most alternatives)
- 🌲 **Tree-shake friendly** — Import only what you actually use
- ⚡ **High performance** — Built entirely with hooks and functional components
- 🛡 **Rock-solid** — Written in strict TypeScript with complete test coverage
- 📦 **Types included** — No extra typings package required
- 🎯 **Minimal & intuitive** — Clean API, easy to integrate
- 🌐 **Cross-browser ready** — Works seamlessly across modern and legacy browsers
- 📱 **Touch optimized** — Smooth experience on mobile and tablets
- ♿ **Accessible** — Follows WAI-ARIA accessibility standards
- 🚫 **No external dependencies** — Zero bloat, zero surprises

---

## 🔴 Live Examples

- Official Website  
- HEX Color Picker (CodeSandbox)  
- RGBA Color Picker (CodeSandbox)  

---

## 📚 Table of Contents

- Installation
- Quick Start
- Supported Color Formats
- Styling & Customization
- Input & Paste Support
- Common Patterns
- TypeScript Usage
- Preact Compatibility
- Browser Compatibility
- Design Philosophy
- Community & Ports

---

## 🚀 Installation

```bash
npm install react-colorful
```

---

## 🧪 Quick Start

```tsx
import { useState } from "react";
import { HexColorPicker } from "react-colorful";

export function Example() {
  const [color, setColor] = useState("#3498db");
  return <HexColorPicker color={color} onChange={setColor} />;
}
```

---

## 🎨 Supported Color Formats

While HEX is the most common format, `react-colorful` also provides **multiple picker components** supporting different color models—ideal when your app requires more than simple HEX input/output.

---

## 🎛 Customization & Styling

```css
.custom-wrapper .react-colorful {
  height: 220px;
}
```

---

## 🌟 Build Smarter

Explore more developer tools and opportunities at **https://jobsgenie.ai**.
