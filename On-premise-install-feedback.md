# Install too complicated

* Too many moving parts, too much to configure
* No DB migrations what so ever.
* ...

# Own branding

* Logos - way too difficult to change for FE and e-mails and will have an update conflict if new release of CitizenOS-FE or API comes out - https://github.com/citizenos/citizenos-fe/issues/89
* Colors - no custom color schemes.

# Own category list

* Ability to add own category list in the FE

Feedback dump:

```
- kui on mõeldud "on-premises" installina, siis tuua need alati muudetavad asjad (domeen, mailiserver) välja admin-GUI-sse, ja install kuidagi dockeri vms-iga, et baasid ja põhikomponendid on kõik ühes masinas
- https konfiks sisseehitatud letsencrypt klient, et panen konfis domeeni ja edasi toimetab ise.
- veel parem kui onpremises oleks mulle multitenant hosted setup - et saan otse teie lehel teha endale tühja <minunimi>.citizenos.org saidi, kus kõik kohe töötab, on vaid üks abiinfo artikkel. seal oleks minimaalne haldusseadistus (GUIga): logo, autentimiste väljalülitus (välismaal pole idkaardil/moblaid-l pointi) jms.
- ma pole pealevaadates veendunud et etherpad-i kogu keerukus piisavalt lisaväärtust annab - seda et mitu inimest teksti peavad saama muuta tuleb üliharva ette ja osad seaded ei ole mitme poolt muudetavad niikuinii. mina asendaksin selle lihtsa editoriga.
```