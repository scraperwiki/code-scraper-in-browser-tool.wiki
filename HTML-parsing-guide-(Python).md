The easiest and most familiar way to extract data from HTML web pages is to use
"CSS selectors". These are part of the same rules which in web stylesheets are
used to describe the spacing, colour and layout of web pages.

For more details, read the [lxml documentation](http://lxml.de/lxmlhtml.html),
or the [CSS selector specification](http://www.w3.org/TR/CSS2/selector.html).

## Getting started

Grab the HTML web page, and parse the HTML using lxml.

```python
import scraperwiki
import lxml.html
html = scraperwiki.scrape("https://scraperwiki.com/")
root = lxml.html.fromstring(html)
```

Select all **&lt;a>** elements that are inside **&lt;div class="featured">**.
These queries work the same way as CSS stylesheets or jQuery. They are called
CSS selectors, and are quite powerful.

```python
for el in root.cssselect("div.featured a"):
    print el
```

Print out all of a tag and its contents as HTML.

```python
    print lxml.html.tostring(el)
```

Read attributes, such as the target of the **&lt;a&gt;** tags.

```python
    print el.attrib['href']`
```

## Simple text extraction

Select the first **&lt;strong>** element inside **&lt;div id="footer_inner">**.

```python
el = root.cssselect("div#footer_inner strong")[0]
print el
```

Extract the text from inside the tag.

```python
print el.text
```

Any trailing text from just after the close tag.

```python
print el.tail
```

## Deep text extraction

Get all text recursively, throwing away any child tags.

```python
eg = lxml.html.fromstring('&lt;h2&gt;A thing &lt;b&gt;goes boom&lt;/b&gt; up &lt;i&gt;on &lt;em&gt;the tree&lt;/em&gt;&lt;/i&gt;&lt;/h2&gt;')
print eg.text_content() # 'A thing goes boom up on the tree'
```

Sometimes you have nearly pure text elements that still have &lt;i&gt; and &lt;b&gt; elements which you want to retain.  
Such an element can be extracted using a recursive function.

```python
def ctext(el):
    result = [ ]
    if el.text:
        result.append(el.text)
    for sel in el:
        assert sel.tag in ["b", "i"]
        result.append("&lt;"+sel.tag+"&gt;")
        result.append(ctext(sel))
        result.append("&lt;/"+sel.tag+"&gt;")
        if sel.tail:
            result.append(sel.tail)
    return "".join(result)
```

This gives an error if there are other unexpected elements, such as &lt;em&gt;.

```python
print ctext(eg)
```

## Finding data manually

Iterate down through the elements in the document and see the tags and attributes on each element.

```python
for el in root:
    print el.tag
    for el2 in el:
        print "--", el2.tag, el2.attrib
```

Navigate around the document.

```python
eg = lxml.html.fromstring('&lt;h2&gt;A thing &lt;b&gt;goes boom&lt;/b&gt; up &lt;i&gt;on &lt;em&gt;the tree&lt;/em&gt;&lt;/i&gt;&lt;/h2&gt;')
print eg[1].tag                # i
print eg[1].getparent().tag    # h2
print eg[1].getprevious().tag  # b
print eg[1].getnext()          # None
print eg[1].getchildren()      # [&lt;Element em&gt;]
```