I got first introduced by CSS Counter during the Weekly Nerd of [Álvaro Montoro](https://github.com/Tomvandenberg11/weekly-nerd-2122/wiki/Weekly-Nerds-%F0%9F%93%9D#2-%C3%81lvaro-montoro). He explained how he made SVG art with CSS Counters. I didn't know this was possible with plain CSS only, and I thought it could be very useful in the future. 

CSS counters let you adjust the appearance of content based on its location in a document. For example, you can use counters to automatically number the headings in a webpage, or to change the numbering on ordered lists. Counters are, in essence, variables maintained by CSS whose values may be incremented or decremented by CSS rules that track how many times they're used. You can define your own named counters, and you can also manipulate the list-item counter that is created by default for all ordered lists. It's like JavaScript variables. 

CSS counters come with the following properties:
- counter-reset - Creates or resets a counter
- counter-increment - Increments a counter value
- content - Inserts generated content
- counter() or counters() function - Adds the value of a counter to an element

For example, you can initialize a counter like this: 
```css
body {
  counter-reset: companies;
}
```

And then for every list item, the counter increases.
```css
li::before {
  counter-increment: companies;
  content: "Company " counter(companies) ": ";
}
```

So if the HTML is looking like this:
```html
<ul>
  <li>Label A</li>
  <li>DEPT</li>
  <li>Build in Amsterdam</li>
  <li>De Voorhoede</li>
</ul>
```

The result will look like the following:

Company 1: Label A

Company 2: DEPT

Company 3: Build in Amsterdam

Company 4: De Voorhoede

### Conclusion
I will surely use CSS Counter in future projects. It saves a lot of time and code if you want to achieve the same result without CSS Counter.

### Sources 
- [mdn](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Counter_Styles/Using_CSS_counters)
- [W3Schools](https://www.w3schools.com/css/css_counters.asp)