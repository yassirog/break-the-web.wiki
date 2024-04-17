## Doel
Het doel van deze Performance test is uitvogelen wat het voor impact heeft op door mij uitgekozen sites.

De onderstaande features ga ik behandelen:

*  Performance test & Internet snelheid
*  Afbeeldingen
*  Custom fonts/icon fonts
*  Kleur & kleurenblindheid
*  Muis/Trackpad
*  JavaScript (volledig)
*  Content/Ad blockers

De website die ik hiervoor heb uitgekozen is: [Puma Website](https://eu.puma.com/nl/nl/home)

## Performance Test
Als allereerst hebben we de performance test, de website heeft zeer slecht gescoord.
De puma website heeft een score van maar 28 van de 100.

![image](https://github.com/yassirog/break-the-web/assets/144006281/3bec5b89-f55a-4aba-b004-474b3f0c3c81)

Daarnaast kunnen we ook zien hoeveel er per onderdeel is gescoord.

![image](https://github.com/yassirog/break-the-web/assets/144006281/f741e2be-eed7-404e-a511-f7c63afbb0ad)

Er zijn 2 onderdelen die zo slecht zijn gescoord. Dat zijn de volgende onderdelen:
* SI ( Speed Index ) 
![image](https://github.com/yassirog/break-the-web/assets/144006281/292f302a-734e-40af-8825-ab70d401e9d4)

* TBT ( Total Block Time ) 
![image](https://github.com/yassirog/break-the-web/assets/144006281/b74291a0-5e18-4f84-8c12-7364a273ef02)

Deze 2 waren zo slecht, dat ze beiden 0 punten hebben opgeleverd aan de performance test.

## Afbeeldingen
Nadat ik de performance test heb afegrond had ik een nieuwe extensie gedownload namelijk de, web developer extension op google chrome. Hierdoor kon ik afbeeldingen testen. 
Ik heb als eerst de afbeeldingen uitgezet en hier beneden zie je de resultaat:

![image](https://github.com/yassirog/break-the-web/assets/144006281/8b80e1c6-b97e-477a-a0c7-0a8af1aa8b4e)

Ik heb de afbeeldingen uitgezet en nu zie je eigenlijk dat de HTML nu elkaar overlapt.

Om dit de voorkomen konden ze misschien een container maken waarin de images komen, zodat wanneer de images niet visible zijn de HTML niet overlapt.

## JavaScript
Ik was klaar met de afbeeldingen te testen toen ben ik over gegaan naar de JavaScript. Als ik de JavaScript uitschakel valt eigenlijk heel de content weg. Ik zal hieronder 2 foto's erin zetten zodat je beter ziet wat er gebeurd.

JavaScript aan:
![image](https://github.com/yassirog/break-the-web/assets/144006281/18b57d7f-a33c-4c90-adeb-b26b4fe33315)

JavaScript uit:
![image](https://github.com/yassirog/break-the-web/assets/144006281/b46893cd-f8db-4de4-9b62-2ad9b5614467)

Eigenlijk is dit een goede voorbeeld waarom Progressive Enhancement erg belangrijk is. Een fix hiervoor is, is om hun HTML zelf te laden en niet de HTML in te laden met JS.

## Custom fonts
Ik heb tot slot ook custom fonts getest, hiervoor heb ik de Firefox browser gebruikt en daar getest of het werkte. In Firefox heb je namelijk een instelling om custom fonts uit te zetten dit heb ik toegepast en dus getest. 

![image](https://github.com/yassirog/break-the-web/assets/144006281/6e9508ce-ceb3-4dbb-a051-f6e390144956)

Hier kwam uit dat Puma een font gebruikt die mijn laptop gewoon ondersteunt, dit betekent echter niet dat als andere gebruikers met andere apparaten dezelfde resultaat zullen krijgen.

