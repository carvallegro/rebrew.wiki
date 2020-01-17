<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [ECMAScript 6 rules](#ecmascript-6-rules)
  - [Clean Code](#clean-code)
  - [Functional programming](#functional-programming)
  - [Immutability](#immutability)
  - [Do not use semi-colons](#do-not-use-semi-colons)
  - [Arrow functions](#arrow-functions)
    - [One line functions](#one-line-functions)
    - [One parameter functions](#one-parameter-functions)
  - [Imports](#imports)
  - [Don't rewrite the wheel](#dont-rewrite-the-wheel)
- [React Rules](#react-rules)
  - [Prefer functional components](#prefer-functional-components)
  - [Props](#props)
    - [Props destructuring](#props-destructuring)
    - [Function Props Default value](#function-props-default-value)
  - [High-Order Component](#high-order-component)
  - [Styled-Components / Emotion](#styled-components--emotion)
- [Redux Rules](#redux-rules)
  - [Flat Structures](#flat-structures)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## ECMAScript 6 rules

We assume that the reader is familiar with the main [ES6 features](https://babeljs.io/docs/en/learn).

### Clean Code

We are aiming to deliver high quality code, and to do so, Clean Code is primordial. If you're not familiar with this aspect of coding, the resources below are useful.

**Further reading:**

* [Clean Code Javascript](https://github.com/ryanmcdermott/clean-code-javascript) - Ryan McDermott
* [Clean Code](https://books.google.com.au/books/about/Clean_Code.html?id=hjEFCAAAQBAJ) - Robert C. Martin
* [The Software Craftman](https://books.google.com.au/books?id=JxvVBQAAQBAJ) - Sandro Mancuso
* [The Clean Coder](https://books.google.com.au/books?id=ik0qCTVzl44C) - Robert C. Martin
* [Clean Architecture](https://books.google.com.au/books/about/Clean_Architecture.html?id=8ngAkAEACAAJ) - Robert C. Martin

### Functional programming

While not adopting a pure functional programming approach, we see the value in FP and will adopt it when necessary \(see further point about [HOC](#high-order-component)\). Using [Ramda](https://ramdajs.com/) is recommended.

**Further reading:**

* [Mostly adequate guide to FP](https://mostly-adequate.gitbooks.io/mostly-adequate-guide/) - MostlyAdequate
* [Awesome FP JS](https://github.com/stoeffel/awesome-fp-js) - Christoph Hermann
* [An introduction to functional programming in JavaScript](https://opensource.com/article/17/6/functional-javascript) - Opensource.com

### Immutability

For the sake of simplicity, consistency and performance, immutability is one of the most important rule in this guide. Always prefer returning an new object rather than modifying the parameter.

```javascript
// ✗ Not OK
const myFunc = book => {
    book.name = 'I hate people'
}

// ✓ OK
const myFunc = book => ({
    ...book,
    name: 'I love consistency and collaboration'
})
```

### Do not use semi-colons

Whilst semicolon is regarded as the default feature in many language, it is only optional in JS. As such, and for the sake of reducing the number of characters in the code, we are not using semi-colon in our codebase.

**Further reading:**

* ["JavaScript Semicolon Insertion, Everything you need to know"](http://inimino.org/~inimino/blog/javascript_semicolons) - ~inimino/blog
* ["An Open Letter to JavaScript Leaders Regarding Semicolons"](http://blog.izs.me/post/2353458699/an-open-letter-to-javascript-leaders-regarding) - blog.izs.me

### Arrow functions

Unless you absolutely need to use the context \(`this`\), it is recommended to use the arrow function notation instead of the traditional one.

```javascript
// ✗ Not OK
function myFunc(a, b) {
    const result = a + b
    return result
}

// ✓ OK
const myFunc = (a, b, isSum) => {
    if(isSum){
       return a + b
    } else {
       return a - b
    }
}

// ✓ OK
function myFunc(a, b) {
    if(this.isSum){
       return a + b
    } else {
       return a - b
    }
}
```

#### One line functions

If you're application only has one instruction, use the minimalistic arrow syntax \(no curly braces\)

```javascript
// ✗ Not OK
const myFunc = (a, b) => {
    return a + b
}

// ✓ OK
const myFunc = (a, b) => a + b
```

#### One parameter functions

When your function only has one parameter, do not use parenthesis around the parameter

```javascript
const isTrue = (param) => param === true // ✗ Why?
const isTrue = param => param === true // ✓ Yes please
```

### Imports

For consistency, the imports should be ordered in a specific way; from generic to specific:

1. General Utils
2. Framework \(eg: React\)
3. Framework utils 
4. Local relative dependencies
5. Same directory dependencies

**Example:**

```javascript
import concat from 'lodash/concat'
import forEach from 'lodash/forEach'
import isEmpty from 'lodash/isEmpty'
import remove from 'lodash/remove'
import size from 'lodash/size'

import React from 'react'
import PropTypes from 'prop-types'
import { compose, withStateHandlers } from 'recompose'

import { TagsWrapper, TagsFlexWrapper, TagStyled, TagButton, TagIcon, Input, BeforeAfterField, TextFieldWrapper } from './styles'
```

### Don't rewrite the wheel

When designing a solution and in need of a new code feature, avoid crafting something on your own. Instead, look into existing solutions. If nothing has been done, look into Open source solutions and communicate about what an ideal solution could be.

A rule of thumb is to choose a solution with a lot of traction from the community. A small project has a lot of chance to die after some times and won't present all of the needed features.

> Always check that there is no dependency already in use.

---

## React Rules

### Component structure

To facilitate testing and avoid files that are too long, each component's folder should be organised that way:

```
componentName/
    index.js        This file exports the default intented component to be used.
    component.js    Contains the pure React component (no Redux matter)
    connect.js      If applicable, contains the Redux matter, it will export the `connect(x, y)` result.
    styles.js       Contains all of the components created with emotion.
    stories.js      Contains the Storybook stories that double as tests.
```

### Prefer functional components

By using Redux, most components don't need a state and even fewer of them actually need to use any of the [React component lifecycle](https://reactjs.org/docs/state-and-lifecycle.html#adding-lifecycle-methods-to-a-class). So unless we are in one of those cases, using a functional component is the recommended way.

If you need use state, prefer the use of the `useState` React Hook

```jsx
// ✗ Not OK
class MyComponent extends React.Component {
    render(props) {
        return <h1>{props.title}</h1>
    }
}

// ✓ OK
const MyComponent = ({title}) => (<h1>{title}</h1>)
```

**Further reading:**

* [The State of Immutability](https://medium.com/dailyjs/the-state-of-immutability-169d2cd11310) - Maciej Sikora
* [Immutable Object](https://en.wikipedia.org/wiki/Immutable_object) - Wikipedia

### Props

#### Props destructuring

Instead of passing the props object and getting all of the values in the function or in the JSX, it is recommended to use the ES6 destructuring feature to get the props directly in the function profile.

```jsx
// ✗ Ugh
const MyComponent = props => (<h1>{props.title} - {props.author}</h1>)

// ✓ Coolsies
const MyComponent = ({title, author, ...props}) => (<h1 {...props}>{title} - {author}</h1>)
```

#### Function Props Default value

When your component has props that are function, you have two scenarios:

* If the component's props is connected to your redux store, flag is as required
* Otherwise its default value should be a blank function.

```javascript
MyComponent.propTypes = {
    // ✗ Nope
    myFunc: PropTypes.func,
    // ✓ Yaas
    connectedFunc: PropTypes.func.isRequired,
    // ✓ Also Yaas
    defaultFunc: PropTypes.func,
}
MyComponent.defaultProps = {
    defaultFunc: () => {}
}
```

### High-Order Component

Related to the point in the Javascript section about Functional Programming, we are going towards [High Order Components](https://reactjs.org/docs/higher-order-components.html) in React. This rule is more of a soft rule that devs should apply for consistency but HOC being a fairly complex concept, it should be applied on a best effort basis.

If the point is raised during a coding review and the contributor is not familiar with HOC, it is **strongly recommended** to organise a pair-programming session.

Further reading:

* [A Quick Intro to React's Higher-Order Components](https://alligator.io/react/higher-order-components/) - Patrick Moriarty
* [What are Higher-Order Components in React?](https://css-tricks.com/what-are-higher-order-components-in-react/) - Kingsley Silas
* [Higher-Order Components: The Ultimate Guide](https://medium.freecodecamp.org/higher-order-components-the-ultimate-guide-b453a68bb851) - David Kopal

### Styled-Components / Emotion

For consistency with Bold and produce a more readable JSX, using [`@emotion`](https://emotion.sh/docs/introduction) is encouraged. It is a powerful library that allows to create CSS-in-JS components and bring React props and styling closer together. In this project we will be using the `@emotion/styled` module that allows to use the `styled-components` syntax.

**Resources:**

* [Styled Component website](https://www.styled-components.com)
* [Styled Components repository](https://github.com/styled-components)

**Further Reading:**

* ["Why we use Styled Components at Decisiv"](https://medium.com/@_alanbsmith/why-we-use-styled-components-at-decisiv-a8ac6e1507ac) - Alan B Smith
* ["Styled Components: To Use or Not to Use?"](https://medium.com/building-crowdriff/styled-components-to-use-or-not-to-use-a6bb4a7ffc21) - Talia Marcassa

## Redux Rules

### Redux toolkit

Redux is a fairly complex state management library and, between the reducers, selectors, actions and action-types, it involves a lot of boilerplate code. To facilitate development, Redux recently released [Redux Toolkit](https://github.com/reduxjs/redux-toolkit) a dependency packaging different helpers.

We are heavily relying on this library so make sure to use it when touching at the redux code.

### Packaging by feature, not layer

The most common packaging method for Redux code is to split it by layers (reducers, actions, selectors...). This is a valid method. However, as the codebase grows this packaging method gets messy and it becomes harder to maintain the code.

This is why we chose to package our Redux code by feature. It means that each reducer, action and such will be grouped together according to which entity of the store they're interacting with.

**Example:**
```
redux/
    classes/                Contains all of the code related to the class object
        reducer.js
        actions.js
        action-types.js
        selectors.js
    spell/                  Contains all of the code related to the spells
        reducer.js
        actions.js
        action-types.js
        selectors.js
    selectors.js            This selector file sits one level higher and contains selectors that are tied to multiple things. ex: "Select the spells of a given class"
```

**Further Reading:**
 - [Package by features, not layers](https://hackernoon.com/package-by-features-not-layers-2d076df1964d) - César Ferreira 
 - [Package by Feature Is Demanded](https://dzone.com/articles/package-by-feature-is-demanded) - Grzegorz Ziemoński

### Flat Structures

For performance and simplicity, we refuse to have any deep reducer state. We are in favor of having a database like redux architecture.

**Further reading:**

* [Why should I keep the state flat](https://stackoverflow.com/questions/38842454/why-should-i-keep-the-state-flat) - StackOverflow
* [Normalizing State Shape](https://redux.js.org/recipes/structuringreducers/normalizingstateshape) - redux.js.org
* [Querying a Redux Store](https://medium.com/@adamrackis/querying-a-redux-store-37db8c7f3b0f) - Adam Rackis

### Selector pattern

To get data from the Redux store we use what are called selectors. Selectors are generally inlined with the `mapStateToProps` function when binding Redux to a component. However we believe that it makes more sense to create the selectors closer to where its reducer(s) is. 

Do remember to use the `createSelector` function from the official Redux toolkit.

## Project Structure

All of the source code is contained in the `src` folder. In this folder, here are the main folders 

- `components`
- `pages`
- `redux`
