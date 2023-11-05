# About NLUX

NLUX (for Natural Language User Experience) is an open-source JavaScript library that enables developers to build conversational AI interfaces. 
It provides UI components to create chatbots and integrate natural language interactions, along with backend 
adapters to connect to leading large language models like GPT-3.

Built with performance in mind, NLUX is designed for use in high-scale production environments. The library 
has no external dependencies beyond LLM frontend SDKs and is offered in vanilla JavaScript and React versions. 
NLUX makes it simple to add advanced conversational experiences to any application.

Created by an ex-Amazon engineer with over 10 years of experience building performant UIs and developer tools,
NLUX puts a powerful chatbot framework into any developer’s toolkit. The library emphasizes usability and 
extensibility, with a focus on enabling developers to quickly and easily build the next generation of AI-powered 
products and services.

## Packages

Here is a summary of the key NLUX packages available via NPM:

* [`@nlux/nlux`](https://www.npmjs.com/package/@nlux/nlux) - The core NLUX library with components and utilities to build conversational UIs and integrate LLMs.
* [`@nlux/openai`](https://www.npmjs.com/package/@nlux/openai) - Adapter for connecting NLUX to OpenAI's API and models.
* [`@nlux/nlux-react`](https://www.npmjs.com/package/@nlux/nlux-react) - React implementation of NLUX with hooks and components for React apps.
* [`@nlux/openai-react`](https://www.npmjs.com/package/@nlux/openai) - It provides React hooks to make it easier to use NLUX React with OpenAI.
* [`@nlux/style`](https://www.npmjs.com/package/@nlux/style) - Theming and styling assets including CSS stylesheets and UI themes.

## Technologies

### Core Package

[`@nlux/nlux`](https://www.npmjs.com/package/@nlux/nlux) is built with the following technologies:

* **HTML5 + JavaScript** - We use the native HTML and JS APIs to build the UI and the logic of the library.

* [TypeScript](https://www.typescriptlang.org/) `^5.2.2` - Typescript code is transpiled to `ES2018` which is supported by 
all modern browsers.
* [Rollup](https://rollupjs.org/guide/en/) `^^4.1.4` - As a bundler, with `esbuild` plugin to transpile TS code to JS, 
and `tsc` to generate type definitions.

We heavily rely on the **native browser APIs**. Here are some of the APIs we use:

* DOM API: `querySelector`, `Fragment`, `createElement`, `apend`, `classList`, `style`, etc.
* Modern CSS: `Flexbox`, `Media Queries`, `Variables`, `Transitions`, etc.
* Web Animations: `requestAnimationFrame` and `animate` to optimise rendering and animate components.
* Web Clipboard: `clipboard` to enable users to copy generated text to clipboard.

And that's it!
<br />
No jQuery, no Bootstrap, no Babel, no nothing. Just pure JS and HTML. 💛
<br />
You can use NLUX with any framework, or no framework at all.

### React Package

[`@nlux/nlux-react`](https://www.npmjs.com/package/@nlux/nlux-react) is the main React package to use if you're building a React app.

We only add React as a dependency to this package, transform the core NLUX components to React components, and add some
React hooks to make it easier to use NLUX in React apps.

* [React JS](https://reactjs.org/) `^18.2.0` - Functional components and hooks are used to build the UI provided in [`@nlux/nlux-react`](https://www.npmjs.com/package/@nlux/nlux-react).

### OpenAI Adapter

[`@nlux/openai`](https://www.npmjs.com/package/@nlux/openai) is the package to use if you want to connect NLUX to 
OpenAI's API.<br />
[`@nlux/openai-react`](https://www.npmjs.com/package/@nlux/openai-react) is the React version of the OpenAI adapter,
that provides React hooks.

This package includes the following dependencies:

* [openai](https://www.npmjs.com/package/openai) `^4.15.0` - The official OpenAI JS SDK.

