# Reddit Private RSS Feeds in CommaFeed (Fix HTTP 429 Rate Limits)

**Last Reviewed:** 2026-12-05

> [!NOTE]
> **Prerequisites:** A Reddit account and a working **CommaFeed** instance (or any RSS reader that supports custom feed URLs). Replace `<YOUR_FEED_TOKEN>`, `<YOUR_REDDIT_USERNAME>`, and `<SUBREDDIT>` with your own values.

> [!CAUTION]
> **Keep your personal `feed` token private!** Anyone with your `?feed=<YOUR_FEED_TOKEN>` query string can read your private Reddit feeds. Never commit real feed URLs to a public repository, share screenshots showing the token, or share an exported **OPML** subscription file containing authenticated Reddit URLs (OPML exports store feed URLs in plaintext). *(If it is ever leaked, changing your Reddit password regenerates the token automatically.)*

---

## 1. Why This Fix Is Needed

Subscribing to public Reddit `.rss` URLs in self-hosted RSS readers like **CommaFeed** frequently triggers **`HTTP 429 Too Many Requests`** errors because Reddit aggressively rate-limits anonymous requests as shared bot traffic.

Appending your personal Reddit private RSS query parameters (`?feed=<YOUR_FEED_TOKEN>&user=<YOUR_REDDIT_USERNAME>`) identifies requests as your own account and avoids most anonymous rate-limiting.

---

## 2. Get (or Refresh) Your Private Reddit Feed Token

1. Sign in to Reddit and open [old.reddit.com/prefs/feeds](https://old.reddit.com/prefs/feeds/).
2. Enable **enable private RSS feeds** (if not already checked) and click **save options**.
3. Right-click any private **RSS** button (for example, under **your front page**) → **Copy link address**.
4. Extract the query suffix from the end of the copied URL:
   ```text
   ?feed=<YOUR_FEED_TOKEN>&user=<YOUR_REDDIT_USERNAME>
   ```

---

## 3. Build Authenticated Subreddit & Thread RSS URLs

Start with the standard public Reddit RSS pattern, then append your personal query suffix:

| Feed Type | Public Base URL | Authenticated URL (Paste into CommaFeed) |
| :--- | :--- | :--- |
| **Subreddit (New Posts)** | `https://www.reddit.com/r/<SUBREDDIT>/new.rss` | `https://www.reddit.com/r/<SUBREDDIT>/new.rss?feed=<YOUR_FEED_TOKEN>&user=<YOUR_REDDIT_USERNAME>` |
| **Subreddit (Hot Posts)** | `https://www.reddit.com/r/<SUBREDDIT>/.rss` | `https://www.reddit.com/r/<SUBREDDIT>/.rss?feed=<YOUR_FEED_TOKEN>&user=<YOUR_REDDIT_USERNAME>` |
| **Specific Thread Comments** | `https://www.reddit.com/r/<SUBREDDIT>/comments/<POST_ID>/<SLUG>/.rss` | `https://www.reddit.com/r/<SUBREDDIT>/comments/<POST_ID>/<SLUG>/.rss?feed=<YOUR_FEED_TOKEN>&user=<YOUR_REDDIT_USERNAME>` |

> **Query-parameter tip:** If a Reddit RSS URL already contains a `?` (for example, a search feed like `/search.rss?q=linux&sort=new`), append **`&feed=<YOUR_FEED_TOKEN>&user=<YOUR_REDDIT_USERNAME>`** with `&` instead of a second `?`.

---

## 4. Add or Update the Feed in CommaFeed

- **New feed:** Click **Subscribe** in CommaFeed and paste the full authenticated URL.
- **Existing rate-limited feed:** Select the feed → **Edit** → overwrite **Feed URL** with the authenticated URL → **Save**.

---

## 5. Troubleshooting Tips

- **`HTTP 403` / `HTTP 429` even with a valid token:**
  - Try swapping `https://www.reddit.com/...` → `https://old.reddit.com/...` in the feed URL.
  - Set a custom `User-Agent` in CommaFeed (`COMMAFEED_HTTP_CLIENT_USER_AGENT` in Docker or `commafeed.http-client.user-agent` in config) if Reddit rejects the default client signature.
- **Feed suddenly stops updating after a password change:** Reddit automatically rotates your `feed` token whenever you change your password. Repeat **Section 2** and update the **Feed URL** in CommaFeed.
- **Still blocked on datacenter / VPS IPs:** Reddit blocks many cloud/VPS IP ranges (including GitHub Actions runners) regardless of RSS tokens — running CommaFeed from a home/residential IP or using Reddit's authenticated OAuth API avoids datacenter IP blocks.
