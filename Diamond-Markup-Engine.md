# Diamond
**Diamond** is the name of the new GUI system planned for the Concordia "da Vinci" refactor milestone, and is a dramatic improvement on MarkupEngine in almost every way.

## Example of Diamond markup engine XML node
Very similar to HTML and CSS, even moreso than MarkupEngine. Best described as a proprietary limited subset of HTML and CSS, radically simplified, with widget-specific nodes.
`<Window id="id" class="class" style="visibility: hidden"></Window>`

## Diamond styles
Every widget has different styles that can be applied to it. Internally, these are book-kept by a proprietary `std::map< std::string, stx::any >` hashtable, using the `stx::any` library for type erasure. They can be changed using a stylesheet that overrides the default values.

|Key                            |Value                                             |Default             |
|-------------------------------|--------------------------------------------------|--------------------|
| `visibility`                  | `visible`/`hidden`                               | `visible`          |
| `dark-primary-color`          | `#RRGGBBAA`                                      | `#0097A7`          |
| `primary-color`               | `#RRGGBBAA`                                      | `#00BCD4`          |
| `light-primary-color`         | `#RRGGBBAA`                                      | `#B2EBF2`          |
| `accent-color`                | `#RRGGBBAA`                                      | `#9E9E9E`          |
| `primary-text-color`          | `#RRGGBBAA`                                      | `#212121`          |
| `secondary-text-color`        | `#RRGGBBAA`                                      | `#757575`          |
| `icon-color`                  | `#RRGGBBAA`                                      | `#FFFFFF`          |
| `divider-color`               | `#RRGGBBAA`                                      | `#BDBDBD`          |
| `font`                        | `default`/(any loaded font)                      | `default` (Roboto) |
| `flow`                        | `ltr`/`rtl`/`ttb`/`btt`/`none`                   | `ltr`              |
| `left`                        | `3` <br>Warns if parent not `flow: none`         | `0`                |
| `top`                         | `3` <br>Warns if parent not `flow: none`         | `0`                |
| `width`                       | `0.5` (percent)<br>`10` (parent `flow: none`)    | `1.0`              |
| `height`                      | `0.5` (percent)<br>`10` (parent `flow: none`)    | `1.0`              |
| `margin`                      | `3`                                              | `0`                |
| `padding`                     | `3`                                              | `5`                |
