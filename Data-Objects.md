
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
       "tags": [1,4,5,13,26]
     },
  }
  "aliases": [
     { "tagId": 0, "aliasId": 1 }
  ]
}
```
- Tags are created and stored in this structure within `data-tags.json` file.
- Usage:
  - For every champ, loop through their tags and add matching tag aliases.
  - Add every champ's name or index to their matching tag object.