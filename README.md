# Finder Quick Actions — Claude Code & VS Code

Twee macOS Quick Actions (Finder-diensten) om vanuit het rechtsklikmenu een map te
openen in **Claude Code** (desktop-app) of **VS Code**.

| Quick Action | Wat het doet | Onder de motorkap |
|---|---|---|
| **Open Claude Code Here** | Start een nieuwe Claude Code-sessie in de Claude desktop-app met de gekozen map als working directory | `open "claude://code/new?folder=<pad>"` |
| **Open in VS Code** | Opent de gekozen map in VS Code | `open -b com.microsoft.VSCode "<pad>"` |

## Installatie

1. Dubbelklik op `Open Claude Code Here.workflow` → klik **Install**.
2. Dubbelklik op `Open in VS Code.workflow` → klik **Install**.

   (Alternatief, handmatig: kopieer beide `.workflow`-mappen naar `~/Library/Services/`.)

3. Rechtsklik op een map in Finder → **Quick Actions** → kies de actie.

Verschijnt een actie niet meteen in het menu? Zet 'm aan via
**Systeeminstellingen → Toetsenbord → Toetscombinaties → Diensten → Bestanden en mappen**,
of log één keer uit en weer in zodat Finder de dienstenlijst herleest.

## Voorwaarden

- **macOS** (de acties zijn beperkt tot Finder, gericht op mappen).
- **Open Claude Code Here**: de **Claude desktop-app** moet geïnstalleerd zijn — die
  levert het `claude://` URL-scheme. De eerste keer dat je een (nog niet vertrouwde) map
  opent toont de app een trust-bevestiging; dat is verwacht veiligheidsgedrag.
- **Open in VS Code**: **VS Code** geïnstalleerd onder bundle-id `com.microsoft.VSCode`
  (de standaard download). We gebruiken bewust `open -b` in plaats van de `code`-CLI,
  zodat het werkt zonder dat je "Shell Command: Install 'code' command in PATH" hebt gedaan.
- Geen verdere afhankelijkheden.

## Niet ondertekend

De workflows zijn niet code-signed. Bij een Gatekeeper-melding kun je gewoon op
**Install** / **Open** klikken (eventueel rechtsklik → Openen). Prima voor intern delen.

## Aanpassen

De logica zit in `Contents/document.wflow` van elke `.workflow` (de `COMMAND_STRING`).
Je kunt een workflow ook in **Automator** openen om bijvoorbeeld:

- een vaste start-prompt mee te geven aan Claude: `claude://code/new?folder=<pad>&q=<prompt>`;
- de map in **Cowork** te openen i.p.v. Code: `claude://cowork/new?folder=<pad>`;
- een andere editor te gebruiken (pas de bundle-id in `open -b` aan, bv. Cursor:
  `com.todesktop.230313mzl4w4u92`).

## Achtergrond — de Claude deep link

De Claude desktop-app (`com.anthropic.claudefordesktop`) registreert het URL-scheme
`claude://`. De route `claude://code/new` accepteert deze query-parameters:

- `folder=<absoluut pad>` — working directory voor de nieuwe Code-sessie (mag herhaald worden);
- `file=<absoluut pad>` — bestand toevoegen aan de sessie;
- `q=` of `prompt=` — initiële prompt.

Het pad moet URL-encoded zijn (spaties → `%20`, enz.). De **Open Claude Code Here**-actie
doet die encoding met een kleine `perl`-one-liner (perl zit standaard in macOS).
