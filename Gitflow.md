Hoe werken jullie met git? Wat voor conventions houden jullie aan voor naamgeving van commits en branches? Waar maken jullie branches voor en wanneer worden deze weer gemerged? Waar staat de final version? en wat doen jullie als er een conflict is? Wie is waar verantwoordelijk voor? Werken jullie misschien met pull requests? Wie keurt deze goed? Welke assets worden gecommit? en wat houden jullie buiten je repo? Hoe gaan jullie om met grote files?

etc...

# Gitflow

## commit conventions
Commit format:
```<type>[scope]: <subject>```

Dev Voorbeeld:
```feature[TradeUI]: Updates the trade UI when currency changes```

Art Voorbeeld:
```model[NPCMesh]: Adds the goblin customer model```

Type: dit is de type verandering of toevoeging die je gamaakt hebt, kies er atlijd eentje uit uit deze lijst:

Scope: dit gaat over wat je hebt toegevoegd of veranderd, dit is eigenlijk bijna altijd ook de naam van je branch.

Subject: dit is de uitleg van wat je specfiek gedaan hebt. Dit moet altijd in de tegenwoordige tijd staan. Schrijf hier wat de commit doet, dus NIET wat JIJ hebt gedaan.