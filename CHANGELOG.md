# AMP Affiliately Jekyll Theme Changelog

All notable changes to the AMP Affiliately Jekyll Theme will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!-- markdownlint-disable MD024 -->

## [3.7.3] - 2026-12-03

### Dependencies
- Bumped `addressable` from 2.9.1 to 2.10.0
- Bumped `glob` from 14.0.4 to 14.0.7
- Bumped `source-map-js` from 1.2.1 to 1.2.2
- Bumped `csv` from 3.3.6 to 3.3.7

### Development Dependencies
- **CSS tooling**:
  - Bumped `postcss` from 8.5.32 to 8.5.33
  - Bumped `autoprefixer` from 10.5.6 to 10.6.1
  - Bumped `cssnano` from 8.0.10 to 9.0.1
- **Build and tooling**:
  - Bumped `sass` from 1.107.1 to 1.108.2
  - Bumped `yargs` from 18.1.0 to 18.2.0
  - Bumped `shell-quote` from 1.10.0 to 1.12.0

### Chore
- Upgraded Ruby to 4.0.1

## [3.7.2] - 2026-09-05

### Changed

- **CI**: Standardized Dependabot commit messages with custom prefixes for npm, bundler, and GitHub Actions ecosystems.
- **CI**: Configured Dependabot update cooldowns (default: 5 days, major: 30 days, minor: 7 days, patch: 3 days) for npm, bundler, and GitHub Actions ecosystems.
- **Build**: Bumped pnpm to 11.20.0 and updated `pnpm-workspace.yaml` with version exclusions and refined PostCSS/terser overrides.
- **Submodule**: Updated `.frontmatter/config` submodule pointer from 6fe5d02 to 1c38c93 to pull in latest configuration changes.

### Removed

- **Build**: Removed `package-lock.json` to complete the migration to pnpm.

### Dependencies

- Bumped `nanoid` from 3.3.15 to 3.3.18 to fix CVE-2026-67213.
- Bumped `autoprefixer` from 10.5.2 to 10.5.4.
- Bumped `cssnano` from 8.0.2 to 8.0.10.
- Bumped `postcss` from 8.5.15 to 8.5.26.
- Bumped `sass` from 1.101.0 to 1.103.1.
- Bumped `yargs` from 18.0.0 to 18.1.0.
- Bumped `google-protobuf` from 4.34.1 to 4.36.1.
- Bumped `sass-embedded` from 1.99.0 to 1.104.0.
- Bumped `concurrent-ruby` from 1.3.7 to 1.3.8.
- Bumped `http_parser.rb` from 0.8.0 to 0.8.1.
- Bumped `i18n` from 1.14.8 to 1.15.2.
- Bumped `json` from 2.20.0 to 2.21.2.
- Bumped `csv` from 3.3.5 to 3.3.6.
- Bumped `sawyer` from 0.9.2 to 0.9.3.
- Bumped `tzinfo-data` from 1.2025.2 to 1.2026.3.

### Chore

- Bumped the development-dependencies group across multiple directories with multiple updates.
- Bumped npm and Ruby dependencies to stable releases.

## [3.7.1] - 2026-07-22

### Added

- **Configuration**: Added `context7.json` configuration file for Context7 integration.

### Changed

- **Build**: Migrated package tooling from npm to pnpm and updated documentation.
- **CI**: Run CI on Node.js 24.x and enable npm cache in GitHub Actions workflows.
- **CI**: Group all GitHub Actions updates via Dependabot for better dependency management.
- **CI**: Add concurrency control and reorder permissions in CI workflow.
- **CI**: Rename GitHub Pages workflow to 'gh pages'.
- **Documentation**: Remove outdated acknowledgement section from README.
- **Documentation**: Remove GitMCP badge and add Context7 badge to README.
- **Links**: Added iubenda affiliate referral links to configuration guide and setup post.

### Fixed

- **CSS**: Prevent layout offset caused by Edge Read Aloud feature.

### Dependencies

- Bumped `actions/checkout` from 5 to 6.
- Bumped `actions/setup-node` in the GitHub Actions group.
- Bumped `actions/configure-pages` from 5 to 6.
- Bumped `actions/deploy-pages` from 4 to 5.
- Bumped `actions/upload-pages-artifact`.
- Bumped `addressable` from 2.8.7 to 2.9.0.
- Bumped `concurrent-ruby` from 1.3.6 to 1.3.7.
- Bumped `faraday` from 2.14.0 to 2.14.3.
- Bumped `faraday-retry`.
- Bumped `gulp-html-minizer-terser`.
- Bumped `immutable` from 5.1.4 to 5.1.5.
- Bumped `json` from 2.18.1 to 2.19.2.
- Bumped `minimatch`.
- Bumped `picomatch`.
- Bumped `rimraf` in the development-dependencies group.
- Bumped `sass` in the development-dependencies group.
- Bumped `postcss` in the development-dependencies group.
- Bumped `autoprefixer` in the development-dependencies group.
- Bumped `cssnano` in the development-dependencies group.
- Bumped `shell-quote` from 1.8.3 to 1.8.4.
- Bumped `svgo` from 4.0.0 to 4.0.1.
- Bumped `jekyll-seo-tag`.

### Chore

- Bumped npm dependencies to stable releases and updated Node.js engine versions.
- Bumped the development-dependencies group across multiple directories with multiple updates.

## [3.7.0] - 2025-12-16

### Changed

- **Front Matter**: Updated the Front Matter CMS setup guide to use a Git submodule for shared configurations, streamlining the process and ensuring consistency.

### Fixed

- **YouTube**: Corrected the `upload_date` format in the `youtube.html` include to accept `YYYY-MM-DDThh:mm:ssZ` for more precise schema markup.

### Dependencies

- Bump `sass` from `1.94.2` to `1.95.0`.

### Refactors

- **Front Matter**: Modularized the Front Matter configuration by moving content type definitions to an external file and using the `extends` feature.

### Chore

- **Front Matter**: Added the shared CMS configuration as a Git submodule.
- **Node.js**: Updated `engines.node` in `package.json` to support LTS versions `^20.19.0`, `^22.12.0`, and `>=23.0.0`.
- **Gemini**: Added Gemini MCP servers configuration.

### Documentation

- **README**: Added a GitMCP badge to indicate adherence to conventional commit standards.

## [3.6.2] - 2025-11-22

### Added

- **Build**: Added PostCSS toolchain for CSS optimization.

### Removed

- **Build**: Removed Gulp-based CSS minification.

### Refactors

- **CSS**: Rebuild CSS stylesheets using `npm run css:build`.

### Chore

- **CI**: Update CSS build script command in workflows.

### Revert

- Reverted "Fix: Resolve PostCSS v7 vulnerability and update Gulp pipeline (#158)".

## [3.6.1] - 2025-11-01

### Changed

- **CI**: Configure Dependabot groups and cooldowns, and rename CI workflow.

### Fixed

- **PostCSS**: Resolved PostCSS v7 vulnerability by upgrading to v8 and refactoring Gulp CSS pipeline.
- **YouTube**: Correct `upload_date` format to ISO 8601 for YouTube includes.

## Dependencies

- Bumped `actions/checkout` from `5` to `6`.
- Bumped `gulp-sourcemaps` from `2.6.5` to `3.0.0`.
- Bumped `sass` from `1.93.2` to `1.94.2`.

## [3.6.0] - 2025-11-01

### Added

- **YouTube**: Add support for custom thumbnail quality.
- **YouTube**: Add Schema.org VideoObject structured data to YouTube embeds to improve SEO.
- **Snippets**: Add `description` and `upload_date` to YouTube snippets.
- Added the ability to ignore specific files from the AMP validation pipeline by using the `--ignore-files` command-line argument in the `gulp validate` task.
- Added new npm scripts for SCSS compilation (`compile:scss`), minification (`minify:css`), and watching (`watch:scss`, `watch:css`, `watch:all`).
- Added a new `build:css` script to orchestrate CSS compilation and minification.
- Added source map generation to the `minifyCSS` Gulp task for easier debugging.
- Added new `npm run build:dev` script for development builds and `npm run test:dev` for full AMP validation.
- Added JSDoc comments to Gulp tasks for better documentation and maintainability.
- Added error handling and improved logging to Gulp tasks (`minifyCSS`, `build`).

### Changed

- **Build**: Enhanced the `build` and `build:dev` scripts to be fully integrated, automatically compiling SCSS and minifying CSS before the Jekyll build, ensuring a complete and reliable asset pipeline.
- **Build**: Updated CI/CD workflows (`jekyll-build.yml`, `jekyll-test.yml`) to incorporate the new CSS asset build step, ensuring consistency with the local build environment.
- **Build**: Refactored the `validate` Gulp task for significantly improved performance by initializing the AMP validator only once per run and improving readability.
- **SCSS**: Migrated from `@import` to the modern Sass module system (`@use`) to fix deprecation warnings and improve modularity.
- **SCSS**: Introduced a structured color schema to centralize theme colors and improve maintainability.
- **SCSS**: Systematically refactored and grouped styles across all major SCSS components for better organization and consistency.
- **SCSS**: Utilized `@each` loops for generating color variants for alerts and badges, reducing code duplication.
- **SCSS**: Separated theme variables into a dedicated partial (`_theme-vars.scss`) to prevent CSS duplication.
- **Build**: Regenerated all compiled CSS files and source maps after SCSS refactoring.
- **Documentation**: Updated `README.md` and `GEMINI.md` to reflect the refactored build/test scripts and Gulp workflow. Enhanced `gulpfile.mjs` with JSDoc comments.
- **Build**: Consolidated and clarified build and test scripts in `package.json`. The `npm run build` command now defaults to a production build, and `npm run test` is the primary validation script.
- **Build**: CI/CD workflows updated to use the new `npm run test` command.
- **Build**: Sourcemaps are now conditionally disabled for production builds in the `minifyCSS` Gulp task.
- **Build**: Refactored `gulpfile.mjs` for better readability, robustness, and consolidated AMP validation.

### Fixed

- **Footer**: Fixed mismatched `<h3>` closing tags in footer includes.

### Removed

- **Scripts**: Dropped the `css_to_scss.sh` script and its related npm scripts.
- **Dependencies**: Removed the `gulp-amphtml-validator` package.

## [3.5.1] - 2025-10-14

### Fixed

- **AMP**: Add `role="checkbox"` and `tabindex="0"` to the code-wrap toggle to resolve AMP validation errors.

### Dependencies

- Bumped `gulp-changed` from `5.0.3` to `5.0.4`.

## [3.5.0] - 2025-10-14

### Added

- **Components**: Introduced a new `alert` component for displaying important messages and notices.
- **CI/CD**: Added a new GitHub Actions workflow (`jekyll-test.yml`) for running tests.

### Changed

- **Accessibility**: Improved accessibility for the code wrap toggle feature by adding `aria-pressed` and `aria-hidden` attributes.

### Dependencies

- Bumped `jekyll` from `~> 4.3.4` to `~> 4.4.1`.
- Bumped `gulp-changed` from `^5.0.2` to `^5.0.3`.

### Refactors

- **Build**: Updated npm scripts to call `gulp` and `markdownlint-cli2` directly without `npx`.

## [3.4.1] - 2025-08-01

### Fixed

- **Layouts**: Adjusted card title margin, list heights, and corrected HTML structure in featured post cards to fix layout misalignments.
- **AMP**: Resolved validation errors for the code block toggle feature by adding missing `role` and `tabindex` attributes.

### Added

- **Development**: Added `markdownlint` scripts for ensuring documentation quality.

### Changed

- **Styling**: Changed the background color for syntax highlighting to improve contrast.

### Refactors

- **Scripts**: Refactored and simplified build scripts in `package.json` for better clarity and maintainability.
- **Scripts**: Created a `test` alias for the AMP validation script.
- **Gulp**: Removed commented-out code from `gulpfile.mjs`.

### Documentation

- **Configuration Guide**: Refined and improved documentation for global settings, installation, navigation, sorting, post-processing, sidebar, social buttons, footer, cookie consent, SEO, and third-party services.
- **README**: Updated and reorganized the main `README.md` file for better clarity.
- **Syntax Highlighting**: Fixed a broken link for the syntax highlighting documentation.

### Dependencies

- Bumped `gulp` from `5.0.0` to `5.0.1`.
- Bumped `@ampproject/toolbox-optimizer` from `^2.9.0` to `^2.10.1`.
- Added the `faraday-retry` gem for improved network request handling.
- Updated core Ruby dependencies:
  - `rake` (13.2.1 → 13.3.0)
  - `public_suffix` (6.0.1 → 6.0.2)
  - `bigdecimal` (3.1.9 → 3.2.2)
  - `ffi` (1.17.1 → 1.17.2)
  - `rexml` (3.4.0 → 3.4.1)
  - `rouge` (4.5.1 → 4.6.0)
  - `google-protobuf` (4.29.3 → 4.31.1)
  - `sass-embedded` (1.83.4 → 1.89.2)
  - `jekyll-sass-converter` (3.0.0 → 3.1.0)
  - `json` (2.9.1 → 2.13.2)
  - `logger` (1.6.5 → 1.7.0)
  - `faraday-net_http` (3.4.0 → 3.4.1)
  - `faraday` (2.12.2 → 2.13.4)
  - `csv` (3.1 -> 3.3)

### Chore

- Ignored `.notes.md` in `.gitignore`.

## [3.4.0] - 2025-03-04

### Added

- **Consent Management**: Implemented conditional rendering of consent UI based on page settings, with AMP geo support and per-page visibility control.
- **YouTube Integration**: Introduced consent-based rendering for YouTube embeds with AMP image placeholders.
- **iubenda Integration**: Added TCF integration in the AMP Cookie Consent embed and a remote consent URL using a Cloudflare Worker for geo-detection.

### Fixed

- **AMP**: Resolved an issue where `<amp-consent>` was missing when `consent_ui: false`.
- **Disqus**: Corrected consent purposes for the Disqus integration.
- **Documentation**: Fixed broken links and references in the iubenda documentation.

### Changed

- **Documentation**: Enhanced iubenda documentation with geo-targeting guides and improved the style guide's layout and typography.
- **Layouts**: Refactored footer configuration links and updated the featured posts structure.

## [3.3.1] - 2025-01-29

### Fixed

- **iubenda**: Corrected TCF purposes configuration, updated to Google Consent Mode v2, and ensured accurate GA4 signal transmission.
- **Consent**: Fixed a typo in the built-in granular user consent label and addressed spacing issues.

### Added

- **Consent**: Enhanced the built-in granular user consent with dynamic domain and state handling.
- **GA4**: Implemented linker configuration for cross-domain tracking.

### Documentation

- **README**: Updated to include new features in v3.x.x, such as iubenda support, GA4 integration, and a customizable footer.
- **Configuration Guide**: Added deprecation notices for legacy consent attributes.

### Chore

- **Configuration**: Removed unused `amp_optimizer` and commented-out consent settings from `_config.yml`.

## [3.3.0] - 2025-01-25

### Added

- **Consent Management**: Introduced a `consent_preview` option, integrated the iubenda CMP, and updated ad/Disqus components to use the remote consent URL.
- **404 Page**: Added a custom-styled 404 error page.
- **Disqus**: Implemented an AMP embed for Disqus with dynamic configuration and custom styles.

### Fixed

- **Styling**: Renamed `amp-ad-styles` to `amp-ad` for consistency and updated styles for ads and Disqus.
- **Frontmatter**: Standardized keys for category naming.

### Changed

- **Styling**: Improved typography, line heights, and table of contents styling for article posts.
- **Dependencies**: Updated Ruby version to `3.3.6`, optimized gem declarations, and added support for the `x64-mingw-ucrt` platform in `sass-embedded`.

### Documentation

- **Consent**: Published a blog post introducing the iubenda AMP Cookie Solution and updated related guides.
- **Configuration**: Added the `consent_preview` attribute to the configuration guide.

### Chore

- **CI/CD**: Updated the Ruby version to `3.3.6` in the Jekyll build workflow.
- **Development**: Updated VS Code settings and extensions to improve the development workflow.
- **Jekyll**: Added a Liquid engine configuration.
- **Linting**: Introduced a `markdownlint` configuration and fixed existing warnings.

## [3.2.0] - 2024-12-06

### Added

- **Headings**: Streamlined anchor link addition for `h2`, `h3`, and `h4` headings.
- **GA4**: Added a custom `ampHost` parameter and enabled debug mode in development environments.
- **Ads**: Implemented a fallback to non-personalized ads for unknown consent status.

### Fixed

- **Links**: Improved outbound link modification logic.
- **GA4**: Corrected configuration logic and video tracking conditions.
- **AMP**: Resolved a validation error for `<amp-youtube>` by using the correct `credentials="omit"` attribute.
- **Build**: Skipped redirect pages during AMP validation.

### Refactors

- **Code Quality**: Enhanced the readability and maintainability of post-processing content.
- **Performance**: Optimized the HTML layout and ad rendering for the production environment.
- **GA4**: Updated GA4 configuration for YouTube and outbound link tracking.

### Documentation

- **GA4**: Created a new post with setup instructions, feature documentation, and debugging guides.
- **YouTube**: Added a new post explaining AMP YouTube embedding.
- **Front Matter CMS**: Added snippet usage instructions and a setup guide.
- **Code Comments**: Enhanced comments in GA4, post-processing, consent, and navigation templates.

### Chore

- **Dependencies**: Updated various gem dependencies.
- **Frontmatter**: Enhanced `frontmatter.json` with new fields, placeholders, and improved image rendering logic.
- **Snippets**: Added detailed snippets for AMP multimedia, Jekyll, and kramdown syntax.

## [3.1.0] - 2024-11-18

### Added

- **Footer**: Introduced options to customize the second and third footer columns via `_config.yml`.
- **GA4**: Implemented video percentage tracking for `10%`, `25%`, `50%`, and `75%` intervals.

### Fixed

- **GA4**: Corrected `outgoing_click` event tracking variables and resolved issues with YouTube event tracking.
- **Documentation**: Resolved an issue with the last modified date format in the configuration guide.

### Removed

- **AddThis**: Removed AddThis share buttons and related configurations.
- **Google Analytics**: Removed outdated Google Analytics configurations.

### Refactors

- **GA4**: Centralized GA4 configuration into a new include file (`_includes/blocks/ga4-config.html`) and modularized site content processing.
- **YouTube**: Improved the YouTube embed attribute organization and removed the inline GA4 tracking script.
- **Layouts**: Reorganized sidebar links and updated post categories for better content organization.

### Documentation

- **Footer**: Created a new documentation page for footer configuration.
- **GA4**: Updated the README and configuration guide to highlight GA4 features and outbound link tracking.
- **Community**: Added a Code of Conduct.

### Chore

- **Jekyll**: Added the `--livereload` flag to Jekyll scripts for a better development experience.
- **Linting**: Configured `markdownlint` to enforce a consistent style for code blocks.

## [3.0.0] - 2024-09-29

### Removed

- **Dependencies**: Uninstalled `trim-newlines` and `gulp-format-md`.
- **Gulp**: Removed deprecated `gulp-minify-inline` and `css2scss` tasks.

### Dependencies

- **NPM**: Upgraded `gulp` to `5.0.0`, `@ampproject/toolbox` to `2.10.1`, and replaced `gulp-htmlmin` with `gulp-html-minifier-terser`.
- **NPM**: Set `"type": "module"` in `package.json`.

### Refactors

- **Gulp**: Renamed `gulpfile.js` to `gulpfile.mjs` to support ES module syntax.
- **Styling**: Added a `css_to_scss.sh` script to convert CSS files to SCSS.

### Chore

- **CI/CD**: Migrated the Jekyll build action from the deprecated `helaili/jekyll-action` to a new workflow.

### Documentation

- **README**: Updated status badges and documented the new Jekyll build workflow.

## [2.9.1] - 2024-03-12

### Fixed

- **AMP**: Removed the `data-ampdevmode` attribute from `<amp-script>` in non-development environments to prevent validation errors.

### Added

- **Configuration**: Introduced `amp_optimizer` and `script_hash` options to the site configuration.

### Styling

- **Tables**: Enhanced table styling by setting `vertical-align: top`.
- **Badges**: Introduced `.blue` and `.green` classes for styling inline code blocks.

### Documentation

- **Styling**: Corrected a typo in the `.github-sponsors-button` CSS class.
- **Badges**: Updated outdated version numbers on badges and migrated `<span>` elements to use kramdown's attribute syntax.

## [2.9.0] - 2024-03-08

### Added

- **Privacy**: Added the ability to customize the privacy policy URL via `_config.yml`.
- **Consent**: Implemented a granular cookie consent notice using `amp-consent`, with options to block components until consent is given.

### Chore

- **AMP**: Extended the import of the `amp-script` extension to allow custom scripts to access locally stored consent states.
- **GA4**: Updated to the latest official Google Analytics 4 support.

## [2.8.0] - 2024-01-15

### Fixed

- **Build**: Resolved an AMP optimizer warning and a conflict with the Jekyll Archives plugin.
- **Security**: Addressed a potential XSS vulnerability in jQuery.

### Added

- **Gulp**: Added AMP Optimizer logs to the gulp task.
- **Git**: Hid the `gh-pages` branch from the Git Graph in VS Code.

### Removed

- **VigLink**: Removed the VigLink affiliate program and the `amp-link-rewriter` extension.
- **CI/CD**: Removed the deprecated CodeQL Action from GitHub Workflows.

### Dependencies

- **NPM**: Updated `cheerio`, `postcss`, `glob-parent`, `semver`, `caniuse-lite`, and `decode-uri-component` to address security vulnerabilities.

### Refactors

- **Layouts**: Simplified the author logic in the `post.html` template.

### Documentation

- **Content**: Fixed typos and broken links in the README, configuration guide, and other documentation files.
- **Gists**: Added documentation for embedding gists using the `<amp-gist>` component.

### Related Issue(s)

- [#27](https://github.com/chriskyfung/amp-affiliately-jekyll-theme/issues/27)
- [#45](https://github.com/chriskyfung/amp-affiliately-jekyll-theme/issues/45)
- [#46](https://github.com/chriskyfung/amp-affiliately-jekyll-theme/issues/46)
- [#48](https://github.com/chriskyfung/amp-affiliately-jekyll-theme/issues/48)
- [#49](https://github.com/chriskyfung/amp-affiliately-jekyll-theme/issues/49)
- [#50](https://github.com/chriskyfung/amp-affiliately-jekyll-theme/issues/50)
- [#52](https://github.com/chriskyfung/amp-affiliately-jekyll-theme/issues/52)
