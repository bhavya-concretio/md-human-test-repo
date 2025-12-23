# Links, Images, and Badges Test

## External Links

Here are some external links:

- [GitHub](https://github.com)
- [Stack Overflow](https://stackoverflow.com)
- [MDN Web Docs](https://developer.mozilla.org)

This is an inline link to [Google](https://www.google.com) in a sentence.

Link with title: [Example](https://example.com "This is a title")

---

## Internal Links

- Link to [Basic Markdown](./01_basic_markdown.md)
- Link to [Simple Tables](./03_simple_tables.md)
- Link to [Complex Tables](./04_complex_tables.md)

Anchor link: [Jump to Images Section](#images)

---

## Images

### Local Images

![Local Image](./images/example.png)

![Local Image with Alt Text](./images/logo.png "Logo Image")

### External Images

![GitHub Logo](https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png)

![MDN Logo](https://developer.mozilla.org/static/img/opengraph-logo.72382e605ce3.png)

### Image with Link

[![Clickable Image](https://via.placeholder.com/150)](https://example.com)

---

## Broken Image Links

These should be handled gracefully:

![Broken Local Image](./images/nonexistent.png)

![Broken External Image](https://example.com/nonexistent-image.png)

![Broken Image No Alt]()

---

## Shields and Badges

### Version Badges

![Version](https://img.shields.io/badge/version-1.0.0-blue)

![npm version](https://img.shields.io/npm/v/npm.svg)

![GitHub release](https://img.shields.io/github/release/user/repo.svg)

### Status Badges

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)

![Build Status](https://img.shields.io/badge/build-failing-red)

![License](https://img.shields.io/badge/license-MIT-green)

### Custom Badges

![Custom Badge](https://img.shields.io/badge/custom-badge-orange)

![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey)

### Multiple Badges in a Row

![Version](https://img.shields.io/badge/version-1.0.0-blue) ![License](https://img.shields.io/badge/license-MIT-green) ![Build](https://img.shields.io/badge/build-passing-brightgreen)

---

## Image Scaling Tests

### Small Image

![Small](https://via.placeholder.com/50)

### Medium Image

![Medium](https://via.placeholder.com/300)

### Large Image

![Large](https://via.placeholder.com/800)

### Very Large Image

![Very Large](https://via.placeholder.com/2000)

---

## Link Validation Checks

- [ ] External links are clickable
- [ ] Internal links navigate correctly
- [ ] Links open in correct target (same tab/new tab)
- [ ] Link titles display on hover

## Image Validation Checks

- [ ] Images scale correctly
- [ ] Images maintain aspect ratio
- [ ] Broken images show alt text or placeholder
- [ ] Images don't overflow container
- [ ] Images are centered/aligned correctly

## Badge Validation Checks

- [ ] Badges render correctly
- [ ] Badge colors display properly
- [ ] Multiple badges align properly
- [ ] Badges are clickable when wrapped in links

---

## Mixed Content

Here's a paragraph with a [link](https://example.com) and an image ![placeholder](https://via.placeholder.com/100) together.

You can also have **bold text** with a [link](https://example.com) and `code` all in one sentence.

![Badge](https://img.shields.io/badge/test-badge-blue) This badge is inline with text.

