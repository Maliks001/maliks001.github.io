# Third-party notices

Deedwork packages include the following third-party files, unmodified. Each package that contains one of them carries its license text in
the package's `licenses/` folder and its own `THIRD-PARTY-NOTICES.md` listing the components it contains.

| Component | Version | Package | License | Source |
|---|---|---|---|---|
| elkjs (Eclipse Layout Kernel, JavaScript build) | 0.12.0 | Deedwork.Core.Web.DevTools | EPL-2.0 | https://github.com/kieler/elkjs, https://github.com/eclipse/elk |
| htmx | 4.0.0 | Deedwork.Core.Web | 0BSD | npm `htmx.org`: https://www.npmjs.com/package/htmx.org |
| Basecoat | 1.0.2 | Deedwork.Core.Web | MIT | npm `basecoat-css`: https://www.npmjs.com/package/basecoat-css |

## elkjs

`Deedwork.Core.Web.DevTools` embeds the JavaScript build of the Eclipse Layout Kernel (elkjs 0.12.0, file `elk.bundled.js`) unmodified, as a
resource of `Deedwork.Core.Web.DevTools.dll`. elkjs is made available under the Eclipse Public License 2.0 or the GNU General Public License,
version 3 or later; Deedwork uses it under the Eclipse Public License 2.0. The layout code is the work of the contributors of the Eclipse ELK
and elkjs projects. Source code: https://github.com/kieler/elkjs and https://github.com/eclipse/elk. License text:
`licenses/elkjs-EPL-2.0.md`. The file is served only in the development environment, on the developer tools' architecture page.

## htmx

`Deedwork.Core.Web` contains `htmx.min.js` (htmx 4.0.0) unmodified, as a static web asset. License: Zero-Clause BSD; text:
`licenses/htmx-0BSD.txt`.

## Basecoat

`Deedwork.Core.Web` contains the Basecoat 1.0.2 style sheets (`basecoat-css`) unmodified. License: MIT; text, with its copyright line:
`licenses/basecoat-MIT.md`.
