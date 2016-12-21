# Database transactions

## 3 high level topics

### 1. Basics a _transaction_ and _database structure_
### 2. Dealing with _failures_/crashes/etc
### 3. Allowing _concurrency_

***


### 1.1. Looginen tietokanta ja transaktiot
  - Peruskäsitteistö

### 1.2. Fyysinen tietokanta
- Sivut, jaksot, monikot, jne
- Levy/ram yhteistoiminta
- Tietokannan tila
- Eheyden takaavat menetelmät

### 2.1. Failures prelude
- Miksi pidetään lokia

### 2.2. Logging protocols
- Kirjaamiskäytännöt (syntaksi)
- Lokiin kirjattavat asiat (semantiikka) 
- Lokikirjauksen ajoitus / puskurinhallinta

### 2.3. Häiriöistä toipuminen
- Transaktioiden peruutukset
- Ongelmien tunnistaminen
- Elvytys, ARIES

### 3.0. Transaktioiden samanaikaisuuden hallinta
- Termit
- Ongelma: Eristyvyysanomaliat
- Ratkaisu: Eristyvyyden tasot ja niiden implementointi
- Eritystyvyys menetelmät (ks lukot)
- Eristyvyys ja peruuntuvuus
- Konfliktisarjallistuvuus

### 3.2. Lukot
- Minkä ongelman ratkaisee
- Lukkojen tyypit (r,w), laajuus, kesto, (fys/log)
- Varaus ja vapautus käytännöt

### 3.3. Lukkiumat
- Skenariot
- Havaitseminen, purkaminen, estäminen -> menetelmät

### 4.0. Muita transaktioiden hallintamenetelmiä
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