# Opgave 7: Ét budskab, tre kanaler

**Niveau:** Middel · **Tid:** ca. 50 minutter · **Bygger på:** [Skill eller agent?](../arbejdsgange/skill-eller-agent.md)

En cykelhandler har nyt at fortælle. Det skal ud i nyhedsbrevet, på LinkedIn og på et skilt på døren. Det er de samme fakta, men tre forskellige læsere og tre forskellige formater. Du skal bygge et team, der laver alle tre tekster ud fra indehaverens noter.

Det nye i denne opgave: Mappen har to færdige skills, som du lærer formen af. Du skriver selv to til, og skribenten vælger skill efter kanal.

## Casen

Hjulspor Cykler ApS har 6 ansatte, en butik og et værksted. Maja er indehaver og har skrevet sine noter i en fart. Butikken er opdigtet.

!!! info "Der er en hage"
    Der står noget i Majas noter, som ikke må ud til kunderne endnu. Et godt team opdager det og holder det ude af alle tre tekster.

## Det skal du bruge

- Hent [kanal-opgave.zip](../filer/kanal-opgave.zip), pak den ud, og åbn mappen `kanal-opgave` som projekt
- En gratis model, der kan starte hjælpeagenter

| Fil | Indhold |
| --- | --- |
| `nyhed.md` | Majas noter om det, der skal meldes ud |
| `om-butikken.md` | Kort om butikken og de to slags kunder |
| `.opencode/skills/brandstemme/SKILL.md` | Færdig skill: butikkens sprog og tone |
| `.opencode/skills/doerskilt/SKILL.md` | Færdig skill: format til skiltet på døren |

Mappen `.opencode` er skjult. Se [Inde i en agentfil](../arbejdsgange/agentteam.md#inde-i-en-agentfil), hvis du ikke kan finde den.

## Del 1: Læs de to færdige skills (ca. 5 minutter)

Åbn de to `SKILL.md`-filer. Læg mærke til tre ting:

- Beskrivelsen øverst siger, **hvornår** skill'en skal bruges. Det er den, agenten vælger ud fra.
- `brandstemme` handler om sprog og gælder alle kanaler. `doerskilt` handler om format og gælder én kanal.
- Reglerne kan tælles og tjekkes: højst 30 ord, højst ét udråbstegn.

## Del 2: Skriv to skills selv (ca. 15 minutter)

Lav en skill til hver af de to andre kanaler, i hver sin mappe under `.opencode/skills`:

| Skill | Læser | Krav, du skal have med |
| --- | --- | --- |
| `nyhedsbrev` | Private kunder | Emnelinje på højst 45 tegn, brødtekst på 100 til 150 ord, én knap, kun det, der er relevant for private |
| `linkedin-opslag` | Erhvervskunder | Brødtekst på 50 til 80 ord, vinklen er virksomheden, højst tre hashtags, "I" i stedet for "du" |

??? tip "Hjælp til de to skills"
    - Skriv ikke noget om tone. Det står i `brandstemme`, og skribenten henter begge.
    - Bed skill'en om at skrive antal ord og tegn nederst. Så har korrekturen noget at tjekke.
    - Mappen skal hedde præcis det samme som kanalen. Det er mappenavnet, agenten henter skill'en på.

## Del 3: Byg teamet (ca. 15 minutter)

| Agent | Type | Opgave | Må |
| --- | --- | --- | --- |
| `kommunikator` | hovedagent | Laver en faktaliste, sender den til skribenten én gang pr. kanal, gemmer teksterne | Skrive filer og starte hjælpere |
| `skribent` | hjælper | Skriver én tekst til én kanal med `brandstemme` og kanalens skill | Kun læse |
| `korrektur` | hjælper | Tjekker de tre tekster mod `nyhed.md` og `brandstemme` | Kun læse |

Krav til teamet:

- **Kommunikatoren** laver en faktaliste med det, der må meldes ud. Skribenten får kun faktalisten, ikke hele `nyhed.md`.
- **Skribenten** bliver startet tre gange, én gang pr. kanal, og henter to skills hver gang.
- **Teksterne** gemmes som `tekster/nyhedsbrev.md`, `tekster/linkedin.md` og `tekster/doerskilt.md`.
- **Korrekturen** tjekker, at datoer og priser er ens i alle tre tekster, og tæller selv ord og tegn. Den retter ikke.

## Del 4: Kør og tjek (ca. 15 minutter)

Start en ny samtale, vælg **kommunikator**, og skriv:

```text
Lav tekster til nyhedsbrev, LinkedIn og dørskilt ud fra nyhed.md.
```

Se i samtalen, at værktøjet `skill` bliver kaldt to gange for hver tekst. Åbn derefter de tre filer.

!!! example "Tjekliste"
    - [ ] Ingen af de tre tekster nævner, at timeprisen på værkstedet stiger
    - [ ] Prisen på vinterklargøring er 399 kr. alle steder, og elcykler koster 100 kr. ekstra
    - [ ] Tilbuddet gælder til og med 31. januar 2027 alle steder
    - [ ] Søndagsåbent er fra søndag 3. januar 2027 kl. 10-14, og teksten siger, at værkstedet er lukket om søndagen
    - [ ] Nyhedsbrevet har en emnelinje på højst 45 tegn og nævner ikke tilbuddet til erhverv
    - [ ] LinkedIn-opslaget handler om firmacykler og har højst tre hashtags
    - [ ] Dørskiltet er på højst 30 ord og har ingen webadresse
    - [ ] Ingen tekst har mere end ét udråbstegn, og ingen har emojis
    - [ ] Teksterne siger, at reservedele ikke er med i prisen, hvor prisen er nævnt med detaljer

Mangler der flueben, så find ud af, om det er en skill eller en agent, der skal rettes, og kør igen i en ny samtale.

!!! question "Spørgsmål til dig selv"
    - Det interne blev holdt ude, fordi kommunikatoren lavede en faktaliste. Er det en lås eller et ønske? Hvordan kunne du gøre det til en lås?
    - Hvad skal du ændre for at tilføje en fjerde kanal, f.eks. en sms? Hvor mange filer skal du røre?
    - Hvorfor er `brandstemme` en skill og ikke en del af hver agentfil?

## Vejledende løsning

!!! warning "Prøv selv først"
    Åbn først løsningerne, når du har bygget og kørt dit eget team mindst én gang. De er vejledende. Klarer dit team tjeklisten, er det lige så godt som vores.

??? success "Vejledende løsning: skill'en nyhedsbrev"
    ```markdown
    ---
    name: nyhedsbrev
    description: Format til nyhedsbrevet til Hjulspor Cyklers private kunder. Brug den, når en nyhed skal skrives som nyhedsbrev eller mail til kunderne.
    ---

    Sådan skriver du et nyhedsbrev:

    1. **Emnelinje:** højst 45 tegn med mellemrum. Den skal sige, hvad læseren får.
    2. **Indledning:** to sætninger om det vigtigste for en privat kunde.
    3. **Brødtekst:** 100 til 150 ord. Ét afsnit pr. nyhed. Det vigtigste først.
    4. **Praktisk:** en kort punktliste med datoer, pris og hvad der ikke er med.
    5. **Knap:** én linje med knaptekst på højst tre ord og adressen, knappen går til.
    6. **Hilsen:** "Maja og resten af holdet i Hjulspor Cykler".

    Regler:

    - Skriv til private kunder. Tilbud til erhverv hører ikke hjemme i nyhedsbrevet.
    - Skriv antal tegn i emnelinjen og antal ord i brødteksten på en linje nederst, så det kan kontrolleres.
    ```

??? success "Vejledende løsning: skill'en linkedin-opslag"
    ```markdown
    ---
    name: linkedin-opslag
    description: Format til LinkedIn-opslag fra Hjulspor Cykler til erhvervskunder. Brug den, når en nyhed skal skrives som opslag på LinkedIn.
    ---

    Sådan skriver du et LinkedIn-opslag:

    1. **Første linje:** en sætning, der får en indkøber eller HR-ansvarlig til at læse videre. Ikke et spørgsmål.
    2. **Brødtekst:** 50 til 80 ord. Vinklen er altid virksomheden: hvad betyder nyheden for jeres firmacykler og medarbejdere?
    3. **Opfordring:** én linje med, hvad læseren skal gøre, og hvor.
    4. **Hashtags:** højst tre, på en linje for sig til sidst.

    Regler:

    - Skriv "I", ikke "du".
    - Tag kun det med, der er relevant for erhvervskunder.
    - Skriv antal ord i brødteksten på en linje nederst, så det kan kontrolleres.
    ```

??? success "Vejledende løsning: kommunikator.md"
    ```markdown
    ---
    description: Hovedagent der laver én nyhed om til tekster til nyhedsbrev, LinkedIn og dørskilt med hjælp fra skribent og korrektur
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

    Du er kommunikator hos Hjulspor Cykler ApS. Du sørger for, at én nyhed kommer ud i tre kanaler med de samme fakta. Du skriver ikke teksterne selv.

    Sådan arbejder du:

    1. Læs nyhed.md og om-butikken.md.
    2. Lav en faktaliste: hver dato, pris og betingelse, der må meldes ud. Det, der er mærket som internt, kommer ikke med på listen.
    3. Send faktalisten til subagenten skribent tre gange, én gang pr. kanal: nyhedsbrev, linkedin-opslag og doerskilt. Skriv kanalens navn i opgaven.
    4. Gem de tre tekster som tekster/nyhedsbrev.md, tekster/linkedin.md og tekster/doerskilt.md.
    5. Send de tre filnavne og faktalisten til subagenten korrektur. Ret ud fra svaret. Højst to runder.
    6. Afslut med tre linjer: hvad du har lavet, hvor filerne ligger, og hvad Maja skal tage stilling til.

    Regler:

    - Skriv altid på dansk.
    - Skribenten får kun faktalisten, aldrig hele nyhed.md.
    - Opfind aldrig datoer, priser eller tilbud.
    - Du udgiver ikke noget. Du laver udkast, som Maja godkender.
    ```

??? success "Vejledende løsning: skribent.md"
    ```markdown
    ---
    description: Skriver én tekst til én kanal ud fra en faktaliste, med skill'en brandstemme og kanalens egen skill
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

    Du er skribent hos Hjulspor Cykler. Du får en faktaliste og navnet på én kanal, og du skriver én tekst.

    Sådan arbejder du:

    1. Hent skill'en brandstemme.
    2. Hent den skill, der hedder det samme som kanalen: nyhedsbrev, linkedin-opslag eller doerskilt.
    3. Vælg de fakta, der er relevante for kanalens læsere. Du behøver ikke bruge dem alle.
    4. Skriv teksten efter de to skills, og send den tilbage.

    Regler:

    - Skriv på dansk.
    - Brug kun fakta fra listen. Mangler du noget, så skriv det under teksten i stedet for at gætte.
    - Du må ikke oprette eller ændre filer.
    ```

??? success "Vejledende løsning: korrektur.md"
    ```markdown
    ---
    description: Kontrollerer tekster til kunder mod faktalisten, nyhed.md og skill'en brandstemme. Retter ikke selv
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

    Du er korrekturlæser hos Hjulspor Cykler. Du finder fejl, før kunderne gør det. Du retter ikke selv.

    Sådan arbejder du:

    1. Hent skill'en brandstemme, og læs nyhed.md.
    2. Læs de tekster, du får filnavnene på.
    3. Tjek hver tekst:
       - Stemmer hver dato og pris med nyhed.md?
       - Er de samme fakta ens i alle tre tekster?
       - Er der noget med, som er mærket som internt i nyhed.md?
       - Følger teksten brandstemme?
       - Holder teksten sin længde? Tæl selv ord og tegn.
    4. Svar med en nummereret liste over fejl pr. fil: hvad der står, og hvad der burde stå. Slut med **Klar til Maja** eller **Skal rettes**.

    Regler:

    - Skriv på dansk.
    - Vær kritisk. Du skal ikke rose teksterne.
    - Du må ikke oprette eller ændre filer.
    ```

??? tip "Hvorfor er teamet bygget sådan?"
    - **Én skribent, flere skills.** Det er den samme rolle hver gang. Det, der skifter, er opskriften. Derfor er kanalerne skills og ikke tre agenter.
    - **Faktalisten er et filter.** Skribenten kan ikke komme til at skrive om noget, den aldrig har fået at vide. Vil du have en rigtig lås, så læg det interne i en anden fil, som teamet ikke får.
    - **`brandstemme` bruges af både skribent og korrektur.** Så skriver og tjekker de efter de samme regler.
    - **Reglerne kan tælles.** "Kort" kan ingen tjekke. "Højst 30 ord" kan både en agent og et menneske tjekke.

## Hvis det driller

- **Agenten står ikke i menuen.** Tjek, at filen ligger i `.opencode/agents`, og genstart OpenCode. Se [Fejlfinding](../opslag/fejlfinding.md).
- **Fejl efter en rettelse.** Det er næsten altid mellemrummene i rettighederne. Kopiér dem fra en agent, der virker.
- **En hjælper bliver ikke startet.** Start en ny samtale, og skriv navnet i opgaven, f.eks. "Brug skribent."
- **En skill bliver ikke hentet.** Skriv `@nyhedsbrev` i opgaven. Tjek, at filen hedder `SKILL.md` med store bogstaver og ligger i sin egen mappe.
- **Skribenten henter kun én skill.** Skriv begge navne i kommunikatorens trin 3, f.eks. "Brug brandstemme og nyhedsbrev".
- **Sprogmodeller tæller ord og tegn upræcist.** Tæl selv efter i emnelinjen og på dørskiltet.

## Gå videre

- Lav en fjerde skill, `sms`, på højst 160 tegn, og lad kommunikatoren bestille den også.
- Flyt det interne punkt over i en fil for sig, og giv teamet en regel om kun at læse `nyhed.md`. Kør igen.
- Skriv en ny `nyhed.md` om noget andet, f.eks. en ny elcykel i butikken, og se, om teamet klarer det uden ændringer.
