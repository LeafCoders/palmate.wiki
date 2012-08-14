## Vanliga sidor med inlägg
Följande trädstruktur beskriver hur sidor (pages) i Wordpress är kopplade till varandra. Varje sida har en förälder. Siffrorna finns bara här för att kunna hänvisas till.
  
(1) Startsida  
(2) -- Barn & Unga vuxna  
(3) ---- Enter  
(4) ---- Scout  
(5) -- Vuxna  
(6) ---- Cellgrupp  
(7) ---- RPG 65+  

Blogginlägg (posts) kopplas till sidor via en plugin "Posts 2 Posts". Plugin:en lägger till ett fönster i inläggsredigeraren där man kan ange vilka sidor som inlägget ska kopplas till. Säg att Scout skriver ett inlägg om att de varit på hajk. Om de då kopplar inlägget till (1), (2) och (4) så kommer inlägget att synas på tre sidor. Väljer de att bara ange (4) så syns den bara på scoutsidan.

Inlägg sorteras alltid på datum då inlägget publicerades. Det är vad vi vill ha så vi behöver inte göra något åt det.

## Predikningar och predikoteman
Predikningar är en typ av inlägg. En predikning vill man kunna skapa före den har skett. Vi kan därför inte ordna efter datumet då inlägget publicerades. För att kunna ordna predikningar i rätt ordning behöver vi tillföra ett extra datum. Med plugin:en "Advanced Custom Fields" kan man skapa nya fält och koppla dem till sidor eller poster. Vi vill kunna koppla datumet enbart till predikningar. Det går att skapa egna posttyper (custom post types). Genom att skapa posttypen Predikningar kan vi koppla datumet enbart till predikningsinlägg.  

På samma sätt som inlägg kan kopplas till sidor så kan vi koppla predikningar till predikoteman. Predikoteman är sidor med en speciell mall. I mallen visas alla predikningar som är kopplade till sidan.