# Static Site Generation analyse
## CSR Client Side Rendering
<img width="504" alt="Schermafbeelding 2023-12-13 om 14 34 45" src="https://github.com/EmonaSantiago/17.SiteGeneration/assets/90447045/6250d0c9-6dc9-448b-81d0-20c2742c27c1">

**Voordelen**

* Snelle laadtijd (vooral bij complexe webapplicaties
* Soepelere en responsievere gebruikservaring
* Niet belast van genereren van volledige html pagina's

**Nadelen**

* Langere tijd door bruikbaarheid
* Zoekmachines kunnen moeite hebben om de inhoud van dynamisch gegenereerde pagina's te indexeren
* vereist vaak complexere ontwikkeling en architectuur

## SSR Static Side Rendering
<img width="559" alt="Schermafbeelding 2023-12-13 om 14 35 25" src="https://github.com/EmonaSantiago/17.SiteGeneration/assets/90447045/5feaae91-8f6b-4b6a-9f5a-b956a0060440">

**Voordelen**

* HTML-inhoud gemakkelijker dan JavaScript, wat de indexering van pagina's verbetert
* Omdat de server de HTML genereert en naar de client stuurt, kan de gebruiker een snellere initiële laadtijd ervaren
* op oudere apparaten of apparaten met beperkte rekenkracht verbeterde prestatie
* Progressive Enhancement, biedt een basisinhoud zelfs als JavaScript is uitgeschakeld .

**Nadelen**

* vereist vaak serverzijde rendering-frameworks en kan complexer zijn
* Omdat de initiële HTML-inhoud volledig moet worden gegenereerd op de server, kan de time-to-interactive (de tijd die het kost voordat de gebruiker daadwerkelijk met de pagina kan interacteren) langer zijn in vergelijking met sommige CSR-technieken.


## SSG Static Site Generation
<img width="546" alt="Schermafbeelding 2023-12-13 om 14 35 40" src="https://github.com/EmonaSantiago/17.SiteGeneration/assets/90447045/e18e57cc-ad1d-4ac1-945f-d13d87da147b">

**Voordelen**

* Performance, snelheid 
* Eenvoudig beheer

**Nadelen**

* Minder dynamisch: Statische sites zijn minder geschikt voor zeer dynamische inhoud of interactieve functies. Als de website afhankelijk is van real-time gegevens, kan een statische aanpak minder geschikt zijn.
* Complexiteit bij grote sites: Bij zeer grote websites met veel pagina's kan het handmatig beheren van statische bestanden complexer worden en meer inspanning vergen.


## ISR Incremental Static Regeneration 
<img width="553" alt="Schermafbeelding 2023-12-13 om 14 36 18" src="https://github.com/EmonaSantiago/17.SiteGeneration/assets/90447045/3dee560e-8def-4ac8-bbc5-65dc3d49ec60">
