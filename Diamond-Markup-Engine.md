# Diamond
**Diamond** is the name of the new GUI system planned for the Concordia "da Vinci" refactor milestone, and is a dramatic improvement on MarkupEngine in almost every way.

## Example of Diamond markup engine XML node
Very similar to HTML and CSS, even moreso than MarkupEngine. Best described as a proprietary limited subset of HTML and CSS, radically simplified, with widget-specific nodes.
`<Window id="id" class="class" style="visibility: hidden"></Window>`

## Diamond styles
Every widget has different styles that can be applied to it. Internally, these are book-kept by a proprietary `std::map< std::string, stx::any >` hashtable, using the `stx::any` library for type erasure. They can be changed using a stylesheet that overrides the default values.

|Key                            |Value                                             |Default             |
|-------------------------------|--------------------------------------------------|--------------------|
| `z-order`                     | `0` to max unsigned int                          | `0`                |
| `visibility`                  | `visible`/`hidden`                               | `visible`          |
| `dark-primary-color`          | `#RRGGBBAA`                                      | `#0097A7FF`        |
| `primary-color`               | `#RRGGBBAA`                                      | `#00BCD4FF`        |
| `light-primary-color`         | `#RRGGBBAA`                                      | `#B2EBF2FF`        |
| `accent-color`                | `#RRGGBBAA`                                      | `#9E9E9EFF`        |
| `primary-text-color`          | `#RRGGBBAA`                                      | `#212121FF`        |
| `secondary-text-color`        | `#RRGGBBAA`                                      | `#757575FF`        |
| `icon-color`                  | `#RRGGBBAA`                                      | `#FFFFFFFF`        |
| `divider-color`               | `#RRGGBBAA`                                      | `#BDBDBDFF`        |
| `fill-color`                  | `#RRGGBBAA`                                      | `#FAFAFAFF`        |
| `font`                        | `default`/(any loaded font)                      | `default` (Roboto) |
| `flow`                        | `ltr`/`rtl`/`ttb`/`btt`/                         | `ltr`              |
| `position`                    | `flow`/`overlay`                                 | `flow`             |
| `left`                        | `3`                                              | `0`                |
| `top`                         | `3`                                              | `0`                |
| `width`                       | `0.5` (percent)<br>`10` (`position: overlay`)    | `1.0`              |
| `height`                      | `0.5` (percent)<br>`10` (`position: overlay`)    | `1.0`              |
| `margin`                      | `3` or clockwise from top `0 1 2 3`              | `0`                |
| `padding`                     | `3` or clockwise from top `0 1 2 3`              | `5`                |
| `vertical-align`              | `top`/`middle`/`bottom`                          | `middle`           |
| `horizontal-align`            | `left`/`center`/`right`                          | `middle`           |
