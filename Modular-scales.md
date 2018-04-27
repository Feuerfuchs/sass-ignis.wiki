From the description of [modularscale-sass](https://github.com/modularscale/modularscale-sass):

> A modular scale is a list of values that share the same relationship. These values are often used to size type and create a sense of harmony in a design. Proportions within modular scales are all around us from the spacing of the joints on our fingers to branches on trees. These natural proportions have been used since the time of the ancient Greeks in architecture and design and can be a tremendously helpful tool to leverage for web designers.

Ignis provides a mixin to create basic and multi-stranded modular scales.
It's a lightweight alternative to modularscale-sass.

## Usage

### Main function

`ig-harmony-modular-scale($times, $base, $ratio)` — Generates a modular scale and returns a value from it (according to `$times`).

- `$times` is the position from the base value. It can be a positive or negative integer value.
- `$base` is either a single base value or a list of multiple base values (to generate a multi-stranded modular scale).
- `$ratio` is the ratio used to generate all values in the modular scale.

### Fluid mixin

`ig-fluid-modular-scale($props, $times, $fluid-map)` — Combines modular scales with [fluid properties](Fluid-properties), i.e. you can use different modular scales for different viewport widths.

- `$props` is either a string or a list of strings that stand for the properties the fluid value is applied to.
- `$times` is the position from the base value. It can be a positive or negative integer value.
- `$fluid-map` is a map with the keys standing for a viewport width and the values standing for the modular scale to use at that viewport width. If you use include-media, this mixin also supports named breakpoints.

### Shortcodes (requires importing the _harmony-shortcodes_ file)

| Original                                             | Shortcodes                                              |
| ---------------------------------------------------- | ------------------------------------------------------- |
| `ig-harmony-modular-scale($times, $base, $ratio)`    | `modular-scale($times, $base, $ratio)`<br> `ms($times, $base, $ratio)` |
| `ig-fluid-modular-scale($props, $times, $fluid-map)` | `fluid-modular-scale($prop, $times, $fluid-map)`<br>`fluid-ms($prop, $times, $fluid-map)`                          |

## Examples

### Regular modular scale

```scss
$mod-scale: 1em 2em, 1.1;

h1 {
   font-size: ig-harmony-modular-scale(3, $mod-scale...); // Will be: 1.128em
}
h2 {
   font-size: ig-harmony-modular-scale(2, $mod-scale...); // Will be: 1.1em
}
h3 {
   font-size: ig-harmony-modular-scale(1, $mod-scale...); // Will be: 1.026em
}
```

### Fluid modular scale

```scss
$fluid-mod-scale: (
    320px: (1rem 2rem, 1.1),
    640px: (1rem 2rem, 1.2)
);

h1 {
    @include ig-fluid-modular-scale(font-size, 3, $fluid-mod-scale);
}
h2 {
    @include ig-fluid-modular-scale(font-size, 2, $fluid-mod-scale);
}
h3 {
    @include ig-fluid-modular-scale(font-size, 1, $fluid-mod-scale);
}
```