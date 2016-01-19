### Contents

- [Usage](#usage)
- [Visibility](#visibility)
- [Box model](#box-model)
- [Position](#position)

### Usage

Chameleon comes with a number of useful helpers. These can be generated as actual CSS using the `classes` mixin.

```scss
@include classes("hidden");
// Generates:
// .hidden {
//   display: none !important
//   visibility: hidden
// }

// Usage :
// <div class="hidden"></div>

@include classes("padded-right", $on: ("base, mobile, mobile-up");
// Generates:
// .padded-right {
//   padding-right: 20px;
// }

// @media (screen and (min-width: 1040px)) {
//   .padded-right-on-tablet-up {
//     padding-right: 20px;
//   }
// }

// Usage :
// <div class="padded-right-on-tablet-up"></div>
```
### Visibility

##### `hidden`

Hides element from both screenreaders and browsers

```scss
@include classes("hidden");
```

https://github.com/djgrant/chameleon/blob/master/assets/stylesheets/helpers/_visibility.sass#L5

##### `concealed`

```scss
@include classes("concealed");
```

Hides element only visually, but keeps it available for screen readers

https://github.com/djgrant/chameleon/blob/master/assets/stylesheets/helpers/_visibility.sass#L10

##### `camouflaged`

```scss
@include classes("camouflaged");
```

Hides element visually and from screen readers, but maintain layout

https://github.com/djgrant/chameleon/blob/master/assets/stylesheets/helpers/_visibility.sass#L23

### Box model

##### `widest`

Makes an element a block and expand it to the full width of its parent.

```scss
@include classes("widest");
```

https://github.com/djgrant/chameleon/blob/master/assets/stylesheets/helpers/_box.sass#L1


### Position

##### `aligned-[left|center|right]`

Aligns inline children elements or text.

```scss
@include classes("aligned-left");
@include classes("aligned-center");
@include classes("aligned-right");
```

https://github.com/djgrant/chameleon/blob/master/assets/stylesheets/helpers/_position.sass#L1-L7

##### `expanded`

Expands the element to contain any floated elements inside of it (clearfix technique).

```scss
@include classes("expanded");
```

https://github.com/djgrant/chameleon/blob/master/assets/stylesheets/helpers/_position.sass#L10


##### `child-centered`

Centers the child element horizontally and vertically.

```scss
@include classes("child-centered");
```
https://github.com/djgrant/chameleon/blob/master/assets/stylesheets/helpers/_position.sass#L20