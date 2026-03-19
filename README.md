# Username Marketplace Website

This folder contains a simple static website for selling rare four‑letter usernames. The design follows minimalist web design principles, emphasising simplicity, clarity and readability. The latest version uses a dark theme with a black background and white text, along with subtle floating names in the background to evoke a premium atmosphere. Key features include:

* A clean layout with generous white space and a limited black‑and‑white colour palette【689608681701467†L31-L41】【689608681701467†L57-L61】.
* Floating four‑letter usernames drift across the background for a dynamic yet unobtrusive effect.
* Responsive table listing each individual username with its use case, price and stock count.
* A “Purchase” button for each username and a call‑to‑action that directs users to your Discord server’s ticket section.
* Adjustable pricing and inventory: edit the `products` array in `script.js` to update prices or stock. The table will update automatically.
* Easy configuration for your Discord link: set the `discordLink` constant in `script.js` to your server’s invite URL; this will update all purchase buttons and the call‑to‑action link.

## Files

| File           | Description |
|--------------- |-------------|
| `index.html`   | Main HTML file defining the page structure. |
| `style.css`    | Stylesheet implementing the minimalist design. You can tweak colour variables defined at the top of this file. |
| `script.js`    | JavaScript file containing product data and logic to populate the table. Adjust prices, stock and Discord link here. |
| `README.md`    | This guide explaining how to customise and deploy the site. |

## Customising the Site

1. **Update the Discord link:**
   Open `script.js` and modify the `discordLink` constant to your actual Discord invite URL. This will ensure all “Purchase” buttons and the CTA link point to your server.

2. **Edit prices and stock:**
   In `script.js`, update the `products` array. Each object has four keys: `category`, `description`, `price` and `stock`. Changing these values will immediately reflect on the page when reloaded.

3. **Adjust the colour scheme:**
   In `style.css`, edit the CSS variables under the `:root` selector. For example, change `--primary-color` to your brand colour. The rest of the design will adapt accordingly.

4. **Deploy the website:**
   This is a static site that requires no server‑side code. Upload the files to any web host that serves static HTML (e.g., GitHub Pages, Vercel, Netlify). Ensure `index.html`, `style.css` and `script.js` are in the same directory.

## Licence

You are free to use and modify this template for personal or commercial projects without attribution.