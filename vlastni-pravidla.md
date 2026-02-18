# Vlastní validační pravidla

Pokud chceme validovat hodnotu a Zod nemá patřičnou validační funkci, nezbývá nám, než si vytvořit vlastní pravidlo. Způsobů je několik.

## Regulární výraz

Regulární výrazy jsou speciální konstrukce, které nám umí ověřit, zda řetězec odpovídá určitému formátu. To se může hodit ve chvíli, kdy chceme, aby byl obsah pole ve formuláři v nějakém konkrétním tvaru/formátu, např. telefonní číslo nebo číslo kreditní karty.

Zod má funkci `.regex()`, pomocí které si můžeme tvar vstupu vynutit, tj. při nedodržení formátu nastane validační chyba.

Chceme-li např. telefonní číslo vždy ve tvaru trojčíslic oddělených mezerou, mohli bychom použít:

```tsx
const schema = z.object({
  phone: z
    .string()
    .trim()
    .regex(/^\d{3} \d{3} \d{3}$/, 'Telefon musí být ve formátu 123 456 789'),
  // …další vlastnosti objektu
});
```

Jak se tvoří regulární výrazy není předmětem lekce, podívat se můžete třeba na [JavaScript.info](https://javascript.info/regular-expressions).

Obvykle se dnes stačí zeptat ChatuGPT, jak má vypadat regulární výraz pro "kreditní kartu, kde jsou skupiy čísel oddělené pomlčkou" nebo cokoliv jiného zrovna potřebujete.


## Úplně vlastní validační funkce

Při definování schématu můžeme nadefinovat i vlastnost `refine`, kam lza napsat vlastní validační funkce. Funkce dostane validovanou hodnotu a pokud vrátí `true`, tvrdíme, že je hodnota v pořádku. Pokud vrátí `false`, tvrdíme, že hodnota validací neprošla.

Jako druhý parametr můžeme do `refine` poslat objekt, který obsahuje naši vlastní chybovou hlášku, pokud validace neprojde.

```tsx
const schema = z.object({
  secret: z
    .string()
    .trim()
    .refine((val) => val.length > 8, { error: 'Moc krátké' })
    .refine((val) => val === val.toLowerCase(), { error: 'Musí být malými písmeny' }),
  // …další vlastnosti objektu
});
```

## Transformace

Příklad výše s formátem telefonního čísla je fajn, ale třeba konkrétně u telefonního čísla byste takovou věc uživatelům neměli dělat. Je k vzteku, když po vás formulář vyžaduje konkrétní formát - často například právě u telefonních čísel nebo kreditních karet.

Nejlepší by bylo, kdybychom nechali uživatele zadat vstup jakkoliv, z něho pak odstranili mezery, pomlčky, případně další znaky, a pak jen zkontrolovali, jestli máme příslušný počet číslic.

K tomu můžeme ještě před validací použít transformaci:

```tsx
const schema = z.object({
  phone: z
    .string()
    .trim()
    .transform((s) => s.replace(/[ -]+/g, ''))
    .regex(/^\d{9}$/, 'Telefon musí mít 9 číslic'),
  // …další vlastnosti objektu
});
```

## Validace

V jednom z příkladů výše jsme si ukazovali, jak můžeme k vlastnosti objektu (tj. k poli ve formuláři) přidat vlastní validační funkci pomocí `refine`. Co kdybychom ale například potřebovali zjistit, zda jsou dvě pole ve formuláři stejná (často u hesla a zopakovaného hesla).

Opět použijeme `refine`, ale ne na jednotlivém poli, ale na celém objektu.


```tsx
const schema = z
  .object({
    password: z.string().min(8),
    confirmPassword: z.string(),
  })
  .refine((data) => data.password === data.confirmPassword, {
    message: "Hesla se neshodují",
    path: ["confirmPassword"],
  });
```

---

Pokračuj samostatně na → [Cvičení 2: Registrační formulář](cviceni-2-registrace.md)