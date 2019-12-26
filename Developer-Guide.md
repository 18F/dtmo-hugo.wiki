# DTMO development guide

Welcome to your new tech stack! Here are some resources to help you get up and running with the new tooling:

## Federalist, Github, and Deployment

* Federalist
* Github

## Hugo and Static HTML sites

* Hugo

### Themes

The theme for the site is the `uswds-dtmo` theme, which lives in the repo under `/themes/uswds-dtmo`. It is essentially just the stock USWDS styles and scripts as a Hugo theme. Any DTMO-specific styles or templates are applied within the site's code rather than the theme. This should ease upgrades to future versions of USWDS.

#### Compiling Sass/SCSS

The `uswds-dtmo` theme leverages [Hugo Pipes](https://gohugo.io/hugo-pipes/introduction/), Hugo's built-in asset pipeline, to process the site's styles and scripts. By and large, this should "just work" as long as the current folder structure is maintained. Pipes are a feature the extended build of Hugo. To install the extended build to Federalist, just prepend `extended_` to the version specified in `.hugo-version` at the project root (i.e. `extended_0.59.0`).

## USWDS

* Components
* Templates
* Sitemap template info 