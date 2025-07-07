```HTML
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>First HTML File</title>
    </head>
    <body>
        <h1> This Is Your First HTML File!</h1>
        <p>HTML stands for HyperText Markup Language. It is designed to format content for the browser 
        to read and parse. All webpages begin with HTML as their foundation.</p>
    </body>
</html>
```

## Introduction
HTML stands for HyperText Markup Language. It is commonly the first coding language that people learn since it is so foundational to a webpage. Properly speaking however, HTML is a markup language, and not a coding language. A markup language takes basic content, like an article, and wraps that content in tags that define the type of content to the browser. This enables the browser to parse through the content and display it appropriately to the user’s device.  
 
Think of HTML like a dictionary, only instead of words being defined, it's content. A paragraph has a `<p>` tag to denote it as a paragraph. A heading has an `<h1>` tag to define it as a heading, and so on. All websites begin with HTML. Although it doesn’t look very pretty in its most basic form, it is simple to learn. In fact, by the end of this article, you will have made an entire HTML page yourself! 

## The `<!DOCTYPE html>` Tag 

```HTML
<!DOCTYPE html>
```

In the featured image for this article, you can see a basic HTML page. It begins with the `<!DOCTYPE html>` tag. All HTML pages begin with this tag to define the page to the source-code editor (the program you are writing your code in) as an HTML document. The doctype tag, when written as shown above, informs the source-code editor that the page is being written in HTML5, the latest version of HTML. This tag is also self-enclosed, meaning it does not have a corresponding closing tag to close it. Most elements in HTML have both opening and closing tags wrapped around content.

## The `<html>` Tag

```HTML
<html lang="en">
...

</html>
```

The `<html>` tag is also always included in an HTML document. This tag defines the scope of the HTML document within the source-code editor. It is saying “everything within these tags is HTML code”. You can still write other coding languages between these tags, but they require special tags to do so. We will discuss this further in a future article.  

You will notice that the <html> tag has other wording inside of it: `lang=”en”`. The `lang` in this code means “language” and it is an attribute. An attribute is a bit of code that is added to an element that enhances the element or adds something new to it. In this case, the “lang” attribute is assigned a value of “en” or English. This tells the browser that the document is written in English and that it should regard it as such.

## The `<head>` Tag

```HTML
 <head>
        <meta charset="UTF-8">
        <title>First HTML File</title>
    </head>
```

The `<head>` tag is a special tag in HTML since it does not affect the content of the HTML page. All the information within the `<head>` tag is there for the browser to display the document properly. Within the `<head>` tag you will see a `<meta>` tag with an attribute (charset) that has a value of “UTF-8”. This `<meta>` tag tells the browser the specifics of what kind of characters to use (the “charset” attribute, in this case, UTF-8). Notice that the `<meta>` tag is also a self-enclosing tag. There are different `<meta>` tags, but they all specify something to the browser to help it display the webpage as intended by the coder (that’s you!).

The other tag within the `<head>` tag is the `<title>` tag. The `<title>` tag tells the browser what the title of the specific page is that the user is on. Unlike the `<meta>` tags, the `<title>` tag does have an output visible to the user. It just doesn’t display within the document itself, but rather, on the tab of the document as shown in the browser. You can see that the `<title>` tag in this document wraps around the text “First HTML File”. In the image below you can see the text displayed in the second tab of the browser.  
<br>
![my_first_HTML_page](https://github.com/user-attachments/assets/649ee1cd-2e08-4bb5-bc25-82cdd0803fb9)

## The `<body>` Tag

```HTML
<body>
    <h1> This Is Your First HTML File!</h1>
    <p>HTML stands for HyperText Markup Language. It is designed to format content for the browser 
        to read and parse. All webpages begin with HTML as their foundation.</p>
</body>
```

Now we come to the meat of the document! The `<body>` tag encloses the body of
content within the document. Everything that you want to display on the webpage
should be within the body tags. In this case there are two different tags that denote two
different types of content. The `<h1>` denotes “heading 1”, or the largest heading
available to HTML. There are in fact six different heading sizes, all with their
corresponding tags (`<h1>`, `<h2>`, `<h3>`, etc.). Headings are used just like they are in
normal word documents, to separate sections of content and add structure to the page.

The `<p>` element wraps around a paragraph and tells the browser that this block of text
is in fact a paragraph. Paragraphs in HTML are just like paragraphs in Word. They are
separated by a line, one from the other to increase readability, and they begin left
aligned on the page when typing in English. Please note that HTML does not indent new
paragraphs with the `<p>` tag. The layout and display of content in an HTML document
should largely be modified using CSS (Cascading Style Sheets).

## “Wrapping” It All Up

Congratulations! If you followed along with this article, you have created your first
HTML webpage! It should look something like the image below. 

![HTML_output](https://github.com/user-attachments/assets/6472be75-e89a-4e86-a933-d8c3458c2a14)

Although there is much more to learn, everything starts with the
foundations laid in this article. The basic terms outlined above like ***tags***, ***elements***,
***attributes***, and ***values*** are universal in HTML, so the better you understand those, the
easier it will be to learn new tags, new attributes, new elements, and new values.
Remember that coding is a skill, and as such, takes practice. So, get out there, get
coding, and begin your odyssey!

## Code Reference Table
| Code | Type | Description | Self-Enclosed Element? |
| ---- | ---- | ----------- | :-------------: |
| `<!DOCTYPE html>` | Element | defines the document as an HTML document to the browser | Yes |
| `<html>` | Element | contains all the HTML code | No |
| `lang="en"` | Attribute | defines the document language as English (`<html>` attribute) | N/A |
| `<head>` | Element | tells the browser how to display the HTML code | No |
| `<meta>` | Element | defines parameters for displaying HTML code (always located within the `<head>` tag) | Yes |
| `charset="UTF-8"` | Attribute | sets the character set to "UTF-8" encoding (`<meta>` attribute) | N/A |
| `<title>` | Element | gives the HTML page a title (displayed in the tab of the browser) | No |
| `<body>` | Element | wraps around all the content to be displayed on the HTML page | No |
| `<h1>`, `<h2>`, `<h3>` | Element | heading tags | No |
| `<p>` | Element | paragraph tag | No | 

