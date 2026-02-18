# Cvičení: Login formulář

1. Založte si nový projekt pomocí Vite nebo pokračujte v projektu z lekce. Zakládáte-li nový projekt, nezapomeňte do něj doinstalovat:
   - React Hook Form
   - Zod
   - Zod Resolvers

   ```bash
   npm install react-hook-form zod @hookform/resolvers
   ```

2. V projektu vytvořte novou komponentu `LoginForm`. Komponenta bude obsahovat jednoduchý přihlašovací formulář, kde uživatel zadá e-mail a heslo. Pokud je při odeslání formuláře vše v pořádku (validace projde bez chyb), data se jen vypíšou do konzole.

3. Vytvořte schéma pro pole ve formuláři:
   - `email` - string, který obsahuje email se všemi náležitostmi. Podívejte se do [dokumentace](https://zod.dev/api#string-formats), zdá *náhodou* Zod nemá speciální variantu stringu, která by dovedla validovat email eutomaticky.
   - `password` - string, minimálně 6 znaků

4. Ze schématu odvoďte typescriptový typ, který použijete pro vytvoření formuláře pomocí React Hook Form.

5. Vytvořte formulář. Nemusíte ho stylovat, jde nám o funkčnost.

6. Zajistěte, aby se pod formulářovými poli vypsaly validační chyby, pokud k nim při odeslání formuláře dojde.

7. Je-li vše vyplněno správně, přihlašovací údaje se při odeslání formuláře vypíšou do konzole.


---

Pokračuj s lektorem na → [Vlastní validační pravidla](vlastni-pravidla.md)