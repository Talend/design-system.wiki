# HTML

This document tries to give little tips on how to write accessible HTML documents and why that matters. 
Fill free to contribute and enhance those tips.

## Any HTML document should be valid

This is just common sense, we won't ship JS syntax error in production, then we need to do the same for HTML.
Even if it's not a full requirement of the [WCAG SC 4.1.1](https://www.w3.org/TR/WCAG22/#parsing), an invalid document leads to a weird error. 
Always validate your document with the [nu validator](https://validator.w3.org/nu/).

## Always start with an HTML5 doctype

```html
<!DOCTYPE html>
```

Without a proper doctype, a document will be interpreted in [quircksmode](https://developer.mozilla.org/en-US/docs/Web/HTML/Quirks_Mode_and_Standards_Mode).

## Always add a lang attribute on the HTML element

```html
<html lang="en" >
```

Without a proper lang attribute, assistive technologies will use the operating system language that won't necessarily match the document language. This is a requirement for [WCAG 3.1.1](https://www.w3.org/TR/WCAG22/#language-of-page)
As a sub-rule, any part of the document that differs from the main language must be tagged with the corresponding lang attribute. [WCAG 3.1.2 language of part](https://www.w3.org/TR/WCAG22/#language-of-parts)

```html
<p>Here is an example <span lang="fr">en français</span></p>
```

## The first element of the head element must be the charset.

Even with the corresponding HTTP header, a document must have a charset.
When there is no charset, a post method would be sent in ASCII, not UTF-8.

## Any page must have a title element

A title element is the first element read on any page, if it doesn't reflect the context, any braille/screen reader users would leave the page. That's why it's a [WCAG SC 2.4.2](https://www.w3.org/TR/WCAG22/#page-titled).
This is also the link value on any search engine.

```html
<title>Semantic HTML - APITeam Doc - Talend</title>
```

## Viewport usage

There is many possible values for the viewport meta, but this one is a good starting point:
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Also, there are no valid needs to disallow zooming. `user-scalable=no` should be prohibited. This can be a [WCAG 1.4.4](https://www.w3.org/TR/WCAG22/#resize-text) failure and also a user-hostile value. 

## HTML order and reading order

The element order must match the visual order so that it's not confusing for a keyboard-only user to use the website. 
When the keyboard navigation is inconsistent this is a [WCAG 2.4.3](https://www.w3.org/TR/WCAG22/#focus-order) failure.

## Link and button

When there is a URL to go to, then you must use a link otherwise use a button.
This seems trivial but keep in mind that many users use ctrl+click or middle-click to open a link in a new tab and that's really frustrating when you can't do it because the link is in fact a button.
The only valid usage of `<a href="#"` is for a go back to top feature, every other usage indicates that this is a button, not a link.

### Skip link

Providing skip links is an easy win for accessibility. When there is no skip link, a user must navigate through all the repetitive content before reading what it's looking for.
This is also a [WCAG 2.4.1](https://www.w3.org/TR/WCAG22/#bypass-blocks) criteria.

### Naming link

Assistive technology can list every link on a given page. 
This allows AT users to navigate through this instead of reading the page until the link they want to navigate to.
This implies that every link should be properly named. 
If there are multiple links with the same name, they must link to the same document. 
Also, we need to provide context. 
The worst-case scenario is to provide many links with "Learn more". 
When doing so AT users won't be able to know what they will learn more.

## Accessible name

Every interactive control must have an accessible name.
Also, every interactive control must have a dedicated role.
When giving a name to an interactive element here is the priority method to follow:
1. Native HTML techniques,
2. `aria-labelledby` pointing at the existing visible text,
3. `Visibly-hidden` content that is still on the page,
4. `aria-label`.

Thanks to [Adrian Roselli](https://adrianroselli.com/2020/01/my-priority-of-methods-for-labeling-a-control.html) and [Léonie Watson](https://tink.uk/the-difference-between-aria-label-and-aria-labelledby/)
Also, keep in mind that [not every element and browser / AT support](https://html5accessibility.com/stuff/2020/11/07/not-so-short-note-on-aria-label-usage-big-table-edition/) `aria-label`

## Placeholder is for example or format, not for labeling

"The placeholder attribute represents a short hint (a word or short phrase) intended to aid the user with data entry when the control has no value. A hint could be a sample value or a brief description of the expected format. The attribute, if specified, must have a value that contains no U+000A LINE FEED (LF) or U+000D CARRIAGE RETURN (CR) characters.
The placeholder attribute should not be used as an alternative to a label. For a longer hint or other advisory text, the title attribute is more appropriate."
This is what [the HTML spec say](https://html.spec.whatwg.org/multipage/input.html#the-placeholder-attribute). 

## Don't use `tabindex` above 0

When using a `tabindex` attribute, there is only 2 valid value: -1 so that it can dynamically give focus to an element and 0 so that the element is accessible with a keyboard.
When we use `tabindex` above 0, the value indicates the tab order. This is really tricky and generally leads to an accessibility issue. 
Keep in mind that the document order must be exactly the same as the visual order.

## Every image must have an alt attribute

An image without an alt attribute is invalid in HTML. The reason is simple. When there is no alt attribute, some assistive technologies would read the `src` attribute.

### How to add a good alt attribute

If the image is purely decorative, an empty alt is the way to go. The AT would just ignore the image.
If the image gives some info, we need to write this info and use a sentence without forgetting punctuation.
 
```html
<img src="foo/bar.png" alt="A cyclist falls on the tramway rails at Mangin station.">
```

This alt must reflect the meaning of the image, we need to focus on what we want to communicate.
In some context, we want to go straight to the point like the example above. Sometimes, we need to provide a longer description for an artistic picture for instance.
We can also provide an even longer description with the `longdesc` attribute. This attribute provides a way to reference a URL that describes the image. This is implemented on [Stéphane Deschamps blog](https://nota-bene.org/La-toilette)

## Every scrollable element must be scrollable with a keyboard

When an element is scrollable (code sample for instance), a keyboard-only user should be able to scroll it through the arrow keys. 
To provide this functionality, the element must be focusable using `tabindex`, as it's now interactive content it needs a label and a role.
We can either use a section or a div with the role region.

```html
<section aria-labelledby="caption01" tabindex="0">
```

```html
<div role="region" aria-labelledby="caption01" tabindex="0">
```

You can see this life on [Adrian Roselli blogpost Under-Engineered Responsive Tables](https://adrianroselli.com/2020/11/under-engineered-responsive-tables.html#HTML).

## Script in the head must have an async or defer attribute

Every javascript and CSS asset declared on the head element is blocking the main thread by default.
If we really need to add a javascript asset in the head, make sure to add a `defer` or `async` attribute so that the main thread is not blocked until the script is downloaded, parsed, and run.

## The document outline

Every page must have a correct heading structure. This means that every page should have an `h1` element and if there is an `h3` there is an `h2` before.
We must see the document outline as a Table of content. On a document, book, etc there is no missing level. This rule is the same for a web document, even if in an app context.

## Don't use the `title` attribute

There is only one valid use case for the title attribute: When using a frame/iframe, we should add a title attribute to set an accessible name to the frame.
All other use cases are mostly [useless and sometimes harmful](https://www.tpgi.com/using-the-html-title-attribute-updated/).

## On landmark usage
### Don't nest landmark element
### only one main
### nav elements
If there is more than one nav element, add an accessible name so that there is no confusion between them.

### article vs section vs div

There is no difference between a section and a div. When a section is not properly labeled so in doubt, use a div.
If we need a landmark we may refer to

## Every input should be in a form element.

First, it's not valid to put an input or textarea outside a form. 
Second, a form should be validated while hitting <kbd>Enter</kbd>, when a form is not inside a form element, this need to be developed manually.

## On table usage

Despite their bad image, table elements are the best way to represent tabular data. Table elements are discouraged only when used for styling purposes. When using properly, they add a real value for AT users ( [see Leonie Watson's blog on how screen readers navigate data table](https://tink.uk/how-screen-readers-navigate-data-tables/) ).

## CSS effects on Accessible Tree

CSS changes the accessible tree. It seems strange at first glance but this is logical.
When an element display property is set to none, the web author doesn't want to communicate those elements to the end-user, so the accessible tree would reflect that.

There is some other tricky part:
* `display: content` can remove any aria role on elements and child. This is quite less true those days, but it's still tricky to use and need some test.
* Some display values can remove the role table on the table element (flex, grid, and so on).
* On VoiceOver, if the list-style property is set to none, the role list would not be communicated to the end-user.

##  Critical CSS

As already said, every asset requested in the head element is blocking the main thread. One way to speed up the website is to only request the CSS that style element above the fold and asynchronously request the rest of the CSS later on.

## Bundling assets

While HTTP2 lets us query the server without having to negotiate the connexion every time and there is no 5 parallel requests limit.
Every request is handled by browsers sequentially. So even in HTTP2, it's still a good thing to limit the number of request per asset