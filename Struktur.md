Här är ett förslag på hur vi kan använda olika funktioner i Wordpress och vilka plugin:er vi kan installera för att bygga upp webplatsen.

## Vanliga sidor
Vanliga sidor (pages) i Wordpress använder vi för att berätta om olika områden i församlingen. T.ex. predikningar, RPG 65+, Barnrytmik, Cafe m.m. Vi skapar olika mallar (page template) till sidorna för att automatisk kunna presentera information om områdena. T.ex. vilka kommande event som finns för dem eller vilka de senaste inläggen är.

Sidor kopplas samman med att ange vilken förälder de har.  
Startsida  
-- Barn & Unga vuxna  
---- Enter  
---- Scout  
-- Vuxna  
---- Cellgrupp  
---- RPG 65+  

## Inlägg
Inlägg (posts) vill vi kunna koppla till olika sidor. Ett inlägg om att Enter varit på läger vill vi kanske kunna visa på sidorna "Enter", "Barn & Unga vuxna" och även på "Startsidan". Ett inlägg om att det finns nya bandymål i motionshallen kanske vi bara vill visa på sidan "Motionshallen".

Inlägg kan vi koppla till sidor via en plugin som heter ["Posts 2 Posts"](http://scribu.net/wordpress/posts-to-posts). Plugin:en lägger till ett fönster i inläggsredigeraren där man kan ange vilka sidor som inlägget ska kopplas till. Man kan koppla inlägg (posts) till sidor, trots namnet på plugin:en. Med hjälp av lite kod kan man från sidan ta reda på vilka inlägg som är kopplad till den. Inlägen ordnas automatisk av Wordpress med senaste inlägget först. Precis som vi vill.

## Predikotema
Predikoteman innehåller ett antal predikningar, bibelstudium eller t.ex. alpha-undervisningar. Vi behöver kunna ange ett startdatum och slutdatum för ett tema för att kunna ordna dem i förhållande till varandra. Även för att kunna visa vilket tema som pågår just nu. Det går inte att ange flera datum till en sida på något bra sätt. Det finns "custom fields" men de är inte så användarvänliga. Plugin:en ["Advanced Custom Fields"](http://www.advancedcustomfields.com/) gör det mera användarvänligt.

Vi vill kunna särskilja teman från vanliga sidor. Vanliga sidor ska inte kunna ange de två datumen. De ska bara finnas för teman. I Wordpress kan man skapa "Custom post types". Det finns en sida som kan hjälpa oss att kodgenerera dessa. Koden blir bara ca 20 rader så det är inte så avancerat. [Custom post types](http://themergency.com/generators/wordpress-custom-post-types/). "Custom post types" kan vara antingen en sida eller ett inlägg. För teman vill vi att det ska vara en sida eftersom vi du kan koppla en mall till dem.

Hur teman teman ska visas på Tema-sidan har jag inte kommit fram till ännu...

## Predikningar
Predikningar ska innehålla ett datum som anger när predikan ska ske eller har skett. P.s.s. som för teman så använder vi "Advanced Custom Types" och "Custom Post Types" till detta. En predikan är av typen inlägg eftersom vi vill kunna visa predikningar som inlägg på en tema-sida.

Man ska kunna lyssna på inspelade predikningar. Tanken nu är att ljudfilerna ska läggas in och hanteras av Rosette och Cordate men vi kanske löser det med en Wordpress-plugin om det behövs. Hur ljudfilerna ska visas på en predikan-inlägg har jag inte kommit fram till ännu. Kanske att man infogar den med en "Shortcode" (en funktion i Wordpress).
