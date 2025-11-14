# urlscan.io – Full URL Extractor (Auto Load All Results + Export)

A JavaScript snippet that automatically:

- Loads **all** results from urlscan.io (auto-clicks “Load more…” until the page is fully loaded)
- Extracts **only the actual URL** shown in the results table (no Age, no Size, no IPs)
- Cleans the text and removes all extra labels (e.g., "Public", "5 years", etc.)
- Downloads a clean `urls.txt` file containing **one URL per line**
- Works for **any urlscan.io search query**

This script is designed to be pasted directly into your browser’s DevTools Console while on a urlscan.io search results page.

---

## Features

✔ Automatically loads all paginated results  
✔ Extracts only the visible URLs from the first column  
✔ Ignores extra table content (Age, Size, Tags, IPs, etc.)  
✔ Supports URLs with:
- domains  
- subdomains  
- IP addresses  
- ports  
- paths  

✔ Works even if urlscan.io changes layout slightly  
✔ Includes fallback (new-tab + clipboard) if browser blocks download  

---

## How To Use

1. Open **urlscan.io** and perform a search  
2. Wait for the first batch of results to appear  
3. Open **DevTools Console**  
   - Windows: `Ctrl + Shift + I` → Console  
   - Mac: `Cmd + Option + I` → Console  
4. Paste the full script (below) into the console  
5. Press **Enter**  
6. Wait while it auto-clicks “Load more…”  
7. When finished, a file named `urls.txt` will download automatically  
8. Done.

---

## Output

The resulting `urls.txt` will contain:

