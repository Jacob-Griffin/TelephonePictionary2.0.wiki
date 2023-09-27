This is a sort of walkthrough of which languages I use in the app, and general structure:

- The main app: [Vue.js](vuejs.org)
- Complex Re-usable components: [Stencil.js](stenciljs.com)
- Simple re-usable components: [Raw Javascript (Webcomponent API)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Components)


## Vue.js

I use vue.js, specifically with its composition API. Components and Views (pages) are structured into three segments via html-like syntax

- <script setup></script>
- \<template>\</template>
- <style></style>

The first section, <script setup> is pretty much native Javascript, run sequentially on page/component load. Variables/functions that are defined in this segment are available for use in the template by default. Where Vue comes into this specifically are what we call refs. Refs are wrapped variables that enable reactivity. Normally, if you update a variable that was defined in setup, that is not in consideration: the function was already run. With refs, they are a lingering proxy for the actual data, and will update the page when they are modified.

Refs are created with the ref() function, and their contents are set modified afterward using `.value`. For example:
const myRef = ref(0);

myRef is now a reference object, which does nothing specifically. However, myRef.value is now 0, and modifying myRef.value will update any places it's used in the template

To be continued...