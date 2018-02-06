# CSS Animation - Best Practice

## tl;dr - the short version
Use only 'good' / performant animations - Oleg is watching you ... :cop:

what | CSS
---|---
position | `transform: translate([n]px);`
scaling | `transform: scale([n]);`
rotation | `transform: rotate([n]deg);`
skew | `transform: skew[X\|Y]([n]deg);`
matrix | `transform: matrix[3d](…);`
opacity | `opacity: 0\|1;`

## the long(er) version
### render theory
If the browser renders a page, the pixel pipeline is as following:

__STYLE__ :arrow_right: __LAYOUT__ :arrow_right: __PAINT__ :arrow_right: __COMPOSITE__

Any change on the page triggers one of the steps from the pipeline. Geometry changes (e.g. `height`, `font-size`) triggers the full pipeline. 'Paint only' (e.g. `color`, `shadow`) triggers __STYLE__, __LAYOUT__ and __COMPOSITE__. 'Composite only' changes (e.g. `opacity`) triggers __STYLE__ and __COMPOSITE__. There is a list where you can see which layout step is triggered. [https://csstriggers.com/](https://csstriggers.com/)

Only __COMPOSITE__ can be calculated by the device GPU. To use 'composite only' changes is the best performing way for CSS animations. But there is an issue: each browser render engine works different. A change triggers in one browser __PAINT__ and in another browser only __COMPOSITE__. Therefore there is no general solution.

### our solution / agreement
We want to try to make all css animations only with `transform` and `opacity` as you can see in the [tl;dr](#tldr---the-short-version) section. If you need a time control you can also use `animation` with `@keyframes`. 

### good to know
Our goal is to show all css animation with 60 FPS - which means each frame is 16ms long. Not much time. Every animation step lasting longer than 16 ms is discarded. The animation then flickers.

### example
__variant 1__
```css
.element {
  animation: move 3s linear;
}

@keyframes move {
  0% {
    top: 10px;
  }
  100% {
    top: 100px;
  }
}
```

__variant 2__
```css
.element {
  transform: translateY(90px); 
  transition: transform 3s linear;
}
```

Both variants do exactly the same, the `.element` goes down 90px. It's not about `animation` vs. `transform` - it's `top` vs. `translateY()`. __Variant 2__ would be the better solution because this triggers in Chrome and Firefox only __COMPOSITE__ - which is GPU based calculated and therefore a smoother animation.