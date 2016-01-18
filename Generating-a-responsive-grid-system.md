One of the defining feature of Chameleon is that no CSS is generated until you explicitly declare some classes to be declared.

Let's get started by adding some building blocks of a responsive grid:

```scss
@import "chameleon";

@include defaults();
@include row-defaults("row");
@include col-defaults("col");

@include classes("cols-spaced", $on: ("base" "fablet-up" "tablet-up" "desktop-up"));
@include classes("cols-to-rows", $on: ("base" "mobile" "fablet-down" "tablet-down"));

@include classes("col-1-2", $on: "base");
@include classes("col-1-3", $on: "base");
@include classes("col-1-4", $on: "base");

@include classes("rows-spaced", $on: "base");
@include classes("cols-spaced", $on: "base");

// If you're not minfiying HTML
// Adjust this to work with your typeset
.row {
  letter-spacing: -0.3em
}
```
Here we use the default breakpoint expressions defined by Chameleon to generate classes that work for different viewport sizes.

Now, import your stylesheet into your page and add some markup:

```html
<div class="row cols-spaced">
  <div class="col-1-2">
    <div class="panel">Half</div>
  </div>
  <div class="col-1-2">
    <div class="panel">Half</div>
  </div>
</div>
```

Congrats! You just generated a super easy to use, easily customisable, responsive grid system.

[Read more about the grid system](https://github.com/djgrant/chameleon/wiki/Grid).