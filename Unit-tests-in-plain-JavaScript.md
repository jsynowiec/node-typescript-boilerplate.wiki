# Unit tests in plain JavaScript

Writing unit tests in TypeScript can sometimes be troublesome and confusing. Especially when mocking dependencies and using spies. Luckily jest allows to use multiply preprocessors and you can import a TypeScript module from JavaScript unit test.

## Setup

To write a unit test in plain JavaScript for a TypeScript module you have to install the `jest-babel` package and use the `babel-preset-node6` babel preset (which adds the ES6 modules) and the `babel-plugin-transform-async-to-generator` plugin so you can use the async&await syntax.

```bash
npm install babel-jest babel-preset-node6 babel-plugin-transform-async-to-generator
```

Don't forget to add a [.babelrc](https://babeljs.io/docs/usage/babelrc) file in your project's root folder. For example, if you are using node6 preset and async-to-generator transform:

```json
{
  "presets": ["node6"],
  "plugins": [
    ["transform-async-to-generator"]
  ]
}

```

Lastly, you have to define a transformer for JavaScript files - when you specify the `transformer` option in Jest config, babel-jest is no more loaded automatically.

```json
    "transform": {
      "^.+\\.ts$": "<rootDir>/preprocessor.js",
      "^.+\\.js$": "<rootDir>/node_modules/babel-jest"
    },
```

## Writing tests

`__tests__/main.spec.js`

```javascript
import greeter from '../src/main.ts';

jest.useFakeTimers();

let hello;

beforeAll(async () => {
  hello = await greeter('John');
});

it('delays the greeting by 2 seconds', () => {
  expect(setTimeout.mock.calls.length).toBe(1);
  expect(setTimeout.mock.calls[0][1]).toBe(2000);
});

it('greets a user with `Hello, {name}` message', () => {
  expect(hello).toBe('Hello, John');
});
```