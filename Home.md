# Database transactions

## 3 high level topics

### 1. Basics a _transaction_ and _database structure_
### 2. Dealing with _failures_/crashes/etc
### 3. Allowing _concurrency_

***


### 1. Looginen tietokanta ja transaktiot
  - Peruskäsitteistö

### 2. Fyysinen tietokanta
- Sivut, jaksot, monikot, jne
- Levy/ram yhteistoiminta
- Tietokannan tila
- Eheyden takaavat menetelmät

### 3. Loki
- Miksi pidetään lokia
- Kirjaamiskäytännöt (syntaksi)
- Lokiin kirjattavat asiat (semantiikka) 
- Lokikirjauksen ajoitus / puskurinhallinta

### 4. Häiriöistä toipuminen
- Transaktioiden peruutukset
- Ongelmien tunnistaminen
- Elvytys, ARIES

### 5. Transaktioiden samanaikaisuuden hallinta
- Termit
- Ongelma: Eristyvyysanomaliat
- Ratkaisu: Eristyvyyden tasot ja niiden implementointi
- Eritystyvyys menetelmät (ks lukot)
- Eristyvyys ja peruuntuvuus
- Konfliktisarjallistuvuus

### 6. Lukot
- Minkä ongelman ratkaisee
- Lukkojen tyypit (r,w), laajuus, kesto, (fys/log)
- Varaus ja vapautus käytännöt

### 7. Lukkiumat
- Skenariot
- Havaitseminen, purkaminen, estäminen -> menetelmät

### 8. Muita transaktioiden hallintamenetelmiä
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