# Benin — OpenStreetMap places and cities

The named places and the cities of **Benin** (BJ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 16,313 places in 2 part(s) of this repository
- 13,726 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **25 cities**, **217 towns** and 13,484 smaller settlements, 13,726 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Abomey | city | 7.1820 | 1.9936 |
| Abomey-Calavi | city | 6.4539 | 2.3542 |
| Allada | city | 6.6658 | 2.1512 |
| Aplahoué | city | 6.9396 | 1.6752 |
| Banikoara | city | 11.3004 | 2.4371 |
| Bohicon | city | 7.1816 | 2.0696 |
| Cotonou | city | 6.3677 | 2.4253 |
| Dassa-Zoumé | city | 7.7815 | 2.1836 |
| Djougou | city | 9.7107 | 1.6652 |
| Dogbo-Tota | city | 6.8014 | 1.7813 |
| Kandi | city | 11.1311 | 2.9322 |
| Kouandé | city | 10.3322 | 1.6920 |
| Kétou | city | 7.3604 | 2.6024 |
| Lokossa | city | 6.6459 | 1.7171 |
| Malanville | city | 11.8618 | 3.3863 |
| N'Dali | city | 9.8623 | 2.7191 |
| Natitingou | city | 10.3051 | 1.3809 |
| Nikki | city | 9.9363 | 3.2086 |
| Ouidah | city | 6.3666 | 2.0854 |
| Ouèssè | city | 8.4919 | 2.4258 |
| Parakou | city | 9.3400 | 2.6278 |
| Pobè | city | 6.9820 | 2.6668 |
| Porto-Novo | city | 6.4991 | 2.6253 |
| Sakété | city | 6.7378 | 2.6552 |
| Savalou | city | 7.9297 | 1.9781 |
| Abomey-Calavi | town | 6.4439 | 2.3527 |
| Adanhondjigon | town | 7.0994 | 2.0184 |
| Adaplamè | town | 7.4523 | 2.5606 |
| Adja-Ouèrè | town | 7.0037 | 2.6102 |
| Adjaha | town | 6.3268 | 1.8354 |
| Adjarra | town | 6.5282 | 2.6629 |
| Adjohoun | town | 6.7175 | 2.4774 |
| Affamè | town | 6.8236 | 2.4731 |
| Agatogbo | town | 6.4018 | 1.9222 |
| Agbangandan | town | 6.3764 | 2.4903 |
| Agbangnizoun | town | 7.0758 | 1.9706 |
| Agbanto | town | 6.3899 | 1.9465 |
| Aglogbè | town | 6.4826 | 2.6726 |
| Agonkanmè | town | 6.3919 | 1.9950 |
| Agosa | town | 6.6721 | 2.7629 |
| Agoué | town | 6.2502 | 1.6817 |
| Aguégués | town | 6.4534 | 2.5436 |
| Aholouyèmè | town | 6.4292 | 2.5651 |
| Akpro-Missérété | town | 6.5585 | 2.5893 |
| Alafiarou | town | 9.0277 | 2.4037 |
| Angaradébou | town | 11.3228 | 3.0413 |
| Atchakpa | town | 8.0169 | 2.3949 |
| Atchannou | town | 6.5450 | 1.7560 |
| Athiémé | town | 6.5813 | 1.6675 |
| Avlamè | town | 7.1090 | 2.1338 |
| Avlo | town | 6.2952 | 1.8945 |
| Avlékété | town | 6.3484 | 2.2040 |
| Avrankou | town | 6.5564 | 2.6551 |
| Awonou | town | 6.7596 | 2.5510 |
| Badou | town | 10.8957 | 2.7349 |
| Bagou | town | 10.8133 | 2.7233 |
| Banigbé | town | 6.6469 | 2.7065 |
| Bassila | town | 9.0075 | 1.6642 |
| Basso | town | 10.4983 | 3.6926 |
| Bembèrèkè | town | 10.2242 | 2.6675 |

The other 182 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
