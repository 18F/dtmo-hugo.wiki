# DTMO development guide

Welcome to your new tech stack! Here are some resources to help you get up and running with the new tooling:

## Federalist, Github, and Deployment

* Federalist
* Github

## Hugo and Static HTML sites

The DTMO site is entirely static HTML/CSS/JS with no back-end database. Content is stored in markdown files, making it easily editable by non-technical users, and then compiled into HTML templates and deployed to cloud.gov through Federalist. In addition to supporting this simple publishing workflow, static sites can be faster, and more secure than database-backed sites, among other advantages.

### Hugo

Hugo is the static-site generator used to build the DTMO site. While the vast majority of sites hosted on Federalist are built using Jekyll, Hugo which ships as a compiled binary (originally written in Go) is orders of magnitude faster than Jekyll which runs as interpreted Ruby. For a site with as many pages as DTMO, Jekyll's performance may become intolerable, hence the decision to move ahead with Hugo.

This is not to say there are not trade-offs involved with choosing Hugo. Because it ships as a binary, Hugo does not support plug-ins. Jekyll's strong plug-in ecosystem and existing [USWDS theme](https://github.com/18F/uswds-jekyll) were big points in favor of Jekyll, but in the end Hugo's performance was the decisive factor. Hugo also ships with some built-in features that exist only as plug-ins for Jekyll, and Hugo's functionality will be sufficient for the DTMO site's needs.

### Themes

The theme for the site is the `uswds-dtmo` theme, which lives in the repo under `/themes/uswds-dtmo`. It is essentially just the stock USWDS styles and scripts as a Hugo theme. Any DTMO-specific styles or templates are applied within the site's code rather than the theme. This should ease upgrades to future versions of USWDS.

#### Styling with SCSS

USWDS (and the `uswds-hugo` theme) uses Sass/SCSS for styling. While it is possible to write SCSS that is indistinguishable from vanilla CSS, some familiarity with more advanced [Sass functionality](https://sass-lang.com/guide) may be helpful in understanding how USWDS works—particularly features like [design tokens](https://designsystem.digital.gov/design-tokens/).

Hugo applies themes by looking first in the root level `/assets` and `/layouts` directories. If any assets or templates in those directories match the path of a file in the theme, the theme file will be overridden entirely. As an example, if you wanted to completely override the USWDS styles, you could just create a file at `/assets/scss/uswds.scss`, which would prevent Hugo from processing `/themes/uswds-hugo/assets/scss/uswds.scss` (but please don't do that). The [documentation](https://gohugo.io/templates/lookup-order/) for Hugo's template lookup order is comprehensive.

The site-specific styling for the DTMO site is fairly minimal, leaving USWDS defaults in place for most things. The main entry point for customizations to the theme is `/assets/scss/uswds-overrides.scss` which is loaded after the base USWDS styles and imports all of the other Sass files under `/assets/scss`. Other than the overrides file, the main files to be aware of in that directory are `colors` and `typography` which define Sass variable for colors for use throughout the site.

#### Compiling Sass/SCSS

The `uswds-dtmo` theme leverages [Hugo Pipes](https://gohugo.io/hugo-pipes/introduction/), Hugo's built-in asset pipeline, to process the site's styles and scripts. By and large, this should "just work" as long as the current folder structure is maintained. Pipes are a feature the extended build of Hugo. To install the extended build to Federalist, just prepend `extended_` to the version specified in `.hugo-version` at the project root (i.e. `extended_0.59.0`).

## USWDS

* Components
* Templates
* Sitemap template info 