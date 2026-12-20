# Voedingswaarden (schema.org `nutrition`): alleen overnemen uit de bron

## Wanneer
- Alleen als de bron voedingswaarden of calorieën noemt (op de pagina, in de metadata, of op de foto).
- Zelf schatten, berekenen of opzoeken mag NIET. Geen waarden in de bron: `nutrition` weglaten.

## Formaat
Top-level object met alleen de waarden die de bron noemt, als getal met eenheid:

```json
"nutrition": {
  "@type": "NutritionInformation",
  "calories": "452.7 kcal",
  "fatContent": "38.6 g",
  "saturatedFatContent": "24.1 g",
  "carbohydrateContent": "23.9 g",
  "sugarContent": "23.8 g",
  "fiberContent": "0 g",
  "proteinContent": "4.4 g",
  "sodiumContent": "46.7 mg"
}
```

- Ook toegestaan: `cholesterolContent` (mg), `transFatContent` (g), `unsaturatedFatContent` (g).
- `calories` is altijd in kcal. Noemt de bron kJ en kcal: neem kcal.
- `sodiumContent` is natrium, niet zout. Noemt de bron alleen zout: veld weglaten.
- Gebruik een punt als decimaalteken (`452.7`, niet `452,7`).

## Per portie (BELANGRIJK)
- Mealie toont de waarden als "per portie". Neem daarom de waarden per portie (of per stuk).
- Geeft de bron alleen waarden per 100 g of voor het hele gerecht: `nutrition` weglaten.
