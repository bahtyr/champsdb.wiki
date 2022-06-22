### TODO
- Add how-to steps.
- Add links of sources and to-be update files.

<br/>

### Champions: Adding a New Champion
- A champion is created from several sources, most of it is from offical Riot API.
1. [`@edit.html`](https://champsdb.gg/edit.html) Run the following functions in order.
```
ddragon.getChamps
ddragon.removeExistingChamps
ddragon.getChampAbilities
ddragon.getChampLoreInfo
ddragon.getChampAbilityVideos
cdragon.getChampRatings
thirdparties.getGolChampUrls
thirdparties.getChampDamageBreakdown
ChampionFunctions.addChamps
Open Spotlight Video Playlist
```
2. The following needs to be filled manually
```
lane
releaseDate
releasePatch
region
species
spotlightVideoID
```
3. Hit _'Save'_ then _'Export to File'_.

<br/>

### Ability Tags
- Not sure how to deal with this, reworks need to be tracked as well to not contain deprecated info.

### Lanes
- This info is extracted from a a game data file [rcp-fe-lol-champion-statistics.js](https://raw.communitydragon.org/latest/plugins/rcp-fe-lol-champion-statistics/global/default/rcp-fe-lol-champion-statistics.js). Updating this once a month could be ideal.
1. [`@edit.html`](https://champsdb.gg/edit.html) Run the following function then, hit _'(Champions) Export to File'_.
```
cdragon.updateChampionLanes
```

### Patch Version
- [`data/patches.json`](https://github.com/bahtyr/champsdb/blob/main/data/patches.json) needs to be updated once a season.