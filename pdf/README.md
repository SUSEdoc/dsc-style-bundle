# PDF build

This folder contains an optional PDF build for product documentation. The PDF build is off until a product repository activates it.

For each product, release and language, the build makes one PDF: the landing pages of the release, then each component version that the release pins. For a product whose releases are the versions of one component, the PDF is that component version. Web sites do not publish this folder, because it is not in `supplemental-files/`.

## Requirements

- GNU Make 4.3 or later. With an older Make, for example 3.81 on macOS, the build stops with an error about `$(shell ...)`. On macOS, install a new Make with `brew install make`, and run `gmake` in place of `make`.
- Ruby with Bundler, Node.js, `curl`, `unzip`, and `sha256sum`.
- Chromium and the libraries that it needs. mermaid-cli and the SVG step of the PDF run use it. If there is no installed Chromium, npm downloads one. On a minimal Linux or on WSL, the downloaded Chromium can fail to start because libraries are missing. To install them, run `npx puppeteer browsers install chrome --install-deps`.
- `python3` with `venv`, only for `ja` and `zh` (the CJK fonts).

On macOS, install `sha256sum` with `brew install coreutils`.

On WSL, clone the repository in the Linux file system, not in `/mnt/c`. On `/mnt/c`, the build is much slower, and Git for Windows can change the line endings. Then the scripts fail.

## Activate the PDF build

1. In the product repository, add the product file. Refer to [Product file](#product-file).
2. Add `pdf-options.yml` in the repository root. Refer to [Options](#options).
3. In the product `Makefile`, include `pdf.mk`. Include it after the first target, so that the default target does not change. If the playbooks have other names, set them first:

   ```make
   PDF_PLAYBOOK ?= playbook-product-local.yml        # make pdf (default: local-product-playbook.yml)
   PDF_LOCAL_PLAYBOOK ?= playbook-product-local.yml  # make local-pdf (default: local-product-playbook.yml)
   PDF_SITE_DIR ?= build/site-product-local          # the site to copy the PDFs into (default: build/site)
   DSC ?= dsc-style-bundle
   -include $(DSC)/pdf/pdf.mk
   ```

4. In the site build targets, add `$(PDF_ANTORA_ARGS)` to the Antora command:

   ```make
   npx antora $(PDF_ANTORA_ARGS) ... local-product-playbook.yml
   ```

Without `pdf-options.yml`, or with `mode: none`, the build does not change.

## Two runs

The PDF build and the site build are different runs. They use the same playbook and the same `pdf-options.yml`.

1. The PDF run (`make pdf` or `make local-pdf`) writes the PDFs and `pdf-manifest.json` to `build/pdf/`. The manifest gives the URL of each PDF and the named destination of each page in it. This run needs the PDF tools.
2. The site run (`make product-local`, `make product-remote`) in mode `deliverable` reads the manifest. It adds the PDFs to the site and a **PDF** link to the toolbar of each page in a PDF. This run does not need the PDF tools.

Do the PDF run first. Without a manifest, the site run gives a warning and adds no links.

## Modes

| Mode | Site build | `make pdf`, `make local-pdf` |
|---|---|---|
| no file, or `none` | No change. | No PDF. |
| `local` | No change. | PDFs in `build/pdf/`. If `build/site/` exists, the PDFs are also copied into it. |
| `deliverable` | Adds the PDFs from `build/pdf/` and the toolbar links. | The same as `local`. |

In CI, use mode `deliverable`, and run `make pdf PDF_PLAYBOOK=remote-product-playbook.yml` before `make product-remote`.

## Make targets

- `make pdf-tools`: installs the tools in `tmp/pdf-tools/`. It installs again only when a lock file or the font version changes.
- `make pdf`: the PDF run with `PDF_PLAYBOOK` (default `local-product-playbook.yml`). The run stops after the PDFs are written. It does not compose the HTML pages, build the search index or publish the site.
- `make local-pdf`: `make pdf` with `PDF_LOCAL_PLAYBOOK` (default `local-product-playbook.yml`).
- `make pdf-summary`: lists the PDFs in `build/pdf/` (or `output_dir`), with the number of printed pages and the size. `make pdf` runs it at the end. The number of printed pages comes from `pdfinfo` (package `poppler-utils`). If `pdfinfo` is not installed, the list shows only the size.

The PDF run also logs a line for each PDF, for example `PDF: build/pdf/suse-security-6.0.0-en.pdf (214 Antora pages)`. This number is the number of Antora pages in the PDF, not the number of printed pages. The site run links each of these pages to its start in the PDF.

To test a dsc-style-bundle checkout that is not the submodule, set `DSC`, for example `make local-pdf DSC=../dsc-style-bundle`.

## Product file

The product file describes the releases of a product. It is in the `shared` component of the product repository, at `shared/modules/ROOT/partials/releases/<product>.yml`. `<product>` is a short name, for example `suse-security`, and it is also the URL prefix of the PDFs. In a site with many repositories, all `shared` components merge, so each product needs its own name.

Three tools read the file: the PDF build, the release selector (`supplemental-files/rancher/helpers/productreleases.js`), and the `release-url-layout` extension in product-docs-common.

A product with releases that pin component versions (SUSE Security):

```yaml
product:
  component: kubewarden          # the landing component
  landing_version: '1.0'         # the version of the landing component for each release
  url_prefix: suse-security      # optional; default: the product name
releases:                        # newest first
  - version: '6.0.0'
    prerelease: false            # optional
    components:
      admission-controller: '1.38'
      sbom-scanner: '0.13'
```

The PDF is the landing pages of the release, then each pinned component version.

A product whose releases are the versions of one component (Rancher Manager):

```yaml
product:
  component: rancher-manager
releases: versions
```

Each version of the component is a release, newest first. A version with `prerelease` in its `antora.yml` is a prerelease. The PDF is the nav of that version. The release selector and `release-url-layout` ignore this kind of product, so the site does not change.

## Options

```yaml
mode: local                     # none, local, or deliverable
product: suse-security         # the product file: shared/modules/ROOT/partials/releases/<product>.yml
releases: latest                # latest (newest release that is not a prerelease), all, or a list
languages: [en, ja, zh]         # one PDF for each language
fallback_language: en           # for components without a nav in the language
site_url: https://example.com   # optional; the site for web links in the PDFs
print:
  show_urls: true               # print the URL after each web link
  printed_date: true            # "Printed <date> <time>" on the title page and in the footer
keep_source: false              # keep the assembled AsciiDoc file, for debugging
attributes: {}                  # more AsciiDoc attributes for the PDF
```

The environment variable `ANTORA_PDF_MODE` overrides `mode`.

### More than one product

A site that has more than one product, for example a publishing playbook, can make the PDFs of each product in one PDF run. Use `products` in place of `product`:

```yaml
releases: latest                # the default for each product
languages: [en]                 # the default for each product
products:
  - suse-security               # a product name: the defaults apply
  - product: rancher-manager    # or an object that sets its own values
    releases: [v2.14]
    languages: [en, zh]
```

- Each product needs a product file in the `shared` component.
- `releases` and `languages` of an item replace the top-level values. The other options are the same for all products.
- The run writes one `pdf-manifest.json` for all products. Each PDF in the manifest has a `product` field.
- Two products cannot have the same landing component or the same URL prefix. The build stops with an error.
- `pdf.mk` installs the CJK fonts for the languages of all products. It runs `node antora-pdf.js languages pdf-options.yml` to get them. This command needs `js-yaml` in the product repository (`npm ci`).

## How it works

The code is in [`antora-pdf.js`](antora-pdf.js). `pdf.mk` adds it to the Antora command with `--extension`, so playbooks do not change. `ANTORA_PDF_RUN=pdf` selects the PDF run.

The PDF run uses `@antora/pdf-extension` from the product repository:

1. `contentAggregated`: `releaseNav` makes a nav file for each release and language in the landing copy of the release. The site menu does not show it.
2. `contentClassified`: replaces attributes in the xref targets of the landing pages, for example `{landing-admc-ref}`. The assembler resolves xrefs before it replaces attributes.
   Also `contentClassified` (`svgsToPng`): asciidoctor-pdf cannot show HTML labels (`<foreignObject>`, the draw.io default) or load remote images in an SVG. Chromium (from mermaid-cli) draws these SVGs of the PDF component versions as PNG, at two times the SVG size. The PNG replaces the contents of the SVG file in this run only, so the file name and the site do not change. On an error, the SVG stays as it is, with a warning.
3. `navigationBuilt`: one assembler run for each language. `takeExports` keeps each PDF, its URL `/<prefix>/<release>/<lang>/<prefix>-<release>-<lang>.pdf`, and the named destination of each page.
4. `navigationBuilt`, after the assembler runs: writes the PDFs and `pdf-manifest.json` to `build/pdf/`. Then `this.stop()` ends the run, so Antora does not compose the pages, and the other extensions of the playbook (for example the search index) do not run after this step.

The site run (`registerLinks`) sets the page attributes `page-pdf-url`, `page-pdf-anchor`, and `page-pdf-title` from the manifest, and adds the PDFs to the site.

The toolbar link is in `supplemental-files/rancher/partials/toolbar.hbs`. It opens the PDF at the page with `#nameddest=<anchor>`.

## Tools and fonts

| Item | Source | Pinned in |
|---|---|---|
| asciidoctor-pdf, asciidoctor-diagram, rouge | Ruby gems | `Gemfile`, `Gemfile.lock` |
| mermaid-cli | npm | `package.json`, `package-lock.json` |
| SUSE and SUSE Mono fonts | [SUSE/suse-font](https://github.com/SUSE/suse-font) release | `pdf.mk`: `PDF_FONT_VERSION`, `PDF_FONT_SHA256` |
| Noto Sans JP and SC fonts (only for `ja` and `zh`) | [google/fonts](https://github.com/google/fonts), variable fonts | `pdf.mk`: `PDF_NOTO_COMMIT`, `PDF_NOTO_SHA256_*` |
| fonttools (makes static Noto fonts) | PyPI, in `tmp/pdf-tools/venv/` | `pdf.mk`: `PDF_FONTTOOLS_VERSION` |

- Keep mermaid-cli on the mermaid major version of `partials/header-scripts.hbs`. Then the PDF diagrams and the web diagrams are the same.
- mermaid diagrams are PNG files at 3 times the size. asciidoctor-pdf does not show the labels of mermaid SVG files.
- The theme is `suse-theme.yml`. The logo is `images/suse-logo.svg`.
- The fonts are not in a repository. `make pdf-tools` downloads them to `tmp/pdf-tools/fonts/`. For `ja` and `zh`, it makes static Regular and Bold Noto fonts (about 11 MB for JP, 21 MB for SC).
- PDFs embed only the characters that they use. The page content is compressed.

## Languages

- Each language has its own PDF. A component without a nav in the language uses the nav of `fallback_language`, so a PDF can have more than one language.
- In a mixed-language PDF, a nav xref to a page in the fallback language goes to the page in the PDF language, if there is one.
- A page can be in more than one PDF. Its toolbar link goes to the PDF in the language of the page, else to the PDF of the fallback language.
- For `ja` and `zh`, `antora-pdf.js` writes a theme in `tmp/pdf-tools/` that adds the Noto font as fallback font, and sets `scripts=cjk` for line breaks between characters.

## Limitations

- The build needs a product file in the `shared` component.
- Only `ja` and `zh` have CJK fonts. Other CJK languages, for example `ko`, need a font in `pdf.mk` and `antora-pdf.js`.
- In a mixed-language PDF, a link in page text to a page of the fallback language stays text, if that page is not in the PDF.
- An xref to a page that is not in the PDF nav stays text, if `site_url` is not set. With `site_url`, it is a web link to that site. `pdf.mk` gives `site_url` only to the PDF run, with `--url`, so the site build does not change.
- asciidoctor-pdf cuts a table cell that is longer than one page. The theme uses a 9 pt table font, so that the long cells of the CRD references fit.
- Only xref targets in the landing pages can use attributes.
- In a nav file, the PDF build expands only `include::partial$<file>[]` and includes with `tag=` or `tags=`. An include with other attributes, or with tag wildcards (`*`) or negations (`!`), is not expanded, and its entries are not in the PDF.
- Antora Assembler rewrites inline macros one line at a time. If an inline macro (`image:`, `xref:`) continues on the next line, the PDF build does not process it. Then the image is missing, or the link is not correct. Keep each inline macro on one line. Refer to the [Assembler known issues](https://docs.antora.org/assembler/latest/known-issues/).
- An SVG with HTML labels or remote images is a PNG in the PDF: sharp in print, but not vector. The remote images need network access in the PDF run. For vector text, export the diagram from draw.io with *Formatted Text* off, or with *Convert labels to SVG* on.

## Follow-ups

- The CRD references are generated. Their template puts long field descriptions, with JSON examples, in table rows. Change the template in the upstream repository to show each field as a description list or a subsection. This is better for the web and for the PDF. Then the 9 pt table font is not necessary.
- The generated CRD references show `Optional: \{}` in the Validation column. Do a check of the escape in the template.
- SUSE and SUSE Mono do not have some symbols in the content: box-drawing characters in directory trees, check marks, circled numbers, and emoji. Add a fallback font for symbols, for example DejaVu Sans Mono for code.
- The tooltip of the toolbar link is in English for all languages.
- Build time and size. suse-security, seven languages: the PDF step adds about 12 minutes to CI (the job takes about 14 minutes, not about 2). The GitHub Pages artifact grows from 130 MB to 200 MB. The PDFs are 45 MB. Possible improvements:
  - Build the languages at the same time, for example with a CI matrix. GitHub runners have 4 cores.
  - Use one diagram cache for all languages (`diagram-cachedir`). The diagram labels are the same in each language.
  - Cache `tmp/pdf-tools/` in CI.
  - Try Ruby YJIT (`RUBY_YJIT_ENABLE=1`).
  - Do a check of the `latest` symlink. The Pages upload follows symlinks, so it possibly puts the PDFs in the artifact two times.
  - Make the mermaid PNG files at 2 times the size, not 3 times.
