# Siin on riskianalüüs, mis on seotud linnafooride tarkvara arendamise projektiga:

Risk                                | Tagajärg                                          | Tõenäosus   | Mõju       | Lahendus
-------------------------------------|-------------------------------------------------|-------------|------------|----------------------------------------------------------
Vale API seadistus                 | Süsteem ei saa liiklusandmeid                    | Keskmine    | Kõrge      | API täiendav testimine
Anduri rike                         | Süsteem ei suuda liiklusele reageerida           | Madal       | Kõrge      | Varuandurite kasutamine
Algoritmide vead                    | Vale signaalide vahetamine                      | Kõrge       | Kõrge      | Algoritmide koormustestimine
Andmete viivitus                    | Liiklusvoogude reageerimise aeg suureneb         | Keskmine    | Keskmine   | Andmete töötlemise optimeerimine
Kaameraprobleemid                   | Liiklusolukordade jälgimise täpsus langeb       | Madal       | Keskmine   | Kaamerate regulaarne hooldus ja testimine
Võrguühenduse katkestus             | Reaalajas andmete edastamine ebaõnnestub         | Madal       | Kõrge      | Võrguseoste backupid ja redundantsus
Väärandmed                          | Liiklusandmed võivad olla ekslikud või puudulikud | Keskmine    | Keskmine   | Andmete validatsioon enne töötlemist
Ebapiisavad andmed                  | Liiklusvoogude täpsed mudelid ei tööta            | Madal       | Kõrge      | Lisainformatsiooni kogumine ja täiendavad andurid
Ebaefektiivne kasutajaliides        | Kasutaja ei saa süsteemi kiiresti mõista või juhtida | Keskmine  | Keskmine   | Kasutajaliidese täiendav testimine ja kasutajakogemuse hindamine
Koormuskatkestus                    | Süsteem ei suuda suure liikluskoormusega toime tulla | Kõrge     | Kõrge      | Koormustestimine ja skaleeritavuse tagamine
Vead algoritmides                   | Vale fooride ajastus või kohandamine            | Keskmine    | Kõrge      | Algoritmide täiendav testimine ja optimeerimine
Tarkvara ühilduvuse probleemid      | Tarkvara ei tööta kõigis keskkondades            | Madal       | Keskmine   | Testimine erinevates keskkondades ja seadmetes
Kasutajategevuse vigade sisestamine | Liiklusfooride käsitsi sekkumise tõttu võivad tekkida vigu | Madal   | Keskmine   | Kasutajate koolitus ja piiratud õigused
Ohutusprobleemid                    | Süsteem ei suuda reageerida ohtlikule olukorrale (nt õnnetus) | Madal | Kõrge     | Erakorraliste olukordade käsitlemise algoritmid
Regulatiivsed muudatused            | Projekti ei pruugi olla kooskõlas seadusandliku nõudega | Madal     | Kõrge      | Regulatiivsete muudatuste pidev jälgimine
Vead tarkvara versioonides          | Uue versiooni installimine võib põhjustada süsteemi rikkeid | Keskmine | Keskmine   | Testimine enne tarkvara värskendust
