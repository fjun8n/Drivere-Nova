# Drivere-Nova

Catalogul de drivere folosit de Nova PC Tuner (Extras > Drivere > Scaner automat).

**Aici nu sunt fisiere de driver.** `catalog.json` spune doar cum recunoaste Nova un dispozitiv (Hardware ID sau nume),
ce pachet `winget` instaleaza si care e pagina oficiala a producatorului. Driverele vin din Windows Update sau de la producator
(licentele NVIDIA, de exemplu, nu permit redistribuirea lor).

## Ce se actualizeaza singur
- Driverele din Windows Update si aplicatiile instalate prin winget (ultima versiune la fiecare instalare).

## Ce se schimba manual
- Catalogul: modele sau producatori noi, linkuri schimbate. Dupa orice modificare creste `serial` si semneaza din nou fisierul;
  Nova ignora un catalog nesemnat, modificat sau mai vechi. Cheia privata nu se pune niciodata aici.
- TP-Link, AMD, Attack Shark si MCHOSE nu au o sursa din care Nova sa descarce automat: se deschide pagina oficiala.

Sursa ID-urilor USB TP-Link: driverele Realtek din kernelul Linux (rtw88, rtl8xxxu).
