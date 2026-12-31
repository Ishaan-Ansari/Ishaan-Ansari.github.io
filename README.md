# updated website

This repo is built on a fork of **Jekyll Now** from [this repository](https://github.com/barryclark/jekyll-now). **Jekyll** is a static site generator that's perfect for GitHub hosted blogs ([Jekyll Repository](https://github.com/jekyll/jekyll))

The website started as a modification of [Jon Barron's website](https://jonbarron.info/), converted for my own use by re-purposing my old markdown posts, and has since been rebuilt as one shared theme (see below). **Feel free to use template for your own purposes**, but please respect copyright for all the images/content in my `images`, `pdfs`, `_posts` folders. 



## theme and structure
Every page shares one theme, so build new pages from the same pieces.
* `style.scss` is the only stylesheet (served as `/style.css`): design tokens in `:root`, then base, layout and components.
* `_includes/head.html`, `header.html` and `footer.html` are the shared head (meta tags, fonts, analytics, CSS), header and footer. `_data/navigation.yml` drives the header links and hides the link to the page you are on.
* `_layouts/default.html` is the whole homepage (sections, section index, newsletter). It never outputs `{{ content }}`, so it can't wrap other pages.
* `/services/` is a standalone page: `services.html` holds only front matter and `_layouts/services.html` renders it from `_data/services.yml`.
* `_layouts/page.html` is the shell for simple pages (title, optional lead, then the page body). `bookshelf.html` uses it and reads its books from `_data/books.yml`.
* `images/profile.jpg` is the small round photo in the hero and `images/signature.png` is the signature in the contact section.

## issues
* In general, jekyll will try to build a full page for every post. I skip that by forcing `permalink: /`. This creates multiple entries in sitemap.xml for index.html but is otherwise fine. Because the homepage layout is rendered once per post, it must never use `page.*` values. 
* If you want multiple paragraphs, consider using `excerpt_separator: <!--more-->` in `_config.yml`, for my own use I didn't need this. 
* My own posts have lots of extra stuff left over from my old jekyll design ("author", long descriptions, etc.), feel free to ignore them
* I use thumbnails, so I can upload arbitrary sized images but then only display small ones. The `_make_thumbnails.sh` script generates them and the html template looks in `tn/` for all images. 
* I have three categories of post with slightly differerent formatting, so changing sizing requires edits in multiple paces. 
