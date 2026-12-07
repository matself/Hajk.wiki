# Hajk Admin — handbok

Fältguider för Admin-gränssnittet i den här forken, skrivna direkt mot koden (inte mot minnet av hur det brukar fungera). Använd sidopanelen till höger för att navigera, eller listan nedan.

## Lagerhanteraren

- [[Lagerhanteraren]] — översikt: lagerlistan, filter, info/radera-ikoner, lägg till/redigera-flödet
- [[WMS-lagerformulär]] — huvudformuläret för WMS-lager
- [[WMS-lagerinställningar]] — per-lager-dialogen ("Inställningar för lager") för WMS
- [[WMTS-lagerformulär]] — formuläret för WMTS-lager
- [[XYZ-lagerformulär]] — formuläret för XYZ/slippy tile-lager
- [[PMTiles-lagerformulär]] — formuläret för rasterlager ur ett PMTiles-arkiv
- [[Vektor-lagerformulär]] — formuläret för Vektor-lager (WFS/GeoJSON)
- [[ArcGIS-lagerformulär]] — formuläret för ArcGIS MapServer-lager

## Kartinställningar

- [[Kartinställningar]] — kartval, Ritordning, Lagerväljare, Teman
- [[Kartinställningar-Inställningar]] — panelen "Inställningar" (kartvy, interaktioner, sidopanel, färgtema)

## Dokumenthanteraren (Admin-flik)

- [[Dokumenthanteraren-(admin-flik)]] — den fristående toppnivåfliken där dokument/kapitel faktiskt skrivs. Inte att förväxla med verktyget nedan som råkar heta likadant.

## Söklager

- [[Söklager]] — konsolen som samlar och redigerar alla sökkällor (söklager och WMS-underlager med sökkonfiguration) på ett ställe; ersätter Söktjänster-fliken, som nu är dold men orörd i koden

## Verktyg

- [[Verktyg]] — översikt: det gemensamma mönstret alla verktygsformulär delar
- [[Verktyg-Rita]]
- [[Verktyg-Mät]]
- [[Verktyg-Dummy]]
- [[Verktyg-Om-kartan]]
- [[Verktyg-Dela]]
- [[Verktyg-Positionera]]
- [[Verktyg-Platser]]
- [[Verktyg-Tyck-till-(e-post)]]
- [[Verktyg-Genvägar]]
- [[Verktyg-Visa-koordinat]]
- [[Verktyg-Lagerjämförare]]
- [[Verktyg-OSM-sökning]]
- [[Verktyg-Adressök]]
- [[Verktyg-Detaljplan]]
- [[Verktyg-Infoklick]]
- [[Infoklick-Mallformat]] — syntaxreferens för Inforuta/Infobox-mallarna (platshållare, villkorsblock, filter, länkar m.m.)
- [[Verktyg-Informationsdialoger]]
- [[Verktyg-Utskrift]]
- [[Verktyg-Dokumenthanterare]]
- [[Verktyg-Sök]]
- [[Verktyg-Google-Street-View]]
- [[Verktyg-Mapillary-gatuvy]]
- [[Verktyg-Externa-kartlänkar]]

## Konfigurationsfiler

- [[Konfigurationsfiler-appConfig-och-config]] — de handskrivna filerna för klienten och Admin
- [[Lagerregistret]] — `layers.json`, för felsökning och enstaka handredigeringar
- [[Kartfiler]] — `App_Data/<karta>.json`: kartinställningar, lagerträd och lagerreferenser

## Övrigt

- [[Client-URL-parametrar]] — referens för parametrarna efter `#` som styr djuplänkar (`m`, `x`, `y`, `z`, `l`, `gl`, `f`, `p`, `q`, `q_pc`, `clean`, `enableAppStateInHash`), delad av Dela och Genvägar
- [[Meddelanden-vid-kartstart]] — notiserna som visas när kartan laddas (`announcements` i `appConfig.json`)
- [[Dölja-verktyg-i-Admin]] — vilka verktyg den här utgåvan döljer, och hur man visar dem (`hiddenTools`)

---

*Källan för dessa sidor är `docs/admin-*.md` i [huvudrepot](https://github.com/matself/Hajk/tree/master/docs). Ordningen ovan och i sidopanelen (`_Sidebar.md`) går att ändra fritt — redigera bara den filen.*
