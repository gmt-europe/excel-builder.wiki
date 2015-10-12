The Excel Builder application is a simple application that allows you to build Excel files from a simple JSON format.

The basic JSON format is as follows:

```js
{
    a1: {
        value: 'Hello world!'
    }
}
```

The root of the input file must contain a JSON object. The keys of that JSON object are the cell indexes and the values of that object describe the contents of the cell. This can either be an object itself, or a direct value, e.g.:

```js
{
    a1: 'Hello world!'
}
```

The effect of putting in the value directly is the same as when an object was specified with just the `value` key.

Excel Builder uses a relaxed JSON parser. Normally, object keys are required to be specified as a string and only the double quote can be used as a string delimiter. The JSON parser used by Excel Builder relaxes these rules and accept the format used in this document.

An example with a few properties specified is:

```js
{
    a1: {
        value: 'Green font color in bold',
        bold: true,
        fontColor: green
    },
    a2: {
        value: 'Red background',
        fill: solid,
        color: red
    }
}
```

When the above document is run through the Excel Builder application, you get the following output:

![sample output](http://i.imgur.com/6QzM18D.png)

# Supported properties

Besides the `value` property, Excel Builder supports many other properties. The supported properties are:

#### `value`

Specifies the value of the cell. The value of the cell can be a string, number or Boolean. For string values, when the string matches the regular expression `\d{4}-\d{1,2}-\d{1,2}T\d{1,2}:\d{1,2}:\d{1,2}(\.\d{1,3})?`, the string will be interpreted as a date and formatted as such. The regular expression describes the [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) date format without the timezone specification.

#### `font`

Specifies the font of the cell.

#### `size` or `fontSize`

Specifies the font size of the cell in points. This is equal to the value that Excel displays in the toolbar.

#### `bold`

A Boolean that specifies whether the font of the cell is bold.

#### `italic`

A Boolean that specifies whether the font of the cell is italic.

#### `underline`

Specifies that the font of the cell must be underlined. This property accepts any of the following strings:

* `none`
* `single`
* `double`
* `single accounting`
* `double accounting`

#### `strikeout`

A Boolean that specifies whether the font of the cell is strikeout.

#### `align` or `alignment`

Specifies the alignment of the cell. This property accepts any of the following strings:

* `default`
* `left`
* `center`
* `right`
* `justify`

#### `valign` or `verticalAlignment`

Specifies the vertical alignment of the cell. This property accepts any of the following strings:

* `top`
* `center`
* `bottom`
* `justify`

#### `fill`

Specifies the fill style of the cell. This property accepts any of the following strings:

* `none`
* `solid`
* `fine dots`
* `alt bars`
* `sparse dots`
* `thick horizontal bars`
* `thick vertical bars`
* `thick backward diagonal`
* `thick forward diagonal`
* `bit spots`
* `bricks`
* `thin horizontal bands`
* `thin vertical bands`
* `thin backward diagonal`
* `thin forward diagonal`
* `squares`
* `diamonds`
* `less dots`
* `least dots`

#### `border`

Specifies the border style of the cell. This property accepts any of the following strings:

* `none`
* `thin`
* `medium`
* `dashed`
* `hair`
* `thick`
* `double`
* `dotted`
* `medium dashed`
* `dash dot`
* `medium dash dot`
* `dash dot dot`
* `medium dash dot dot`
* `slanted dash dot`

#### `fontColor`, `foreColor` or `textColor`

Specifies the font color of the cell. This property accepts any of the following strings:

* `black`
* `brown`
* `olive green`
* `dark green`
* `dark teal`
* `dark blue`
* `indigo`
* `80%`
* `orange`
* `dark yellow`
* `green`
* `teal`
* `blue`
* `blue grey`
* `50%`
* `red`
* `light orange`
* `lime`
* `sea green`
* `aqua`
* `light blue`
* `violet`
* `40%`
* `pink`
* `gold`
* `yellow`
* `bright green`
* `turquoise`
* `dark red`
* `sky blue`
* `plum`
* `25%`
* `rose`
* `light yellow`
* `light green`
* `light turquoise`
* `pale blue`
* `lavender`
* `white`
* `cornflower blue`
* `lemon chiffon`
* `maroon`
* `orchid`
* `coral`
* `royal blue`
* `light cornflower blue`
* `tan`

#### `color` or `backColor`

Specifies the background color of the cell. Note that for this color to appear, a `fill` other than `none` must be specified, e.g. `solid`. This property accepts the same values as the `fontColor` property.

#### `height` and `width`

The `height` and `width` properties specified the row height and column width. Note that these properties put on a single cell, but apply to the full row or column. When multiple cells in a row have a height specified, or multiple cells in a column had a width specified, the largest value is used.

#### `span`, `colspan` or `columnSpan`

Specifies the number of columns the cell must span.

#### `vspan`, `rowspan` or `rowSpan`

Specifies the number of rows the cell must span.
