The data can be updated at [`@edit.html`](https://champsdb.gg/edit.html) page. Each 'file' has its own section, which can be toggled on/off from the header menu. <br/>
**Note:** When editing a champion's tags the `champions.json` file needs to be updated not `tags.json`, `tags.json` only contains tag name and id.
<br/>

### Champions: Adding a New Champion
- A champion is created from several sources, most of it is from offical Riot API.
1. Run the following functions in order from **`Functions`** section.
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
3. Hit **`(Champions) Save`** then **`(Champions) Export to File`**.


### Lanes
- Updating this each patch (~2 weeks) would be ideal.
- This info is extracted from a game file [rcp-fe-lol-champion-statistics.js](https://raw.communitydragon.org/latest/plugins/rcp-fe-lol-champion-statistics/global/default/rcp-fe-lol-champion-statistics.js). Riot generates the data based on players, if a champ is new or not played much they might not have lane info.
1. Run the following function from `Functions` section then, hit **`(Champions) Export to File`**.
```
cdragon.updateChampionLanes
```

### Patches
- [`data/patches.json`](https://github.com/bahtyr/champsdb/blob/main/data/patches.json) needs to be updated once a season (a year~).
1. Go to [Patch Schedule - League of Legends](https://support-leagueoflegends.riotgames.com/hc/en-us/articles/360018987893-Patch-Schedule-League-of-Legends) by clicking **`Schedule`** button.
2. Select and copy the schedule table.
3. Paste it to the input box then, hit **`Extract`** then, hit **`Export to File`**.


### Tags
- Not sure how to deal with this, reworks need to be tracked as well to not contain deprecated info.
