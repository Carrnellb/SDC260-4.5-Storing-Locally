# SDC260 4.5 Guided Practice: Storing Locally

**Molten Dreams Glassworks**: a responsive storefront for an artisan glassblowing studio with a shopping cart that persists in `localStorage` and a 15-minute reservation timer.

- **Course:** SDC260 Web Interface Design, ECPI University (Prof. Bethany Gottschall)
- **Student:** Carrnell Baskerville (carbas9620)
- **Live site:** https://carrnellb.github.io/SDC260-4.5-Storing-Locally/

## What it does

- Builds the product cards from a JavaScript array (nine pieces, including three new ones: Lagoon Paperweight, Twilight Bud Vase and Glacier Tumbler Set).
- **Add To Cart** lowers stock, saves the inventory, cart and reservation end time to `localStorage`, shows a notification and updates the cart count.
- Sold-out cards show an "OUT OF STOCK" tooltip that follows the mouse, and their button is disabled.
- The cart page (`cart.html`) lists the reserved items and the total, read from `localStorage`.
- The first item added starts a 15-minute reservation. When it ends, the stock is put back and the saved cart is removed.
- Because the data is in `localStorage`, the cart survives a refresh or a closed browser until the timer ends (unlike `sessionStorage`).

## Files

| File | Purpose |
|---|---|
| `index.html` | Storefront page (Step 1 links the CSS and main script) |
| `cart.html` | Cart page (Step 2 links the CSS and `cart.js`) |
| `GP_Storing-Locally_StarterFile.js` | Products, storage, navigation, tooltip, cards, add to cart, save, timer, clear cart (Steps 3–11) |
| `cart.js` | Cart rendering and reservation expiry (Steps 12–13) |
| `GP_Storing-Locally_StarterFile.css` | Provided theme (not edited) |
| `images/` | Product photos (the three new ones were made in Gamma) |

## Test it

1. Open the live site and add a few products. Watch the stock and cart count change.
2. Click **View Cart** to see the items and the total.
3. Refresh. The cart is still there.
4. Open DevTools > Console and type `localStorage` to see the `products`, `cart` and `cartEndTime` keys.
