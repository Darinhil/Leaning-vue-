# Vue Greeting Card Homework

This project completes the Session 1 homework by adding three features to a Vue 3 greeting card:

- Counter: the "Add cheer" button tracks how many cheers were sent.
- Dark mode: the checkbox switches the editor and card preview to a dark theme.
- Character limit: the message field is limited to 120 characters and shows the remaining count.

## Vue 3 Intro Notes

Three things that surprised me from the Vue 3 introduction docs:

- Vue can update the page automatically when a `ref` changes, without manually finding DOM elements.
- `v-model` keeps form inputs and JavaScript state in sync with very little code.
- Computed values are useful because they update from other state but still read like normal variables in the template.

## Run It

```bash
npm install
npm run dev
```
