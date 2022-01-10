
## Champion
```json
[
  {
    "id": "Aatrox",
    "name": "Aatrox",
    "title": "the Darkin Blade",
    "tags": ["Fighter", "Tank"],
    "portrait": "http://ddragon.leagueoflegends.com/cdn/11.23.1/img/champion/Aatrox.png",
    "splash": "http://ddragon.leagueoflegends.com/cdn/img/champion/splash/Aatrox_0.jpg",
    "abilities": [
      { "name": "Deathbringer Stance", "img": "http://ddragon.leagueoflegends.com/cdn/11.23.1/img/passive/Aatrox_Passive.png" },
      { "name": "The Darkin Blade", "img": "http://ddragon.leagueoflegends.com/cdn/11.23.1/img/spell/AatroxQ.png" },
      { "name": "Infernal Chains", "img": "http://ddragon.leagueoflegends.com/cdn/11.23.1/img/spell/AatroxW.png" },
      { "name": "Umbral Dash", "img": "http://ddragon.leagueoflegends.com/cdn/11.23.1/img/spell/AatroxE.png" },
      { "name": "World Ender", "img": "http://ddragon.leagueoflegends.com/cdn/11.23.1/img/spell/AatroxR.png" }
    ],
    "splashPosition": "-653px -71px",
    "lanes": "Top Middle"
  }
]
```
- Notes:
  - `id` of a champion does not always match their name, ie: `MonkeyKing` for `Wukong` or it can be `DrMundo` for `Dr. Mundo`.
  - `tags` are a champion's 'Roles'. It is provided by RiotApi in an array format.
  - `lanes` data is manually added later, in string format separetedy by a _space_.
  - `abilities[]` ability key letter is not stored.
  - `splashPosition` _was_ meant to be used to align champions splash images, when their images were shown on the champ card.
  - id_ naming convention:
  - kebab-case, pascal-case, game (from riot's champ. summary file)
  - pascal / kebab case might be different for a few champs like wukong and nunu&willump
<br/>


## Tags
```json
{
  "tags": [
     { "id": 0, "name": "CC" },
     { "id": 1, "name": "Stun" },
     { "id": 2, "name": "Charm", "champNames": ["Aatrox", "Ahri"], "champIndexes": [0,1] }
  ]
  "champs": {
     "Aatrox": {
       "index": 0,
       "tagArrays": [
         [1,4,5,13,26],
         [1,2,3],
         [1,2,3],
         [1,2,3],
         [1,2,3],
         [1,2,3]
       ]
     },
  }
  "aliases": [
     { "tagId": 1, "aliasId": 0 }
  ]
}
```
- Tags are created and stored in this structure within `data-tags.json` file. <br/>
  When using them only the `tags` object is kept, `champs` and `aliases` are deleted to not keep them in memory.
- Usage:
  - For every champ, loop through their tags and add matching tag aliases.
  - Then add every champion to their matching tags' `champNames` or `champIndexes` array.
- `tagArrays` contains 6 arrays which contain an array of `tag` ids
  - [0]: first element is for general champion related tags
  - [1-5]: remaining 5 arrays are for 'P,Q,W,E,R' respectively