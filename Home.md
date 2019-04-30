# Browser engine

# Oversikt

Dette er en start på på en browsermotor, skrevet fra scratch. Er kun en start, og blir nok mest med det. Browsermotorer er omfattende greier og Microsoft har nå til og med gitt opp sin egen og gått over til Chrome sin browsermotor ("If you can´t beat them, join them" antar jeg). Men dette er FoU for egen del så da kan man lage hva man vil og hvor mye av det man vil.

## FoU mål

Har slitt litt tidligere med å skjønne web layout og alle disse display modusene, CSS, og hvordan browsere fungerer. For mye prøv og feil og ikke nok struktur over det, så bestemte meg for at kunne forsøke lære dette ved å implementere selve algoritmene.

Noe av utfordringen jeg har hatt er at jeg er vant til å gjøre desktop layouts (mere som flex layouts i HTML) mens HTML er ment for layout av hypertext i en lang flyt (ala nettaviser). Singlepage applications uten flex blir fort en del hacks å få til.

## Status
 - delvis HTML og CSS parsere skrevet selv. Disse kan jeg gjenbruke i IDE for syntax highlighting og andre IDE triks.
 - layout støtte for display: inline, block og inline-block.
 - noe basis rendering
 - en del unit tester for layout.
 
## Kompletteringsmål

Om jeg kunne få floats til å fungere og rendre relativt enkle HTML sider som nettaviser så hadde det vært bra. Kanskje støtte for tabeller, table layout algoritme kan gjøres generisk og gjenbrukes utenfor en browser kontekst.

## Design 

Designet er lagd for
 - å kunne laste og vise sider så raskt som overhode mulig.
   - parserne gjør ikke noe kopiering av tekststrenger
   - som kompilatoren, gjøre det mulig med en binær-enkoda modell for mindre minnebruk.
   - ikke bufre rendrede HTML layers, kun bufre rendre-operasjoner siden grafikk-kort burde gjøre tekst og linjerendring så raskt at det ikke er noe nytte i å bufre disse. I stedet bare kjøre renderoperasjoner. Lignende som for X Core hvor vinduer kan ha backingstore (bufring) eller at Exposure events sendes til applikasjonen og applikasjonen utfører tegneoperasjonene som behøvs.
 - lavt minnebruk, binær datamodell muliggjør å enkelt serialisere til disk tabs som ikke vises for øyeblikket, gitt de ikke har noe Javascript timere gående. Ved valg av annen tab leses websida raskt tilbake fra disk. De temporærere filene ville slettes om var fra en gammel versjon av nettleseren (browserversjon lagres i filene).
 
## Forskjell fra Chrome
 
Motoren jeg har påbegynt har et noe mere lagdelt design enn hva jeg kunne lese ut av kildekoden til Chrome. Chrome har render() og lignende som metoder på objektet som representerer HTML elementet.

I designet av denne her motoren ses det mere på som en protokoll mellom HTML og grafikkortet der en har en strikt lagdeling mellom parsing -> layout -> render queue (bufrede tegneoperasjoner) -> operativsystem / displayserver

Chrome sitt design er mere objektorientert, det blir mere switch-case i min kode men gitt at Chrome elementene hadde tilsynelatende oppmot hundre metoder i hver HTML element klasse, så er jeg ikke sikker på om dette er et bedre design. Hvis HTML rendering egentlig er en slags protokoll med lagdeling mens man Chrome legger logikken for alle lagene inn i samme klasse så er det fort at man kaller på funksjonaliteteter fra feil kontekst, f.eks kaller en renderingfunksjon fra layout motoren eller oppdaterer layout fra rendringa. En strikt lagdeling forhindrer dette (så kan det vise seg at det er corner cases hvor slike hacks faktisk er nødvendige)

Motoren jeg jobber med er designet for å gjøre parsing, layout og rendering i ett og same pass etter som HTML-sida lastes ned. Dvs parseren kaller en listener, som i dette tilfelle er layout motoren, som kaller på render-køen for å legge til render-operasjoner (slik som tegne et rektangel eller et bilde). 

Et unntak fra denne lagdelingen er at man må kunne bytte rekkefølge på elementer i render-køen etter hvert som en gjør layout. Et eksempel er om et HTML element har en bakgrunnsfarge men en ikke vet høyden på element før en når end-taggen av element (summen av høyden til alle display:block elmenter i mellom). En kan da ikke rendre elementene i rekkefølgen de leses inn siden en vet høyden på bakgrunnselementet sist, men må altså rendre bakgrunnen til sida først. Dette løses med et isolert hack ved å sette background-render operasjonen inn i render-køa på stedet der man fant start-taggen til elementet, dette gjøres i det man når end-taggen til elementet som definerer bakgrunnsfarge.

Så fort en har nok høyde av pixels til å vise hele vinduet vil en kunne gjøre en flush av render-køa til operativsystemet slik at hele sida tegnes i rask rekkefølge. Her må det likevel tas høyde for om det er noe onload Javascript callbacks som skal kjøres etter at sida har lastet og som gjør endringer i DOMen med innvirkning på hvordan sida rendres.

## Load queue og rendring i ett pass

Ved all parsing vil filer som er linket til og som trenges legges på en loadqueue der man kan laste ned flere filer fra denne i parallell for å redusere tiden det tar å laste en side.

Det er unntak hvor det ikke er så lett å rendre alt i ett pass. Et eksempel er hvor det er en img-tag hvor det ikke er oppgitt høyde/bredde på elementet i img-tagen. Om img tagen har høyde/bredde så kan man bare sette inn et hvitt rektangel der bildet skal være og så rendre så fort bildet er laste via loadqueue (gjerne etter at en har vist resten av websida til brukeren, noe en ofte ser skjer i nettlesere). Mulig løsninger her er
 - bare rendre som bildet ikke har noen bredde og høyde å så gjøre relayout av hele sida så fort bildet er lastet ned. Dette gir et noe dårlig inntrykk til brukeren da sida vil flakke litt i layouten før den vises stabilt.
 - andre løsninga (som jeg har valgt) er at så fort parseren finner noe som mangler for at layout motoren skal beregne sida korrekt, så står den tråden som HTML parseren kjører på og blokker inntil det elementet er lastet ned og fortsetter deretter. Da skjer fortsatt hele parsinga og rendringa av sida i ett pass, men med nødvendig layout-informasjon tilgjengelig.
Et annet tilfelle for dette er ved CSS filer, layout dimensjonene i HTML sida er avhengig av disse og dermed må parseren blokke til en CSS fil er lastet ned om det er en link til en slik i HTML sida.

I begge tilfellene over vil selve nedlasting av fila fortsette uavhengig av om parseren blokker, nedlastingen skjer på en annen tråd som skriver til et minnebuffer parseren leser fra. Dette kan gjøres som en algoritme uten synkronisering, skrivetråden oppdaterer antall bytes i et eget felt i minne og denne er alltid inkrementerende, lesetråden vil da aldri lese mer ut av bufferet enn den gamle verdien. Forutsetter likevel at CPUen flusher oppdaterte verdier til RAM og invaliderer denne i cachen til andre CPU-cores innen rimelig tid.


## Mulige Javascript optimaliseringer

Det kan være en mulig optimalisering å kjøre javascript som skal trigges etter lasting av side allerede før hele HTMLen er lastet ned. Om Javascript koden forsøker å aksesserer elementer i HTML eller CSS DOMene som ikke finnes så vil kjøringen blokkes til sida er lastet ned (og en evt. ser at elementet mangler) eller at elementet blir parset av parseren som en del av inputen. Hvor hensiktsmessig dette er kan en kun finne ut ved å teste på eksisterende sider.

## Layout motor

Layout motoren er implementert som en listener, dvs den har push semantikk, ikke pull semantikk. Dette gjør at den kan eksekveres i parse-passet før hele sida er lastet ned. Koden blir da noe mere komplisert, den har en stack som den benytter for å summere dimensjonene og finne posisjonenen til elementene.

Mye av logikken er separert ut i egne klasser for hver av kombinasjonene av display: taggen. F.eks InlineBlockWithinInline, InlineWithinInline, InlineBlockWithinBlock osv. Uten denne delingen ble det for vanskelig å tenke rundt layout og være sikker på at en har dekt alle tilfellene.

## Render queue

Render-køa er binær-enkoda slik at en om mulig kan sende dette til en annen prosess, dvs kjøre hele parsing og layout prosessen i en operativsystem-prosess og rendringa i en annen. Dette muliggjør en-prosess-per-tab modellen til Chrome. Nå er dette ikke like aktuelt her siden Java er mindre crash-prone enn C++ og det er vanskeligere å starte en ny instans av VMen (AOT kompilator løser dette).
Binær formatet gjør det enkelt å kopiere renderoperasjonene og bufre disse separat, i stedet for å bufre hele layers og ferdigrendrede områder i offscreen grafikkbuffer.
