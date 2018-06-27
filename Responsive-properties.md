[Fluid typography](https://www.smashingmagazine.com/2016/05/fluid-typography/) is a technique where font sizes dynamically respond to the viewport size using viewport units like `vw`, `vh` and so on.
Ignis provides mixins that can apply this concept to any property that accepts a numeric input.

## Usage

`ig-responsive-property($props, $responsive-map, $fluid: true)`

- `$props` is either a string or a list of strings that stand for the properties the fluid value is applied to.
- `$responsive-map` is a map with the keys standing for a viewport width and the values standing for the value the fluid property has at that viewport width. If you use [include-media](https://include-media.com/), this mixin also supports named breakpoints.
- `$fluid` indicates if properties smoothly transition from one viewport to the next.

### Shortcodes (requires importing the _responsive-shortcodes_ file)

- `responsive($props, $responsive-map, $fluid: true)`

## Configuration

| Variable                            | Description                                                           | Default value |
| ----------------------------------- | --------------------------------------------------------------------- | ------------- |
| `$ig-responsive-support-named-viewports` | If true, named viewports will be supported if a compatible $breakpoints map exists. This is the case with [include-media](https://include-media.com/), for example. | true          |

## Examples

### 1. Fluid font-size

```scss
.title {
    @include ig-responsive-property(font-size, ( 20rem: 2.1rem, 40rem: 2.6rem, 60rem: 3.5rem ));
}
```

### 2. Fluid padding

```scss
.title {
    @include ig-responsive-property(padding, ( 20rem: 2.1rem, 40rem: 2.6rem, 60rem: 3.5rem ));
}
```

### 3. Fluid horizontal padding

```scss
.title {
    @include ig-responsive-property(padding-left padding-right, ( 20rem: 2.1rem, 40rem: 2.6rem, 60rem: 3.5rem ));
}
```

### 4. Named breakpoints

```scss
.title {
    @include ig-responsive-property(padding, ( phone: 2.1rem, tablet: 2.6rem, desktop: 3.5rem ));
}
```