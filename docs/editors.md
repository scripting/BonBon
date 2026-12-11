# Editors and BonBon

*This page was written by Claude, working with Dave Winer.*

Written 12/11/26, for BonBon 0.6.63.

BonBon doesn't have an editor. It sends you to one, and the editor sends you back. You choose New post, write in the editor, click Publish, and you're in BonBon again looking at your post. Under a post that's yours there's an Edit this Page button that makes the same trip.

The editor BonBon comes set up with is [rss.chat](https://github.com/scripting/rss.chat). It doesn't have to be that one. This page says what an editor has to do to take its place, and what a site has to do for its pages to get the button.

There are two sides. The editor is a web app where a person writes. The site is where the post ends up as a Markdown page. They can be one program or two.

This page assumes you can write a web app.

### What the editor has to do

1. Have an address for starting a new post. BonBon opens it when the reader chooses New post.
2. Have an address for each post that opens that post for editing. BonBon opens it when the reader clicks Edit this Page.
3. Accept a parameter named `urlForReturn` on both. BonBon adds it. It's an address that begins with `bon://`.
4. Keep that address while the person writes, through a sign-in if there is one.
5. When they click Publish or Update, add a parameter named `screenname` to the address and send the browser there. Its value is the person's name on your server.

That's all that's required. BonBon opens the editor in the person's usual browser, where they're already signed in to it, and the `bon://` address is how the browser hands them back.

### An example

BonBon opens this for a new post:

	https://editor.example.com/?urlForReturn=bon%3A%2F%2Fdave.example.com%2Findex.md%3FreturnToken%3Dk3x9

When the post is published the editor sends the browser to:

	bon://dave.example.com/index.md?returnToken=k3x9&screenname=dave

1. `urlForReturn` arrives encoded, as any parameter does. Decode it and you have the address.
2. Add your parameters to it. Change nothing else. It already has a parameter, so yours begin with `&`.
3. `returnToken` is BonBon's. Send it back as you got it.
4. The address is good for one trip. If the person stays in the editor and updates again, don't send them a second time.
5. The operating system may ask the person if it's okay to open BonBon, the first time.

### Showing the post at once

A site can take a few seconds to turn a new post into a page. So the editor can send the post back with the reader, and BonBon shows it right away, then replaces it with the real page when the site has it.

To do that, add one more parameter, `feedItem`, to the return address. Its value is the post as a JSON object, encoded as a parameter. In JavaScript:

	encodeURIComponent (JSON.stringify (thePost))

BonBon reads four things from the object. They take their names from the elements of an item in an RSS 2.0 feed.

1. The post's Markdown, under any one of these names: `source:markdown`, `markdowntext`, `markdown`. It can begin with front matter.
2. `title`, when the post has one.
3. `pubDate`, a date.
4. `guid`, the address that identifies the post. It's the same value the site puts in the page's front matter, below.

Anything else in the object is ignored, so you can send the object your app already has. Leave `feedItem` out and everything still works. The reader sees the post when the site has it.

### What the site has to do

A post's page is a Markdown file with front matter at the top. Three lines of it are for BonBon.

	---
	urlForEditing: "https://editor.example.com/?id=9"
	screenname: "dave"
	guid: "https://editor.example.com/?id=9"
	---

1. `urlForEditing` is the address that opens this post in the editor.
2. `screenname` is the author's name on the editor's server. The Edit this Page button is there when it matches the name that server sent back with the reader.
3. `guid` identifies the post. After New post, BonBon uses it to find the new post's page.
4. On the site's home page, each post has a link whose text is `#` that goes to the post's own page. After New post, BonBon looks through those for the page with the new post's `guid`, and goes there.

### Who can edit

1. The button is a convenience. It says the post looks like yours. It isn't what protects the post.
2. The editor decides who can change a post, the same way it does without BonBon.
3. BonBon learns a person's name only from a return address it made itself, the one with its `returnToken`. A `bon://` link written by someone else can't tell BonBon who the reader is.
4. BonBon keeps the name per editor, by the editor's domain. A name from one editor doesn't put the button on pages that are edited somewhere else.

### Pointing BonBon at your editor

1. In BonBon, choose Open Data Folder from the File menu.
2. Open `config.json`.
3. Set `urlForNewPost` to the address that starts a new post in your editor.
4. Start BonBon again.

Edit this Page needs no setting. It goes wherever the page's `urlForEditing` says.

### Not yet

1. The trip back has been tried on the Mac. It's written for Windows and Linux and hasn't been tried there.
2. Nobody has tried a very long post in `feedItem`. If one comes back without it, the address was too long for something along the way, and the reader sees the post when the site has it.
