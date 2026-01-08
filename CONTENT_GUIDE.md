# Content Management Guide

## Current Approach: Content in HTML Files

For a simple static site like this, **the easiest approach is to edit content directly in the HTML files**. This is the current setup.

### How to Update Content

1. **House Page Content** (`house.html`):
   - Open `house.html` in your editor
   - Find the `<div class="home-content">` section (around line 41)
   - Edit the `<h1>` for the title and `<p>` for the text
   - Save and refresh your browser

2. **Other Pages** (stewards.html, holdings.html, ledger.html):
   - Same process - edit the content directly in each HTML file
   - Add content in the `<main>` section

### Pros of This Approach:
- ✅ Simple and straightforward
- ✅ No additional files to manage
- ✅ Easy to see content in context
- ✅ Works immediately with static hosting

### Cons:
- ❌ Content mixed with structure
- ❌ Need to edit HTML (though it's simple)

---

## Alternative: Separate Content File (Optional)

If you prefer to separate content from structure, you can use the `content.js` file I created.

### How It Works:
1. Edit `content.js` - update the text content there
2. The HTML files load content from `content.js` using JavaScript
3. More separation between content and structure

### To Use This Approach:
- Uncomment the script tag in your HTML files
- Edit content in `content.js` instead of HTML
- Slightly more complex but better separation

---

## Recommendation

**For your use case, I recommend keeping content in the HTML files** because:
- Your site is simple and personal
- You're the only one editing it
- It's easier to maintain
- No build process needed

Just edit the HTML files directly - it's the simplest and most maintainable approach for a personal static site.

---

## File Structure

```
Ben_Tremblay/
├── index.html          (Home page - logo only)
├── house.html          (House page - edit content here)
├── stewards.html       (Stewards page - add content here)
├── holdings.html       (Holdings page - add content here)
├── ledger.html         (Ledger page - add content here)
├── styles.css          (All styling)
├── content.js          (Optional - if you want separated content)
└── images/             (All images)
```

