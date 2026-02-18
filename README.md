# Lekce 11: Validace formulářů

Přímo navážeme na minulou lekci, kde jsme si ukázali, jak vytvářet formuláře pomocí knihovny React Hook Form. Ta má přímo v sobě zabudovanou i jednoduchou validaci formulářových polí.

Jen pro připomenutí, vypadalo to nějak takto:

```tsx
<input {...register('firstName', {
  required: 'Jméno je povinné' }
)} />

<input {...register('lastName', {
  required: 'Příjmení je povinné',
  minLength: {
    value: 4,
    message: 'Přijmení musí mít minimálně 4 znaky',
  },
})} />
```

Pravidla pro validaci jsme definovali přímo u jednotlivých formulářových polí. To je ale často nepraktické a komplikované.

## Validační knihovna Zod

Zod je knihovna pro validaci a parsování dat v JavaScriptu/TypeScriptu. Data nejprve popíšeme pomocí schématu (*schema*), což je např. objekt s vlastnostmi. Zod pak umí ověřit, že vstupní hodnota opravdu odpovídá očekávanému tvaru.

**Výhody v praxi:**
- Jeden zdroj pravdy pro validační pravidla i pro typy.
- Typy se odvodí ze schématu: z jednoho schématu dostaneme i TypeScript typ (`z.infer<...>`), takže se validace a typy nerozejdou.
- Bezpečné zpracování "neznámých" dat: typicky data z API, formulářů, URL parametrů, localStorage apod. Zod buď potvrdí, že jsou data ve správném formátu nebo vrátí chyby. **Zod tedy není jenom pro validaci formulářů**, ale jakýchkoliv dat.
- Pokročilé validace: podmínky mezi poli, transformace, “coerce” (např. převod string → number) a přehledné chybové hlášky.

→ [Dokumentace ke knihovně Zod](https://zod.dev/)

## Instalace

```bash
npm install zod
```

## Definování schématu

Jako první si musíme vytvořit schéma. To může být extrémně jednoduché. Pokud například potřebujeme ověřit, že daný vstup je string, naše schéma může vypadat takto:

```tsx
import * as z from "zod";

const schema = z.string()
```

K ověření hodnoty použijeme metodu `parse`.

```tsx
const jmeno = schema.parse('Alena')
```

Je-li vstup validní, Zod vrátí silně typovanou kopii hodnoty.

Pokud vstup není validní, Zod vyhodí `ZodError` chybu, která obsahuje podrobné informace o vlidačních problémech.

```tsx
try {
  schema.parse(5)
} catch(error) {
  if (error instance of z.ZodError) {
    console.log(error.issues)
  }
}
```

## Schéma pro objekty

My obvykle potřebujeme validovat složitější datové typy jako jsou např. objekty.

```tsx
import * as z from "zod";

const UserSchema = z.object({
  firstName: z.string(),
  lastName: z.string(),
  age: z.number(),
});

console.log(
  UserSchema.parse({
    firstName: 'Alena',
    lastName: 'Nováková',
    age: 27,
  })
)
```

Podrobný popis, jaké typy dává Zod k dispozici, najdete v [dokumentaci ke schématům](https://zod.dev/api).

## Zod a React Hook Form

Zod lze použít jako validační knihovnu samostatně, my ho ale propojíme s React Hook Form, což nám přinese spoustu výhod.

K tomu budeme potřebovat tzv. *resolver*, který slouží jako most mezi React Hook Form a Zodem. Resolvery jsou součástí React Hook Form, ale instalují se samostatně:

```bash
npm install @hookform/resolvers
```

## Vytvoření schématu a odvození typu

Naše Zod schéma bude *zdroj pravdy*, ze kterého odvodíme typescriptový typ potřebný pro React Hook Form.

```tsx
import { useForm } from "react-hook-form";
import { z } from "zod";
import { zodResolver } from "@hookform/resolvers/zod";

// Zod schéma
const schema = z.object({
  firstName: z
    .string()
    .min(1, 'Jméno je povinné'),
  lastName: z
    .string()
    .min(4, 'Přijmení musí mít alespoň 4 znaky'),
  age: z
    .number()
    .int('Věk musí být celé číslo')
    .min(18, 'Musí ti být alespoň 18'),
});

// Ze Zod schématu odvodíme typescriptový typ
type FormValues = z.infer<typeof schema>;
```

Komponenta s formulářem vytvořeným pomocí React Hook Form pak bude vypadat následovně. Všimněte si hlavně vlastnosti `resolver` uvnitř volání `useForm`.

```tsx
import { useForm, SubmitHandler } from "react-hook-form"

// zde kód pro definici schématu a odvození typu, viz výše
// ...

const Form = () => {

  const {
    register,
    handleSubmit,
    watch,
    formState: {errors},
  } = useForm<Inputs>({
    resolver: zodResolver(schema),
    defaultValues: {
      firstName: 'Alena',
      lastName: 'Nováková',
      age: 27,
    },
    mode: 'onBlur',
  })

  const onSubmit: SubmitHandler<Inputs> = (data) => {
    console.log(data)
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
         placeholder="Jméno"
         {...register('firstName')}
      />
      {errors.firstName && <p>{errors.firstName.message}</p>}

      <input
        placeholder="Příjmení"
        {...register('lastName')}
      />
      {errors.lastName && <p>{errors.lastName.message}</p>}

      <input
        placeholder="Věk"
        type="number"
        {...register('age', {valueAsNumber: true})}
      />
      {errors.age && <p>{errors.age.message}</p>}

      <button type="submit">Odeslat</button>
    </form>
  );
}
```

A máme relativně jednoduše vytvořený formulář, ze kterého dostáváme silně typované hodnoty, automaticky se provádí jeho validace a vypisují se případné chyby.

## Jednoduché transformace hodnot

Možná jste si výše všimli, že *povinné pole* řešíme v Zodu jako `string().min(1)`, text o délce alespoň jeden znak.

Co když někdo do pole napíše jednu nebo několik mezer? Splní se tím povinnost délky minimálně jednoho znaku, ale správné jméno nebo příjmení to asi nebude.

Zod nabízí [jednoduché transformační funkce](https://zod.dev/api#strings). Jedna z nich je např. i `.trim()`, pomocí které můžeme odstranit mezery na začátku nebo na konci textového řetězce.

Naše schéma můžeme upravit takto:

```tsx
const schema = z.object({
  firstName: z
    .string()
    .trim()  // <---
    .min(1, 'Jméno je povinné'),
  lastName: z
    .string()
    .trim()  // <---
    .min(4, 'Přijmení musí mít alespoň 4 znaky'),
  age: z
    .number()
    .int('Věk musí být celé číslo')
    .min(18, 'Musí ti být alespoň 18'),
});
```

---

Pokračuj samostatně na → [Cvičení 1: Login formulář](cviceni-1-login.md)