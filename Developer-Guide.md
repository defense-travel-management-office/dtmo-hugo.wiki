Welcome to your new tech stack! Here are some notes on the core technologies to help you get up and running with the new tooling.

## Contents

1. [Federalist, Github, and Deployment](#federalist-github-and-deployment)
2. [Hugo and Static HTML sites](#hugo-and-static-html-sites)
3. [USWDS](#uswds)
4. [Set Up a Local Development Environment](#getting-started-with-local-development)

## Federalist, Github, and Deployment

### Federalist

[Federalist](https://federalist.18f.gov/) is a GSA-built solution for continuous deployment of static sites to cloud.gov. Federalist monitors every branch of the Github repo associated with the DTMO site and, on every commit, does the following (among other things—this is a high level overview):

1. Creates a new Docker container to run the site's code
2. Runs a Hugo build
3. Deploys the container to cloud.gov

Using Federalist obviates any need to do your own DevOps work. And by building *every* branch of the repo, Federalist makes it trivial to preview new features and content. 

DTMO has purchased an additional support package, so the Federalist team will be available to help with any issues that come up. Federalist also has solid [developer documentation](https://federalist.18f.gov/documentation/) that you should peruse.

### Github

In addition to using Github for its tight integration with Federalist, Github is where DTMO staff will edit content. For most use cases, markdown and Hugo shortcodes should allow non-technical users to do most of the content work. However, you may need to pitch in if a user needs to implement something that needs more complicated markup.

As developers, you are more likely to interact with Github via the git command line interface. However, Github's [issue tracking](https://guides.github.com/features/issues/) and [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests)/[code review](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-request-reviews) workflows are tremendously useful in keeping a sane codebase.

The current default branch for the DTMO repo is `master`. There are trade-offs to this to this that may be worth considering. See the [tech todos](https://github.com/defense-travel-management-office/dtmo-hugo/wiki/Tech-Todos) for more.

## Hugo and Static HTML sites

The DTMO site is entirely static HTML/CSS/JS with no back-end database. Content is stored in markdown files, making it easily editable by non-technical users, and then compiled into HTML templates and deployed to cloud.gov through Federalist. In addition to supporting this simple publishing workflow, static sites can be faster, and more secure than database-backed sites, among other advantages.

### Hugo

Hugo is the static-site generator used to build the DTMO site. While the vast majority of sites hosted on Federalist are built using Jekyll, Hugo which ships as a compiled binary (originally written in Go) is orders of magnitude faster than Jekyll which runs as interpreted Ruby. For a site with as many pages as DTMO, Jekyll's performance may become intolerable, hence the decision to move ahead with Hugo.

This is not to say there are not trade-offs involved with choosing Hugo. Because it ships as a binary, Hugo does not support plug-ins. Jekyll's strong plug-in ecosystem and existing [USWDS theme](https://github.com/18F/uswds-jekyll) were big points in favor of Jekyll, but in the end Hugo's performance was the decisive factor. Hugo also ships with some built-in features that exist only as plug-ins for Jekyll, and Hugo's functionality will be sufficient for the DTMO site's needs.

### Building with Hugo

A full explanation of how Hugo works is beyond the scope of this document and would be redundant given [Hugo's extensive documentation](https://gohugo.io/documentation/). However, there are few basics that it may be helpful to explain here as well as some implementation details to highlight.

#### Configuration

The main site configuration is handled at the project root in `config.toml`. That file specifies basic details such as:

* the site's base URL and title, which thereby become available to use in templates
* the theme
* the main navigation

The above are the only configuration options currently in use on the site, but there are [many more](https://gohugo.io/getting-started/configuration/) that can be set.

#### Templates

Hugo uses [Go's templating language](https://golang.org/pkg/text/template/) to programmatically insert and manipulate text in templates. Template files still just use the `.html` extension. Working with Go templates is pretty straightforward if you've used any other templating language (like Twig or ColdFusion). Every page under `/content` must have a template applied to it in order for it to render (unless the template has the same name as the content file, like `index.html` and `index.md`—this is obviously a special case). Specify the template to be applied in the front matter like so:

```yaml
layout: "content"
``` 

…which will apply the `/layouts/_default/content.html` template.

This is a snippet from `/templates/index.html` which we will walk through in some detail just to see how all of the parts of the templating system fit together:

```html
{{ define "main" }}
<main id="main-content">
   {{ .Content }}
   <section class="usa-hero">
   <div class="grid-container">
     <div class="usa-hero__callout">
       <h1 class="usa-hero__heading">
         <span class="usa-hero__heading--alt">{{ .Params.hero.heading }}</span>
         {{ .Params.hero.callout }}
       </h1>{{ .Params.hero.explanation }}<a class="usa-button" href="javascript:void(0)">{{ .Params.hero.ctaBtn }}</a>
     </div>
   </div>
 </section>
```

The first line (`define "main"`) is a directive that indicates it is the main content block in the template. This corresponds to this line in `/layouts/_default/baseof.html`:

```go
{{- block "main" . -}}{{ end }}
```

Anything inside the block delimited by `{{ define "main"}}` and `{{ end }}` will fill that space in the `baseof.html` template.

As an aside, some template tags, like `block`, require a closing `{{ end }}` tag (`define` also requires an `end` which you can see at the end of the full `/templates/index.html`). If a tag needs an `end` and you forget to include it, the template will not compile, and the Hugo build will fail.

Returning to the template snippet, `{{ .Content }}` is the slot where any body content will go. In the corresponding `/content/index.md` file, anything that comes after the front matter will go into this space. There are several more template variables included in the snippet, such as `.Params.hero.heading` and `.Params.hero.callout`, etc. These correspond to the following values in the front matter of `index.md`:  

```yaml
hero:
   heading: Lorem Ipusm
   callout: Donec tempus justo vel maximus.
   explanation: Vivamus eu nunc nec nisl pellentesque bibendum. Sed sed aliquam mi. Cras tristique lobortis.
   ctaBtn: Learn more
```

Note that each one of these variables in the template is invoked via `Params`. Any variable you create in the front matter will live in `.Params`. Aside from a handful of special variables Hugo knows about (i.e. `.Content`, `.Site`, `.Title`, etc.), even most Hugo-specific variables are scoped to `.Params`.

#### Partials

Hugo partials are just mini templates that can be reused throughout the site. Partials are found in `/layouts/partials` and can be included in other templates by calling `{{ partial "partialFilename.html" . }}`. The period is a required argument to the `partial` function which passes in a scope or execution context. In most contexts `.` is sufficient. The `dtmo-hugo` theme has several partials, but the DTMO site code has one for the side nav and for the breadcrumb navigation.

#### Shortcodes

Shortcodes are analogous to partials, but whereas partials are used in templates, shortcodes are used inside markdown. At the moment, the only custom shortcodes in the DTMO site are implementations of USWDS components. As such, they are part of the theme (in `/themes/dtmo-hugo/layouts/shortcodes/`). You can see all of the currently implemented shortcodes on the Kitchen Sink page. For more on shortcodes, check out the [Hugo docs](https://gohugo.io/content-management/shortcodes/).


#### Page Bundles

Hugo's Page Bundles provide a convenient way of sharing assets between related pages. A page bundle is just a directory with one or more pages in it as well as any assets used by the page(s). The kitchen sink page is an example of a page bundle. Within the `/content/kitchen-sink/` directory, there is a `index.md` file which contains the page's content and metadata. In that directory is also a single image file (`pup-on-a-pillow.jpg`) referenced within the page. Because the image is in the page bundle, its path is just relative to the page with which it shares a folder (`<img src="pup-on-a-pillow.jpg">`). This is a convenient way to organize assets that are only used by a single page or by multiple pages that are siblings of one another. For assets that are used in multiple pages throughout the site, it may be better to keep them in the `assets` directory. You can find more info about page bundles in the [Hugo docs](https://gohugo.io/content-management/page-bundles/).

#### Navigation

The DTMO site uses two different types of navigation. The main navigation uses [Hugo's menu system](https://gohugo.io/content-management/menus/) and is specified in the site's main `config.toml` file. By contrast, the sidebar navigation is based almost entirely on the organization of the content in the filesystem using [content sections](https://gohugo.io/content-management/sections/). The only aspect of the sidebar that is not determined by the filesystem structure is the order of the nav items which respects the same [weight-based ordering](https://gohugo.io/content-management/menus/) as the main nav.

NB: The landing page template uses the same kind of filesystem traversal as the side nav to list its child pages.

### Themes

The theme for the site is the `uswds-dtmo` theme, which lives in the repo under `/themes/uswds-dtmo`. It is essentially just the stock USWDS styles and scripts as a Hugo theme. Any DTMO-specific styles or templates are applied within the site's code rather than the theme. This should ease upgrades to future versions of USWDS.

#### Styling with SCSS

USWDS (and the `uswds-hugo` theme) uses Sass/SCSS for styling. While it is possible to write SCSS that is indistinguishable from vanilla CSS, some familiarity with more advanced [Sass functionality](https://sass-lang.com/guide) may be helpful in understanding how USWDS works—particularly features like [design tokens](https://designsystem.digital.gov/design-tokens/).

Hugo applies themes by looking first in the root level `/assets` and `/layouts` directories. If any assets or templates in those directories match the path of a file in the theme, the theme file will be overridden entirely. As an example, if you wanted to completely override the USWDS styles, you could just create a file at `/assets/scss/uswds.scss`, which would prevent Hugo from processing `/themes/uswds-hugo/assets/scss/uswds.scss` (but please don't do that). The [documentation](https://gohugo.io/templates/lookup-order/) for Hugo's template lookup order is comprehensive.

The site-specific styling for the DTMO site is fairly minimal, leaving USWDS defaults in place for most things. The main entry point for customizations to the theme is `/assets/scss/uswds-overrides.scss` which is loaded after the base USWDS styles and imports all of the other Sass files under `/assets/scss`. Other than the overrides file, the main files to be aware of in that directory are `colors` and `typography` which define Sass variable for colors for use throughout the site.

#### Compiling Sass/SCSS

The `uswds-dtmo` theme leverages [Hugo Pipes](https://gohugo.io/hugo-pipes/introduction/), Hugo's built-in asset pipeline, to process the site's styles and scripts. By and large, this should "just work" as long as the current folder structure is maintained. Pipes are a feature the extended build of Hugo. To install the extended build to Federalist, just prepend `extended_` to the version specified in `.hugo-version` at the project root (i.e. `extended_0.59.0`).

## USWDS

The [US web design system](https://designsystem.digital.gov/) is the basis for the DTMO theme. Most of the ways you'll use the USWDS were covered above in the theme documentation, but here are just a couple of notes about other aspects of using the system.

### Components

The USWDS includes several [components](https://designsystem.digital.gov/components/). Hugo shortcodes for some of these have already been implemented. Depending on user needs, it may be helpful to implement more. When deciding whether to implement a component as a shortcode, consider the usage recommendations in the documentation. These guidelines will help deliver a good experience for all users.

### Templates

The theme templates are based on the [templates](https://designsystem.digital.gov/page-templates/) that ship with the USWDS. If anything looks odd after tweaking the templates, refer to these as a reference. The stock USWDS templates will also be useful as a reference when upgrading to future versions of the USWDS.

For other USWDS-related matters, consult the documentation. If you get stuck or find a bug, you can [raise an issue on Github](https://github.com/uswds/uswds/issues/new) or talk to the team in the [#uswds-public Slack channel](https://chat.18f.gov/).

## Getting Started with Local Development

For development work, it is much easier to work with the code locally on your own machine rather than making all of your changes via the Github web interface. To do this, you just need to 1. clone the site's code repository; and 2. get Hugo running locally.

### Checking out the code

This Guide assumes use of the git command line interface. GUI users should follow whatever workflow their tool provides for interacting with remotes. To get the site's code, you will need to clone it from github. Just run:

```
git clone https://github.com/defense-travel-management-office/dtmo-hugo.git
```

(**This URL will change as soon as the code is moved over to the DTMO Github organization**)

to check out the main branch (add `--mirror` to automatically get [all of the branches](https://stackoverflow.com/questions/3959924/whats-the-difference-between-git-clone-mirror-and-git-clone-bare) as well. If you don't use `--mirror` you can always get remote branches later with `git checkout --track origin/my-remote-branch-name`). `cd` into that directory. You'll know you're in the right place when you see a directory layout like this:

```
├── .git
├── .gitignore
├── .hugo-version
├── .prettierignore
├── README.md
├── archetypes
├── assets
├── config.toml
├── content
├── layouts
├── resources
└── themes
```

This is the directory you where you'll run the Hugo development server. 

### Set Up a Local Development Environment

Once you have the code, you'll need install Hugo. For the time being, you should get version `0.59.0 (extended)`. You can download a tarball of the binary compiled for your system from Hugo's [releases page](https://github.com/gohugoio/hugo/releases/tag/v0.59.0). But here are direct links for [Windows](https://github.com/gohugoio/hugo/releases/download/v0.59.0/hugo_extended_0.59.0_Windows-64bit.zip), [MacOS](https://github.com/gohugoio/hugo/releases/download/v0.59.0/hugo_extended_0.59.0_macOS-64bit.tar.gz), and [Linux](https://github.com/gohugoio/hugo/releases/download/v0.59.0/hugo_extended_0.59.0_Linux-64bit.tar.gz). (**Note:** These links are all for 64-bit systems. If you need a 32-bit build, or a build for another platform, it should be up there on the release page under "Assets"—just be sure to get the "extended build").

**Linux or MacOS** users should extract the tarball and either move the binary to a directory in your `PATH` or add the directory you're in to your system's `$PATH` variable. If it is installed correctly, you should be able to see hugo's path by running `which hugo`, and running `hugo version` should print the version string. If both of those work, you're ready to start working with Hugo. 

If you're on **Windows**, Hugo's documentation has [step-by-step documentation](https://gohugo.io/getting-started/installing/#windows) for getting up and running. Hugo's docs cover the setup for [more technical](https://gohugo.io/getting-started/installing/#technical-users) and [less technical](https://gohugo.io/getting-started/installing/#less-technical-users) users, and for environments ranging from [Windows 10](https://gohugo.io/getting-started/installing/#for-windows-10-users) all the way back to [Windows 7](https://gohugo.io/getting-started/installing/#for-windows-7-and-8x-users).

Once you have Hugo installed somewhere in your system's path, go to the directory where you've put the DTMO site's code and run `hugo serve --watch`. This will launch a development server that will rebuild the site every time you make a change.

If you need to run multiple versions of Hugo (which you shouldn't for the time being, but may need to consider if/when you want to upgrade the version the site runs on), you may find this [blog post](https://www.neotericdesign.com/articles/2019/11/how-to-run-multiple-versions-of-hugo-on-macos-part-1-tarballs/) helpful.