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

