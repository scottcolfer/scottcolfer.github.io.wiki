#Doctype

You'll notice the addition of a DOCTYPE up front.
The World Wide Web Consortium (known as W3C) has a helpful wiki.
The W3C wiki has a useful [article](https://www.w3.org/wiki/Choosing_the_right_doctype_for_your_HTML_documents) on DOCTYPE which explains that it's used for two things: web browsers use it to determine which rendering mode they should use; markup validators look at the doctype to determine which rules they should check the document against.

The DOCTYPE for HTML5 is simply:

    <!DOCTYPE html>

#HTML Tags

HTML (mainly) works via tags that tell the web browser what to do.
Instructions exist between a '<' and a '>'.
Instructions (mainly) need an on and an off, so

    <html>

is a tag that turns on the instruction that 'this is HTML' and

    </html>

is a tag that turns off the instruction. Together,

    <html></html>

creates a container for your HTML.

The [W3C wiki](https://www.w3.org/wiki/The_HTML_head_element) suggests that the HTML tag should also define the documents's primary language in order to help screenreaders so I've now added this:

    <html lang="en-GB">

#Head

Here's how the W3C wiki describes the 'head':

> "The head is the place where most of the instructions for the browser are located and where you store extra information — so called meta information — about the document."

We'll store four things in the 'head': 

1. the character set
2. the title
3. a description 
4. key words. 

##Character set

Character encoding tells the browser which character set to use. The first character set was called ASCII and supported 127 alpha numeric characters.
HTML5 changed the default character set to one called UTF-8 which covers almost all characters and symbols in the world.
A browser will therefore choose UTF-8 by default when a HTML file does not contain any other instructions.
So, although this is returned as an error by the HTML Validator (because it is bad practice not to specify a character set), in my case it doesn't cause a problem.
It's up to me whether I want to take the time to specify a character set which I will do since I want to learn HTML best practice.

    <meta charset="utf-8">

##Title

The title is (in many ways) how your website will be judged, being used by search engines for indexing and displayed in a web browser's title bar.

    <title>Scott Colfer - Product Manager</title>

##Description and key words

The W3C wiki explains the description and key words as follows:

> "If you open this document in a browser you’ll not see [the description and keywords], however, if you put this document online and search engines index it, the description will be displayed as the text below the link in search engine results".

    <meta name=”description” content=”Website for Scott Colfer, Product Manager.”>
    <meta name=”keywords” content=”scott colfer,product, product manager”>

#What have we got?

    <!DOCTYPE html>
    <html lang="en-GB">
    <meta charset="utf-8">
    <title>Scott Colfer - Product Manager</title>
    <meta name=”description” content=”Website for Scott Colfer, Product Manager.”>
    <meta name=”keywords” content=”scott colfer,product, product manager”>
    </html>