
Konversation geöffnet. 1 Nachricht ungelesen.

Direkt zum Inhalt
Gmail mit Screenreadern verwenden
  Mehr 
1 von 5.093
 
asda 
Posteingang
x 

Jonas Strandqvist
Anhänge13:24 (vor 2 Minuten)
an mich 

Bereich mit Anhängen
	
Hier klicken: Antworten oder Weiterleiten
13,73 GB (91 %) von 15 GB belegt
Verwalten
Nutzungsbedingungen - Datenschutz
Letzte Kontoaktivität vor 0 Minuten
Details


**Angreppssätt:**
* Manuella tester utförda av personer.
* Stress-test (kommer utföras genom att skapa en stor databas innan testning)<br>_(vid ett tidigt stress-test så insågs det att listan gjorde att appen kraschade vid ett visst antal filmer, detta löstes genom en komplett om-design av list-renderingen, vilket verkar ha löst problemet)_<br>

_Tyvärr uteblir automatiska tester för denna applikation, i och med hur komplicerat det är att faktiskt testa nästlade Komponenter. I och med att jag redan slösat ett antal timmar på att försöka lära mig detta, och insett att det kommer ta ytterligare timtal att försöka få till någon funktionalitet alls._
<hr>

### Vad som kommer att testas och varför:

*  **Lägga till film:** I och med att det är en grundpelare i denna applikation.<br>
*  **Ta bort film:** Eftersom man definitivt även vill kunna ta bort något man har lagt till.<br>
*  **Lista filmer:** Då en stor del av appens idé att kunna överblicka sina filmer man har sparat.<br>
*  **Filtrera filmer:** Då man vid en större lista inser att det krävs att man på något vis kan hantera den.<br>
*  **Film detaljer:** Eftersom man ska kunna komma åt mer specifik information man har sparat.<br>
*  **Editera film:** I och med att man även ska kunna uppdatera eller rätta sparad information.<br>
*  **Sök titel:** Då man inte alltid vill lägga till all information manuellt.<br>
*  **Statistik:** Då extrafunktionen är implementerad.<br>
*  **Login och Backup:** Då extrafunktionen är implementerad.
<hr>

### När har funktionalitet testats:
<Table>
<tr>
<th>Test:</th>
<th>Vecka 4</th>
<th>Vecka 5</th>
<th>Vecka 6</th>
<th>Vecka 7</th>
<th>Vecka 8</th>
<th>Vecka 9</th>
<th>Vecka 10</th>
</tr>
<tr>
<td>Lägga till film</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Ta bort film</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Lista filmer</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Filtrera filmer</td>
<td>ej implem.</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Film detaljer</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Editera film</td>
<td>ej implem.</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Sök titel</td>
<td>ej implem.</td>
<td>ej implem.</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Statistik</td>
<td>ej implem.</td>
<td>ej implem.</td>
<td>ej implem.</td>
<td>ej implem.</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Login och Backup</td>
<td>ej implem.</td>
<td>ej implem.</td>
<td>ej implem.</td>
<td>nej</td>
<td>ja</td>
<td>ja</td>
<td>ja</td>
</tr>
<tr>
<td>Stress-Test</td>
<td>ja</td>
<td>nej</td>
<td>nej</td>
<td>nej</td>
<td>ja</td>
<td>nej</td>
<td>nej</td>
</tr>
</Table>
<br>
** I och med att 90% av alla tester är gjorda i samband med programmeringen, så är felaktiga tester inte alltid loggade .<br>
Då jag hittat specifika fel har de blivit lösta omgående.<br><br>
* Efter sista stress-testet har jag inte haft något behov att göra fler, då datahanteringen är oändrad sedan dess.

<hr>

# MoviePocket  -- Manuella tester

## Innan du börjar:
<Table>
<td width="42%">
1. Ladda ner appen här: <a href="https://exp-shell-app-assets.s3-us-west-1.amazonaws.com/android%2F%40lendzin%2Fmoviepocket-b567bd48-64b9-11e8-bdc7-0a580a780606-signed.apk">Nedladdning</a>
<br>
2. Installera APK fil, på android telefon eller i emulator.
<br>
3. Starta appen genom att klicka på ikonen: <center><img src="https://lendzin.se/images/icon.png" width="20%">
<br>
4. Vänta på 'splash-screen'.
<br>
5. Appen ska nu efterlikna bilden:
</td>
<td width="42%"><img src="https://lendzin.se/images/appzerostart.png"></td>
<td></td>
</Table>
<hr>

## Säkerhetsställ 'noll-läge' för 'Lista Filmer':
 <Table>
  <tr> 
    <th width="42%">Uppgift</th>
    <th width="42%">Väntat resultat</th>
<th></th>
  </tr>
<tr>
    <td width="42%">1. Klicka Filter:Search<br>
<br>
    2. Klicka Filter:Genre<br>
<br>
    3. Klicka Filter:Year</td>
<br>
<td width="42%"><img src="https://lendzin.se/images/nomatches.png"></td>
<td>
</tr>
  <tr> 
    <th width="42%">Uppgift</th>
    <th width="42%">Väntat resultat</th>
<th></th>
  </tr>
<tr>
    <td width="42%">4. Klicka Filter:Reset</td>    <td width="42%">Inget resultat</td><td></td>
</tr>
</Table>

<hr>


## Testa 'Add Movie'

### Säkerhetsställ 'noll-läge':
1. Appen ska efterlikna bilderna:
<img src="https://lendzin.se/images/appzerostart.png" width="30%">
<img src="https://lendzin.se/images/addmoviestart.png" width="30%">
<hr>

### Lägga till film:
 <Table>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
  <tr>
    <td>Lämna formuläret tomt, klicka 'Save'</th>
    <td><img src="https://lendzin.se/images/addtitleerror.png"></td> 
    <td>Fyll i alla fält utom 'Title', klicka 'Save'</th>
    <td><img src="https://lendzin.se/images/addtitleerror.png"></td> 
  </tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
  <tr>
    <td>Fyll 'Title' med blanksteg, klicka 'Save' </th>
    <td><img src="https://lendzin.se/images/addtitleerror.png"></td>
    <td>Fyll i formuläret, Klicka 'Clear'</td>
    <td>Formuläret ska vara återställt till nolläge</td> 
  </tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
  <tr>
    <td>Fyll i 'Title' med en titel, klicka 'Save'</th>
    <td><img src="https://lendzin.se/images/moviesaved.png">, och formuläret tomt.</td> 
    <td>Fyll i 'Title' med exakt samma titel igen, klicka 'Save'</th>
    <td><img src="https://lendzin.se/images/titleexist.png"></td> 
 </tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
  <tr>
    <td>Efter att sparat en film (utan poster), klicka 'List Movies'</th>
    <td><img src="https://lendzin.se/images/addedmovie.png"> titeln bör överensstämma med vad som skrevs.</td>
    <td>Klicka på filmen i listan (utan poster), lägg märke till bilden.</th>
    <td><img src="https://lendzin.se/images/noposterdetails.png"></td> 
  </tr>

</Table>

### Ta bort Film
_Krav: att 'Lägg till film' fungerar_<br>
_Start: Normal start, med en eller fler filmer tillagda_

 <Table>
  <tr>
    <th width="42%">Uppgift</th>
    <th width="42%">Väntat resultat</th>
<th></th>
  </tr>
  <tr>
    <td width="42%">Klicka på en av filmerna i listan,<img src="https://lendzin.se/images/movieinlist.png">  använd sedan 'Delete-knappen' längst ner i nästa vy, för att ta bort filmen. <img src="https://lendzin.se/images/deletebutton.png"> 
    <td width="42%"><img src="https://lendzin.se/images/deletedmovie.png"> filmen bör ej längre vara representerad i listan.</td> 
<td>
  </tr>
</Table>
<hr>


### Testa 'Lista Filmer' och 'Filtrera Filmer'
_Krav: att 'Lägg till film' fungerar_

**Innan du börjar**
_Här ska vi lägga till 16 filmer i 4 olika kategorier, men följ stegen över hur du bör lägga till data_
1. Sätt en titel på filmen, för att underlätta felsökning senare bör du sätta titeln på filmerna efter deras egenskaper som du sparar ex: 'Fav Action'/'Seen Action','FavSeen Action' eller liknande. 
2. Lägg till en film i en kategori, ex. Action, Thriller, Comedy, Drama. 
3. I varje kategori du har valt, ska det finnas en 'Favorite', och en med 'Seen', och de resterande två ska vara med båda markeringarna eller helt utan markeringar. 
4. Årtalet bör ändras så att det är samma på alla med bara 'favorite', ex. '2000', med 'Seen' ex. '2004', med Seen och Favorite ex '2019', och helt utan båda, välj då ett framtida datum ex. '2020'. (Detta för att lättare kontrollera dessa när du filtrerar efter år)
5. Lämna 'Length' tom.
6. Lämna 'Description' tom.
7. Lämna 'posterURL' tom.
8. Gå till 'List Movies' 

<hr>
<Table>
<td>Appen bör visa 16 filmer efter tidigare steg:</td width="33%">
<td width="33%"><img src="https://lendzin.se/images/firsthalfallmovies.png"></td>
<td width="33%"><img src="https://lendzin.se/images/secondhalfallmovies.png"></td>
</Table>

<Table>
<td  width="33%"> De andra två listorna bör visa 8 filmer styck</td>
<td width="33%"><img src="https://lendzin.se/images/favlist.png"></td>
<td width="33%"><img src="https://lendzin.se/images/toseelist.png"></td>
</Table>


**Testa Filter:Search:**
 <Table>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Klicka på 'Filter:Search'</td>
<td><img src="https://lendzin.se/images/firsthalfallsearchfilter.png"></td><td  width="25%"><img src="https://lendzin.se/images/secondhalfallsearchfilter.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td width="25%">Klicka på en favorit i listan.</td>
<td ><img src="https://lendzin.se/images/filtersearchall.png"></td>
<td ><img src="https://lendzin.se/images/filtersearchfav.png"></td>
<td ><img src="https://lendzin.se/images/filtersearchtosee.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Klicka på 'Filter:Search'-knappen igen eller Filter:Reset.</td><td>Appen bör åter igen visa 16 / 8 / 8 filmer i vyerna.</td>
</tr>
</Table>

**Filter:Genre:**
 <Table>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Klicka på 'Filter:Genre'</td>
<td><img src="https://lendzin.se/images/filtergenre.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td width="25%">Klicka på något av alternativen.</td>
<td ><img src="https://lendzin.se/images/filtergenreall.png"></td>
<td ><img src="https://lendzin.se/images/filtergenrefav.png"></td>
<td ><img src="https://lendzin.se/images/filtergenretosee.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Klicka på 'Filter:Genre'-knappen igen eller Filter:Reset.</td><td>Appen bör åter igen visa 16 / 8 / 8 filmer i vyerna.</td>
</tr>
</Table>

**Filter:Year:**
 <Table>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Klicka på 'Filter:Year'</td>
<td><img src="https://lendzin.se/images/filteryear.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td width="25%">Klicka på något av alternativen.</td>
<td ><img src="https://lendzin.se/images/filteryearall.png"></td>
<td ><img src="https://lendzin.se/images/filteryearfav.png"></td>
<td ><img src="https://lendzin.se/images/filteryeartoosee.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Klicka på 'Filter:Year'-knappen igen eller Filter:Reset.</td><td>Appen bör åter igen visa 16 / 8 / 8 filmer i vyerna.</td>
</tr>
</Table>

<hr>

### Testa 'Search Title-funktionen' i 'Lägga till film', Movie Details och Edit Movie:
**Innan du börjar**
_Krav: att 'Lägga till film' fungerar, 'Filter:Search' fungerar, 'Lista Filmer' fungerar.
Start: 'Add Movie'-sidan.

 <Table>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Skriv in film-namn och klicka på: <img src="https://lendzin.se/images/searchtitle.png"></td>
<td><img src="https://lendzin.se/images/searchtitlelist.png"></td>
<td>Klicka på filmen som hittades i listan.</td>
<td><img src="https://lendzin.se/images/addspecificmovie.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Spara filmen, gå sedan till 'List Movies' och gör en 'Filter:Search' efter filmen.</td>
<td><img src="https://lendzin.se/images/specificsearch.png"></td>
<td>Välj filmen som filtrerats ut.</td>
<td><img src="https://lendzin.se/images/specificfind.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Klicka på filmen som filtrerats ut.</td>
<td><img src="https://lendzin.se/images/detailscreen.png"></td>
<td>Gå vidare med 'Edit' knappen längst ner till vänster.</td>
<td><img src="https://lendzin.se/images/editdetails.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Ändra informationen för filmen.</td>
<td><img src="https://lendzin.se/images/changededit.png"></td>
<td>Spara den editerade filmen</td>
<td><img src="https://lendzin.se/images/filmgone.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Stäng av aktiverat filter, och filtrera efter nysparade titeln</td>
<td><img src="https://lendzin.se/images/searchend.png"></td>
<td>Välj filmen i filtret, klicka sedan filmen i listan</td>
<td><img src="https://lendzin.se/images/enddetails.png"></td>
</tr>


</Table>

<hr>

### Statistik
<Table>
  <tr>
    <th width="42%">Uppgift</th>
    <th width="42%">Väntat resultat</th>
<th></th>
  </tr>
<tr>
<td>Efter alla tidigare test, gå till statistik-sidan</td>
<td><img src="https://lendzin.se/images/statistics.png"></td>
</tr>
</Table>

<hr>

### Login och Backup
 <Table>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Börja på login-skärmen och klicka på 'Log in with google'</td>
<td><img src="https://lendzin.se/images/googlelogin.png"></td>
<td>Använd tillbakafunktionen på din enhet.</td>
<td><img src="https://lendzin.se/images/cancellogin.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Tryck login igen och sedan välj eller skapa/ange en användare.</td>
<td><img src="https://lendzin.se/images/userloggedin.png"></td>
<td>Klicka på 'Save Data'</td>
<td><img src="https://lendzin.se/images/overwriteserver.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>

<td>Klicka på 'Overwrite'.</td>
<td><img src="https://lendzin.se/images/backupsaved.png"></td>
<td>Gå till: <a href="https://lendzin.se/">lendzin.se</a></td>
<td>En av användarna borde nu ha en identisk lista som dig.</td>

</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Stäng av uppkopplingen på din enhet (ex. via flightmode), försök sedan använda 'Save Data' med 'Overwrite' igen.</td>
<td><img src="https://lendzin.se/images/failedsave.png"></td>
<td>Avinstallera appen, Installera om appen, Kontrollera nollställning</td>
<td>Appen ska vara nollställd.</td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Logga in igen med samma konto, stäng åter igen av uppkopplingen, använd sedan 'Retrieve Data'.</td>
<td><img src="https://lendzin.se/images/overwritedevice.png"></td>
<td>Klicka 'Overwrite'</td>
<td><img src="https://lendzin.se/images/failedretrieve.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Klicka 'Retrieve Data', tryck sedan cancel.</td>
<td><img src="https://lendzin.se/images/cancelretrieve.png"></td>
<td>Klicka 'Save Data', tryck sedan cancel.</td>
<td><img src="https://lendzin.se/images/cancelsave.png"></td>
</tr>
  <tr>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
    <th width="25%">Uppgift</th>
    <th width="25%">Väntat resultat</th>
  </tr>
<tr>
<td>Med uppkoppling på klicka 'Retrieve Data' med 'Overwrite'</td>
<td><img src="https://lendzin.se/images/retrievedbackup.png"></td>
<td>Kolla statusen på appen</td>
<td>Appen bör åter igen inneha alla filmer som tidigare sparats innan avinstallation.</td>
</tr>

</Table>
text.txt
text.txt wird angezeigt.