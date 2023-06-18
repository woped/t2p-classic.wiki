Beim Anfragen wird bei einem Fehler eine Rückgabe erstellt diese enthält folgende Elemente:
- Statuscode (todo: Enum)
  - bspw. HTTP-Code 400
- Rückgabetext (Body-Information der Response)
  - bspw. "Der Zeichen # im Kontext [...]kument #10 dieser [...] an der Position 86 ist nicht zulässig."
Der Rückgabetext enthält Informationen, welche in der UI angezeigt werden können.
Dieser Text soll dem Anwender helfen seine Anfrage anzupassen und folgend erfolgreich Absenden zu können.