# Frontend (Kasutajaliides)

Kasutatud tehnoloogiad:

- React.js: React on valitud, kuna see pakub kiiret ja efektiivset komponentide haldust, mis on vajalik dünaamiliseks ja reaalajas liiklusandmete kuvamiseks. Reacti abil on lihtne luua interaktiivseid ja kasutajasõbralikke liideseid, mis võivad töötada suurte andmemahtudega (nt pidevalt uuenevad liiklusandmed).
- Redux: Kasutatakse Reacti koos Reduxiga, et hallata rakenduse seisundit (nt liiklusfooride olekud, ajakavad, häired), eriti suurte ja muutuvate andmemahtude puhul.
- WebSocket või Server-Sent Events (SSE): Need tehnoloogiad võimaldavad reaalajas andmete edastamist serverilt kasutajaliidesesse, et liiklusvoogude ja fooride staatus oleks alati ajakohane.
- Material-UI või Tailwind CSS: Kasutatakse stiilimiseks, et saavutada kaasaegne ja puhas disain, mis keskendub kasutajakogemusele. Material-UI pakub valmis komponente, mis aitavad arendust kiirendada ja saavutada professionaalne välimus.

Funktsioonid:

- Liiklusvoogude visualiseerimine interaktiivsel kaardil.
- Valgusfooride ajakava ja oleku kuvamine.
- Liiklusolukorra analüüs ja ennustamine (nt ummikud, koormus).
- Häirete haldamine ja erakorraline olukordade käsitlemine.