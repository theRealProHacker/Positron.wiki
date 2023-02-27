This is a definitely incomplete list

### HTML
- Many attributes like `srcset`, `cors` or `referer` are just unnecessary
- Additionally, many `width` and `height` attributes will be ignored in favor of using CSS styling. 
- `a`-Elements ignore `target`
- `html` has its size set to the screen's size (`body{height:100%}` works)
- any `aria` attributes are ignored right now. 
- To link CSS, you can just use style tags. `<style src="style.css"></style>`
    - [Why?](https://youtu.be/zyNhxN6sToM?t=415)

### CSS
1. Numbers in CSS can be written with a trailing `.`  
Example: `line-height: 1.`
2. In CSS, `-10` is parsed as the minus sign and a number token. However, I consider this a bug, and it causes problems all over the place: `calc(12px+-10px)` is invalid and not parsed as (`12px`)`+`(`-10px`) which totally goes against the rule of maximally valid output from minimally valid input. Instead, parsing should be dependent on the context. 
3. `margin: 0 0 inherit inherit` is also valid and maps to 
```css
margin-top:     0;
margin-left:    0;
margin-bottom:  inherit;
margin-right:   inherit;
```
4. Also, if any of the four values in `margin` were invalid, the rest would still be accepted.
5. URLs can generally also be absolute or relative paths. `file`-URLs are not accepted