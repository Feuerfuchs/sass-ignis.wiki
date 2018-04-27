Ignis' main feature is its BEM system which was developed over the course of two years. Features include:

- **Full [BEM](https://en.bem.info/) and [BEMIT](https://csswizardry.com/2015/08/bemit-taking-the-bem-naming-convention-a-step-further/) support:** Namespaced blocks, suffixes, states, and so on.
- **Robustness:** Most selector-related operations use SASS' native selector functions instead of manual parsing and assembling.
- **Quality:** All mixins generate optimal selectors with a minimal degree of specificity.
- **Safety:** All mixins perform checks if they are used correctly.
- **Flexibility:** Mix BEM selectors and other selectors however you like — the BEM system will adapt.
- **Rules:** The BEM system allows you to set rules that control how the BEM mixins may or may not be used.

**Overview:**

- **[When the BEM system can be useful](#when-the-bem-system-can-be-useful)**
- **[Comparison](#comparison)**
- **[Configuration](#configuration)**
- **[Validators](#validators)**
- [Mixin reference](#mixin-reference)
    - **[Block](#block)**
    - **[Element](#element)**
    - **[Modifier](#modifier)**
    - **[Suffix](#suffix)**
    - **[State](#state)**
    - [Relations](#relations)
        - **[Composition](#composition)**
        - **[Related element](#related-element)**
        - **[Twin element](#twin-element)**
        - **[Block at theme](#block-at-theme)**
    - **[Multi](#multi)**

## When the BEM system can be useful

### 1. It reduces cognitive load and prevents errors

SASS by itself is already well-equipped to support simple BEM selectors without involving any kind of mixins or variables:

```scss
.block {
    // decl 1
    
    &__element {
        // decl 2
    
        &--modifier {
            // decl 3
        }
    }
    
    &--modifier {
        // decl 4
    }
}
```

But things get more complicated the moment you need to reference a selector that precedes the current one.
Consider this example:

```scss
.block {
    // decl 1
    
    &:hover {
        // decl 2
    
        &__element {
            // decl 3
        }
    }
}
```

This will produce `.block:hover__element`, which is obviously not what you wanted.
You'll have to use an alternative solution like this:

```scss
.block {
    // decl 1
    
    $block: &;
    &:hover {
        // decl 2
    
        #{$block}__element {
            // decl 3
        }
    }
}
```

So whenever you encounter a case where the ampersand won't suffice, you have to create all the necessary variables and assemble the selector yourself. Not only does this redirect your attention from designing to writing valid selectors, it's also easy to make errors that aren't immediately obvious.

The BEM system will automatically generate valid selectors, and if it's used in a way that doesn't make sense, it will emit an error telling you so.

### 2. It can enforce rules

Linters help you ensure that your CSS or SASS code adheres to a certain set of rules. In the same vein, the BEM system allows you to enforce rules about how BEM mixins may or may not be used:
1. **Built-in rules.** There is, for example a rule for nested elements: You can either allow it so that selectors like `.block__elem1 .block__elem2` are valid, you can append the nested selector name to the current selector so that selectors like `.block__elem1__elem2` will be generated, or you can ban nesting altogether so that errors are emitted.
2. **Validators.** These are custom functions that will be called before a BEM entity is created. They can accept or reject the mixin usage.

## Comparison

The following table compares feature between Ignis, [sass-bem](https://github.com/zgabievi/sass-bem), [bem-sass](https://github.com/jaeseungyum/bem-sass) and [bem-constructor](https://github.com/danielguillan/bem-constructor).

| Feature                                    | sass-bem                       | bem-sass                      | bem-constructor               | Ignis                       |
| ------------------------------------------ | ------------------------------ | ----------------------------- | ----------------------------- | --------------------------- |
| BEM support                                | Yes                            | Yes                           | Yes                           | Yes                         |
| BEMIT support                              | No                             | Partial                       | Yes                           | Yes                         |
| Immutable CSS support                      | No                             | Yes                           | Yes                           | Yes                          |
| Support for mixing with non-BEM selectors  | Limited                        | No                            | No                            | Yes                         |
| Safety checks                              | No                             | Yes <sup>1</sup>              | Yes <sup>2</sup>              | Yes <sup>3</sup>            |
| Custom validation                          | No                             | No                            | No                            | Yes                         |
| Generate multiple entities at once         | Yes                            | No                            | No                            | Yes                         |
| Additional mixins                          | Yes <sup>4</sup>               | No                            | No                            | No                          |

<sup>1</sup>: Definition order can be enforced according to used block namespace, mixins check if they are used correctly (basic)  
<sup>2</sup>: Mixins check if they are used correctly (very restrictive)  
<sup>3</sup>: Definition order can be enforced with assertions and custom validators, mixins check if they are used correctly, user-configurable restrictions  
<sup>4</sup>: Additional mixins for states (checked, enabled, editable, etc.), pseudo elements (before, after) and pseudo selectors (first, last, etc.)

## Configuration

| Variable                         | Description                                                                    | Default value                           |
| -------------------------------- | ------------------------------------------------------------------------------ | -------------------------------------------- |
| `$ig-bem-element-separator`      | Character sequence that separates an element from its block                    | `'__'`                      |
| `$ig-bem-modifier-separator`     | Character sequence that separates a modifier from its block or element         | `'--'`                                  |
| `$ig-bem-suffix-separator`       | Character sequence that separates a suffix from its block, element or modifier | `'\\@'`                                 |
| `$ig-bem-namespaces`             | Namespaces for all block types | `( utility: 'u', object: 'o', component: 'c', layout: 'l', scope: 's', theme: 't', js: 'js', qa: 'qa', hack: '_' )` |
| `$ig-bem-max-depth`              | Restriction of how many BEM mixins can nested at most                          | `99`                                    |
| `$ig-bem-element-nesting-policy` | Indicates how nested elements should be handled.<br>'allow' means elements will be nested.<br>'disallow' means an error will be emitted.<br>'append' means the element name will be appended to the parent element.          | `'allow'`                               |
| `$ig-bem-context-id`             | The ID of the context stack created by the BEM system.                         | `'bem'`                               |

## Validators

Validators are custom functions that will be called before a BEM entity is created.
They check if the current mixin usage is valid or not and thus they are a flexible way to let you implement your own rules.

Validator functions receive the following information:

1. BEM entity type
2. Arguments passed to the mixin
3. The generated selector
4. The generated context, if any

Additionally, the [context stack](Context-stacks) used by the BEM system can be examined.

### Usage

#### Adding / removing a validator

`ig-bem-add-validator($func-name, $func-names...)`  
`ig-bem-remove-validator($func-name, $func-names...)`

In both cases, `$func-name`/`$func-names` is the name of a validator function.

#### Validator specification

`validator($type, $args, $selector, $context)`

- `$type` is the BEM entity type
- `$args` is a map of arguments passed to the BEM mixin
- `$selector` is the generated selector
- `$context` is the generated context, or null

It must return a list with two items:
1. `true` if the mixin usage is valid, otherwise `false`.
2. A string with the rejection reason (can be empty if the mixin usage is valid).

### Built-in validators

#### ig-bem-validator--enforce-namespace-order

Namespaced blocks must be defined in an order that depends on their namespace.
The default order is determined by the key order in `$ig-bem-namespaces`, though you can define your own order by setting `$ig-bem-namespace-order` to a list where all items have to be a key from `$ig-bem-namespaces`.
You may leave out block namespaces if their ordner doesn't matter.

#### ig-bem-validator--immutable-entities

Makes all BEM entities immutable, which means once an entity is defined, it can't be redefined later on.
The benefits of this appraoch are explained in [this article about immutable CSS](https://csswizardry.com/2015/03/immutable-css/).

## Mixin reference

**Note:** Shortcodes require importing the _bem-shortcodes_ file.

### Block

`ig-bem-block($name, $type: null)` — Generate a new BEM block, optionally with a type which adds a namespace prefix to the name.

#### Usage

```scss
@include ig-bem-block('button', 'object') {
    // decl
}

// Produces:

.o-button {
    // decl
}
```

#### Alternatives

| Alternative                        | Alias for                                               |
| ---------------------------------- | ------------------------------------------------------- |
| `ig-bem-object($name)`             | `ig-bem-block($name, 'object')`                         |
| `ig-bem-component($name)`          | `ig-bem-block($name, 'component')`                      |
| `ig-bem-layout($name)`             | `ig-bem-block($name, 'layout')`                         |
| `ig-bem-utility($name)`            | `ig-bem-block($name, 'utility')`                        |
| `ig-bem-scope($name)`              | `ig-bem-block($name, 'scope')`                          |
| `ig-bem-theme($name)`              | `ig-bem-block($name, 'theme')`                          |
| `ig-bem-js($name)`                 | `ig-bem-block($name, 'js')`                             |
| `ig-bem-qa($name)`                 | `ig-bem-block($name, 'qa')`                             |
| `ig-bem-hack($name)`               | `ig-bem-block($name, 'hack')`                           |

#### Shortcodes

| Original                           | Shortcodes                                              |
| ---------------------------------- | ------------------------------------------------------- |
| `ig-bem-block($name, $type: null)` | `block($name, $type: null)`<br> `b($name, $type: null)` |
| `ig-bem-object($name)`             | `object($name)`<br>`ob($name)`                          |
| `ig-bem-component($name)`          | `component($name)`<br>`cb($name)`                       |
| `ig-bem-layout($name)`             | `layout($name)`<br>`lb($name)`                          |
| `ig-bem-utility($name)`            | `utility($name)`<br>`ub($name)`                         |
| `ig-bem-scope($name)`              | `scope($name)`<br>`sb($name)`                           |
| `ig-bem-theme($name)`              | `theme($name)`<br>`tb($name)`                           |
| `ig-bem-js($name)`                 | `js($name)`                                             |
| `ig-bem-qa($name)`                 | `qa($name)`                                             |
| `ig-bem-hack($name)`               | `hack($name)`                                           |

### Element

`ig-bem-element($name, $names...)` — Generate one ore multiple BEM elements. Elements may be nested depending on what `$ig-bem-element-nesting-policy` is set to.

#### Usage

```scss
@include ig-bem-component('figure') {
    // decl 1
    
    @include ig-bem-element('caption') {
        // decl 2
    }
    
    @include ig-bem-element('another', 'more') {
        // decl 3
    }
}

// Produces:

.c-figure {
    // decl 1
}

.c-figure__caption {
    // decl 2
}

.c-figure__another,
.c-figure__more {
    // decl 3
}
```

#### Shortcodes

- `element($name, $names...)`
- `e($name, $names...)`

### Modifier

`ig-bem-modifier($name, $names...)` — Generate one or multiple BEM modifiers for a block, element or another modifier. 

#### Usage

```scss
@include ig-bem-component('menu') {
    // decl 1
    
    @include ig-bem-modifier('open') {
        // decl 2
    }
    
    @include ig-bem-element('item') {
        // decl 3
    
        @include ig-bem-modifier('larger', 'evenlarger') {
            // decl 4
        }
    }
    
    @include ig-bem-modifier('appearance') {
        // decl 5
        
        @include ig-bem-modifier('open') {
            // decl 6
        }
        
        @include ig-bem-modifier('round' true) {
            // decl 7
        }
    }
}

// Produces:

.c-menu {
    // decl 1
}

.c-menu--open {
    // decl 2
}

.c-menu__item {
    // decl 3
}

.c-menu__item--larger,
.c-menu__item--evenlarger {
    // decl 4
}

.c-menu--appearance {
    // decl 5
}

.c-menu--appearance.c-menu--open {
    // decl 6
}

.c-menu--appearance--round {
    // decl 7
}
```

#### Shortcodes

- `modifier($name, $names...)`
- `m($name, $names...)`

### Suffix

`ig-bem-suffix($name)` — Generate a new BEMIT suffix. These are commonly used to generate media query-dependent classes.

#### Usage

```scss
@include ig-bem-utility('hidden') {
    // decl 1
    
    @include ig-bem-suffix('phone') {
        @media (max-width: 320px) {
            // decl 2
        }
    }
    
    @include ig-bem-modifier('mod') {
        // decl 3
    
        @include ig-bem-suffix('phone') {
            @media (max-width: 320px) {
                // decl 4
            }
        }
    }
    
    @include ig-bem-element('child') {
        // decl 5
    
        @include ig-bem-suffix('phone') {
            @media (max-width: 320px) {
                // decl 6
            }
        }
    
        @include ig-bem-modifier('anothermod') {
            // decl 7
    
            @include ig-bem-suffix('phone') {
                @media (max-width: 320px) {
                    // decl 8
                }
            }
        }
    }
}

// Produces:

.u-hidden {
    // decl 1
}

@media (max-width: 320px) {
    .u-hidden\@phone {
        // decl 2
    }
}

.u-hidden--mod {
    // decl 3
}

@media (max-width: 320px) {
    .u-hidden--mod\@phone {
        // decl 4
    }
}

.u-hidden__child {
    // decl 5
}

@media (max-width: 320px) {
    .u-hidden__child\@phone {
        // decl 6
    }
}

.u-hidden__child--anothermod {
    // decl 7
}

@media (max-width: 320px) {
    .u-hidden__child--anothermod\@phone {
        // decl 8
    }
}
```

#### Shortcodes

- `suffix($name)`
- `s($name)`

### State

`ig-bem-is($state, $states...)`, `ig-bem-has($state, $states...)` — Generate a new BEMIT state class. It usually indicates a temporary state.

#### Usage

```scss
@include ig-bem-component('menu') {
    // decl 1
    
    @include ig-bem-is('open') {
        // decl 2
    }
    
    @include ig-bem-element('item') {
        // decl 3
    
        @include ig-bem-has('subitems') {
            // decl 4
        }
    }
}

// Produces:

.c-menu {
    // decl 1
}

.c-menu.is-open {
    // decl 2
}

.c-menu__item {
    // decl 3
}

.c-menu__item.has-subitems {
    // decl 4
}
```

#### Shortcodes

- `is($state, $states...)`
- `has($state, $states...)`

### Relations

#### Composition

`ig-bem-composed-of($block, $blocks...)` — Indicate what other blocks the current block, element,... is composed of. It's an assertion that throws an error if one of the blocks is not found. This way, you can make sure blocks are defined in the right order.

##### Usage

```scss
@include ig-bem-object('button') {
    // decl 1
}

@include ig-bem-component('menu') {
    // decl 2
    
    @include ig-bem-element('item') {
        @include ig-bem-composed-of('button' 'object');
        
        // decl 3
    }
}

// Produces:

.o-button {
    // decl 1
}

.c-menu {
    // decl 2
}

.c-menu__item {
    // decl 3
}
```

##### Shortcodes

- `composed-of($block, $blocks...)`
- `co($block, $blocks...)`

#### Related element

`ig-bem-related-element($sign, $name, $names...)` — Generate a new BEM element that is related to the current element.

##### Usage

```scss
@include ig-bem-component('menu') {
    // decl 1
    
    @include ig-bem-element('item', 'separator') {
        // decl 2
    
        @include ig-bem-related-element('+', 'item', 'separator') {
            // decl 3
        }
    }
}

// Produces:

.c-menu {
    // decl 1
}

.c-menu__item
.c-menu__separator {
    // decl 2
}

.c-menu__item + .c-menu__item,
.c-menu__item + .c-menu__separator,
.c-menu__separator + .c-menu__item,
.c-menu__separator + .c-menu__separator {
    // decl 3
}
```

##### Alternatives

| Alternative                                       | Alias for                                                                 |
| ------------------------------------------------- | ------------------------------------------------------------------------- |
| `ig-bem-sibling-element($name, $names...)`        | `ig-bem-related-element('~', $name, $names...)`                           |
| `ig-bem-next-element($name, $names...)`           | `ig-bem-related-element('+', $name, $names...)`                           |

##### Shortcodes

| Original                                          | Shortcodes                                                                |
| ------------------------------------------------- | ------------------------------------------------------------------------- |
| `ig-bem-related-element($sign, $name, $names...)` | `related-element($sign, $name, $names...)`<br>`re($sign, $name, $names...)` |
| `ig-bem-sibling-element($name, $names...)`        | `sibling-element($name, $names...)`<br>`se($name, $names...)`               |
| `ig-bem-next-element($name, $names...)`           | `next-element($name, $names...)`<br>`ne($name, $names...)`                  |

#### Twin element

`ig-bem-next-twin-element` — Generate a copy of the current element as next sibling to itself.

##### Usage

```scss
@include ig-bem-component('menu') {
    // decl 1
    
    @include ig-bem-element('item', 'separator') {
        // decl 2
    
        @include ig-bem-next-twin-element {
            // decl 3
        }
    }
}

// Produces:

.c-menu {
    // decl 1
}

.c-menu__item
.c-menu__separator {
    // decl 2
}

.c-menu__item + .c-menu__item,
.c-menu__separator + .c-menu__separator {
    // decl 3
}
```

##### Shortcodes

- `next-twin-element`
- `te`

#### Block at theme

`ig-bem-at-theme($name, $names...)` — Generate rules that change the appearance of a block if a theme is active.

##### Usage

```scss
@include ig-bem-component('menu') {
    // decl 1
    
    @include ig-bem-element('item') {
        // decl 2
    
        @include ig-bem-modifier('small') {
            // decl 3
        }
    }
    
    @include ig-bem-at-theme('dark') {
        // decl 4
    
        @include ig-bem-element('item') {
            // decl 5

            @include ig-bem-modifier('small') {
                // decl 6
            }
        }
    }
}

// Produces:

.c-menu {
    // decl 1
}

.c-menu__item {
    // decl 2
}

.c-menu__item--small {
    // decl 3
}

.t-dark .c-menu,
[class*=' t-'] .t-dark .c-menu {
    // decl 4
}

.t-dark .c-menu,
[class*=' t-'] .t-dark .c-menu__item {
    // decl 5
}

.t-dark .c-menu,
[class*=' t-'] .t-dark .c-menu__item--small {
    // decl 6
}
```

##### Shortcodes

- `at-theme($name, $names...)`
- `at($name, $names...)`


### Multi

`ig-bem-multi($first, $others...)` — Define multiple unrelated entities and even your own selectors at once. Accepts any function that returns a list of two items: 1. the produced selector, 2. the context to push or null. About the 2nd item, if it's not null, it has to be a list with 2 items: 1. the context id, 2. the context data.

#### Usage

```scss
@include ig-bem-object('buttonstrip') {
    // decl 1
     
    @include ig-bem-multi('modifier:' 'mod', 'element:' 'button' 'separator', '> a') {
        // decl 2
    }
}

// Produces:

.o-buttonstrip {
    // decl 1
}

.o-buttonstrip--mod {
    // decl 2
}

.o-buttonstrip__button,
.o-buttonstrip__separator {
    // decl 2
}

.o-buttonstrip > a {
    // decl 2
}
```

#### Shortcodes

- `multi($first, $others...)`