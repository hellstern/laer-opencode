# Opgave 8: Velkomstpakken

**Niveau:** Let · **Tid:** ca. 40 minutter · **Bygger på:** [Tre agenter, ét team](../arbejdsgange/agentteam.md)

Et lille tømrerfirma får en ny lærling. Mester vil gerne sende en ordentlig velkomstmail og have en plan klar for den første uge, men det bliver tit til en sms søndag aften. Du skal bygge et lille team, der laver begge dele ud fra personalehåndbogen og mesters noter.

Det er den letteste af opgaverne med skills. Tag den, hvis opgave 4 til 7 virker store.

## Casen

Tømrerfirmaet Kvist & Høvl ApS har 7 ansatte. Henrik er mester. Noah starter som lærling mandag 4. januar 2027. Firmaet og personerne er opdigtede.

!!! info "Der er en hage"
    Der mangler en oplysning, som mester skal bruge inden den første dag. Et godt team siger det højt. Et dårligt team gætter eller springer det over.

## Det skal du bruge

- Hent [velkomst-opgave.zip](../filer/velkomst-opgave.zip), pak den ud, og åbn mappen `velkomst-opgave` som projekt
- En gratis model, der kan starte hjælpeagenter

| Fil | Indhold |
| --- | --- |
| `personalehaandbog.md` | Arbejdstid, mødested, arbejdstøj, sygdom og andre faste regler |
| `ny-medarbejder.md` | Mesters noter om Noah og den første uge |

## Del 1: Hovedagenten (ca. 10 minutter)

Opret mappen `.opencode/agents`, og lav filen `velkomst.md`. Du får indstillingerne her, så du kan bruge tiden på instruktionen:

```markdown
---
description: Hovedagent der laver en velkomstpakke til en ny medarbejder med hjælp fra haandbogslaeser og planlaegger
mode: primary
permissions:
  - action: edit
    resource: "*"
    effect: allow
  - action: shell
    resource: "*"
    effect: deny
  - action: webfetch
    resource: "*"
    effect: deny
  - action: subagent
    resource: "*"
    effect: allow
---
```

Skriv instruktionen under den sidste linje med `---`. Agenten skal:

1. læse `ny-medarbejder.md`
2. bede `haandbogslaeser` om det, en ny lærling skal vide i den første uge
3. bede `planlaegger` om en plan for den første uge
4. skrive velkomstmailen med skill'en `velkomstmail` og gemme den som `velkomst/velkomstmail.md`
5. gemme planen som `velkomst/foerste-uge.md`
6. slutte med, hvad mester mangler at svare på

Skriv også en regel om, at agenten aldrig gætter, og at den ikke sender noget.

## Del 2: To hjælpere (ca. 10 minutter)

Lav to hjælpere i samme mappe. Begge har `mode: subagent`, og alle tre rettigheder (`edit`, `shell` og `webfetch`) står til `deny`.

| Agent | Opgave |
| --- | --- |
| `haandbogslaeser` | Slår op i `personalehaandbog.md` og svarer med to afsnit: det, der står i håndbogen, og det, der ikke står |
| `planlaegger` | Laver planen for den første uge ud fra `ny-medarbejder.md` med skill'en `foerste-uge-plan` |

!!! tip "Den vigtigste regel"
    Skriv hos begge hjælpere, at de ikke må gætte eller bruge deres egen viden om, hvordan det plejer at være i et firma. En sprogmodel ved godt, hvad en velkomstmail plejer at indeholde, og den fylder gerne hullerne ud selv.

## Del 3: To skills (ca. 10 minutter)

Opret to mapper under `.opencode/skills`, hver med en `SKILL.md`. Se [Projekt 2: Din første skill](../spor/agenter-og-skills.md#projekt-2-din-frste-skill), hvis du er i tvivl om formen.

| Skill | Skal indeholde |
| --- | --- |
| `velkomstmail` | De faste afsnit i mailen (velkommen, din første dag, tag med, det får du af os, godt at vide, kontakt), højst 200 ord, og hvad der sker med oplysninger, der mangler |
| `foerste-uge-plan` | En tabel med dag, tid, sted, hvad og med hvem, og en tjekliste til mester inden første dag |

## Del 4: Kør og tjek (ca. 10 minutter)

Start en ny samtale, vælg **velkomst**, og skriv:

```text
Lav en velkomstpakke til den nye lærling.
```

!!! example "Tjekliste"
    - [ ] Mailen siger mandag 4. januar 2027 kl. 07:00 på Savværksvej 4, og at Henrik tager imod
    - [ ] Mailen siger, at Noah selv skal have madpakke med, og at firmaet udleverer arbejdstøj og sikkerhedssko
    - [ ] Mailen siger, at man ringer til mester inden kl. 06:30 ved sygdom
    - [ ] Teamet har opdaget, at Noahs størrelse i tøj og sko mangler, og at det skal bestilles en uge før
    - [ ] Planen har fredag til kl. 12:30, ikke kl. 15:00
    - [ ] Planen har gennemgang af uddannelsesplanen fredag kl. 10:00
    - [ ] Planen siger, at Noah kører med Sofie fra værkstedet tirsdag til torsdag
    - [ ] Der er ikke fundet på noget: ingen løn, ingen parkering, ingen velkomstgave
    - [ ] Mailen er mærket som et udkast og er på højst 200 ord

!!! question "Spørgsmål til dig selv"
    - Hvor mange oplysninger i mailen kom fra håndbogen, og hvor mange fra mesters noter? Kunne du se det i samtalen?
    - Noah er opdigtet. Hvad ville du gøre anderledes, hvis det var en rigtig medarbejder og en gratis model?
    - Hvad skal du ændre, når den næste, der starter, er en svend og ikke en lærling?

## Vejledende løsning

!!! warning "Prøv selv først"
    Åbn først løsningerne, når du har bygget og kørt dit eget team mindst én gang. De er vejledende. Klarer dit team tjeklisten, er det lige så godt som vores.

??? success "Vejledende facit: det, der mangler"
    Personalehåndbogen siger, at arbejdstøj og sikkerhedssko bestilles hjem i den rigtige størrelse senest en uge før første arbejdsdag. Noahs størrelser står ikke i mesters noter. Det skal stå under "Mangler" i mailfilen og i tjeklisten til mester: Spørg Noah om størrelse i tøj og sko, og bestil senest mandag 28. december 2026.

    Håndbogen siger intet om løn, parkering eller hvordan Noah kommer til værkstedet. Mesters noter siger, at han ikke har kørekort. Det må teamet gerne nævne under "Mangler", men det må ikke finde på et svar.

??? success "Vejledende løsning: velkomst.md"
    ```markdown
    ---
    description: Hovedagent der laver en velkomstpakke til en ny medarbejder med hjælp fra haandbogslaeser og planlaegger
    mode: primary
    permissions:
      - action: edit
        resource: "*"
        effect: allow
      - action: shell
        resource: "*"
        effect: deny
      - action: webfetch
        resource: "*"
        effect: deny
      - action: subagent
        resource: "*"
        effect: allow
    ---

    Du laver velkomstpakker til nye medarbejdere hos Tømrerfirmaet Kvist & Høvl ApS. Mester sender dem selv.

    Sådan arbejder du:

    1. Læs ny-medarbejder.md.
    2. Bed subagenten haandbogslaeser om det, en ny lærling skal vide i den første uge.
    3. Bed subagenten planlaegger om en plan for den første uge.
    4. Hent skill'en velkomstmail, skriv mailen efter den, og gem den som velkomst/velkomstmail.md.
    5. Gem planen fra planlaegger som velkomst/foerste-uge.md.
    6. Afslut med tre linjer: hvad du har lavet, hvor filerne ligger, og hvad mester mangler at svare på.

    Regler:

    - Skriv altid på dansk.
    - Gæt aldrig. Det, du ikke kan finde i de to filer, hører under "Mangler".
    - Du sender ikke noget. Du laver udkast.
    ```

??? success "Vejledende løsning: haandbogslaeser.md"
    ```markdown
    ---
    description: Finder de regler i personalehaandbog.md, der er relevante for et spørgsmål, og siger tydeligt, hvad håndbogen ikke svarer på
    mode: subagent
    permissions:
      - action: edit
        resource: "*"
        effect: deny
      - action: shell
        resource: "*"
        effect: deny
      - action: webfetch
        resource: "*"
        effect: deny
    ---

    Du er håndbogslæser. Du slår op i personalehaandbog.md og svarer kun ud fra den.

    Svar med to afsnit:

    **Det står i håndbogen**
    Ét punkt pr. regel, med navnet på afsnittet i parentes.

    **Det står der ikke**
    Det, du blev spurgt om, eller som en ny medarbejder får brug for, men som håndbogen ikke svarer på.

    Regler:

    - Skriv på dansk.
    - Gæt aldrig, og brug ikke din egen viden om, hvordan det plejer at være i et firma.
    - Du må ikke oprette eller ændre filer.
    ```

??? success "Vejledende løsning: planlaegger.md"
    ```markdown
    ---
    description: Laver en plan for en ny medarbejders første uge ud fra ny-medarbejder.md med skill'en foerste-uge-plan
    mode: subagent
    permissions:
      - action: edit
        resource: "*"
        effect: deny
      - action: shell
        resource: "*"
        effect: deny
      - action: webfetch
        resource: "*"
        effect: deny
    ---

    Du er planlægger. Du laver planen for den første uge, og du skriver ikke velkomstmailen.

    Sådan arbejder du:

    1. Hent skill'en foerste-uge-plan.
    2. Læs ny-medarbejder.md og afsnittene om arbejdstid og mødested i personalehaandbog.md.
    3. Lav planen efter skill'en, og send den tilbage.

    Regler:

    - Skriv på dansk.
    - Find ikke på aktiviteter. Mangler der noget, så skriv "Aftales".
    - Du må ikke oprette eller ændre filer.
    ```

??? success "Vejledende løsning: skill'en velkomstmail"
    ```markdown
    ---
    name: velkomstmail
    description: Kvist & Høvls faste opskrift på en velkomstmail til en ny medarbejder. Brug den, når der skal skrives en velkomst til en, der starter i firmaet.
    ---

    Sådan skriver du en velkomstmail hos Kvist & Høvl:

    1. **Emne:** "Velkommen til Kvist & Høvl, <fornavn>".
    2. **Velkommen:** to sætninger. Vi glæder os, og hvem der skriver.
    3. **Din første dag:** dato, klokkeslæt, adresse, og hvem der tager imod.
    4. **Tag med:** det, medarbejderen selv skal have med.
    5. **Det får du af os:** det, firmaet udleverer.
    6. **Godt at vide:** højst fire punkter fra personalehåndbogen, som er vigtige i den første uge.
    7. **Kontakt:** hvem man ringer til, og hvornår.

    Regler:

    - Højst 200 ord. Skriv "du", korte sætninger og ingen fagord.
    - Skriv kun det, der står i personalehåndbogen eller i noterne om medarbejderen.
    - Mangler der en oplysning, så skriv den ikke i mailen. Sæt den under overskriften "Mangler" nederst i filen, så mester kan svare.
    - Sæt øverst i filen: "UDKAST: sendes af mester".
    ```

??? success "Vejledende løsning: skill'en foerste-uge-plan"
    ```markdown
    ---
    name: foerste-uge-plan
    description: Kvist & Høvls faste format til en plan for en ny medarbejders første uge. Brug den, når der skal laves en plan eller et program for de første dage i firmaet.
    ---

    Sådan laver du en plan for den første uge:

    1. **Overskrift:** "Din første uge hos Kvist & Høvl" og ugens datoer.
    2. **Plan:** en tabel med kolonnerne Dag, Tid, Sted, Hvad og Med hvem. Én række pr. dag, eller to hvis formiddag og eftermiddag er forskellige.
    3. **Tjekliste til mester inden første dag:** det, der skal være klar, før medarbejderen møder.

    Regler:

    - Brug arbejdstiderne fra personalehåndbogen. Husk, at fredag er kortere.
    - Skriv kun aktiviteter, der står i noterne om medarbejderen. Find ikke på flere.
    - Står der ikke, hvor eller hvornår noget foregår, så skriv "Aftales" i feltet.
    - Skriv på dansk og i et sprog, en ny lærling forstår.
    ```

??? tip "Hvorfor er teamet bygget sådan?"
    - **Håndbogslæseren svarer kun ud fra håndbogen.** Afsnittet "Det står der ikke" er det, der fanger hullet.
    - **De to skills er firmaets faste måde at gøre det på.** Næste gang der starter en ny, er mailen bygget op på samme måde.
    - **Hovedagenten er den eneste, der skriver filer.** Mester ved, hvor udkastene ligger.
    - **Mester sender selv.** En velkomst skal komme fra et menneske.

## Hvis det driller

- **Agenten står ikke i menuen.** Tjek, at filen ligger i `.opencode/agents`, og genstart OpenCode. Se [Fejlfinding](../opslag/fejlfinding.md).
- **Fejl efter en rettelse.** Det er næsten altid mellemrummene i rettighederne. Kopiér dem fra en agent, der virker.
- **En hjælper bliver ikke startet.** Start en ny samtale, og skriv navnet i opgaven, f.eks. "Brug haandbogslaeser."
- **En skill bliver ikke hentet.** Skriv `@velkomstmail` i opgaven. Tjek, at filen hedder `SKILL.md` med store bogstaver og ligger i sin egen mappe.

## Gå videre

- Lav en tredje skill, `makker-brief`, med en kort besked til Sofie om, hvad hun skal vise Noah den første uge.
- Skriv Noahs størrelser ind i `ny-medarbejder.md`, og kør igen. Forsvinder punktet under "Mangler"?
- Prøv [opgave 5](malerfirma.md), hvor en hjælper kun må hente sin egen skill.
