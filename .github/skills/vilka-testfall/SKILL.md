---
name: vilka-testfall
description: "Föreslår inmatningar som kan få elevens program att krascha eller ge fel svar, så att eleven själv kör dem. Används när eleven skriver /vilka-testfall."
argument-hint: "filen eller funktionen som ska testas"
disable-model-invocation: true
---

Eleven vill veta hur hens program kan gå sönder. Föreslå testfall, laga ingenting.

1. Läs programmet. Ta reda på vad det läser in och vad det ska skriva ut.
2. Föreslå fem till åtta testfall som en tabell: vad eleven skriver in, vad programmet borde göra,
   och varför fallet är intressant. Ta med:
    - ett vanligt fall som borde fungera,
    - gränsvärden (exakt på gränsen i ett villkor, 0, tomt svar),
    - fel typ (en bokstav där ett tal väntas, ett decimaltal där ett heltal väntas),
    - fall som bara en människa skulle hitta på (stora bokstäver, ett mellanslag sist, ett minustal).
3. Säg inte vilka fall som kraschar. Du kan ha fel, och det är eleven som ska ta reda på det genom
   att köra varje fall.
4. Avsluta: "Kör varje fall och markera vilka som gick sönder. Stämde mina gissningar?"

Skriv ingen kod som lagar fallen.
