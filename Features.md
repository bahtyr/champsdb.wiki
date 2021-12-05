### 📔 Todo
- Export champions & abilities
- View champion releae date & rework date
- Sort list (A-Z, Release Date, Rework Date)
- Ability Attributes List next to search

### 🔍 Search
- Search by Champion Name
- Filter by Roles & Lanes
- Search by ability attributes (ie. Stun, Empowered AA..) [`new`]()
- Prev. / Next item selection with arrow keys

### 🙂 Champion
- Copy ability names
- Links to champions' Fandom Wiki page
- Links to champions' Official Universe page

### ⭐ Quality of Life
- Selection
   - clicking on the sampe champ clears selection
   - clicking on a blank space clears selection
   - selecting filters clears selection
   - when search is empty selection clears
- Search
   - typing even without a focus auto directs to search
   - search timeout: clear search and restart when starting to type after 5s [`new`]()
- While Searcing
  - the first champ is selected
  - pressing right arrow key selects the next champ, if caret is at the end
  - the followings clear search focus withouting clearing selection to allow arrow keys navigation
    - clicking on a blank space does not immediately clear selection
    - pressing tab key focuses on an invisible element (to allow arro key navigation)
- Arrow Keys
  - arrow keys navigates through visible champs
  - changing selection by clicking does not break arrow keys navigation on a filtered list
  - pressing arrow down key while champcard closes the card and does not scroll the page