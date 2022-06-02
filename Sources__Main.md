## Champion Spotlights
[Official Youtube Playlist](https://www.youtube.com/playlist?list=PLbAFXJC0J5GaVjPNNw_i-oLNKc7bVQcFk)

<br/>

## Patch Info
Official [Patch Schedule](https://support-leagueoflegends.riotgames.com/hc/en-us/articles/360018987893-Patch-Schedule-League-of-Legends)   
DDragon API: [versions.json](https://ddragon.leagueoflegends.com/api/versions.json)   
CDragon: [patches.json](https://raw.githubusercontent.com/CommunityDragon/Data/master/patches.json), [repo](https://github.com/CommunityDragon/Data)   

<br/>

## Champions / DDragon
_! requires patchversion_

[champion.json](http://ddragon.leagueoflegends.com/cdn/11.11.1/data/en_US/champion.json)   
[champion/Aatrox.json](http://ddragon.leagueoflegends.com/cdn/11.11.1/data/en_US/champion/Aatrox.json)    

<br/>

## Champions' Lane Playrate
`exports.LANE.key` is champion id from `champion-summary.json`   
`exports.LANE.value` can be multiplied for simpler representation (* 100 maybe)   
`roles[]` values are in lowercase

[rcp-fe-lol-champion-statistics.js](https://raw.communitydragon.org/latest/plugins/rcp-fe-lol-champion-statistics/global/default/rcp-fe-lol-champion-statistics.js)
```js
   a.exports = {
      SUPPORT: {
         3: .0078,
         12: .01953,
         16: .02722
      },
      MIDDLE: {},
      TOP: {},
      BOTTOM: {},
      JUNGLE: {}
   }
```
[champion-summary.json](https://raw.communitydragon.org/pbe/plugins/rcp-be-lol-game-data/global/default/v1/champion-summary.json)
```json
[
   {
      "name": "Annie",
      "id": 1,
      "squarePortraitPath": "",
      "roles": ["mage"]
   },
   {}
]
```
<br/>

## Champion Design Page (CDP)
[/rcp-be-lol-game-data/.../1.json](https://raw.communitydragon.org/latest/plugins/rcp-be-lol-game-data/global/default/v1/champions/1.json)   
Id used in file name is from [champion-summary.json](https://raw.communitydragon.org/pbe/plugins/rcp-be-lol-game-data/global/default/v1/champion-summary.json)   
Ability's damage type info can be retrieved from `spells[0].dynamicDescription` maybe?   
Also contains ability cost / cooldown / range / ammo, champ icon, choose / ban VO.
```json
{
   "tacticalInfo": {
      "style": 10,
      "difficulty": 1,
      "damageType": "kMagic"
   },
   "playstyleInfo": {
      "damage": 3,
      "durability": 1,
      "crowdControl": 3,
      "mobility": 1,
      "utility": 2
   },
   "passive": {},
   "spells": [
      {
         "abilityVideoPath": "champion-abilities/0001/ability_0001_Q1.webm",
         "dynamicDescription": "Annie hurls a fireball, dealing <magicDamage>@TotalDamage@ magic damage</magicDamage>..."
      }
   ]
}
```
<br/>

## Champion Offical Web Page
[the page](https://www.leagueoflegends.com/en-us/champions/aatrox/)   
[aatrox/page-data.json](https://www.leagueoflegends.com/page-data/en-us/champions/aatrox/page-data.json)  
Contains more info such as; splash, links, skins 
```json
{
   "result": {"data": {"all": {"nodes": [ {
      
      "data_dragon_id": "Aatrox",
      "champion_name": "Aatrox",
      "recommended_lanes": ["is always empty..."],
      "recommended_roles": ["Fighter", "Tank"],

      "champion_passive": {},      
      "champion_q": {
      	 "champion_q_video_mp4": "https://d28xe8vt774jo5.cloudfront.net/champion-abilities/0266/ability_0266_Q1.mp4",
         "champion_q_video_webm": "https://d28xe8vt774jo5.cloudfront.net/champion-abilities/0266/ability_0266_Q1.webm"
      },
      "champion_w": {},
      "champion_e": {},
      "champion_r": {}

   }]}}}
}
```
<br/>

## Champion Game Data
[aatrox/aatrox.bin.json](https://raw.communitydragon.org/latest/game/data/characters/aatrox/aatrox.bin.json)  
Contains lots of information, file's structure has to be deciphered first.   
Contains ability info such as; targeting type, is-movement ability, is-projectile etc..
```json
{

}
```
<br/>

## Ability Assets
_The following folder contains ability icons including multi-cast abilities' icons._

Ability Icons: [game/assets/characters/`aatrox`/hud/icons2d](https://raw.communitydragon.org/latest/game/assets/characters/aatrox/hud/icons2d/)   
Ability Cast Indicators: [game/assets/characters/`aatrox`/spells](https://raw.communitydragon.org/latest/game/assets/characters/aatrox/spells/) [/data/spells/textures](https://raw.communitydragon.org/latest/game/data/spells/textures/)   
Ability Buff / Debuff Icons: [`todo`]()

<br/>
