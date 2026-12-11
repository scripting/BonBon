# BonBon web reference

*This page was written by Dave Winer and Claude. Claude maintains it.*

BonBon is an Electron app that implements a variant of the standard web browser. Its native file format is Markdown, not HTML.

A website is a collection of Markdown pages and can include files that can be linked to, including CSS and JavaScript, so it can be used to manage development work, but the content has no control over how things are rendered, that is strictly Markdown.

Markdown plays the role of HTML in the Chrome web. 

### Pages

Pages are Markdown files, served as `text/markdown; charset=utf-8`. 

When BonBon asks a server for a page it sends `Accept: text/markdown, text/x-opml`. A server that has both an HTML and a Markdown version of a page at one address can use that to send BonBon the Markdown.

### Links

Links between pages can be relative links. 

Links to HTML files open in the reader's default browser, unless the page says it has a Markdown copy. It says so with a link element in its head, `<link rel="alternate" type="text/markdown" href="...">`. Then BonBon shows the copy.

Pictures are shown by drawing the picture. 

PDFs are shown in the tab.

A link that starts with `bon://` in place of `https://`, on a page in another browser, opens the page in BonBon. Example: `bon://dave.writersweb.org/index.md`. On the Mac only, for now.

Text files are shown as the text they contain, unless it's one of the types we know how to render. Examples include JavaScript, JSON, CSS, YAML, Python, shell, C, PHP, Ruby, Go, Rust, Java, TypeScript, SQL, ini and toml files, and OPML, XML and HTML as XML.

A page handler teaches BonBon to show another kind of file. See [Page handlers](handlers.md).

BonBon doesn't have an editor, it sends you to one and the editor sends you back. To write from BonBon, choose New post. Under a post that's yours there's an Edit this Page button. What an editor has to do to work this way is in [Editors and BonBon](editors.md).

For any other kind of file, BonBon shows a page that offers it as a download.

Code is never executed as the result of a user viewing it in the BB.

### Front matter

BonBon looks for eight fields. 

* title: determines the title of the page. 

* description: plays the same role as a description in any other context. 

* author: the name of the author of the page. Example: Bull Mancuso.

* pubDate: the date and time the page was published. Intended to reflect the value in RSS 2.0 item for this post. Example: Fri, 23 Oct 2026 15:19:45 GMT.  We use RFC 822 format, the same one used in RSS 2.0.

* link: if present, where we display the title, it becomes a link to the value of this front matter bit. 

* urlPrev: if present the page has a leftarrow that takes you to this place.

* urlNext: if present the page has a rightarrow that takes you to this place.

* image: a picture that stands for the whole page. It isn't drawn in the page; it's up to the renderer what to do with it. The demo uses it for the card that's shown when a link to the page is shared. Obsidian and others use the same name for it.

Macros: All front matter values can be used in macros, to place the value in a page where you want it. We use the syntax of Jekyll, so {{page.title}} will insert the title text at the location where the macro appears. 

### Markdown extensions

1. A paragraph that only contains a picture is centered with its caption. Example below. 

> `![Emily at her desk](https://example.com/emily.png)`.

2. A picture that appears at the head of a paragraph floats to the right of the paragraph text. 

>`![Emily](https://example.com/emily.png) This is the text of the paragraph.`

### No HTML, CSS or JavaScript

It's legal in Markdown to include HTML code but BonBon strips it all out. 

This is core to the definition of the product, no HTML and thus no JavaScript or CSS. 

### How folders are served

When a URL ends with a slash, we will render whatever comes back from the server, whatever type it is.

BonBon respects the Content-Location header. If the server sends it, BonBon knows which file the folder’s address stands for, and that’s what lets a folder’s page find itself in the table of contents for its arrows. 

### toc.opml

The table of contents is an optional OPML outline that links to all the content in a website or part of a website. It's at `/.well-known/toc.opml`.

BonBon uses the table of contents to give each page arrows to the page before it and the page after it. (We don't have space and time here to document all the uses.)

An [example](https://dave.writersweb.org/scripting/.well-known/toc.opml), the toc.opml file for the writersweb.org version of Scripting News.  

Outlines can contain other outlines with *include* nodes, which pull in another outline, so a domain’s toc can bring in each folder’s own, and one domain can hold many collections of writing.

An [example](https://dave.writersweb.org/.well-known/toc.opml), the toc.opml file for the top level of dave.writersweb.org, note that it includes the toc.opml file from the scripting directory on the server.  

BonBon asks for it once per site, the way a browser asks for favicon.ico.

A page works with the part of the outline that covers the folder it’s in.

### bonbon.json

A site can say things about itself in an optional file at `/.well-known/bonbon.json`, beside toc.opml. BonBon looks for three values.

* urlSearch: the address of the site's search program. BonBon adds `?q=` and the words the reader typed, and shows the page that comes back.

* urlUpdateSocket: where BonBon listens for changes. When a page changes on the server, it's updated in the window.

* urlMirrorOf: the address of the HTML site this one is the Markdown version of. A link to a page on that site goes to the copy here, when there is one.



### Basic AI skill doc

This is the [handoff doc](bonbonSkillFromClaude.md) that Dave asked Claude to write for other AI apps, but it will also be useful to humans.
