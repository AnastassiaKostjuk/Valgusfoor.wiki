# Backend (Serveri- ja API-arhitektuur)

Kasutatud tehnoloogiad:

- Node.js (Express.js): Node.js on valitud, kuna see pakub kiiret, asünkroonset töötlemist ja sobib suurepäraselt reaalajas andmete haldamiseks. Express.js raamistik on ideaalne RESTful API loomiseks, mis suudab tõhusalt käsitleda liikuvaid andmeid (nt liiklusvoogude muutused) ja suurte koormuste korral kiirelt vastata.
- Flask (alternatiiv): Kui vajatakse lihtsat ja kerget raamistikku, siis Flask on suurepärane alternatiiv, kuna see võimaldab kiiret arendamist ja paindlikkust. Flask sobib hästi väiksemate projektide jaoks, kui ei ole vaja suurt serveri koormust.

API-de kirjeldus:
 Liiklusandmed API: Reaalajas liiklusandmete päringud, nt sensori andmed või kaamerate pildid.
  - GET /api/traffic-data: Tagastab kõigi andurite ja kaamerate viimased liiklusandmed.
  - GET /api/traffic-light/{id}: Tagastab konkreetse foori oleku ja ajakava.
  - PUT /api/traffic-light/{id}: Uuendab valgusfoori ajakava või olekut, et optimeerida liiklusvoogusid.
  - POST /api/alerts: Luua häirete korraldus, nt õnnetuse korral või liiklusummiku tekkimise korral.

 Riistvara integreerimise API: Kasutatakse reaalajas andmevahetuseks riistvaraga (andurid, kaamerad).
  - MQTT on ideaalne protokoll, kuna see võimaldab kerget ja asünkroonset sõnumite vahetust.
