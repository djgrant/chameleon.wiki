### Selector naming

`.[block][-element][-version | --modifier]`

`.block` is the root level element of the component.

`.typeofBlock` - use natural language and pascal case to disambiguate things.

`.block-element` represents a descendent of `.block` that helps form `.block` as a whole.

`.block-version` represents a different version of `.block`.

`.block--modifier` represents a set of rules that modify `.block` (more about this later)

Always use full names unless the meaning of the abbreviation is completely obvious e.g. 'nav'.


##### Selector checklist 

Use this table to verify that your selectors are correctly composed. 

Usage | Type of word | Examples
--- | --- | ---
block, element | noun | **.horizontalNav**-**item**-highlighted-on-mobile
modifier, helper | adjective (or noun if no adjective is available) | .horizontalNav-item-**highlighted**-on-mobile, **.padded**
media state | preposition-noun | **.on-mobile**, .visibile-**on-tablet**
application state | verb-adjective | **.is-active**, **.is-previous**, .modal-**is-open**
placeholder, mixin | verb | **%insert**-loading-image, **+hide**


### Wrappers

There are 3 types of wrappers for blocks and elements: wrapper, inner and group.

`.[block | block-element | element][-version | --modifier][-group | -wrapper | -inner]`

`.block-wrapper` is an optional container used for layout e.g. height: 100%.

`.block-inner` is an optional container used to for layout e.g. centring contents.

`.block-group` is an optional container used to group a set of matching elements.

##### Groups

Groups allow you to create selectors that represent a group of elements via their parent and are defined as:

`.[element-][-version | --modifier]-group`

For readability and clarity, `-group` always proceeds the singular element name:

```
.control-group
  position: relative
```

You can create versions of all the elements within a group:

```
.control--inline-group
  @extend .control-group
  .Control
    display: inline-block
```

You could also create a version of the group itself:

```
.control-group--inline
  @extend .control-group
  display: inline-block
```

You can also create a group that targets all its children:

```
.stacked-group > *
  margin-bottom: rem(20)

.stacked-group > *:last-child
  margin-bottom: 0
```

This would allow you to build a set of stacked modules without modifying (or applying helpers to) each individual element.

```
<div class="stacked-group">
  <div class="module"></div>
  <div class="module"></div>
  <div class="module"></div>
</div>
```


### Stacking classes 

It is often more efficient to create multiple classes to modify the base class. A double hyphen delimeter can be used to represent this usage.

```
<div class="verticalTabs-nav verticalTabs-nav--short"></div>
```

```
.verticalTabs-nav
  display: inline-block
  height: rem(50)

.verticalTabs-nav--short
  height: rem(30)
```

### Silent classes (placeholders)

```
%img-loading
  width: rem(16)
  height: rem(16)
  background-image: inline-image('ui/loading16.gif')

%insert-img-loading
  &:before
    content: ''
    position: absolute
    top: 50%
    left: 50%
    margin: -rem(8) 0 0 -rem(8)
    @extend %img-Loading
```

### Mixins/Functions

verb-noun:

```
@function remove-unit($number){
 @return $number / ($number * 0 + 1);
}
```

### Writing rulesets

* Sass syntax
* 2 space indented
* No vendor prefixes
* Declarations in relevance (not alphabetical) order

##### Property Ordering

1. Sass specifics
2. Position
3. Box model
4. Typography
5. Decorative