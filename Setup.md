## Install Daisy UI

First thing's first, you'll need to install both DaisyUI & Tailwind CSS:
- [TailwindCSS installation](https://tailwindcss.com/docs/installation)
- [DaisyUI installation](https://daisyui.com/docs/install/)


## Installation & Setup of Daisy UI React Components
- Install the components package: `npm install daisy-ui-react-components`
- Modify your `tailwind.config.js` file by adding the below to the [content](https://tailwindcss.com/docs/content-configuration) config object:

```javascript
module.exports = {
    content: [
        "./node_modules/daisy-ui-react-components/**/*.{js,ts,jsx,tsx}",
        ...
    ],
    plugins: [require("daisyui")],
    daisyui: {...}
};
```

## Using The Components
That's all there is to setting up the components! Now you're all ready to start using them. Please see the individual component docs for usage details.