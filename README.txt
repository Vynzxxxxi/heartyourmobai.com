HEART YOUR MOBAI - Final Project (CIT16233Z)
Group: BESTSACALL
Members: Johnpaul Maligad, Frix D. Ribo, Charles Vince V. Galedo

HOW TO OPEN
  Open index.html in any modern browser (Chrome, Edge, Firefox). No installation
  and no internet connection are needed: Bootstrap 5.3.2 and jQuery 3.6 are
  included in the css/ and js/ folders.

PAGES
  index.html ................ Home: hero, Featured Picks carousel, browse by genre / mood
  genres.html ............... All movies by genre, with live search and genre filter
  moods.html ................ Movies by mood, with mood filter
  decide.html ............... "Help Me Decide" form: pick a mood, get a movie
  mylist.html ............... Your favorites and watched movies (saved in the browser)
  movie-*.html (10 pages) ... One details page per movie

REQUIREMENTS CHECKLIST
  Consistent layout, colors, typography ... css/style.css (pink theme, Segoe UI) on every page
  Bootstrap components .................... navbar (collapses on mobile), grid, cards, carousel,
                                            modals, forms + validation, alerts, toast, tabs,
                                            badges, breadcrumb, buttons
  JavaScript / jQuery (js/main.js) ........ 1) Featured Picks carousel (Bootstrap)
                                            2) Quick view modal on every movie card
                                            3) Live search + genre filter, mood filter
                                            4) Help Me Decide form with validation + result modal
                                            5) Favorite / Watched buttons with navbar counter,
                                               saved in localStorage, shown on My List
  Links, images, buttons, forms ........... every link and image checked; no broken or
                                            unused elements; all buttons and forms work
  Desktop and mobile ...................... responsive grid (2 / 3 / 4 columns), tested at
                                            1280 px and 375 px wide

PUBLISH ON GITHUB PAGES (website URL requirement)
  1. Create a new public repository on github.com (for example: heart-your-mobai).
  2. Upload everything INSIDE this folder (index.html must be at the top level of the
     repository, not inside a sub-folder).
  3. Repository Settings -> Pages -> Build and deployment -> Source: "Deploy from a branch",
     Branch: main, folder: / (root) -> Save.
  4. After a minute the site is live at:  https://<your-username>.github.io/heart-your-mobai/
  5. Open that link and test it, then submit the URL.

NOTES
  - Favorites and Watched are stored in each visitor's own browser (localStorage).
  - Movie data for the interactive features is in js/movies.js; the page cards are in the HTML files.
