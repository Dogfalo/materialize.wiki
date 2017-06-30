To properly utilize grids in Materialize grids, you'll have to understand `s`, `m` and `l` classes. These describe the width of the columns when the screen size is small, medium and large. By combining these classes together, and you'll be able to adapt the layout responsively, like on the example below. Notice that the full column width always adds up to 12.

```html
<div class="row">
      <div class="col s6 m2 l4">1</div>
      <div class="col s6 m10 l8">2</div>
</div>
```
Check [this interactive screencast](https://scrimba.com/casts/cast-1950) to get a proper walkthrough of this feature.