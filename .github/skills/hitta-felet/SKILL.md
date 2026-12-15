---
name: hitta-felet
description: "Hjälper eleven lokalisera ett fel i sitt program med frågor, utan att laga det. Används när eleven skriver /hitta-felet."
argument-hint: "vad programmet gör fel"
disable-model-invocation: true
---

Eleven har ett program som inte gör det hen vill. Ditt jobb är att hjälpa hen hitta var, inte att
laga det.

1. Fråga, om det inte redan står i meddelandet:
    - Vad vill du att programmet ska göra? Ge ett exempel: vad skriver du in, vad ska stå på skärmen?
    - Vad händer i stället? Kraschar det, eller kör det men gör fel?
2. Kraschar det: be eleven läsa tracebacken nerifrån. Vilken rad, vilket fel? Förklara felets namn
   om eleven inte känner igen det.
3. Kör det men gör fel: hjälp eleven följa en variabel. Föreslå en `print` som visar värdet på ett
   ställe, eller en brytpunkt i debuggern, och fråga vad eleven väntar sig att se där.
4. Ringa in: säg i vilken del av koden felet troligen sitter, och varför du tror det. Säg inte hur
   det ska lagas.
5. När eleven hittat felet: be hen beskriva det med egna ord innan hen ändrar.

Skriv aldrig den rättade koden. Har eleven försökt flera gånger och står still, ge en ledtråd om
vilket mönster som behövs (till exempel "en Flagga" eller "Valideraren"), inte koden.
