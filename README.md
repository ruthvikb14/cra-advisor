# Embedded Security & CRA Advisor

A web page that helps embedded product teams plan device security and prepare for the EU Cyber Resilience Act (CRA). Choose your MCU family, product category and focus areas to get a plan you can share or save as Markdown.

> **Guidance only.** This is not legal advice or certification. Check security features against your MCU's datasheet, reference manual, errata and security advisories. Check legal duties against the official legal text and European Commission guidance.

## What's in a plan

- Warnings about risky or contradictory choices
- Security features and known limits for your MCU family
- Steps for each focus area, such as secure boot, OTA updates, keys and vulnerability handling
- Your product's likely CRA class, plus the conformity routes for Class I, Class II and Critical products
- Radio Equipment Directive (RED) and EN 18031 guidance, where relevant
- CRA duties and the documents to prepare, unless the product category is excluded
- Steps for creating and scanning a software bill of materials (SBOM), with a CycloneDX example

## Get started

There is nothing to install or build.

1. Open [`cra-advisor.html`](cra-advisor.html) in a current version of Edge, Chrome, Firefox or Safari.
2. Choose your MCU, product category, attacker level, radio option and focus areas.
3. Select **Generate plan** and read **Check these first**, if it appears.
4. Copy the plan as Markdown, download it, or copy a link to it.

If you change your choices, select **Generate plan** again. Until you do, the copy, download and link buttons still use the plan on screen.

### Attacker levels

| Level | Who you are defending against |
|---|---|
| L1 | Remote attackers only (network, radio or cloud) |
| L2 | Attackers with physical access and low-cost tools |
| L3 | Lab attackers using fault injection or side channels |

These levels are this tool's shorthand, not CRA terms.

## Share a plan

A plan link stores your choices, not the plan text. Opening it creates the plan again using that copy of the page, so the guidance may have changed. To keep an exact record, download the Markdown file.

To share links with other people, host the page somewhere they can open it. Links to a file on your computer won't work for them.

Example: `cra-advisor.html?mcu=esp32&cat=homesec&lvl=2&radio=yes&focus=boot,vuln`

| Parameter | Value |
|---|---|
| `mcu` | A key from `MCUS` |
| `cat` | A key from `CATS` |
| `lvl` | `1`, `2` or `3` |
| `radio` | `yes`, `no` or `unsure` |
| `focus` | Keys from `FOCUS`, separated by commas. Leave the value empty for none. |

Missing parameters use the defaults, and unrelated ones are ignored. If a value is invalid or no longer available, the page asks you to check your choices and doesn't create a plan automatically.

## Privacy

The page has no analytics, and its code doesn't send your choices or plans anywhere. However, your choices are in the page's URL. They can appear in browser history, in web server logs if the page is hosted, and anywhere you share the link. Source links open external websites.

## Known limits

- CRA classes are a starting point. Classification depends on the product's core function, and a category here may not match your product exactly.
- The page doesn't assess in detail how the CRA applies to products already on the market.
- MCU guidance covers whole families. Features and known attacks vary by part and silicon revision.
- "Last updated" shows when the content last changed. It doesn't mean that every claim was checked on that date, and many claims don't have a source link yet.
- Some CRA links go to unofficial copies or third-party trackers. Check them against the Official Journal.
- A clean vulnerability scan doesn't prove that C/C++ code is safe. See the SBOM section of the plan.

## Update the content

Everything is in `cra-advisor.html`. The content is near the top of its `<script>` block:

| Name | Contents |
|---|---|
| `MCUS` | MCU guidance and SBOM steps. `radio: true` means most parts in the family have a built-in radio. |
| `CATS` | Product categories, CRA class and scope |
| `CLASS_ROUTES` | Conformity routes for Class I, Class II and Critical products, plus the Class I standards status |
| `RED_ITEMS` | RED and EN 18031 guidance |
| `FOCUS` | Steps for each focus area |
| `CRA_TIMELINE`, `CRA_CORE`, `DOCS` | CRA dates, duties and documents |
| `SBOM_GENERIC`, `SBOM_EXAMPLE` | General SBOM steps and the CycloneDX example |
| `RULES` | Warnings based on combinations of choices |
| `UPDATED` | The "Last updated" date shown on the page and in Markdown plans |

### Category fields

| Field | Use |
|---|---|
| `name`, `badge` | Text shown on the page |
| `cls` | `default`, `class1`, `class2`, `critical`, `excluded` or `uncertain`. Sets the badge style. The Class I, Class II and Critical values also add conformity routes. |
| `scope` | `in`, `out` or `uncertain`. Use `out` to leave out the CRA duties and documents sections, plus items marked with `cra()`. |
| `items` | Guidance for the category |
| `red: false` | Optional. Leaves out the RED section. |
| `redNote` | Optional. Adds a note to the RED section. |

### Writing content

- Use `link(url, text)` to add a source. Prefer official or vendor sources.
- In `FOCUS` and `SBOM_GENERIC`, use `cra("...")` for items that apply only under the CRA. It isn't supported in other lists.
- Use only `<code>`, `<b>`, `<i>` and `link()`, and don't nest them. Other HTML tags are removed from the Markdown version.
- Content is added to the page as HTML, so never insert untrusted text.
- Avoid renaming keys in `MCUS`, `CATS` or `FOCUS`, because older links use them.
- Say when time-sensitive information was checked. Recheck the Class I standards status before each release.
- Change `UPDATED` whenever you change the content.

### Check your changes

There are no automated tests in this project yet. Before sharing a change:

1. Generate plans that use the content you changed, including one for an excluded category such as **Medical device**. Check the browser console for errors.
2. Copy and download a plan, then check the Markdown formatting and source links.
3. Change a choice without regenerating. Check that the warning appears and that the downloaded file's name matches the plan on screen.
4. Open a plan link and check that it restores your choices. Then try `?mcu=constructor`, which should show a message without creating a plan.

## Licence

This project uses the [MIT License](LICENSE).
