### Frontend Test Plan — PriceScout

#### Smoke Navigation
- Load `/` returns status 200 and renders header/footer.
- CTAs present: Start Here, Shop Now, View All.
- Nav links route to `/about`, `/contact`, `/privacy-policy`, `/more`.

#### UI/UX
- Sticky header adds shadow after scroll.
- Scroll progress bar widens with scroll.
- AOS animations do not throw JS errors.

#### Auth Modals
- Clicking Login/Register opens respective modal; background scroll locks.
- Close buttons and outside click dismiss modals and restore scroll.
- Switch links toggle between login/register.

#### Forms Validation
- Register: require name(≥2), valid email, password(≥6), confirm matches.
- Login: require valid email format and non-empty password.
- Error toasts appear for invalid inputs.

#### Auth Flow (happy path — requires backend running)
- Register new user → success toast, swap to login.
- Login with created user → success toast, token+user stored in localStorage, header shows Welcome and Logout.
- Logout clears storage and restores Login/Register buttons.

#### Content Blocks
- Top Picks grid renders 4 cards with images, titles, and prices.
- Limited Offers marquee animates horizontally.


