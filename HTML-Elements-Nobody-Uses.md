**meter & progress**

Creates a progress meter

```html
<meter
  min="0"
  max="100"
  low="25"
  high="75"
  optimum="80"
  value="50"
></meter>

```

**sup & sub**

Superscripts and subscripts

```html
<p>
  <var>x<sup>2</sup></var>
</p>
```
Result:
<p>
  <var>x<sup>2</sup></var>
</p>

**datalist**

_datalist_ allows you to add autocomplete capabilities to an input element.

```html
<label for="city">Choose a city:</label>
<input list="cities" id="city" name="city">
<datalist id="cities">
  <option value="London">
  <option value="Dallas">
  <option value="Tokyo">
  <option value="New York">
</datalist>
```

<label for="city">Choose a city:</label>
<input type="text" list="cities" id="city" name="city">
<datalist id="cities">
  <option value="London">
  <option value="Dallas">
  <option value="Tokyo">
  <option value="New York">
</datalist>

**map & area**

_map_ and _area_ allow you to create images with clickable areas

```html
<img
  src="workplace.jpg"
  alt="Workplace"
  usemap="#workmap"
  width="400"
  height="379"
/>
<map name="workmap">
<area
    shape="rect"
    coords="34,44,270,350"
    alt="Mountain"
    href="mountain.html"
  />
  <area
    shape="rect"
    coords="290,172,333,250"
    alt="Sky"
    href="sky.html"
  />
  <area
    shape="circle"
    coords="337,300,44"
    alt="Beach"
    href="beach.html"
  />
</map>
```

<img
  src="https://github.com/jseger/knowledge/blob/main/assets/images/hawaii.jpg?raw=true"
  alt="Vacation"
  usemap="#vacationmap"
  width="400"
  height="379"
/>
<map name="vacationmap">
  <area
    shape="rect"
    coords="34,44,270,350"
    alt="Mountain"
    href="mountain.html"
  />
  <area
    shape="rect"
    coords="290,172,333,250"
    alt="Sky"
    href="sky.html"
  />
  <area
    shape="circle"
    coords="337,300,44"
    alt="Beach"
    href="beach.html"
  />
</map>

**details & summary**

```html
<details>
  <summary>Details</summary>
  This text is collapsable
</details>
```

<details>
  <summary>Details</summary>
  This text is collapsable
</details>

**object**
Embed videos, pdfs, and audio.

```html
<object data="./Some Document.pdf"/>
```

**abbr**

Create an abbreviation.

```html
What the heck does <abbr title="Just *freaking* Google it">JFGI</abbr> mean?
```

What the heck does <abbr title="Just *freaking* Google it">JFGI</abbr> mean?