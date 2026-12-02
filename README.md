# Squarespace 7.1 CSS Snippets

Ready-to-paste CSS for the fixes Squarespace clients ask for most: mobile spacing, buttons, navigation, images, forms, accordions and page-specific tweaks.

Written for **Squarespace 7.1** and **Fluid Engine** by [Jeremiah Alagbe](https://github.com/contactkunaddotech-ctrl), Squarespace Circle Silver Partner, Kunaddo Design Studio.

## How to use

1. In Squarespace, open **Pages > Website Tools > Custom CSS**.
2. Copy only the snippet you need from one of the files below and paste it at the bottom.
3. Replace anything in `CAPS` (colours, sizes, block IDs) with your own values.
4. Save, then check the page on desktop, tablet and phone.

For page-specific CSS, wrap the snippet in `<style> ... </style>` and paste it in **Page Settings > Advanced > Page Header Code Injection** (Business plan or higher).

## Files

| File | What it fixes |
| --- | --- |
| [`mobile-fixes.css`](mobile-fixes.css) | Section padding on phones, sideways scrolling, hiding or resizing a block on mobile only |
| [`buttons.css`](buttons.css) | Pill buttons, hover lift, full-width buttons on mobile |
| [`navigation.css`](navigation.css) | Nav link underline on hover, highlighted last menu item as a button |
| [`images.css`](images.css) | Rounded image corners, soft shadows, gentle hover zoom |
| [`forms.css`](forms.css) | Cleaner form fields, focus states, full-width submit button |
| [`accordion.css`](accordion.css) | Accordion block spacing and dividers for FAQ sections |
| [`page-specific.css`](page-specific.css) | Hiding the header or footer on one landing page |

## Finding a block ID

Many snippets target one block, for example `#block-yui_3_17_2_1_1234567890`. To find the ID:

- Right-click the block on the live page and choose **Inspect**, then look for the `id="block-..."` on the block's outer `div`, or
- Use a free "Squarespace ID Finder" browser extension.

## Good habits

- Test on a **duplicate page** first, so nothing on your live page changes until it looks right.
- Add a comment above every snippet you paste, so you know what it does a year from now.
- Squarespace sometimes renames its internal classes. If a snippet stops working after an update, inspect the element and update the selector.

## Need help?

If a fix needs more than a snippet, I can take a look. Find me on [Upwork](https://www.upwork.com/freelancers/~018074065a6fd9776b).

## License

MIT. Use these snippets on your own and your clients' websites.
