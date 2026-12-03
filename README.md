# Receptenboek

Persoonlijk receptenboek als één HTML-pagina, opgezet zoals het Kelderboek.

- Filters op keuken, gang, ingrediënten (met/zonder), kenmerken en per portie op kcal, eiwit, koolhydraten, vet en bereidingstijd.
- Per recept een schema in Cooking-for-Engineers-vorm: ingrediënten links, bewerkingen naar rechts, samengevoegde cellen waar ingrediënten samenkomen.
- Schermvullende weergave van het schema en export naar A4-PDF (jsPDF).

De recepten staan in de array `RECEPTEN` in `index.html`. Kcal komen van het receptblad; overige voedingswaarden zijn berekend uit de ingrediënten.

De PDF-download gebruikt de `downloads`-capability van Claude-artifacts; buiten claude.ai werkt die knop niet.
