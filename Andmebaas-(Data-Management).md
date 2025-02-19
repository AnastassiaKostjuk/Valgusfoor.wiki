# Andmebaas (Data Management)

Valitud andmebaas: 
PostgreSQL PostgreSQL on avatud lähtekoodiga relatsiooniline andmebaas, mis on valitud, kuna see suudab töödelda keerukaid päringuid, pakub andmete koondamist ja analüüsi võimalusi ning on usaldusväärne suurte andmemahtude puhul, nagu linnaliikluse andmed.

Andmebaasi struktuur:

1. Traffic_Lights: Tabel, mis salvestab iga valgusfoori asukoha ja ajakava.

* id (PK): Foori unikaalne ID.
* location (Point/GeoJSON): Geograafiline asukoht.
* status (string): Foori hetkeolek (roheline, kollane, punane).
* schedule (json): Ajakavakoodid foori ajakava jaoks.

2. Traffic_Data: Tabel, mis salvestab kõik andmed, mis on kogutud liiklusanduritelt.

* id (PK): Unikaalne andmepunkt.
* sensor_id (int): Sensori ID, mille kaudu andmed on kogutud.
* timestamp (timestamp): Andmete kogumise aeg.
* vehicle_count (int): Liiklusvoo arvutatud sõidukite arv.
* traffic_density (float): Liiklus tihedus (väärtus, mis näitab tee koormust).

3. Alerts: Tabel, kus salvestatakse kõik süsteemi poolt genereeritud häired ja teated.

* id (PK): Häire unikaalne ID.
* alert_type (string): Häire tüüp (nt õnnetus, liiklusummik, tehniline rike).
* description (string): Häire kirjeldus.
* timestamp (timestamp): Häire tekkimise aeg.
* resolved (boolean): Kas häire on lahendatud (jah/ei).



