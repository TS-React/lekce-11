# Cvičení: Registrační formulář

1. Zkopíruj si komponentu Login z předchozího cvičení a přejmenuj ji na `Register`.

2. Přidej do formuláře:
   - `firstName` - křestní jméno, povinné
   - `surname` - příjmení, povinné
   - `age` - věk, číslo
   - `phone` - telefon, ve formátu `+420 123 456` (zeptej se ChatuGPT na regulární výraz)
   - `confirmPassword` - heslo znovu, musí být stejné jako pole `password`, které už ve formuláři máme

3. Nastav správně validační pravidla.

4. Po odeslání formuláře vypiš data do konzole, pokud je vše v pořádku, jinak zobraz u polí validační chyby.
