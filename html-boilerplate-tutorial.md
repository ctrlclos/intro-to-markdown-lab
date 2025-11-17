# How to Write an HTML Boilerplate

![Web Development](https://images.unsplash.com/photo-1547658719-da2b51169166?auto=format&fit=crop&q=80&w=1600)

An HTML boilerplate is the basic template structure that every HTML document should have. It provides the foundation for building web pages and ensures proper rendering across different browsers. This tutorial will guide you through creating a standard HTML5 boilerplate.

## 1. The Document Type Declaration

```html
<!DOCTYPE html>
```

- **DOCTYPE**: Declares that this is an HTML5 document
- **Purpose**: Tells the browser which version of HTML the page is written in
- **Placement**: Must be the very first line of your HTML file

***Example:***

```html
<!DOCTYPE html>
<html lang="en">
```

> Tip: Always include the DOCTYPE declaration. Without it, browsers may render your page in "quirks mode," which can cause unexpected layout issues.

## 2. The HTML Root Element

The `<html>` element wraps all the content on the page and is known as the *root* element.

```html
<html lang="en">
  <!-- All content goes here -->
</html>
```

- **lang attribute**: Specifies the language of the document
- **Common values**: `"en"` for English, `"es"` for Spanish, `"fr"` for French
- **Importance**: Helps screen readers and search engines understand your content

## 3. The Head Section

The `<head>` contains *metadata* about the document - information that isn't displayed on the page itself.

***Example:***

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Page Title</title>
</head>
```

### Essential Meta Tags

- **charset**: Defines the character encoding (UTF-8 supports all languages)
- **viewport**: Makes your page responsive on mobile devices
- **title**: The text that appears in the browser tab

## 4. The Body Section

The `<body>` element contains all the *visible* content of your web page.

```html
<body>
  <h1>Welcome to My Website</h1>
  <p>This is where your content goes.</p>
</body>
```

## 5. Complete HTML5 Boilerplate

Here's the complete boilerplate template you can use for any HTML project:

***Complete Boilerplate:***

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>

</body>
</html>
```

## Quick Tip: VS Code Shortcut

If you're using Visual Studio Code, you can generate an HTML boilerplate instantly:

1. Create a new file with the `.html` extension
2. Type `!` and press `Tab`
3. The complete boilerplate will be inserted automatically!

> Pro Tip: Save this boilerplate as a snippet in your code editor to speed up your workflow. You can also add common links to stylesheets or scripts that you frequently use.

## Additional Optional Elements

As your projects grow, you might want to include these additional elements in your `<head>`:

***Extended Head Section:***

```html
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="A brief description of your page">
  <meta name="author" content="Your Name">
  <title>Document</title>
  <link rel="stylesheet" href="styles.css">
  <script src="script.js" defer></script>
</head>
```

For more information about HTML structure and best practices, check out the [MDN Web Docs on HTML](https://developer.mozilla.org/en-US/docs/Web/HTML).

---

**Next Steps:**
- [ ] Create your first HTML page using this boilerplate
- [ ] Add some content to the body section
- [ ] Link a CSS stylesheet to style your page
