# Front-End Style Guide

## 1. Introduction
This style guide establishes consistent design patterns and coding practices for the front-end of the CCC Portal using Next.JS and Tailwind CSS. 
## 2. Project Structure
```
my-nextjs-app/
│── components/       # Reusable UI components
│── pages/            # Next.js pages
│── styles/           # Global styles (if needed)
│── utils/            # Utility functions
│── public/           # Static assets (images, fonts, icons)
│── tailwind.config.js # Tailwind configuration
│── postcss.config.js  # PostCSS configuration
```

## 3. Naming Conventions
- Use **camelCase** for variables and functions (`handleClick`).
- Use **PascalCase** for components (`ButtonComponent`).
- Use **kebab-case** for CSS class names (`btn-primary`).
- Use meaningful, self-explanatory names.

## 4. Component Guidelines
### Functional Components
- Use functional components with React Hooks.
- Keep components small and reusable.
- Example:
```jsx
import React from "react";

const Button = ({ text, onClick }) => {
  return (
    <button className="bg-blue-500 text-white px-4 py-2 rounded-lg hover:bg-blue-600" onClick={onClick}>
      {text}
    </button>
  );
};

export default Button;
```

### Component Props
- Use destructuring in props (`{ text, onClick }` instead of `props.text`).
- Define prop types using TypeScript or PropTypes.

## 5. Tailwind CSS Best Practices
### Class Naming
- Use **utility-first** classes (avoid writing custom CSS unless necessary).
- Use **responsive prefixes** (`md:text-lg` for medium screens).
- Avoid deeply nested styles.

### Example Usage
```jsx
<div className="p-4 bg-gray-100 rounded-lg shadow-md md:flex md:items-center">
  <h2 className="text-lg font-semibold text-gray-800">Hello, World!</h2>
</div>
```

## 6. Typography
- Use Tailwind's typography utilities (`text-lg`, `font-bold`).
- Maintain consistency with global font sizes and styles.
- Example:
```css
@layer base {
  h1 {
    @apply text-2xl font-bold;
  }
  h2 {
    @apply text-xl font-semibold;
  }
  p {
    @apply text-base;
  }
}
```

## 7. Color Palette
Define a consistent color scheme in `tailwind.config.js`:
```js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: "#2563eb", // Blue
        secondary: "#9333ea", // Purple
        accent: "#f59e0b", // Amber
      },
    },
  },
};
```
Usage example:
```jsx
<div className="bg-primary text-white p-4">Primary Color</div>
```

## 8. Forms & Inputs
- Use Tailwind's form styling utilities (`input`, `border`, `focus:outline-none`).
- Example:
```jsx
<input type="text" placeholder="Enter your name" className="border border-gray-300 rounded-md p-2 w-full focus:outline-none focus:ring-2 focus:ring-primary" />
```

## 9. Responsive Design
- Use Tailwind’s responsive utilities: `sm:`, `md:`, `lg:`, `xl:`.
- Example:
```jsx
<div className="p-4 md:p-8 lg:p-12 xl:p-16">Responsive Padding</div>
```

## 10. Accessibility (a11y)
- Use `aria-label` for buttons without visible text.
- Ensure proper contrast ratios.
- Use `tabindex` and keyboard navigation.
- Example:
```jsx
<button aria-label="Close" className="focus:ring-2 focus:ring-offset-2 focus:ring-primary">X</button>
```

## 11. Animations & Transitions
- Use Tailwind’s `transition` utilities (`transition ease-in-out duration-300`).
- Example:
```jsx
<button className="bg-primary text-white px-4 py-2 rounded-lg transition duration-300 hover:bg-blue-600">Hover me</button>
```

## 12. State Management
- Use React Context API or Zustand/Recoil instead of Redux for lightweight state management.
- Example using React Context:
```jsx
import { createContext, useState, useContext } from "react";

const ThemeContext = createContext();
export const useTheme = () => useContext(ThemeContext);

export const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState("light");
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
};
```

## 13. Performance Optimization
- Use `next/image` for optimized images.
- Use dynamic imports (`import('component')`) for lazy loading.
- Enable caching with `getStaticProps` and `getServerSideProps`.

## 14. Error Handling & Logging
- Handle errors gracefully with try/catch blocks.
- Use error boundaries for critical UI components.
- Example:
```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }
    return this.props.children;
  }
}
```

## 15. Deployment Guidelines
- Set environment variables in `.env.local`:
```env
NEXT_PUBLIC_API_URL=https://api.example.com
```

