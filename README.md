# Electron Vue Typescript Tailwind Template

This is a simple starter template for an Electron + Vue3 + Typescript + Tailwind3 application.

## Getting Started

1. Clone the repository
2. Navigate to project directory and install dependencies

```bash
npm install
```

3. Run development server

```bash
npm run dev
```

This will start the Vite dev server and launch the Electron app with hot-reload enabled.

## How this template was created

Many of the Electron + Vue templates I found online missed step-by-step insutrctions on how they were achieved, so if something was broken/deprecated I had no idea how to fix it. Thus, here are step by step instructions for generating this template:

1. Create a new Vue + Typescript project

```bash
npm create vue@latest
```

Make sure to select Typescript when prompted.

2. Install electron dependencies:

```bash
npm install --save-dev electron electron-builder
```

```bash
npm install --save-dev vite-plugin-electron vite-plugin-electron-renderer
```

3. Install Tailwind CSS (NOTE: this installs Tailwind v3)

```bash
npm install -D tailwindcss@3 postcss autoprefixer
```

```bash
npx tailwind init -p
```

4. Configure Tailwind (NOTE: this is the Tailwind v3 configuration. To install Tailwind v4, follow [these instructions](https://tailwindcss.com/docs/installation/using-vite)):

- Configure `tailwind.config.js`:

```js
export default {
  content: ['./index.html', './src/**/*.{vue,js,ts,jsx,tsx}'],
  theme: {
    extend: {},
  },
  plugins: [],
}
```

- Add tailwind directives to `src/assets/main.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;
```

5. Configure electron: create an `electron` folder in the source directory and paste the sample code for `electron/main.ts` and `electron/preload.ts`.
6. Update `vite.config.ts` to include Electron plugins

```js
// ...
import electron from 'vite-plugin-electron'
import renderer from 'vite-plugin-electron-renderer'

export default defineConfig({
  plugins: [
    vue(),
    electron([
      {
        entry: 'electron/main.ts',
      },
      {
        entry: 'electron/preload.ts',
        onstart(options) {
          options.reload()
        },
      },
    ]),
    renderer(),
  ],
  resolve: {
    alias: {
      '@': fileURLToPath(new URL('./src', import.meta.url)),
    },
  },
  base: './',
})
```

7. Update `package.json` with the electron configuration as found [here](./package.json).

## Contributing

Feel free to open any issue or pull request.
