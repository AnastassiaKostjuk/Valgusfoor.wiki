# Riistvaraline integratsioon (Sensors, Cameras, MQTT)

Kasutatud tehnoloogiad ja riistvara:

* Liiklusandurid: Need võivad olla erinevad andurid, mis mõõdavad sõidukite arvu, kiirus, tee koormus, vms. Näiteks: kaaluandurid, infrapuna-andurid, radarandurid.
* Liikluskaamerad: Kaamerad, mis suudavad tuvastada liiklusolukordi, näiteks õnnetusi või teatud liiklusvoo tihendusi. Neid saab kasutada ka liiklusmustriks ja analüüsimiseks.
* MQTT (Message Queuing Telemetry Transport): Kasutatakse suhtlemiseks riistvaraga. MQTT on kerge ja asünkroonne sõnumiprotokoll, mis võimaldab tõhusalt edastada andmeid liiklusanduritelt ja kaameratelt serverisse. Kõik andurid ja kaamerad suudavad edastada oma andmed MQTT sõnumite kaudu, mis jõuavad serverisse ja saadetakse edasi API-le analüüsiks.