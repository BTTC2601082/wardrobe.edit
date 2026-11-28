# Wardrobe Edit — Personal Wardrobe Organizer

**Student:** Mayank Rai  
**Enrollment No.:** BTTC26O1082  
**Course:** Web Technology Lab (34261107)  
**Allocated topic:** Personal Wardrobe Organizer

## Project overview
Wardrobe Edit is a responsive, multi-page website for organizing clothing items, creating outfit combinations, viewing favourite pieces and exploring wardrobe collection ideas.

## Pages
1. `index.html` — Home page and project introduction
2. `wardrobe.html` — Add, search, filter, favourite and remove clothing items
3. `outfits.html` — Select wardrobe pieces and save outfit combinations
4. `collections.html` — Curated wardrobe collection ideas
5. `favorites.html` — View and manage favourite wardrobe pieces
6. `about.html` — Project and student details

All pages are interconnected through the navigation menu and footer links.

## Technologies and requirements
- HTML5 semantic elements: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`
- External CSS in `css/style.css`, including Flexbox, Grid, responsive media queries and reusable styles
- JavaScript in `js/app.js` for DOM rendering, item creation, search, category filtering, favourites, outfit creation/deletion and form validation
- Browser `localStorage` persists clothing items and saved outfits on the same browser/device
- `data/wardrobe-data.xml` contains well-formed structured sample wardrobe information
- Original SVG illustrations are included in `assets/`

## Run the project
1. Extract the ZIP file.
2. Open the extracted `Personal_Wardrobe_Organizer` folder.
3. Double-click `index.html` or open it with a browser.
4. For best results, use a local development server such as VS Code Live Server.

No build step or package installation is required. Google Fonts are optional; the site uses fallback fonts if offline.

## JavaScript interactive features
1. Add wardrobe items with required-field validation.
2. Search wardrobe items by name, colour or category.
3. Filter items by category.
4. Mark/unmark favourite pieces and view the favourites page.
5. Create and save outfits by selecting at least two items.
6. Delete wardrobe items and saved outfits.
7. Live dashboard counts for wardrobe items, favourites and outfits.

## XML
The sample data file is `data/wardrobe-data.xml`. It has a single root element (`wardrobe`) and nested `student` and `items` elements.

## Notes
This is a front-end academic demonstration, not a hosted multi-user application. Data is stored locally in the browser. To publish it, upload the extracted project folder to a GitHub repository or a static hosting service.
