# <a>

[The HTML anchor element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a)

## Description

The anchor element can be clicked by the user. When it is clicked, it navigates to `href`.

## Attributes

`href`: A hyper reference, aka URL

## Usage

This link will navigate to google.com when it is clicked.
```html
<a href = "google.com"></a>
```

## Default Event handlers

`click`: Pushes the `href` attribute onto the `Navigator` if given

`auxclick`: Same as click

```py
def on_click(self):
    if href := self.attrs.get("href"):
        Navigator.push(href)
    else:
        log_error("Anchor without href clicked")
```

## Further Development

### Context Menu
The <a> Element will get a custom context menu. The content is not determined yet, but should be configurable by the user by setting some attribute of the `positron.Element.AnchorElement` class. 

### Make <a> draggable
For this, a Draggable API needs to be designed first. 

### `download` or `download = filename`
The linked document will be downloaded instead of being navigated to. What happens then is not decided yet, but probably the default editor will just open up at the location of the already saved file. Or it could open a save dialogue and suggest the file. 

### `disabled`
The link is disabled, its default color becomes more of a gray instead of blue, the anchor element generally behaves more like a "normal" element, has no drag, no pointer cursor and has no default click behavior. The context menu is also the default context menu. 

### Maybe `type`
https://developer.mozilla.org/en-US/docs/Web/HTML/Element/a#attr-type