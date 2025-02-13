Omschrijf in de pipeline voor alle typen assets welke route deze afleggen voor dat deze in de game zitten. Wie is waar verantwoordelijk voor?

Bij Character animaties:

Pietje maakt de models in Maya, en plaatst deze in de art branch Henkie doet het riggen in Maya Frits maakt textures en levert deze aan in de unity map. Per character is er een aarte map waarin alle onderdelen van dit character zitten..

etc...

Voeg eventueel ook screenshots toe

Denk ook aan implementatie van de animaties , bijhorende effecten en scripts

Is er nog een lead artist die controleert of het juist in de game zit??

etc...

- Voor elke userstory waar aan gewerkt wordt, moet een git branch aangemaakt worden.
- Art taken:
  - Als er art klaar is, dan wordt dit eerst gestuurd in het art-feedback kanaal in, dit wordt dan gecheked door Luuk en/of Rida. 
  - Als dit goed is dan wordt het in Unity gezet door de artist zelf. 
  - Hierna worden potentieel verdere dingen, zoals: implementeren van animaties of toevoegen van effects gedaan door een dev als dit nodig is. 
  - Zodra alle to-do's klaar zijn, wordt er een pull requests aangemaakt. 
  - Deze wordt dan gechecked door Sten of er geen merge issues zijn en of het volgens alle afspraken en conventies is gemaakt. 
  - Als dit goed is, dan merged Sten het met de main branch.
- Dev taken:
  - Als er een dev taak klaar is, dan wordt dit eerst getest door een andere dev en als het een belangrijk gameplay element is ook door een artist.
  - Als dit goed is en alle to-do's zijn klaar dan wordt er een pull request gemaakt.
  - Dan wordt de code en conventies nagekeken door een willekurige dev.
  - Zodra de code goedgekeurd is, dan merged Sten het met de main branch