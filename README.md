# Len my dvaja – hra pre páry (18+)

Webová aplikácia (PWA) pre iPhone aj Android. Všetko je v `index.html`, ostatné súbory
(`manifest.webmanifest`, `sw.js`, ikony) slúžia na inštaláciu na plochu a offline režim.

## Čo hra obsahuje
- **Polohy** (38), **Výzvy** (59), **Pravda** (39), **Dotyky** (25), **Hra/role** (22) – spolu 183 kariet
- **🚗 V aute** – „🚦 Ideme“ (len rozprávanie, karty číta spolujazdec) a „🅿️ Stojíme“ (polohy, výzvy a dotyky do auta, len keď auto stojí na súkromnom mieste); 60 kariet
- **Vlastné karty** – v appke (✏️ Vlastné karty) si pridáš kartu do ľubovoľnej kategórie a intenzity, aj s časovačom; ukladá sa v telefóne
- Pri menách sa volí muž/žena – texty sa podľa toho správne skloňujú
- 3 intenzity: 🌸 Jemná, 🌶️ Pikantná, 🔥 Horúca + režim „postupne pridávať“
- Časovač pri úlohách (pípne a zavibruje), skóre, striedanie hráčov
- **Kocky lásky** – akcia + časť tela + čas
- Mená a nastavenia sa pamätajú len v telefóne (nič sa nikam neposiela)

## Úprava kariet
V `index.html` nájdi `const CARDS = [` – nad ním je vysvetlené, aké značky môžeš v texte použiť.
Karta sa číta tomu, kto je na ťahu, a je písaná jemu („Daj partnerke bozk…“):
- `{A}` meno toho, kto je na ťahu, `{P}` meno partnera/ky
- `{P3}` partnerovi/partnerke, `{P4}` partnera/partnerku, `{ho}` ho/ju, `{mu}` mu/jej …
- `[A:urobil/urobila]` – tvar podľa pohlavia hráča na ťahu (`[B:…]` partnera/ky)
- v polohách `{ON}`, `{ONA}` a `[ONA:ním/ňou]`
Príklad: `{ c: "vyzva", l: 2, t: "Pobozkaj {P4} na krk.", s: 60 }` (`s` = časovač v sekundách, nepovinné).
Po zmene zvýš verziu v `sw.js` (napr. `lmd-v4` → `lmd-v5`), aby si telefón stiahol novú verziu.
