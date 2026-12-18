+++
title = "How I Made jopen?"
date = "2025-07-06T18:00:00+03:30"
dateFormat = "06-01-02" # per-post date formatting‍
cover = "cover.png"
tags = ["success", "software", "markdown", "obsidian", "git", "github", "blog", "hugo", "jopen"]
description = "How I built a blog using just Markdown and Git"
showFullContent = false
readingTime = true
hideComments = false
draft = false
+++

jopen is a blog about mostly tech-related projects I do for fun. In fact, jopen itself is one of them! I wanted to take notes on the process of my projects, and there was no reason to keep them private. So, I made this blog, _To Learn In Public_.  
I don't like bloated CMSs. This stack is [almost] free, open-source, and lets me focus on writing in a tool I already use (~~Obsidian~~ VS Code). Plus, it’s plain text and future-proof.

Here's how I made it:

---

## Tools & workflow

- [~~Obsidian~~](https://obsidian.md/) for writing posts & local Markdown management
- [GitHub](https://github.com/) for cloud-based version control + repo hosting
- [Hugo](https://gohugo.io/) (with [Terminal theme](https://github.com/panr/hugo-theme-terminal/)) as the static site generator
- [Cloudflare Pages](https://pages.cloudflare.com/) for free, automated deployment
- [Giscus](https://giscus.app/) to integrate a comment system via [GitHub Discussions](https://github.com/features/discussions)

Every push to GitHub updates the blog via Cloudflare and every comment shows up on GitHub as well.

## Setup

### A. Buying a domain

This was the only step in which I paid for something, purchasing this `.link` domain for ~$10 a year. But there were cheaper (even free) options as well.

### B. Hugo site and Terminal theme

I customized the font family to [JetBrains Mono](https://www.jetbrains.com/lp/mono/) and the color scheme to gruvbox-dark-hard-aqua using the [Terminal CSS customizer](https://panr.github.io/terminal-css/), and chose ~~#282828~~ `#1d2021` as the background, `#ebdbb2` as the foreground, and `#689d6a` as the accent color. This generated a `.css` file, a **favicon**, and an **OG image** that I added to the site.

And here's the list of changes I made to the `/themes/terminal/config.toml` file:

```toml
[params]
customCSS = ["css/terminal.css"]
centerTheme = true
showLastUpdated = false
updatedDatePrefix = "@"
readMore = "Read →"
# A reference from the movie Star Wars: Episode IV - A New Hope:
missingContentMessage = "This is not the webpage you're looking for."
missingBackButtonLabel = "Homepage"
minuteReadingTime = "minutes"
words = "words"

[params.logo]
logoText = "jopen"

[menu]

[[menu.main]]
identifier = "about"
name = "About"
url = "/about"
weight = 10

[[menu.main]]
identifier = "tags"
name = "Tags"
url = "/tags"
weight = 20

[[menu.main]]
identifier = "search"
name = "Search"
url = "https://www.google.com/search?q=site%3Ajfryusef.link+QUERY"
weight = 30
```

### C. Creating a Git repo and connecting it to GitHub

I initialized the local Hugo files in [Git](https://git-scm.com/) and turned on Discussions as a feature on [jopen's GitHub repo](https://github.com/jfryusef/jopen) (so I can use Giscus in step F).

### D. Deploying via Cloudflare Pages

Added `jfryusef.link` and `www.jfryusef.link` as two custom domains.

### ~~E. Setting up Obsidian~~

I merged the Obsidian vault root and local files of Hugo, and every once in a while, I push its content to GitHub to sync manually because I couldn't make the [Git Obsidian-plugin](https://github.com/Vinzent03/obsidian-git) to work properly.

Here is the list of all the core plugins that are enabled in my vault:

- Backlinks
- Bookmarks
- Command palette
- File recovery
- Files
- Graph view
- Outgoing links
- Outline
- Page preview
- Quick switcher
- Search
- Slash commands
- Tags view
- Template
- Word count
- Workspaces

And here is the list of the community plugins that I use:

- [Style Settings plugin](https://github.com/mgmeyers/obsidian-style-settings) - to control and adjust theme, plugin, and snippet CSS variables
- [Minimal Theme Settings plugin](https://github.com/kepano/obsidian-minimal-settings) - to change the colors, fonts and features of [Minimal Theme](https://github.com/kepano/obsidian-minimal)
- [File Explorer Note Count plugin](https://github.com/ozntel/file-explorer-note-count) - to see the number of notes under each folder within the file explorer
- [Settings Search plugin](https://github.com/javalent/settings-search) - to globally search settings in Obsidian

![Vault screenshot](jopen-obsidian-vault.jpg)

And here's the metadata (frontmatter) for this post:

```toml
title = "How I made jopen?"
date = "2025-06-20T18:00:00+03:30"
# per-post date formatting‍:
dateFormat = "06-01-02"
cover = "cover.png"
tags = ["software", "markdown", "obsidian", "git", "github", "blog", "hugo", "jopen"]
description = "How I built a blog using just Markdown and Git"
showFullContent = false
readingTime = true
# Until the post is finished:
draft = true
```

### F. Enabling Giscus

Nothing special. I just enabled comments in almost every page, because why not?

```html
<script
	src="https://giscus.app/client.js"
	data-repo="jfryusef/jopen"
	data-repo-id="[REPO ID]"
	data-category="Comments"
	data-category-id="[CATEGORY ID]"
	data-mapping="pathname"
	data-strict="0"
	data-reactions-enabled="1"
	data-emit-metadata="0"
	data-input-position="top"
	data-theme="gruvbox_dark"
	data-lang="en"
	data-loading="lazy"
	crossorigin="anonymous"
	async
></script>
```

---

## Updates

### A. Using VS Code instead of Obsidian

Recently I use [VS Code](https://code.visualstudio.com/) + [this md extension](https://github.com/yzhang-gh/vscode-markdown) and [this Gruvbox theme](https://github.com/jdinhify/vscode-theme-gruvbox) instead of Obsidian for writing posts & local Markdown management. It has built-in GitHub integration as well.

### B. Showing full post content instead of summary in RSS readers

I noticed the full content of my posts didn't show up on RSS readers, with the help of ChatGPT, I figured out it was because of the Terminal theme. So I made this custom RSS template in `/layouts/_default/rss.xml` which I think overrides the one in `/themes/terminal/layouts/_default/rss.xml`  
I added the following content to the file:

```xml
{{- $pctx := . -}}
{{- $pages := where site.RegularPages "Type" "in" site.Params.mainSections -}}
{{- $pages = $pages | first 50 -}}
{{- printf "<?xml version=\"1.0\" encoding=\"utf-8\"?>" | safeHTML }}
<rss version="2.0">
  <channel>
    <title>{{ site.Title }}</title>
    <link>{{ site.BaseURL }}</link>
    <description>{{ site.Params.description | default site.Title }}</description>
    <language>{{ site.LanguageCode | default "en-us" }}</language>
    <generator>Hugo -- gohugo.io</generator>

    {{- range $pages }}
    <item>
      <title>{{ .Title }}</title>
      <link>{{ .Permalink }}</link>
      <guid>{{ .Permalink }}</guid>
      <pubDate>{{ .Date.Format "Mon, 02 Jan 2006 15:04:05 -0700" }}</pubDate>

      <!--  This is the key line that gave me FULL CONTENT -->
      <description>
        {{ $content := .Content }}
        {{ $content = replaceRE "<img( [^>]+)>" "<img$1 />" $content }}
        {{ $content | htmlEscape | safeHTML }}
      </description>
    </item>
    {{- end }}
  </channel>
</rss>
```

### C. Using Cloudflare Email Routing

From now on, cloudflare will forward every email sent to mail@jfryusef.link to my main Gmail inbox. This way people can't see my actual email address until I answer them.

### D. Adding an intro card on top of my homepage

I made a logo using [this ASCII-art generator](https://patorjk.com/software/taag/#p=display&f=Pagga&t=jopen&x=none&w=40) and created `content/_index.md` with this content:

```markdown
---
title: ""
---

---

░░░░▀░░░░░░░░░░░░░░░░░░
░░▀▀█░█▀█░█▀█░█▀█░█▀█░░
░░░░█░█░█░█░█░█▀▀░█░█░░
░░░░█░▀▀▀░█▀▀░▀▀▀░▀░▀░░
░░▀▀▀░░░░░▀░░░░░░░░░░░░

# Welcome to my little corner of the Internet =)

jopen is a blog about mostly tech-related projects I do for fun. In fact, [jopen itself is one of them](https://jfryusef.link/posts/jopen/)!  
I wanted to take notes on the process of my projects, and there was [no reason to keep them private](https://github.com/jfryusef/jopen). So, I made this blog, _to learn in public._

---

<!-- more -->
```

### E. ~~not-by-AI badge in the footer~~

After putting `Written-By-a-Human-Not-AI-Badge-black.svg` in `static/images`, here is the content of my `themes/terminal/layouts/partials/footer.html`:

```html
<footer class="footer">
	<!-- Comment section: -->
	<div class="footer__inner">{{ partial "giscus.html" . }}</div>

	<!-- "not by AI" badge: -->
	<div class="not-by-ai">
		<a href="https://notbyai.fyi" target="_blank" rel="noopener">
			<img
				src="/images/Written-By-a-Human-Not-By-AI-Badge-black.svg"
				alt="Written by a Human, Not by AI"
			/>
		</a>
	</div>
</footer>

{{ $menu := resources.Get "js/menu.js" | js.Build }} {{ $prism := resources.Get
"js/prism.js" | js.Build }} {{ $bundle := slice $menu $prism | resources.Concat
"bundle.js" | resources.Minify }}

<!-- Extended footer section -->
{{ partial "extended_footer.html" . }}
```

### F. [imood](https://www.imood.com) indicator

Edited my `hugo.toml` like this:

```toml
baseURL = 'https://jfryusef.link/'
languageCode = 'en-us'
title = 'jopen'
theme = 'terminal'

# forcing Hugo to render te HTML:
[markup]
  [markup.goldmark]
    [markup.goldmark.renderer]
      unsafe = true
```

~~And added this imood-generated-HTML on top of my About page~~

```html
<div class="imood">
	<a href="https://www.imood.com/users/jfryusef">
		<img
			src="https://moods.imood.com/display/uname-jfryusef/fg-ebdbb2/trans-1/imood.gif"
			alt="The current mood of jfryusef at www.imood.com"
			border="0"
		/>
	</a>
</div>
```

### G. Intranet-ready [support-page](https://jfryusef.link/support/)

Added an extra payment-method as a HTML comment on my support page:

```html
<!-- intrnaet

# Litecoin 【Ł】

> 0.0005 LTC  
> **only send from personal wallets (not exchanges)**

`ltc1q2u7gzswvftusppj566a86nwkgx548gqpa7kny8`

![ltc qr-code](ltc.jpg)

-->
```

This way I can un-comment it right before [my country's Internet-blackouts](https://en.wikipedia.org/wiki/Internet_censorship_in_Iran).

### H. Cleaning things up

Remember the custom RSS template I made in update B? Apparently, all 20 of my RSS feeds were identical! I fixed the template so each tag gets its own relevant posts. Don't ask me how...

> Feel free to share similar projects =)
