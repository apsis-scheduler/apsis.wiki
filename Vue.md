# Scrolling

To set up scrolling:
```pug
div.scroll(style="height: 200px; overflow-y: scroll;" v-on:scroll="scroll($event)")
```

To watch the scroll position (maybe there's a more Vue way to do this):
```js
    scroll(event) {
      console.log(event.target.scrollTop)
    },
```
