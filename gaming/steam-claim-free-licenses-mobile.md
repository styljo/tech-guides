# Steam - Claim Free Games & Licenses from Mobile Browser

**Last Reviewed:** 2026-12-06

Claim free-to-keep Steam packages or hidden free licenses straight from a phone browser (Chrome / Brave on Android) without needing a PC or the Steam desktop client.

---

## Steps (Android Chrome / Brave)

1. Sign in to **Steam** (`https://store.steampowered.com`) in your mobile browser and open a standard storefront page — such as the store homepage (`https://store.steampowered.com/`) or any game page (`https://store.steampowered.com/app/<AppID>/`). *(Do **not** run this from `/account/licenses/`, `checkout.steampowered.com`, or `steamcommunity.com` — those pages don't load the storefront script that defines `AddFreeLicense()`.)*
2. Tap the browser **address bar**, manually type `javascript:`, then paste:
   ```text
   AddFreeLicense(<SubID>)
   ```
   *(Full string example: `javascript:AddFreeLicense(620296)`)*
3. Press **Enter / Go** — Steam executes the claim in your active session and displays a confirmation popup *(or an error popup if the SubID is invalid, region-locked, or already owned)*.

---

## Mobile Browser Gotchas & One-Tap Bookmarklet

- **Address bar strips `javascript:` on paste (Self-XSS safety):** Chrome and Brave remove the leading `javascript:` prefix on paste to protect against Self-XSS attacks — always type `javascript:` manually for your own `AddFreeLicense(<SubID>)` call, and **never** paste untrusted third-party `javascript:` snippets from forums or chat into a signed-in Steam session.
- **One-tap bookmarklet alternative:** Save a browser bookmark named **`Steam Claim`** with this URL:
  ```text
  javascript:(function(){var id=prompt('Enter SubID:');if(id&&/^\d+$/.test(id.trim()))AddFreeLicense(Number(id.trim()));})();
  ```
  While signed in on `store.steampowered.com`, tap the address bar, type `Steam Claim`, and tap the bookmark from suggestions. *(Opening it from the Bookmarks menu will not execute on the active tab.)*
- **`SubID` vs. `AppID`:** `AddFreeLicense()` expects the numeric **SubID** (Package ID) of a free (`NoCost`) package, not the AppID from the store URL. Look it up on **SteamDB** (`steamdb.info`) under the **Packages** tab.
- **Activation rate limit:** Steam limits license/key activations to roughly **50 per hour** — batch-claiming more than that triggers a temporary cooldown error.
- **Fallback:** Because `AddFreeLicense()` is an undocumented Steam web-store helper, if mobile bookmarklets are blocked or Valve changes the page script, use **SteamDB's "Add Free License" button** or the **"Add to Account"** button on the Steam mobile app / web store.
