# Transaktioden hallinta

## Aiheet

### Looginen tietokanta ja transaktiot
- Peruskäsitteistö

### Fyysinen tietokanta
- Sivut, jaksot, monikot, jne
- Levy/ram yhteistoiminta
- Tietokannan tila
- Eheyden takaavat menetelmät

### Loki
- Miksi pidetään lokia
- Kirjaamiskäytännöt (syntaksi)
- Lokiin kirjattavat asiat (semantiikka) 
- Lokikirjauksen ajoitus / puskurinhallinta

### Häiriöistä toipuminen
- Transaktioiden peruutukset
- Ongelmien tunnistaminen
- Elvytys, ARIES

### Transaktioiden samanaikaisuuden hallinta
- Termit
- Ongelma: Eristyvyysanomaliat
- Ratkaisu: Eristyvyyden tasot ja niiden implementointi
- Eritystyvyys menetelmät (ks lukot)
- Eristyvyys ja peruuntuvuus
- Konfliktisarjallistuvuus

### Lukot
- Minkä ongelman ratkaisee
- Lukkojen tyypit (r,w), laajuus, kesto, (fys/log)
- Varaus ja vapautus käytännöt

### Lukkiumat
- Skenariot
- Havaitseminen, purkaminen, estäminen -> menetelmät

### Muita transaktioiden hallintamenetelmiä
- U-lock (update lock)
- Lukkiuman estäminen
- Heikommat eristyvyysasteet
- Commit-LSN
- Elvytys ja samanaikaiset transaktiot
- Moniversiova samanaikasuuden hallinta
- Versionhallinta (alkioille)
- Lausetason lukujohdon mukaisuus
- Tilannevedoseristyvyys
- Viivästetyt päivitykset