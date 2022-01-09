### 📔 Planned Features
- Advanced ability details
  - Such as Cast Type & Range, Targeting Type, isMissile and more..
- Patch Info
  - Recent Changes
  - Show if the change is a buff or nerf
- Table View
- Search
  - Advanced search
  - Multi tag selection
- Export results as champions / abilities

<br/>

### 📔 Etc.
- View champion releae date & rework date [`new`]()
- Sort list (A-Z, Release Date, Rework Date) [`new`]()
- Ability Attributes List next to search [`new`]()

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
   - clear on scrol ldown [`new`]()
- Search
   - typing even without a focus auto directs to search
   - search timeout: clear search and restart when starting to type after 5s [`new`]()
- While Searcing
  - the first champ is selected
  - pressing right arrow key selects the next champ, if caret is at the end
  - the followings clear search focus withouting clearing selection to allow arrow keys navigation
    - clicking on a blank space does not immediately clear selection
    - pressing tab key focuses on an invisible element (to allow arrow key navigation)
- Arrow Keys
  - arrow left / right keys navigates through visible champs
  - arrow down closes champcard before scrolling the page
  - changing selection by clicking does not break arrow keys navigation on a filtered list