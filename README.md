# Benin — OpenStreetMap places and cities

The named places and the cities of **Benin** (BJ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 25,416 places in 3 part(s) of this repository
- 13,725 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 273 transport stops and 1 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **25 cities**, **217 towns** and 13,483 smaller settlements, 13,725 rows in all:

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
| Badou | town | 10.8957 | 2.7350 |
| Bagou | town | 10.8133 | 2.7233 |
| Banigbé | town | 6.6469 | 2.7065 |
| Bassila | town | 9.0075 | 1.6642 |
| Basso | town | 10.4983 | 3.6926 |
| Bembèrèkè | town | 10.2242 | 2.6675 |
| Bensékou | town | 10.9859 | 3.1514 |
| Birni-Lafia | town | 11.9786 | 3.2206 |
| Biro | town | 9.9035 | 2.9469 |
| Bogo-Bogo | town | 12.1035 | 3.1059 |
| Bonou | town | 6.9052 | 2.4539 |
| Bopa | town | 6.5893 | 1.9669 |
| Bori | town | 9.7476 | 2.4387 |
| Boria | town | 9.4145 | 3.1591 |
| Bouanri | town | 10.1971 | 2.8786 |
| Boukombé | town | 10.1832 | 1.1000 |
| Béroubouay | town | 10.5349 | 2.7257 |
| Bétérou | town | 9.2022 | 2.2737 |
| Chabi Kouma | town | 10.0043 | 1.4743 |
| Challa-Ogoï | town | 8.4032 | 2.5904 |
| Cobli | town | 10.4893 | 1.0082 |
| Comè | town | 6.4042 | 1.8841 |
| Copargo | town | 9.8395 | 1.5468 |
| Coussi | town | 6.8520 | 2.1397 |
| Covè | town | 7.2195 | 2.3400 |
| Daagbé | town | 6.5770 | 2.6977 |
| Dahè | town | 6.5160 | 1.9427 |
| Damè-Centre | town | 6.8388 | 2.2283 |
| Dan | town | 7.3251 | 2.0814 |
| Dangbo | town | 6.5851 | 2.5509 |
| Dassari | town | 10.8115 | 1.1439 |
| Djakotomey | town | 6.9020 | 1.7179 |
| Djanglanmey | town | 6.4125 | 1.8130 |
| Djidja | town | 7.3448 | 1.9343 |
| Djèrègbé | town | 6.4280 | 2.6251 |
| Domè | town | 7.0962 | 2.3090 |
| Donwari | town | 11.1179 | 2.8532 |
| Doutou | town | 6.5725 | 1.8793 |
| Dunkassa | town | 10.3557 | 3.1498 |
| Dèdo | town | 6.6548 | 2.3727 |
| Dédomè | town | 6.5761 | 2.0099 |
| Dékanmè | town | 6.5666 | 1.9960 |
| Démè | town | 6.6976 | 2.4794 |
| Dérassi | town | 10.1615 | 3.2617 |
| Dévé | town | 6.7650 | 1.6648 |
| Ekpè | town | 6.3877 | 2.5420 |
| Firou | town | 10.9173 | 1.9442 |
| Founougo | town | 11.4765 | 2.5326 |
| Gamia | town | 10.3969 | 2.7287 |
| Gangban | town | 6.6687 | 2.4693 |
| Ganvié | town | 6.4681 | 2.3900 |
| Garou | town | 11.7982 | 3.4770 |
| Gbanlin | town | 8.4949 | 2.3718 |
| Gbozounmè | town | 6.5800 | 2.6743 |
| Gbégourou | town | 9.4459 | 2.7432 |
| Gbéhoué | town | 6.3552 | 1.8952 |
| Glazoué | town | 7.9732 | 2.2407 |
| Gnanro | town | 10.3698 | 2.3966 |
| Gninsy | town | 9.6128 | 3.0528 |
| Gobé | town | 7.9993 | 2.4076 |
| Godomey | town | 6.3854 | 2.3432 |
| Gogounou | town | 10.8393 | 2.8350 |
| Golo-Djigbé | town | 6.5593 | 2.3032 |
| Gomparou | town | 11.3284 | 2.4702 |
| Gomè-Sota | town | 6.5863 | 2.5885 |
| Goro | town | 8.9761 | 2.4978 |
| Goumori | town | 11.1796 | 2.2990 |
| Gouré Tèpa | town | 10.1231 | 2.9905 |
| Grand-Popo | town | 6.2764 | 1.8067 |
| Guessou-Banm Taka | town | 10.0417 | 2.6474 |
| Guinagourou | town | 9.5653 | 2.9500 |
| Guéné | town | 11.7250 | 3.2233 |
| Hinvi | town | 6.7693 | 2.1673 |
| Honhoué | town | 6.5524 | 1.9156 |
| Houègbo | town | 6.8047 | 2.1738 |
| Houédomey | town | 6.5842 | 2.5006 |
| Houéyogbé | town | 6.5662 | 1.8547 |
| Hêvié | town | 6.4499 | 2.2406 |
| Ifangni | town | 6.6806 | 2.7183 |
| Ikèmon | town | 8.5910 | 2.5531 |
| Ina | town | 9.9668 | 2.7265 |
| Kabo | town | 9.1885 | 3.0548 |
| Kalalé | town | 10.2881 | 3.3793 |
| Kaobagou | town | 11.0676 | 1.9206 |
| Karimama | town | 12.0684 | 3.1844 |
| Kika | town | 9.2874 | 2.7828 |
| Kilibo | town | 8.5739 | 2.6007 |
| Kinta | town | 7.0730 | 2.0085 |
| Klouékanmè | town | 6.9797 | 1.8427 |
| Kodé | town | 6.7533 | 2.4809 |
| Kokey | town | 11.3847 | 2.5286 |
| Kokiborou | town | 11.2027 | 2.3200 |
| Kokoro | town | 8.3993 | 2.6160 |
| Kolokondé | town | 9.8909 | 1.7811 |
| Kompa | town | 12.2060 | 3.0348 |
| Kosubosu | town | 9.5507 | 3.2281 |
| Koudo | town | 6.7145 | 1.7930 |
| Koulou | town | 12.2204 | 3.0654 |
| Kpakpamè | town | 7.2938 | 2.1362 |
| Kpakpanin | town | 8.8194 | 2.6078 |
| Kpedekpo | town | 7.2325 | 2.5007 |
| Kpinnou | town | 6.5837 | 1.7709 |
| Kpomassè | town | 6.4450 | 2.0137 |
| Kérou | town | 10.8263 | 2.1128 |
| Késsounou | town | 6.5791 | 2.5195 |
| Lagbè | town | 6.6827 | 2.6932 |
| Lalo | town | 6.9301 | 1.8902 |
| Laminou | town | 8.4941 | 2.4216 |
| Libantè | town | 10.7871 | 3.5850 |
| Liboussou | town | 10.9186 | 3.4875 |
| Lobogo | town | 6.6271 | 1.9035 |
| Lougou | town | 11.1186 | 3.3729 |
| Madécali | town | 11.7038 | 3.5483 |
| Manigri | town | 8.9737 | 1.7236 |
| Massi | town | 6.9713 | 2.2408 |
| Materi | town | 10.6962 | 1.0631 |
| Morou | town | 10.6369 | 3.3182 |
| name unknown | town | 10.1815 | 3.0108 |
| Onigbolo | town | 7.1621 | 2.6529 |
| Ouaké | town | 9.6642 | 1.3859 |
| Oudougba | town | 8.5001 | 2.4062 |
| Ouinhi | town | 7.0914 | 2.5104 |
| Oumako | town | 6.4354 | 1.8414 |
| Ounet | town | 11.2288 | 2.4055 |
| Ouénou | town | 9.7866 | 2.6370 |
| Pahou | town | 6.3839 | 2.2128 |
| Pira | town | 8.4940 | 1.7250 |
| Possotomè | town | 6.5217 | 1.9681 |
| Prékété | town | 8.6659 | 1.6330 |
| Pèrèrè | town | 9.7980 | 2.9914 |
| Péhunco | town | 10.2309 | 2.0004 |
| Péonga | town | 10.3397 | 3.2683 |
| Saah | town | 11.1743 | 3.0670 |
| Sado | town | 6.5386 | 2.6981 |
| Sanson | town | 9.2776 | 2.4291 |
| Savè | town | 8.0320 | 2.4842 |
| Sazué | town | 6.4426 | 1.8026 |
| Sekere | town | 10.4462 | 2.4516 |
| Setto | town | 7.4976 | 2.0742 |
| Sinendé | town | 10.3445 | 2.3822 |
| Sokotindji | town | 10.8487 | 3.4283 |
| Sompérekou | town | 11.3226 | 2.4916 |
| Sontou | town | 9.7184 | 2.8502 |
| Soroko | town | 11.3368 | 2.3853 |
| Sè | town | 6.5169 | 1.8230 |
| Sègbohouè | town | 6.4063 | 1.9629 |
| Sèhouè | town | 6.9258 | 2.2711 |
| Sèmè-Kpodji | town | 6.3815 | 2.6045 |
| Sèmèrè I | town | 9.5590 | 1.3778 |
| Sèmèrè II | town | 9.5536 | 1.3721 |
| Ségbana | town | 10.9287 | 3.6952 |
| Sékou | town | 6.6362 | 2.2271 |
| Sô-Ava | town | 6.4970 | 2.4005 |
| Takon | town | 6.6506 | 2.6191 |
| Tangbo | town | 6.5957 | 2.2785 |
| Tanguieta | town | 10.6301 | 1.2706 |
| Tantéga | town | 10.8306 | 1.0259 |
| Tanwé-Hèssou | town | 7.0456 | 2.1014 |
| Tapoga | town | 10.5694 | 0.9905 |
| Tchaada | town | 6.5906 | 2.6864 |
| Tchalinga | town | 9.8072 | 1.3956 |
| Tchaourou | town | 8.8882 | 2.5961 |
| Tchatchou | town | 9.1267 | 2.5583 |
| Teme | town | 9.8968 | 2.4713 |
| Thio | town | 7.9983 | 2.2977 |
| Toffo | town | 6.8381 | 2.1131 |
| Togba | town | 6.4651 | 2.3049 |
| Tohouè | town | 6.4307 | 2.6631 |
| Toko-Toko | town | 9.7413 | 2.0227 |
| Tomboutou | town | 11.8554 | 3.2890 |
| Tori-Bossito | town | 6.5025 | 2.1442 |
| Toucountouna | town | 10.4984 | 1.3780 |
| Toui | town | 8.6831 | 2.5918 |
| Toura | town | 11.2406 | 2.3781 |
| Toviklin | town | 6.8935 | 1.8361 |
| Vèkky | town | 6.4860 | 2.4202 |
| Wara | town | 10.6762 | 2.6718 |
| Yoko | town | 6.7130 | 2.6125 |
| Yokpo | town | 6.6092 | 2.2984 |
| Za-Kpota | town | 7.2309 | 2.2170 |
| Za-Tanta | town | 7.2653 | 2.1631 |
| Zangnanado | town | 7.2225 | 2.3871 |
| Zogbodomey | town | 7.0683 | 2.1188 |
| Zoungamè | town | 6.4513 | 2.5437 |
| Zoungbonou | town | 6.5652 | 1.8175 |
| Zoungou-Pantrossi | town | 10.7327 | 2.9789 |
| Zè | town | 6.7202 | 2.2879 |
| Zè | town | 6.7222 | 2.2883 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
