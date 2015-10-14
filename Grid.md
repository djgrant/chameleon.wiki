# Grid

This section is based on [https://github.com/djgrant/chameleon](https://github.com/djgrant/chameleon).

#### Containers

```
<div class="container">1000px container</div>
<div class="container-medium">700px container</div>
<div class="container-small">500px container</div>
<div class="container-tiny">250px container</div>
```

#### A basic grid

```
<div class="row">
  <div class="col-1-2"></div>
  <div class="col-1-2"></div>
</div>
```

#### Nesting

You must not combine col- and row in one element.

```
<div class="row">
  <div class="col-1-2">
    <div class="row">
      <div class="col-1-3">
      <div class="col-1-3">
      <div class="col-1-3">
    </div>
  </div>
</div>
```



#### Reverse column order

```
<div class="row cols-reversed">
  <div class="col-1-4"></div>
  <div class="col-3-4"></div>
</div>
```

#### Column spacing (gutter)

```
<div class="row cols-spaced">
  <div class="col-1-4"></div>
  <div class="col-3-4"></div>
</div>
```

#### Row spacing (baseline gutter)

```
<div class="rows-spaced">
  <div class="row"></div>
  <div class="row"></div>
</div>
```

#### Responsive

Indicate for what devices the grid stacks.

```
<div class="row cols-to-rows-on-mobile">
  <div class="col-1-4"></div>
  <div class="col-1-2"></div>
  <div class="col-1-4"></div>
</div>
```

When the columns turn into rows they are also targeted by the `rows-spaced` class so you can have a vertical gutter between columns and a baseline gutter when the cols become rows.

```
<div class="row cols-spaced-big cols-to-rows-on-mobile rows-spaced-small">
  <div class="col-1-4"></div>
  <div class="col-1-2"></div>
  <div class="col-1-4"></div>
</div>
```

And for extreme control you can adjust the amount of spacing on certain devices.

```
<div class="row cols-spaced cols-spaced-big-on-desktop-up cols-to-rows-on-tablet-down rows-spaced-on-tablet rows-spaced-small-on-fablet-down">
  <div class="col-1-4"></div>
  <div class="col-1-2"></div>
  <div class="col-1-4"></div>
</div>
```

Although that would be a bit crazy.


#### Writing classes to stylesheet

To keep the stylesheet lightweight only write out the classes you need in your project. Adjust the list of devices in the second argument of the class mixin to reverse cols on certain devices:

```
+classes("cols-reversed", $on: (base, fablet-down, tablet-up))
```

```
<div class="row cols-reversed-on-fablet-down">
  <div class="col-1-3"></div>
  <div class="col-2-3"></div>
</div>
```

By default the classes mixin will only write the base class to the stylesheet. Device breakpoints need to be declared.

#### Supported sizes

* 1/2
* 1/3
* 1/4
* 1/5
* 1/6
* 2/3
* 2/5
* 3/4
* 3/5
* 4/5

---

<div class="text-muted">
  <span class="strong leaded-small">Files:</span>
  <code><a href="https://github.com/Lostmyname/eagle/blob/master/app/assets/stylesheets/eagle/partials/base/objects/_grid.sass" target="_blank">partials/base/objects/_grid.sass</a></code>
</div>
