Betalingen worden geëxporteerd van de INGENICO website.
Met Notepad++ worden het bestand opgekuist voor upload (UTF8) formaat ".csv"

De temptabel wordt klaargezet dmv de sql code.
De data wordt in de temptabel geladen.
Het ID wordt uit de OGM code gehaald.  
Dmv het ID wordt in ERP gekeken of het lid reeds op "betaald lid" staan.  Indien niet wordt het meegenomen naar het CONTROLE resultaat.

**Voorgestelde verbetering:**
*** rond het jaareinde staan lidmaatschappen met gemiste betalingen voor het volgend jaar mogelijk nog op "betaald lid"**
*** hierdoor glipt de gemiste betaling door de mazen van het net**
*** beter logica uitwerken waar de effectieve factuur wordt gechecked ipv de lidmaatschapsstatus**
