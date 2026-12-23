# Uganda — OpenStreetMap places and cities

The named places and the cities of **Uganda** (UG), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 120,336 places in 11 part(s) of this repository
- 62,898 cities, towns, villages and hamlets in 5 file(s) under `cities/`
- 468 transport stops and 13 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **25 cities**, **223 towns** and 62,650 smaller settlements, 62,898 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Anaka | city | 2.5973 | 31.9508 |
| Bukwo | city | 1.2890 | 34.7410 |
| CITY OF KAJO KEJI | city | 3.8350 | 31.5768 |
| Entebbe | city | 0.0612 | 32.4699 |
| Fort Portal | city | 0.6562 | 30.2779 |
| Gulu | city | 2.7702 | 32.3044 |
| Hoima | city | 1.4310 | 31.3525 |
| Iganga | city | 0.6155 | 33.4795 |
| Jinja | city | 0.4353 | 33.2056 |
| Kampala | city | 0.3177 | 32.5814 |
| Kanoni | city | 0.1726 | 31.9065 |
| Kasese | city | 0.1724 | 30.0857 |
| Kira | city | 0.4003 | 32.6392 |
| Lira | city | 2.2457 | 32.8962 |
| Masaka | city | -0.3390 | 31.7466 |
| Masaka | city | 3.5319 | 31.5323 |
| Masindi | city | 1.6852 | 31.7206 |
| Mbale City | city | 1.0712 | 34.1750 |
| Mbarara | city | -0.6108 | 30.6533 |
| Mityana | city | 0.4021 | 32.0450 |
| Mpigi | city | 0.2283 | 32.3199 |
| Nansana | city | 0.3658 | 32.5292 |
| Njeru | city | 0.4307 | 33.1504 |
| Wakiso | city | 0.3986 | 32.4801 |
| Yumbe | city | 3.4674 | 31.2459 |
| Abim | town | 2.7161 | 33.6638 |
| Achol-Pii | town | 2.6581 | 33.1246 |
| Adjumani | town | 3.3769 | 31.7906 |
| African Quarters | town | 3.4703 | 31.2546 |
| Agago | town | 2.8331 | 33.3400 |
| Agip Trading Centre | town | 1.5965 | 33.4022 |
| Agweng Town Council | town | 2.4874 | 32.9351 |
| Akademothy | town | 2.9763 | 34.1851 |
| Akadot Trading Centre | town | 1.3421 | 33.8118 |
| Amudat | town | 1.9538 | 34.9458 |
| Amuria | town | 2.0326 | 33.6448 |
| Amuru | town | 2.8142 | 31.9372 |
| Anafio | town | 3.4834 | 31.2674 |
| Anafio | town | 3.4846 | 31.2633 |
| Anaka | town | 2.5989 | 31.9473 |
| Apac | town | 1.9847 | 32.5342 |
| Arua | town | 3.0225 | 30.9105 |
| Atiak | town | 3.2588 | 32.1237 |
| Atutur | town | 1.4121 | 33.9911 |
| Bamunanika | town | 0.6867 | 32.6080 |
| Biira | town | 0.3373 | 32.5091 |
| Bira | town | 3.8341 | 33.5874 |
| Bombo | town | 0.5770 | 32.5370 |
| Bubulo | town | 0.9489 | 34.2764 |
| Bubutu | town | 0.8144 | 34.3247 |
| Bubwa | town | 0.9613 | 34.2964 |
| Budaka | town | 1.0158 | 33.9491 |
| Bugema Center | town | 1.0396 | 34.1782 |
| Bugiri | town | 0.5651 | 33.7518 |
| Bugobero | town | 0.8921 | 34.2638 |
| Buhuka | town | 1.2386 | 30.7410 |
| Bukalasi | town | 1.0067 | 34.4022 |
| Bukedea | town | 1.3475 | 34.0445 |
| Bukomansimbi | town | -0.1673 | 31.6198 |
| Bulisa | town | 2.1180 | 31.4115 |
| Bumangi | town | -0.3181 | 32.2370 |
| Bumbo | town | 0.8611 | 34.3977 |
| Bunamwaya | town | 0.2651 | 32.5460 |
| Bundibugyo | town | 0.7074 | 30.0638 |
| Bupoto Town Council | town | 0.9061 | 34.3572 |
| Busembatia | town | 0.7748 | 33.6238 |
| Busesa | town | 0.6262 | 33.5988 |
| Bushenyi | town | -0.5410 | 30.1888 |
| Busia | town | 0.4444 | 34.1275 |
| Busia | town | 0.4676 | 34.0905 |
| Busolwe | town | 0.8499 | 33.9263 |
| Busunju | town | 0.5675 | 32.2060 |
| Butaleja | town | 0.9168 | 33.9601 |
| Butogota | town | -0.8863 | 29.6365 |
| Buwenge | town | 0.6490 | 33.1706 |
| Buyende | town | 1.1690 | 33.1579 |
| Bwera | town | 0.0335 | 29.7594 |
| Bweyale | town | 1.9478 | 32.1360 |
| Bwizibwera | town | -0.4405 | 30.5726 |
| Chepkube | town | 0.8427 | 34.4329 |
| Dokolo | town | 1.9174 | 33.1717 |
| Dubayi | town | 3.3048 | 30.8772 |
| East Yumbe | town | 3.4659 | 31.2487 |
| Endinzi | town | -0.8637 | 31.1470 |
| Gayaza | town | 0.4518 | 32.6111 |
| Gayaza Namavundu village | town | 0.4470 | 32.6162 |
| Gayaza Town | town | 0.4488 | 32.6118 |
| Ibanda | town | -0.1328 | 30.4957 |
| Igorora | town | -0.2211 | 30.5475 |
| Ishaka | town | -0.5433 | 30.1372 |
| Isingiro | town | -0.7956 | 30.8171 |
| Jezza | town | 0.3757 | 32.2676 |
| Kaabong | town | 3.5092 | 34.1375 |
| Kabale | town | -1.2561 | 29.9905 |
| Kabarwa Trading Centre | town | 1.4400 | 34.1291 |
| Kaberamaido | town | 1.7638 | 33.1572 |
| Kabwohe | town | -0.5810 | 30.3782 |
| Kagadi | town | 0.9383 | 30.8103 |
| Kagoma | town | 1.1544 | 30.7537 |
| Kajjansi | town | 0.2105 | 32.5427 |
| Kakindu | town | 0.3096 | 32.1499 |
| Kakira | town | 0.5083 | 33.2878 |
| Kakiri | town | 0.4187 | 32.3908 |
| Kakumiro | town | 0.7812 | 31.3244 |
| Kal Centre | town | 3.0000 | 32.1438 |
| Kalagi | town | 0.5039 | 32.7495 |
| Kalaki | town | 1.8149 | 33.3374 |
| Kalangala | town | -0.3201 | 32.2924 |
| Kaliro Town | town | 0.8942 | 33.5058 |
| Kalisizo | town | -0.5340 | 31.6212 |
| Kalongo | town | 3.0389 | 33.3716 |
| Kalungu Town Council | town | -0.1710 | 31.7581 |
| Kamonkoli | town | 1.0737 | 34.0954 |
| Kamuli | town | 0.9446 | 33.1237 |
| Kangulumira | town | 0.5817 | 33.0294 |
| Kanungu | town | -0.8970 | 29.7755 |
| Kapchorwa | town | 1.3966 | 34.4491 |
| Kapedo | town | 3.6858 | 33.9504 |
| Kapelebyong | town | 2.2741 | 33.7745 |
| Kapir | town | 1.6537 | 33.7865 |
| Karenga | town | 3.5677 | 33.6951 |
| Kasangati | town | 0.4377 | 32.6049 |
| Kasonga | town | 1.1891 | 30.7822 |
| Katakwi | town | 1.9125 | 33.9588 |
| Katenga town | town | -0.6148 | 30.0818 |
| Katerera | town | -0.1979 | 30.1699 |
| Katuna | town | -1.4214 | 30.0099 |
| Kayanja | town | 0.3871 | 32.8594 |
| Kayunga | town | 0.3966 | 32.4988 |
| Kayunga | town | 0.7012 | 32.9035 |
| Kebida | town | 3.5690 | 31.1805 |
| KHiman | town | 4.0866 | 33.8739 |
| Kibaale | town | 0.7908 | 31.0633 |
| Kibingo | town | -0.5960 | 30.3581 |
| Kiboga | town | 0.9156 | 31.7668 |
| Kibuku | town | 1.0462 | 33.7998 |
| Kigumba | town | 1.8105 | 32.0116 |
| Kigumba | town | 1.8129 | 32.0088 |
| Kikingura Trading Centre | town | 1.4896 | 31.6478 |
| Kikuube | town | 1.3396 | 31.2213 |
| Kinoni | town | -0.3544 | 31.5558 |
| Kiruhura | town | -0.2102 | 30.8391 |
| Kiryandongo | town | 1.8779 | 32.0624 |
| Kisoro | town | -1.2822 | 29.6927 |
| Kitagwenda | town | -0.0269 | 30.3410 |
| Kitagwenda | town | 0.0089 | 30.3705 |
| Kitebi | town | 0.2736 | 32.5469 |
| Kitemu | town | 0.2736 | 32.4661 |
| Kitgum | town | 3.2965 | 32.8818 |
| Koboko | town | 3.4097 | 30.9603 |
| Kole | town | 2.4283 | 32.8010 |
| Kolir | town | 1.3203 | 34.1650 |
| Koloin | town | 1.6114 | 33.8132 |
| Koreng Trading Centre | town | 1.4787 | 34.0882 |
| Kotido | town | 3.0081 | 34.1153 |
| Kotiokot Trading Centre | town | 1.3961 | 34.1422 |
| Kumi | town | 1.4862 | 33.9331 |
| Kwapa | town | 0.7506 | 34.2379 |
| Kyangwali | town | 1.2273 | 30.8193 |
| Kyazanga | town | -0.3868 | 31.3222 |
| Kyegegwa | town | 0.4813 | 31.0553 |
| Kyengera | town | 0.2946 | 32.5021 |
| Kyenjojo | town | 0.6113 | 30.6434 |
| Kyetume | town | -0.3989 | 31.4092 |
| Kyotera | town | -0.6437 | 31.5333 |
| Laropi | town | 3.5590 | 31.8187 |
| Latayi | town | 3.1698 | 32.9541 |
| Lugazi | town | 0.3693 | 32.9367 |
| Lukaya | town | -0.1489 | 31.8747 |
| Luweero | town | 0.8409 | 32.4935 |
| Lwakhakha | town | 0.7978 | 34.3780 |
| Lwemiyaga | town | 0.0830 | 31.0970 |
| Lwengo | town | -0.4372 | 31.4415 |
| Lyantonde | town | -0.4064 | 31.1536 |
| Madi Opei | town | 3.6088 | 33.0902 |
| Malaba | town | 0.6407 | 34.2630 |
| Manafwa | town | 0.9504 | 34.2744 |
| Maracha | town | 3.2369 | 30.9235 |
| Masindi-Port | town | 1.6946 | 32.0927 |
| Mbiriizi | town | -0.3927 | 31.4584 |
| Migoro | town | 3.3969 | 31.2986 |
| Migyera | town | 1.4073 | 32.2606 |
| Moroto | town | 2.5286 | 34.6587 |
| Moyo | town | 3.6538 | 31.7245 |
| Mubende | town | 0.5553 | 31.3951 |
| Mukongoro | town | 1.3259 | 33.8878 |
| Mukono | town | 0.3609 | 32.7461 |
| Mulungu | town | 0.2319 | 32.6226 |
| Munkaga Center | town | 1.0496 | 34.1792 |
| Naboa | town | 1.0409 | 34.0205 |
| Nagalama | town | 0.5136 | 32.7710 |
| Nagongera B | town | 0.7651 | 34.0380 |
| Nakalama | town | 0.6290 | 33.5193 |
| Nakaloke | town | 1.1425 | 34.1643 |
| Nakaseke | town | 0.7290 | 32.4133 |
| Nakasongola | town | 1.3165 | 32.4652 |
| Namatumba | town | 0.8354 | 33.6844 |
| Namayingo | town | 0.2732 | 33.8216 |
| Namayingo | town | 0.3417 | 33.8782 |
| Namokora | town | 3.3483 | 33.3344 |
| Napak | town | 2.1168 | 34.2269 |
| Ndagwe | town | -0.5339 | 31.3818 |
| Ndeeba | town | -0.5186 | 31.4275 |
| Ndeeba | town | 0.6204 | 32.6844 |
| Ndejje | town | 0.6042 | 32.4753 |
| Nebbi | town | 2.4785 | 31.0900 |
| Ngora | town | 1.4567 | 33.7767 |
| Nkoni | town | -0.3431 | 31.6383 |
| Ntoroko | town | 1.0520 | 30.5373 |
| Ntungamo | town | -0.8715 | 30.2676 |
| Nyakagongo Town | town | 0.6415 | 30.9925 |
| Obongi | town | 3.2418 | 31.5519 |
| Occapa | town | 1.5004 | 33.5470 |
| Okollo | town | 2.6520 | 31.1454 |
| Olevu | town | 2.9466 | 30.9631 |
| Omiya Anyima | town | 3.2670 | 33.2086 |
| Omukitaro | town | -0.5746 | 30.1963 |
| Orom | town | 3.3998 | 33.4693 |
| Ovujo | town | 3.2344 | 30.9193 |
| Oyam | town | 2.2141 | 32.3703 |
| Oyaru | town | 3.4632 | 31.2485 |
| Oyaru | town | 3.4639 | 31.2516 |
| Oyaru | town | 3.4660 | 31.2560 |
| Pader | town | 2.8793 | 33.0858 |
| Paidha | town | 2.4167 | 30.9853 |
| Pallisa | town | 1.1677 | 33.7097 |
| Rakai | town | -0.7079 | 31.4045 |
| Rubindi | town | -0.3232 | 30.5832 |
| Rubirizi | town | -0.2769 | 30.1088 |
| Rukiga | town | -1.1137 | 30.0329 |
| Rukungiri | town | -0.7911 | 29.9249 |
| Rwahi | town | -1.1402 | 30.1272 |
| Sembabule | town | -0.0809 | 31.4603 |
| Semuto | town | 0.6201 | 32.3298 |
| Sironko | town | 1.2315 | 34.2458 |
| Soroti | town | 1.7140 | 33.6113 |
| Suam | town | 1.2196 | 34.7343 |
| Tiriri | town | 1.9010 | 33.4593 |
| Tororo | town | 0.6918 | 34.1791 |
| Uleppi | town | 2.7755 | 31.0388 |
| Vura | town | 2.9091 | 30.8825 |
| Wairaka | town | 0.4762 | 33.2641 |
| Wandageya | town | 0.3598 | 32.7407 |
| West Yumbe | town | 3.4638 | 31.2448 |
| Wobulenzi | town | 0.7191 | 32.5286 |
| Zigoti | town | 0.3790 | 32.1657 |
| Zirobwe | town | 0.6815 | 32.7020 |
| Zombo | town | 2.5135 | 30.9090 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
