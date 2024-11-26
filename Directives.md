# Directives

### Ignore

#### Total ignore

```css
/* rtl:ignore */
.simple-class {
    float: right;
    direction: ltr;
    margin-right: 5px;
}
```
```css
.simple-class {
    float: right;
    direction: ltr;
    margin-right: 5px;
}
```

#### Selective ignore

```css
/* rtl:ignore:float,direction */
.simple-class {
    float: right;
    direction: ltr;
    margin-right: 5px;
}
```
```css
.simple-class {
    float: right;
    direction: ltr;
    margin-left: 5px;
}
```

### Remove

#### Total remove

```css
/* rtl:remove */
.simple-class {
    float: right;
    direction: ltr;
    margin-right: 5px;
}

a { color: red; }
```
```css
a { color: red; }
```

#### Selective remove

```css
/* rtl:remove:float,margin-right */
.simple-class {
    float: right;
    direction: ltr;
    margin-right: 5px;
}
```
```css
.simple-class {
    direction: rtl;
}
```

### Rename

#### Selector rename

```css
/* rtl:rename:.my-class */
.simple-class {
    float: right;
    direction: ltr;
    margin-right: 5px;
}
```
```css
.my-class {
    float: left;
    direction: rtl;
    margin-left: 5px;
}
```

### Discard

#### Selector discard

```css
/* rtl:discard:.simple-class */
.simple-class, #id {
    float: right;
}
```
```css
#id {
    float: left;
}
```

### Raw

#### Rules raw

```css
/* rtl:raw:
    font-size: 12px;
    color: red;
*/
.simple-class {
    float: right;
}
```
```css
.simple-class {
    float: left;
    font-size: 12px;
    color: red;
}
```
