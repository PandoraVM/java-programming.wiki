API Star Wars, que provê dados sobre a franquia. 

| Description    | Method | path                                 |
|:---------------|:-------|:-------------------------------------|
| Create         | POST   | /planets                             |
| Get by ID      | GET    | /planets/1                           |
| Get by Name    | GET    | /planets/name/tattoine               |
| List by filter | GET    | /planets?climate=arid&terrain=desert |
| Remove         | DELETE | /planets                             |

* **Planet**

| Attributes | Type   |
|:-----------|:-------|
| Name       | String |
| Climate    | String |
| Terrain    | String |