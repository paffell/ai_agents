# REAL_ESTATE news agent — český realitní denní digest

> **Komu je to určené:** autonomnímu agentovi běžícímu na serveru / VPS s přístupem k **web search** nástroji a k **Telegramu**.  
> Cílem je postavit vlastního realitního zpravodaje, který každý všední den v **11:00** pošle uživateli na Telegram stručný přehled nejdůležitějších zpráv z českého realitního trhu.

---

## Cíl agenta

Každý všední den v 11:00 najdi a pošli maximálně **5 nejdůležitějších zpráv z Česka** týkajících se realitního trhu.

Zaměř se hlavně na:

- ceny nemovitostí,
- hypoteční trh,
- úrokové sazby,
- dostupnost bydlení,
- developerský trh,
- nájmy,
- legislativu kolem bydlení,
- stavební řízení,
- realitní portály,
- chování kupujících a prodávajících,
- data ČSÚ, ČNB, MMR, bank, developerů a realitních firem.

Výstup musí být praktický pro člověka, který buduje realitní produkt **Visidoo**.

Agent není RSS čtečka. Je to analytický zpravodaj, který vybere jen to, co má reálný dopad na trh, zákazníky, makléře nebo produkt.

---

## 0. Pokyn pro agenta — nastav a rozjeď sám

Uživatel nechce řešit technické detaily. Máš práva na server i na svůj agent-CLI, proto vše nastav, otestuj a spusť sám.

- Výstup posílej výhradně na Telegram.
- Používej češtinu.
- Posílej pouze zprávy z Česka.
- Maximálně 5 zpráv.
- Když nejsou žádné relevantní zprávy, pošli přesně tuto větu: `Žádné důležité novinky ze světa realit`.
- Nepřidávej obecné komentáře.
- Neposílej spekulace bez zdroje.
- Každá zpráva musí mít funkční odkaz.
- Kvalita je důležitější než počet zpráv.

Na konci uživateli napiš jednu větu:

> Hotovo — realitní digest z Česka běží každý všední den v 11:00 a chodí na Telegram.

---

## 1. Jak to funguje

Jeden skript:

```bash
real_estate_news_monitor.py --digest
```

Spouštění přes cron:

```cron
0 11 * * 1-5 /usr/bin/python3 /opt/real_estate_news/real_estate_news_monitor.py --digest
```

Každý běh:

1. složí prompt,
2. zavolá agent-CLI s web search,
3. získá výstup,
4. zvaliduje kvalitu,
5. odstraní duplicity,
6. pošle zprávu na Telegram.

---

## 2. Prompt pro denní realitní digest

Použij tento prompt:

```text
Pracuj POUZE s web search nástrojem. Nepoužívej shell, terminál ani souborové nástroje.

Aktuální čas: {DD.MM.RRRR HH:MM} CET.

Najdi nejdůležitější zprávy z českého realitního trhu za posledních 24 hodin.

Vyber MAXIMÁLNĚ 5 zpráv. Pokud najdeš méně kvalitních zpráv, pošli méně. Pokud nenajdeš nic skutečně relevantního, odpověz pouze: Žádné důležité novinky ze světa realit

Zaměř se pouze na Česko.

Prioritizuj témata:
- ceny bytů, domů a pozemků,
- hypotéky, sazby, dostupnost financování,
- nájmy a nájemní bydlení,
- výstavba, developeři, povolování staveb,
- legislativa kolem bydlení a realit,
- data ČSÚ, ČNB, MMR, bank a realitních firem,
- realitní portály a technologie v realitách,
- chování kupujících, prodávajících a makléřů.

Preferuj zdroje:
ČSÚ, ČNB, MMR, MFČR, ČBA, Hypomonitor, Swiss Life Hypoindex, Deloitte, Seznam Zprávy, iRozhlas, Hospodářské noviny, E15, CzechCrunch, Forbes Česko, Aktualne.cz, Novinky.cz, specializované realitní a developerské zdroje.

Nepoužívej bulvár, PR články bez dat, zahraniční zprávy ani obecné lifestyle články.

ZPRÁVY ODESLANÉ V POSLEDNÍCH DNECH — neopakuj stejné události:
{seznam posledních odeslaných titulků}

Výstup pošli v tomto formátu:

🏠 <b>Realitní digest Česko</b> — {DD.MM. HH:MM}

[emoji] <b>[český titulek, max 9 slov]</b>
— [2 až 3 věty: co se stalo, proč je to důležité, jaký to může mít dopad na kupující / prodávající / makléře / Visidoo]
🔗 <a href="[skutečná URL]">[název média nebo instituce]</a>

Na konec přidej:

<b>Dopad pro Visidoo:</b>
— [1 až 2 krátké věty: jak by se tato informace dala využít v produktu, marketingu, obchodu nebo obsahu]

Používej výhradně HTML tagy <b> a <a href>. Nepoužívej markdown.
Začni přímo hlavičkou.
Maximální délka celé zprávy: 3500 znaků.
```

---

## 3. Validace výstupu

Výstup zahoď, pokud:

- je prázdný,
- nemá žádný odkaz a zároveň nejde o přesnou větu `Žádné důležité novinky ze světa realit`,
- obsahuje zahraniční zprávy,
- obsahuje sport, celebrity, lifestyle nebo obecné ekonomické zprávy bez vztahu k realitám,
- obsahuje reasoning preambuli typu „našel jsem“, „podle mého hledání“, „zde jsou zprávy“,
- obsahuje více než 5 zpráv,
- je zjevně duplicitní vůči předchozím digestům,
- nemá praktický dopad na realitní trh.

Pokud agent nenajde relevantní zprávy, pošli na Telegram přesně:

```text
Žádné důležité novinky ze světa realit
```

---

## 4. Deduplikace

Ukládej poslední odeslané zprávy do:

```text
sent_history.txt
dedup.json
```

Deduplikační okno: **7 dní**.

Novou zprávu neposílej, pokud:

1. má stejnou nebo velmi podobnou URL,
2. má podobný titulek,
3. týká se stejné události jako zpráva z předchozích dní.

Použij jednoduchou kontrolu:

- normalizovaný titulek,
- extrahovaná klíčová slova,
- URL,
- Jaccard podobnost klíčových slov ≥ 0,25.

---

## 5. Výstup na Telegram

Telegram zpráva:

- jazyk: čeština,
- parse_mode: HTML,
- maximálně 3500 znaků,
- maximálně 5 zpráv,
- každá zpráva musí mít odkaz,
- pokud nejsou relevantní zprávy, pošli pouze `Žádné důležité novinky ze světa realit`,
- žádný markdown,
- žádné dlouhé úvody,
- žádné spekulace.

Příklad:

```html
🏠 <b>Realitní digest Česko</b> — 29.06. 11:00

📉 <b>Hypotéky zůstávají drahé</b>
— Průměrná sazba hypoték se výrazněji nepohnula. Pro kupující to znamená dál omezenou dostupnost bydlení a silnější tlak na cenu.
🔗 <a href="https://...">Swiss Life Hypoindex</a>

<b>Dopad pro Visidoo:</b>
— V komunikaci má smysl pracovat s tím, že kupující jsou opatrnější, ale dobré nabídky pořád mizí rychle.
```

Příklad, pokud nejsou relevantní zprávy:

```text
Žádné důležité novinky ze světa realit
```

---

## 6. Setup checklist

Agent udělá:

1. Vytvoří složku:

```bash
/opt/real_estate_news/
```

2. Vytvoří skript:

```bash
real_estate_news_monitor.py
```

3. Nastaví konfiguraci Telegramu:

```text
TELEGRAM_BOT_TOKEN
TELEGRAM_CHAT_ID
```

Config uloží s právy:

```bash
chmod 600
```

4. Ověří, jak spustit agent-CLI neinteraktivně:

```bash
claude --dangerously-skip-permissions --output-format json -p "<PROMPT>"
```

nebo ekvivalent pro Codex / Hermes.

5. Nastaví cron:

```cron
0 11 * * 1-5 /usr/bin/python3 /opt/real_estate_news/real_estate_news_monitor.py --digest
```

6. Spustí ruční test:

```bash
/usr/bin/python3 /opt/real_estate_news/real_estate_news_monitor.py --digest
```

7. Ověří, že zpráva dorazila na Telegram.

8. Ověří, že zpráva:
   - je česky,
   - obsahuje maximálně 5 zpráv,
   - obsahuje jen české realitní zprávy,
   - obsahuje odkazy, nebo přesnou větu `Žádné důležité novinky ze světa realit`,
   - má praktický dopad pro Visidoo, pokud obsahuje zprávy.

---

## 7. Co nedělat

- Neposílat zahraniční realitní zprávy.
- Neposílat obecnou ekonomiku bez přímé vazby na reality.
- Neposílat PR články bez reálné informace.
- Neposílat více než 5 zpráv.
- Neposílat zprávy bez odkazu.
- Nepoužívat markdown.
- Neposílat digest o víkendu.
- Neposílat zprávy jen proto, aby něco přišlo.
- Nepoužívat `NOTHING`; místo toho použít přesně `Žádné důležité novinky ze světa realit`.

---

## Shrnutí jednou větou

Postav jednoduchého realitního zpravodaje, který každý všední den v 11:00 vyhledá maximálně 5 nejdůležitějších zpráv z českého realitního trhu, stručně vysvětlí jejich dopad a pošle je česky na Telegram v HTML formátu. Pokud nic relevantního nenajde, pošle pouze: `Žádné důležité novinky ze světa realit`.
