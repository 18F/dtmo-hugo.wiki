# DTMO development guide

Welcome to your new tech stack! Here are some resources to help you get up and running with the new tooling:

## Federalist, Github, and Deployment

* Federalist
* Github

## Hugo and Static HTML sites

* Hugo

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