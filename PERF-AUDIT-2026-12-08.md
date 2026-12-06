# tahamadni.com (Creatives Pool) — speed audit, 8 Dec 2026

**Short version:** The site was slow because six project photos were huge (22 MB together, from camera-size originals). They're now properly sized, so the home page is about **15× lighter** (25 MB → 1.7 MB). The look, animations, text, the IT TRADERS footer and the Meta verification tag are all unchanged.

**Ready to go live? Yes.** Everything below was tested. It's **not live yet**: the changes sit on a separate branch (`perf-2026-12-08`) and only go live when you say yes.

---

## 1. What was wrong

| # | Problem | Why it matters |
|---|---|---|
| 1 | **Six project photos were 5,000–6,000 pixels wide and 1–7.5 MB each** (The Bare Edit, Protect It, AFJA, Investor Hub, Affiliate Platform, PropOne). On screen they show at about 600–1,200 pixels. | Phones downloaded 22 MB of photos before the page felt finished. On a mobile connection, the /work page's main picture took **over 60 seconds** to appear. |
| 2 | All photos downloaded immediately, even ones far down the page. | They competed with the top of the page for bandwidth. |
| 3 | The voice assistant's code ("Talk to Taha", Vapi) loaded before the page appeared, on every visit, even though few people start a call. | It added 75 KB of JavaScript to the home page's first load. |
| 4 | A few small accessibility mistakes, invisible on screen (labels on the wrong kind of element, hidden carousel slides that keyboard users could still tab into). | Screen readers announced some things wrongly. |
| 5 | No `robots.txt` or `sitemap.xml`. | Search engines like having them; without them they have to guess which pages exist. |

Things that were **already fine:** no console errors, no broken links, all pages are pre-built (static) and served from Vercel's CDN, page layout doesn't jump around while loading, and the SEO basics (title and description) are in place.

## 2. What I changed

1. **Made web-sized copies of the six big photos** (WebP format, 2,400 px wide, which is still sharp on Retina and 4K screens). Total: **22 MB → 0.6 MB**. The original JPGs are still in the project, untouched.
   - Image quality check: each new photo was compared pixel-by-pixel with its original and scored 38–47 dB on a similarity scale (PSNR). Above about 35 dB the eye can't tell the difference.
2. **Lazy-loaded photos further down the page**, so they download as you scroll toward them. I left this off for the first picture on /work, which is visible straight away, and for the Side Businesses carousel, where it could make a slide look blank for a moment.
3. **The voice assistant now loads right after the page appears** instead of before it. It still works the same way. The only difference: if someone taps "Talk to Taha" within the first second or so, nothing happens yet (the button already behaved this way before the assistant had loaded).
4. **Fixed the invisible accessibility issues** (no visual change).
5. **Added `robots.txt` and `sitemap.xml`.**

Files changed: 12 code files plus 6 new image files. Two commits on branch `perf-2026-12-08`.

## 3. Before and after numbers

Measured with Google Lighthouse. To be fair, both versions were built and run on the same Mac, and measured back-to-back with the same settings. "Mobile" simulates a mid-range phone on 4G.

| Page | | Speed score (out of 100) | Page weight | Main content visible (LCP) | Accessibility score |
|---|---|---|---|---|---|
| **Home** – mobile | before | 53 | 25.1 MB | 4.1 s | 89 |
| | **after** | **80** | **1.7 MB** | 4.0 s | **93** |
| **Home** – desktop | before | 94 | 25.1 MB | 1.0 s | 85 |
| | **after** | **96** | **1.5 MB** | 0.8 s | **93** |
| **/work** – mobile | before | 65 | 23.1 MB | **62 s** | 88 |
| | **after** | **87** | **1.2 MB** | **4.0 s** | **92** |
| **/work** – desktop | before | 71 | 23.1 MB | 9.9 s | 84 |
| | **after** | **100** | **1.2 MB** | **0.8 s** | **92** |

Other numbers:
- **"Visually complete" time (Speed Index), home on mobile:** 11.5 s → 5.5 s. /work on mobile: 12.2 s → 1.8 s.
- **Time the phone is "frozen" by scripts (Total Blocking Time), home on mobile:** 1,228 ms → 202 ms.
- **JavaScript on first load (`next build`):** home 327 KB → **252 KB**; /work unchanged at 178 KB.
- **Server response time (TTFB) on the live site:** 0.57–0.69 s per page (measured three times each). This depends on Vercel's servers, not the code, so these changes don't affect it. The 1.46 s seen earlier was a first, "cold" request.
- **Best Practices and SEO scores:** 100 before and after.
- There are no separate case-study pages on this site (only `/` and `/work`), so none could be measured.

On the live site itself (tahamadni.com, before the change), Lighthouse on mobile gave home a speed score of 34, with the main content appearing at 67 s.

## 4. What I tested

- ✅ Production build passes, type check passes, lint has 0 errors.
- ✅ Side-by-side visual check of old vs new at **desktop (1440 px)** and **phone (375 px)** sizes: /work header and first case study, home Side Businesses carousel, and the footer. They look identical, with no sideways scrolling on the phone.
- ✅ The new photos load at full quality (checked in the browser).
- ✅ The **`facebook-domain-verification` tag** and the **"© 2026 Creatives Pool, a brand of IT TRADERS, 19 KM Multan Road, Lahore."** footer are present.
- ✅ No errors in the browser console. The voice assistant's code loads about 1.4 s after the page starts.
- ✅ Checked all 96 links and files on the live pages. The only "failures" were LinkedIn blocking automated checkers (normal) and a false alarm from my own checker.
- ⚠️ **Not tested:** actually starting a voice call (that needs a microphone and a real person). Worth one quick test on the preview before going live.

## 5. Preview link

**https://portfolio-8oz79v4z2-tahailyas38-work1.vercel.app** (built from commit `b9b1d1e`; the `robots.txt`/sitemap commit `9b51dd8` gets its own preview link from Vercel, listed on the GitHub branch.)

Vercel protects preview links: open it in a browser where you're logged in to the Vercel account that owns this project (`tahailyas38-work`). Please tap **"Talk to Taha"** once to confirm the voice call still starts.

## 6. Not done: recommendations, with their risk

These would change how something looks or need your decision, so I left them alone.

| Suggestion | Benefit | Risk / why I didn't do it |
|---|---|---|
| Make some faint text darker (footer small print, section labels, the coloured initials in the hero) | Easier to read; accessibility score goes up | **Changes the look.** Your design choice. |
| Make the tiny carousel dots bigger tap targets | Easier to tap on phones | **Changes the look** slightly. |
| Add link-preview tags (Open Graph) and a canonical URL | Nicer previews when the link is shared on WhatsApp/LinkedIn | You need to decide the title and image (Taha vs Creatives Pool). That's a branding decision. |
| Delete files the site never uses: 4 images (~8 MB: `Avatar.png`, `profile-avatar.png`, `investor-hub-case-study.jpg`, `brainwave-full.png`) and 47 MB of design-study PDFs in `public/projects/design-studies/pdfs`; also the 6 old JPGs once the new version is live | Smaller project, faster deploys. **No effect on visitors.** | Low, but someone might have a direct link to a PDF. Needs your OK. |
| Lighten the opening animations (splash, fluid cursor, stroke text) | Phones would feel quicker. On mobile, the "main content" moment is that hero animation itself, at about 4 s. | **Changes the animations.** Not recommended unless you want it. |

## 7. Your next step

Reply **"yes, go live"** and I'll merge `perf-2026-12-08` into `main`. Vercel then publishes it to tahamadni.com automatically, and I'll re-check the live site afterwards (speed, footer, Meta tag). Nothing reaches the live site before that.

### Note for this Mac
The macOS "lightningcss.darwin-arm64.node Not Opened" pop-ups are fixed. The project's `node_modules` folder came from a .zip download, so macOS blocked its compiled files. It has now been deleted and reinstalled cleanly with `npm ci`, and 0 files are blocked. No macOS security settings were changed.
