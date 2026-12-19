# COMPLETE PROMPT — Doomsday Movie Guide Website

Use this prompt to recreate this exact website template in any AI website builder / coding tool.

---

## PROMPT (copy-paste)

Build a complete, premium, cinematic movie guide website template called **"Doomsday — Movie Guide"** for Avengers: Doomsday and related Marvel movie collections. It must look like a real streaming/movie platform, not a plain landing page. Every section must be filled with visible images and complete detail — no empty cards, no placeholder boxes, no broken images, no error text.

### Theme / Style
- Dark cinematic theme based on the Avengers: Doomsday official trailer mood.
- Colors: near-black green background `#050A08`, deep emerald `#0B2E22`, teal `#1F5C4D`, glowing emerald green `#4ADE6B`, pale mint text `#D7F5DD`, antique gold `#C9A227`, warm amber `#E8C766`, ivory/off-white headings.
- Mood: ominous, regal, cathedral throne-hall, stained-glass windows, haze and light rays, reflective floor, symmetrical composition.
- Glassy (glassmorphism) header, footer, cards and panels: translucent dark green background, backdrop blur, thin gold/emerald border, soft shadow, rounded corners.
- Animations everywhere: hero background crossfade, fanned arc poster carousel auto-rotating, hover zoom/lift on cards, scroll reveal, smooth transitions. Buttons must never break shape or become oval at any screen width.
- No emojis anywhere. Google Fonts + Google Material icons only (inline SVG icons so they always render visibly).

### Fonts
- Headings: bold condensed uppercase display font (Google Fonts, e.g. "Oswald" / "Bebas Neue" style), huge monumental lettering with slight letter-spacing, pale mint/ivory with emerald glow.
- Body: clean premium sans (Google Fonts "Inter" / "Poppins" style), readable sizes, mint/grey secondary text.
- Numbers/ratings: bold, gold accent.

### Layout / Navigation (Desktop)
- Slim left icon rail navigation (Material icons: home, movies, series, search, bookmark, user, admin).
- Top glassy header: left nav links (Movies, Series, TV Shows / Collections), center logo "DOOMSDAY", right search icon + profile + Admin button.
- Hero section: full-viewport cinematic background image (throne hall), left side huge title "AVENGERS: DOOMSDAY", rating stars, genre/year/runtime chips, short story description, gold/emerald "Watch Trailer" pill button + plus/bookmark button, carousel dots. Right side large character artwork, circular play button in center, stacked thumbnail stills on far right. Clicking a poster/thumbnail crossfades hero background, title and detail.
- Spotlight Arc Carousel: fanned arc poster carousel — center poster upright, largest, full color; side posters tilted, smaller, slightly faded; auto-rotating with rotate/scale transitions; click center poster to open detail.
- Recommendations section: heading + filter pills (All, Avengers, Iron Man, Captain America, Guardians, Black Panther, Captain Marvel) + search box; 5-column poster card grid; each card: full poster image, rating, year, title, hover "Watch Now"; pagination below.
- Franchise Sections: separate sections for Doomsday, Iron Man, Captain America, Guardians of the Galaxy, Black Panther, Captain Marvel, Avengers — each with its own heading, background tint and movie cards in order (Iron Man 1, 2, 3 one by one; Black Panther + Wakanda Forever sequel; Captain Marvel + The Marvels).
- Watch Order section: numbered timeline of all movies in viewing order with small posters.
- Doomsday Cast & Characters section: Doctor Doom, returning heroes and new MCU debuts, character cards with images and role detail.
- Choose Your Plan: 3 glassy pricing cards (Gold / Platinum / Diamond), center card highlighted with gold border and badge.
- FAQ section, then glassy footer: logo, nav links, social icons (real brand colors), copyright line.

### Movie Detail Page (every movie)
- Clicking any movie card opens its own detail page/view.
- Top: video player area with visible poster thumbnail and big play button; clicking plays the official YouTube trailer embedded inside the page (youtube-nocookie embed). Never upload movie videos; only official trailer links.
- Below video: title, year, genre, runtime, IMDb rating + IMDb link, full story description, cast names, director, watch-order position, related movies row (clickable cards), back button.
- Movies included (20): Avengers: Doomsday, Avengers: Secret Wars (no trailer yet — show "Trailer coming soon", never fake video), Iron Man, Iron Man 2, Iron Man 3, Captain America: The First Avenger, The Winter Soldier, Civil War, Brave New World, Guardians of the Galaxy Vol. 1, Vol. 2, Vol. 3, Black Panther, Black Panther: Wakanda Forever, Captain Marvel, The Marvels, The Avengers, Age of Ultron, Infinity War, Endgame.

### Images (very important)
- Create every image with an image-generation model — original, non-copyright cinematic poster artwork. Do NOT copy Marvel/Google/eBay/IMDb posters or actor faces.
- Every image must match its movie name/theme like official poster style: Doomsday = hooded armored king on throne, emerald/gold cathedral; Iron Man = red-gold armored hero, workshop/city, glowing chest light (different scene for 1, 2, 3); Captain America = shield hero, blue/red; Guardians = cosmic space team + spaceship + nebula; Black Panther = futuristic African city, panther king; Captain Marvel = cosmic energy heroine, red/blue/gold; Avengers = team city battle; Endgame = dramatic final battle.
- Different image for every card — never reuse the same image, never plain SVG shapes, never empty/gradient-only cards.
- Poster cards portrait size (2:3), hero landscape full-screen, detail thumbnail 16:9. Images must actually render on the live link — verify each one.

### Trailers / Teasers
- Search Google/YouTube for each movie's official Marvel trailer/teaser and embed that exact video. Doomsday main trailer: https://www.youtube.com/watch?v=irVNGjRFZGk ; secondary teaser: https://www.youtube.com/watch?v=f17J3AXVK5w
- Verify every trailer ID before embedding. No pirated streaming/download links anywhere.

### Admin Panel
- Admin login gate (demo password in static preview) with dashboard: add/edit/remove movies, upload image OR paste image link, paste video/trailer link, edit title/year/rating/description; changes show immediately; Export/Import movie list (JSON) to keep data.
- Inside admin, a "Backend Setup" section documenting secure production setup: HTML/CSS/JS frontend + PHP/MySQL (Hostinger) OR Node.js/Express backend, database schema, and note that static preview admin edits live in browser session only — real secure login needs the backend.

### Mobile Responsive (full, every page)
- Fully responsive at 390px and all widths: no horizontal overflow, no broken buttons.
- Mobile header: logo left, search + hamburger right; slide-in drawer menu with all nav links.
- Hero stacks: title, chips, description, Watch button, poster below; play button reachable.
- Poster grid becomes 2 columns; franchise sections horizontal scroll rows; arc carousel swipeable.
- Detail page: video 16:9 on top, detail stacked below, related movies scroll row.
- Sticky bottom navigation bar (glassy): Home, Movies, Search, Saved, Admin — Material icons + labels.
- Glassy footer stacks centered: logo, links, socials, copyright.
- Touch targets minimum 44px, text never clipped, images never cropped badly (object-fit cover with focal center).

### Quality Rules
- Show complete detail everywhere: story, year, genre, rating, cast, director, runtime — a visitor must see a full, rich website, nothing empty.
- Verify desktop + mobile screenshots before delivery: hero image visible, every card image visible and different, trailer plays, no console errors, no broken images.
- Deliver with: live preview link, desktop+mobile template thumbnail image (1920x1280), code pack zip on Google Drive, code pushed to GitHub with GitHub Pages live, and project added to portfolio website with thumbnail + description + live link.

---

## Project Links
- Live (Muse): https://muse.ai/s/doomsday-movie-guide-website-xpxj7exgxy2xxtxdxh/mW4BvV4dm1o8ofKRrrW75U7UHFNIjMOEjnAwZKncfUU
- GitHub: https://github.com/usmankhanaass112282-creator/Doomsday-Movie-Guide-Website
- GitHub Pages: https://usmankhanaass112282-creator.github.io/Doomsday-Movie-Guide-Website/
- Nextora Portfolio: https://nextoradigital.online/portfolio/doomsday-movie-guide-website
- Admin demo password: doomsday123 (static preview only)
