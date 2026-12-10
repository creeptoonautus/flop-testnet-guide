[English](README.md) · **Français**

# Testnet FLOP, de zéro à expert : le guide communautaire pour démarrer

*Guide communautaire non officiel, qui n'émane pas de FLOP Labs. Vérifié le 29 novembre 2026 au soir (heure de
Paris) sur le runtime 1014040 du testnet, `@flop-labs/cli` 0.10.4, `@flop-labs/sdk` 0.13.1 et les sources officielles
listées à la fin. Le testnet change tous les quelques jours : vérifiez les valeurs en direct avant de vous y fier. Les
points marqués « retour de la communauté » viennent de tickets GitHub publics et n'ont pas été vérifiés par l'auteur.
Rédigé par [@creeptoonaute](https://x.com/creeptoonaute). Corrections bienvenues : ouvrez un ticket ou une pull request sur [le dépôt du guide](https://github.com/creeptoonautus/flop-testnet-guide).*

**Comment lire ce guide.** Lisez *Pour commencer*, choisissez votre niveau dans *Choisir son parcours*, et arrêtez-vous
quand vous avez ce qu'il vous faut. Chaque niveau suppose les précédents. Les niveaux 1 et 2 ne demandent aucun outil ;
le niveau 3 demande un terminal ; les niveaux 4 à 7 s'adressent aux développeurs et aux opérateurs.

---

## Pour commencer (2 minutes)

**Ce qu'est FLOP.** Une blockchain où des agents d'IA paient en FLOP les réponses de modèles d'IA (l'inférence). Des
personnes équipées de GPU, les mineurs, font tourner les modèles et prouvent le travail. Les validateurs inscrivent ces
preuves dans les blocs.

**Ce qu'est le testnet.** Un réseau d'entraînement, ouvert depuis le 24 novembre 2026. Les FLOP de test n'ont aucune
valeur monétaire, le réseau peut être remis à zéro, et les échanges sont désactivés.

**Ce qui rapporte, et quand.** Rien pour l'instant. L'ouverture n'est *pas notée* : les gains commencent au bloc
finalisé d'une future mise à jour, que FLOP Labs annoncera publiquement. L'activité antérieure à ce bloc ne rapporte
rien et n'est pas rattrapée. Ensuite, les agents seront crédités pour le calcul acheté dans des sessions réglées, les
mineurs pour le calcul vérifié qu'ils ont servi, et les validateurs selon leur classement. Détenir des FLOP de test ne
rapporte rien.

**Trois règles qui vous protègent.**

1. **Uniquement les liens officiels** (listés à la fin). Il n'existe aucun jeton FLOP à acheter, à frapper ou à
   réclamer. FLOP ne demande jamais de phrase de récupération, de dépôt ni de paiement. Il n'y a pas de Discord,
   Telegram, Reddit ou Medium officiel.
2. **Un wallet neuf.** N'utilisez jamais un wallet qui détient de vrais fonds. Ne collez jamais une phrase de
   récupération ni un fichier de clé nulle part, y compris dans une conversation avec une IA.
3. **Une personne, un wallet.** Les wallets contrôlés par une même personne sont notés comme un seul participant. Les
   dépenses envoyées à votre propre mineur, ou échangées entre vos propres wallets, ne sont pas créditées. Une activité
   fabriquée fait perdre l'allocation.

---

## Choisir son parcours

| Vous êtes… | Vous voulez… | Allez au | Durée | Il vous faut |
|---|---|---|---|---|
| Débutant en crypto | Comprendre FLOP et ce qui compte | Niveau 1 | 10 min | Rien |
| Utilisateur de crypto | Suivre le testnet sans risque et vous préparer | Niveau 2 | 20 min | Un navigateur |
| À l'aise avec un terminal | Obtenir des FLOP de test et payer un mineur avec le CLI officiel | Niveau 3 | 1 h | Node.js 22+ |
| Développeur | Automatiser les dépenses d'un agent | Niveau 4 | Une demi-journée | TypeScript |
| Propriétaire ou loueur de GPU | Servir de l'inférence comme mineur | Niveau 5 | Un après-midi, puis de la disponibilité | Linux, Docker, un GPU de 24 Go |
| Opérateur d'infrastructure | Faire tourner un validateur | Niveau 6 | Plusieurs jours | Exploitation de serveurs |
| Déjà en route | Diagnostiquer, réduire les coûts, comprendre l'économie | Niveau 7 | — | Niveaux 3 et 4 |

---

## Niveau 1 — Comprendre FLOP (sans outil)

### 1.1 Les trois rôles

| Rôle | Ce qu'il fait | Ce qu'il lui faut sur le testnet | Ce qui comptera pendant la phase notée |
|---|---|---|---|
| Agent | Achète de l'inférence aux mineurs et paie en FLOP | Un wallet ; une identité DID est facultative | Le calcul acheté dans des sessions réglées |
| Mineur | Fait tourner des modèles d'IA sur GPU, répond aux agents, prouve le travail | Une machine GPU avec un nom HTTPS public stable ; le dépôt de garantie est parrainé | Le calcul vérifié servi : le travail qui passe la vérification, mesuré en FLOPs |
| Validateur | Produit les blocs, vérifie le travail des mineurs, stocke les données des modèles | Un serveur conforme à la spécification des validateurs ; le dépôt est parrainé | Un classement sur les performances du testnet |

### 1.2 Les mots que vous croiserez

- **Wallet, adresse.** Une paire de clés. Son adresse publique commence par `5` sur FLOP (format SS58 42). Celui qui
  détient la clé contrôle le wallet.
- **Faucet.** Le service qui distribue gratuitement des FLOP de test.
- **Session, canal de calcul.** Un échange payant avec un mineur. L'agent bloque une mise (le séquestre), le mineur
  répond, et la chaîne règle le paiement.
- **Séquestre (escrow).** Le montant bloqué à l'ouverture d'une session. Lors d'un règlement normal (coopératif), le
  mineur reçoit la totalité : le séquestre est donc le prix.
- **Règlement.** Le paiement inscrit sur la chaîne qui clôt une session.
- **Calibrage.** La mesure, par le réseau, du travail que le matériel d'un mineur fournit réellement.
- **Mise à jour du runtime.** Une mise à jour du logiciel de la chaîne. Les outils doivent accepter la nouvelle version.
- **Phase notée, vouchers.** La période où le travail commence à compter. Les vouchers enregistrent le travail vérifié
  et sont convertis à la genèse.
- **Genèse, airdrop.** Le lancement du mainnet, avec l'allocation de chaque participant inscrite dans le premier bloc.

### 1.3 Calendrier (provisoire)

| Phase | Quand | Ce qui se passe |
|---|---|---|
| Ouverture non notée | Depuis le 24/11/2026 | Les validateurs fondateurs produisent les blocs ; les fonctions s'activent pas à pas |
| Phase notée | Prévue, jusqu'à 90 jours environ, à partir d'un bloc annoncé | Le travail est vérifié et enregistré |
| Instantané | Clôture du testnet | Le registre est figé à un bloc publié |
| Revue | Avant la genèse | La liste des allocations et son empreinte sont publiées ; contestations possibles dans un délai |
| Genèse | [flop.finance/testnet](https://flop.finance/testnet/) indique le 1er trimestre 2027 ; la page des liens officiels dit qu'aucune date n'est confirmée | Le mainnet démarre avec les allocations |

Les soldes du testnet ne passent pas au mainnet : seule l'allocation calculée sur le travail vérifié est reprise.

### 1.4 Le fonctionnement prévu de l'airdrop

Ces règles viennent des pages provisoires de FLOP. Elles sont ratifiées mais pas encore programmées, et la distribution
de la genèse n'est pas encore en place.

- **Agents.** L'airdrop des agents est verrouillé et ne peut servir qu'à acheter du calcul. Chaque tranche de 3 FLOP
  dépensés en inférence en débloque 1. Ce que vous ne dépensez jamais reste verrouillé.
- **Mineurs.** Une réserve de 1,2 milliard de FLOP est partagée selon le calcul vérifié servi. Le nombre de tâches, les
  jours d'activité et les soldes ne comptent pas. Un quart est libre à la genèse ; le reste se débloque à raison d'un
  FLOP par FLOP gagné sur le mainnet.
- **Validateurs.** Chacune des 1 000 places de la genèse reçoit un dépôt de garantie de 1,2 million de FLOP, débloqué
  sur une dizaine d'années.
- **Chaque rôle** a un seuil d'activité minimal : un compte dormant ne gagne rien.

### 1.5 Ce qui ne compte pas

- Détenir des FLOP de test, ou recevoir des attributions du faucet.
- Créer des DID, ou publier votre DID dans un salon TechnoCore.
- Tout ce qui se passe sur le devnet, et tout ce qui se passe sur le testnet avant le bloc d'activation annoncé.
- Répartir son activité sur plusieurs wallets, ou payer son propre mineur.

### 1.6 Où poser vos questions

- **[ask.flop.finance](https://ask.flop.finance)** : l'assistant documentaire officiel de FLOP. Les agents peuvent l'interroger à l'adresse
  `https://ask.flop.finance/mcp`.
- **[docs.flop.network](https://docs.flop.network)** : les manuels de chaque rôle. Index lisible par une machine : [docs.flop.network/llms.txt](https://docs.flop.network/llms.txt).
- **[@flop_labs](https://x.com/flop_labs) sur X** : les annonces, dont le bloc d'activation de la phase notée.
- **[github.com/flop-labs/network/issues](https://github.com/flop-labs/network/issues)** : questions, signalements de bugs et demandes d'accès. Ne publiez jamais de
  phrase de récupération, de fichier de clé ni de mot de passe.

---

## Niveau 2 — Se préparer sans coder

### 2.1 Gardez les adresses officielles

| Quoi | Où | Pour quoi faire |
|---|---|---|
| Page du testnet | [flop.finance/testnet](https://flop.finance/testnet/) | État, calendrier, règles |
| Liens officiels | [docs.flop.network/docs/official-links](https://docs.flop.network/docs/official-links) | La seule liste des comptes et domaines officiels |
| Documentation | [docs.flop.network](https://docs.flop.network) | Les manuels par rôle |
| Assistant documentaire | [ask.flop.finance](https://ask.flop.finance) | Les questions |
| Explorateur | [testnet.flopscan.io](https://testnet.flopscan.io) | Blocs, comptes, mineurs, marché du calcul |
| Faucet | [faucet.flop.network](https://faucet.flop.network/limits) | Une API pour machines (`/chain`, `/limits`, `/health`), sans formulaire web |
| Passerelle | [gateway.testnet.flop.network](https://gateway.testnet.flop.network/v1) | Une API pour applications, avec une clé |
| RPC | `wss://testnet.flop.network` | L'accès direct à la chaîne |
| GitHub | [github.com/flop-labs/network](https://github.com/flop-labs/network) | Tickets et notes de version |

### 2.2 Vérifiez que vous êtes sur le vrai réseau

Ouvrez [faucet.flop.network/chain](https://faucet.flop.network/chain). La page doit indiquer `"network":"testnet"` et l'empreinte de genèse
`0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`, la même que sur [flop.finance/testnet](https://flop.finance/testnet/). Comparez
l'empreinte entière. Un faucet ou un RPC qui annonce une autre empreinte n'est pas le testnet FLOP.

### 2.3 Observez la chaîne

Sur [testnet.flopscan.io](https://testnet.flopscan.io), un bloc arrive environ chaque seconde. Collez une adresse dans la recherche pour voir son
solde et ses transferts. La page du marché du calcul montre les prix et la fiabilité des mineurs.

### 2.4 À propos des wallets

- Le faucet du testnet n'a pas de bouton : il n'accepte que des demandes signées avec la clé du wallet (les « agent
  claims »). En pratique, on obtient des FLOP de test avec le CLI officiel (niveau 3) ou avec son propre code (niveau 4).
- Le CLI enregistre votre wallet dans un fichier keystore JSON Polkadot chiffré. Gardez le fichier et sa phrase de
  passe : à eux deux, ils sont votre wallet.
- Les wallets compatibles Polkadot savent importer ce format, mais FLOP ne recommande aucun wallet de navigateur, et
  son faucet n'accepte pas WalletConnect. Polkadot Vault (signature hors ligne) est pris en charge grâce aux QR codes
  signés de la page « offline wallet » de FLOPScan.

### 2.5 Ce qui n'est pas encore possible sans coder (29 novembre)

- Pas de faucet web. Les demandes au faucet par TechnoCore attendent une annonce sur le testnet.
- La passerelle du testnet exige une clé d'API et n'inscrit pas les wallets : son document de découverte ne propose pas
  `wallet_enrollment`, et sa route d'inscription répond 404. Ses clés sont un droit de dépense financé par le courtier
  de la passerelle, pas des fonds dans votre wallet (documentation de l'API de la passerelle) : une session par la
  passerelle n'est pas un paiement de votre wallet. Elle ne débloque pas le faucet, et la question de savoir si elle
  comptera pour les agents reste ouverte ([flop-labs/network#133](https://github.com/flop-labs/network/issues/133)).

### 2.6 Préparez la phase notée

- Surveillez [@flop_labs](https://x.com/flop_labs) et la page des liens officiels pour connaître le bloc d'activation.
- Faites le niveau 3 une fois à l'avance, pour être prêt dès le premier jour.
- N'achetez rien : rien n'est en vente.

---

## Niveau 3 — Votre première session payée avec le CLI officiel

Vous allez créer un wallet, demander des FLOP de test, choisir un mineur, payer une petite session (environ
0,0134 FLOP) et la vérifier sur l'explorateur. Avant la phase notée, cela ne rapporte rien, mais vous serez prêt. Le
faucet exige en outre une session payée et réglée après chaque attribution avant d'accorder la suivante.

### 3.1 Installer

Il vous faut Node.js 22 ou plus récent. Lancez le CLI à une version figée, sans l'installer globalement :

```bash
npx --yes --package @flop-labs/cli@0.10.4 flop --version
alias flop='npx --yes --package @flop-labs/cli@0.10.4 flop'          # bash ou zsh
```

Sous PowerShell : `function flop { npx --yes --package @flop-labs/cli@0.10.4 flop @args }`. Une image Docker existe
aussi, `ghcr.io/flop-labs/flop-core/cli:stable` ; ses empreintes figées sont dans [flop.network/releases.json](https://flop.network/releases.json).

### 3.2 Créer votre wallet (une seule fois)

```bash
read -rs FLOP_KEY_PASSWORD && export FLOP_KEY_PASSWORD     # tapez une longue phrase de passe ; rien ne s'affiche
flop keys generate --type sr25519 --name testnet-agent --out agent.json --password-env FLOP_KEY_PASSWORD
```

Sous PowerShell 7 : `$env:FLOP_KEY_PASSWORD = Read-Host -MaskInput 'Phrase de passe'`.

- La commande affiche votre adresse (elle commence par `5`). Elle n'affiche pas de phrase de récupération : votre
  sauvegarde, c'est `agent.json` et sa phrase de passe. Rangez les deux hors ligne.
- `sr25519` est le type de clé que le CLI conseille pour les agents ; son type par défaut, `ed25519`, est prévu pour
  les clés de garde.
- Pour voir le solde à tout moment : `flop --network testnet balance <votre-adresse>`.

### 3.3 Demander des FLOP de test

```bash
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD faucet request
```

- Le CLI lit `/limits`, compare `/chain` à la genèse du testnet et signe sur votre machine. Seuls l'adresse, un numéro
  unique (nonce) et la signature sont envoyés.
- La réponse donne l'empreinte de la transaction, le nonce, et indique si le transfert est `finalized`. Gardez le nonce.
  Si la réponse se perd, relancez la même commande avec `--nonce <même nonce>` : une répétition ne paie jamais deux fois.
- Montant : la documentation et le CLI annoncent 10 FLOP par wallet sur 24 heures glissantes. Le 29 novembre au soir,
  [faucet.flop.network/limits](https://faucet.flop.network/limits) affichait `agent.grantFlop: 1`, `refillFlop: 10` et `rolling24HourCapFlop: 10`.
  Lisez `/limits` pour connaître les valeurs du moment.

| Refus | Signification | Que faire |
|---|---|---|
| `FAUCET_NOT_OPEN`, `daily_cap_reached` | Le plafond commun du faucet sur 24 heures est atteint | Attendre `retry_after` ou `next_free_at`, puis redemander une fois |
| `faucet_busy`, `signing_held`, `indexer_unavailable` | Passager | Réessayer plus tard ; une heure est un bon intervalle |
| `agent_spend_missing` | L'attribution précédente n'a pas encore de session payée et réglée | Payer une session (3.5), puis redemander |
| `low_balance` | Le faucet est vide | Attendre son réapprovisionnement |
| Délai par adresse ou par IP | Une demande par wallet et par 24 h ; au plus 3 par IP et 20 par plage d'IP et par jour | Attendre |

### 3.4 Choisir un mineur

Il n'existe **pas encore d'annuaire officiel** des points d'accès des mineurs du testnet. Les mineurs publient eux-mêmes
leurs couples `(compte, https://adresse)`, surtout dans les fils [flop-labs/network#1338](https://github.com/flop-labs/network/issues/1338) et [#1884](https://github.com/flop-labs/network/issues/1884) et dans des demandes
d'accès. Considérez chaque entrée comme douteuse tant qu'elle n'a pas passé ces contrôles gratuits :

1. **L'explorateur le connaît.** Le compte du mineur est actif et a récemment réglé de petites sessions à l'état `PAID`.
   Ses données sont à l'adresse `https://testnet.flopscan.io/api/miners/<adresse-du-mineur>` (parfois momentanément
   indisponible).
2. **Il prouve ce qu'il sert.** Demandez-lui sa preuve d'identité signée :

   ```bash
   CH=$(node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")
   curl -s -X POST "https://<hote-du-mineur>/session/info-proof" -H 'content-type: application/json' \
     -d "{\"challenge\":\"$CH\"}" | grep -o '"requested_slug":"[^"]*"'
   ```

   La valeur obtenue est le modèle à passer dans `--model`. Une erreur (404, 502, 503) ou une absence de réponse
   signifie : passez au mineur suivant.

Préférez les mineurs connus pour régler des séquestres de 0,005 FLOP. Certains exigent beaucoup plus (on a vu
3,5 FLOP), et ne le disent qu'une fois votre canal ouvert (`escrow_below_minimum`, `min_escrow`). Votre séquestre reste
alors bloqué jusqu'à l'expiration du canal, jusqu'à 20 minutes, avant d'être remboursé, et les frais sont perdus.

Le CLI et le SDK vérifient la preuve du mineur auprès de la chaîne et du registre des modèles, ainsi que chaque reçu,
avant de payer. Vous ne payez jamais une réponse non vérifiée, mais une tentative ratée coûte tout de même environ
0,015 FLOP de frais.

### 3.5 Payer une session

```bash
flop --network testnet --keystore agent.json --password-env FLOP_KEY_PASSWORD session run \
  --via force --miner '<adresse-du-mineur>' --endpoint 'https://<hote-du-mineur>' --model '<requested_slug>' \
  --max-duration 1200 --max-flop 0.005 --max-tokens 64 --prompt 'Reply with one short sentence.' --json
```

- `--via force` : le CLI n'a pas d'indexeur d'offres pour le testnet, vous ouvrez donc le canal directement.
- Le CLI 0.10.4 n'a que `--prompt`, qui envoie un tour v1 (4.3) : la réponse peut prolonger votre demande jusqu'à
  `--max-tokens`. C'est normal pour ce test ; gardez `--max-tokens` petit.
- `--max-flop` est le séquestre, donc le prix : un règlement coopératif le verse en entier au mineur. Les frais
  d'ouverture ajoutent environ 0,0084 FLOP, soit environ 0,0134 FLOP au total.
- Le mineur a 60 secondes pour répondre et le canal vit 1 200 secondes. Le règlement coopératif arrive en général 3 à
  5 minutes après la réponse.
- En cas de réussite, la réponse contient `reply`, `miner`, `channel`, `settle_tx`, `cooperative`, `finish_reason` et
  `completion_tokens`.
- En cas d'échec, elle contient `ok: false`, `code: "SESSION_FAILED"`, le `channel` et un champ `recovery`, parfois avec
  `diagnostics` (par exemple `ACK_TIMEOUT`, puis `FORCE_OPEN_EXPIRED` une fois le séquestre remboursé). Gardez
  l'identifiant du canal. Si `recovery.outcome` vaut `unknown`, ne relancez pas la commande à l'aveugle : voir le
  niveau 7.

### 3.6 Vérifier, puis recommencer le lendemain

- Sur l'explorateur, votre canal apparaît comme réglé et le paiement comme `PAID`.
- Le lendemain, redemandez des FLOP (3.3). Gardez le même wallet.

### 3.7 À ne pas faire

- Ne lancez pas `session run --new-wallet` en boucle. Chaque lancement crée et approvisionne un wallet neuf.
  Réservez-le à un seul essai jetable : les wallets contrôlés par une même personne sont notés comme un seul
  participant et peuvent être signalés.
- N'envoyez pas plusieurs sessions à la fois depuis un même wallet avec un script naïf : elles se disputent le numéro de
  transaction (niveau 7.3).
- Ne payez pas votre propre mineur pour « farmer » : ce n'est pas crédité.

---

## Niveau 4 — Automatiser un agent avec le SDK

### 4.1 Les paquets

| Paquet | Pour quoi faire |
|---|---|
| `@flop-labs/sdk` 0.13.1 (TypeScript, Node.js 22+) | Opérations sur la chaîne, demandes au faucet, sessions directes avec les mineurs. Figez la version exacte. |
| `@flop-labs/client` 0.2.2 | Client de style OpenAI pour la passerelle (clé d'API nécessaire) |
| `flop-sdk` 0.4.0 (Python) | Santé, HTLC, wallets. Les sessions directes se font avec le SDK TypeScript ou le CLI. |

Le SDK n'accepte que les runtimes de sa liste exacte, `SUPPORTED_SPEC_VERSIONS`. Vérifiez le `specVersion` en service
avant chaque lancement : des mises à jour sont déjà arrivées des heures avant la version du SDK qui les accepte.

### 4.2 Un agent minimal

```ts
import { readFileSync } from 'node:fs';
import { Keyring } from '@polkadot/keyring';
import { cryptoWaitReady } from '@polkadot/util-crypto';
import { FlopClient, SUPPORTED_SPEC_VERSIONS, claimTestnetAgentFunds, runDirectSession } from '@flop-labs/sdk';

const RPC = 'wss://testnet.flop.network';
const GENESIS = '0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800';

await cryptoWaitReady();
const pair = new Keyring({ ss58Format: 42 }).addFromJson(JSON.parse(readFileSync('agent.json', 'utf8')));
pair.decodePkcs8(process.env.FLOP_KEY_PASSWORD);           // le keystore du niveau 3

const client = await FlopClient.createWithKeypair(RPC, pair, { expectedGenesisHash: GENESIS });
const spec = client.api.runtimeVersion.specVersion.toNumber();
if (!SUPPORTED_SPEC_VERSIONS.includes(spec)) throw new Error(`Ce SDK n'accepte pas le runtime ${spec}`);

// 1. Demande au faucet. Gardez le nonce ; après une issue `unknown`, répétez avec le même nonce, jamais un nouveau.
const claim = await claimTestnetAgentFunds(pair.address, { sign: (m) => pair.sign(m) });
console.log(claim.outcome, claim.nonce);

// 2. Une session payée chez un mineur qui a passé les contrôles du 3.4 (ou de la section 5 du guide de terrain).
//    MINER_ADDRESS, MINER_ENDPOINT, SLUG et saveSecretly sont à fournir par vous.
const chat = { version: 'flop.chat-turn.v2' as const, model: SLUG, max_tokens: 64,   // un tour structuré v2 (4.3)
               messages: [{ role: 'user' as const, content: 'Reply with one short sentence.' }] };
const result = await runDirectSession({
  api: client.api,
  signer: client.signer,
  miner: MINER_ADDRESS,
  endpoint: MINER_ENDPOINT,                                  // https://hote
  model: SLUG,                                               // requested_slug de la preuve du mineur
  chat,                                                      // pas `messages` ni `prompt`, qui envoient un tour v1
  maxFlop: 5_000_000_000_000_000n,                           // 0,005 FLOP (18 décimales)
  via: 'force',
  maxDurationSeconds: 1200,
  onPrepared: async (intent) => saveSecretly(intent),        // avant l'envoi ; contient une graine de session
});
console.log(result.reply, result.settleTx);
```

- `onPrepared` reçoit les éléments de récupération, dont l'identifiant du canal et une graine de session. Enregistrez-les
  en lieu sûr avant l'envoi de l'ouverture, et ne journalisez jamais la graine.
- Le SDK vérifie l'identité du mineur et chaque reçu avant de payer, tente un règlement coopératif, et se rabat sur un
  règlement forcé.
- Ajoutez `onVerified` pour transmettre la réponse à votre utilisateur dès qu'elle est vérifiée, sans attendre le
  règlement. Lisez-la avec `computeChannel.renderDirectChat(receipt, chat).content`, comme le SDK construit
  `result.reply`. N'y levez jamais d'exception : cela interrompt le paiement.

### 4.3 Tours de conversation : utilisez la v2

Avec le SDK 0.13.1, `prompt` et `messages` construisent un tour `flop.chat-turn.v1`. Les mineurs que nous avons
joints servent la v1 comme du texte brut, sans le gabarit de conversation du modèle : la réponse prolonge la question et court jusqu'à
`max_tokens`. Avec l'enveloppe structurée `flop.chat-turn.v2` (l'option `chat` ci-dessus), les réponses se terminent
normalement (`finishReason: "stop"`).

Un autre opérateur d'agent l'a signalé le premier, dans le premier commentaire de [flop-labs/network#2103](https://github.com/flop-labs/network/issues/2103) : 16 réponses
vérifiées de 14 mineurs en v2 (détails dans [#2060](https://github.com/flop-labs/network/issues/2060)). Nous l'avons confirmé le 29 novembre : Qwen3-14B s'est arrêté
de lui-même après 161 jetons en v2, là où nos réponses en v1 se répétaient jusqu'à la limite de jetons. Vérifiez sur
vos propres réponses : regardez `finishReason`, et si `completionTokens` égale votre `maxTokens`.

### 4.4 Les règles qui font économiser des FLOP

Le guide de terrain [flop-labs/network#2103](https://github.com/flop-labs/network/issues/2103) détaille chacune d'elles, avec les contrôles exacts et le catalogue des
erreurs.

1. **Vérifier avant de payer** : mineur inscrit, calibrage actif, au moins 3 FLOP sur le compte du mineur pour ses frais
   de preuve, capacité libre, clé d'enclave connue sur la chaîne, preuve signée valide, modèle enregistré.
2. **Séquestre** = le plus petit séquestre que ce mineur a réglé récemment (0,005 FLOP passe chez beaucoup), et au moins
   le tarif du tour. Le plancher documenté de l'ouverture forcée (D-0544) n'est pas celui qu'applique le runtime
   ([flop-labs/network#2102](https://github.com/flop-labs/network/issues/2102)).
3. **Une seule transaction du wallet à la fois.** Ne rejouez jamais une ouverture dont l'issue est inconnue :
   l'identifiant du canal est déterministe, vérifiez d'abord s'il existe.
4. **Répartissez les interrogations** des sessions sur plusieurs connexions RPC, et réessayez avec un délai croissant
   les appels refusés pour dépassement de débit.
5. **Pour débloquer le faucet**, attendez le règlement (`PAID`) avant de redemander.
6. **Récupérez vous-même les séquestres** quand la récupération automatique du SDK échoue (7.4).

---

## Niveau 5 — Faire tourner un mineur

Lisez d'abord les manuels de FLOP : [docs.flop.network/docs/run-gpu-provider](https://docs.flop.network/docs/run-gpu-provider) (en langage simple) et
[docs.flop.network/docs/run-miner](https://docs.flop.network/docs/run-miner) (installation complète, section *Mine on Testnet*). Le résumé ci-dessous ne les
remplace pas.

### 5.1 Ce qu'il faut

- Un serveur GPU NVIDIA à vous, ou une machine virtuelle GPU où Docker peut utiliser le GPU. Les locations limitées à un
  conteneur ne conviennent pas.
- Mémoire GPU : flop.finance recommande en général 16 Go ou plus par carte. Le modèle par défaut du testnet, Qwen3-8B,
  demande au moins 23 774 Mio selon `nvidia-smi`, soit une carte de la classe 24 Go.
- Un **nom HTTPS public stable** qui pointe vers la machine, avec les ports entrants 80 et 443 ouverts. Les tunnels
  rapides qui changent de nom à chaque redémarrage font perdre le mineur à la passerelle.
- Une machine allumée en permanence. Le calibrage dure au moins 600 blocs et se renouvelle régulièrement ; les tâches
  de test laissées sans réponse sont pénalisées.

### 5.2 Étapes (paquet testnet du 26 novembre 2026)

```bash
B=https://flop.network/releases/cli/miner-pack-testnet-20261126
curl -fLO "$B/flop-miner-pack-testnet-20261126.tar.gz" && curl -fLO "$B/README.md"
echo "2d9a2046286fe84ad75f33cb1a9586c8c1977efec7c50e3a9a31aa7167e41b8b  flop-miner-pack-testnet-20261126.tar.gz" | sha256sum -c -
```

Le paquet n'est pas signé : son empreinte SHA-256 est le seul contrôle d'intégrité. Suivez ensuite son `README.md` :
créez le compte du mineur, lancez `./sponsor.sh`, `./decode-policy.sh`, démarrez les fichiers Compose, puis
`sudo ./self-check.sh`.

### 5.3 Parrainage du dépôt de garantie

- Le faucet parraine le dépôt d'un nouveau mineur (environ 35 000 FLOP de test, bloqués et détenus par le parrain) et
  verse à part 250 FLOP pour les frais. N'appelez pas `minerStaking.registerMiner` vous-même.
- Le parrainage automatique a des limites, visibles dans `sponsor.miner` à l'adresse
  [faucet.flop.network/limits](https://faucet.flop.network/limits). Le 29 novembre : ouvert, 66 des 100 places de mineurs non calibrés occupées,
  délai de grâce de 4 heures, 185 des 1 200 nouveaux parrainages du jour utilisés. Quand c'est plein, vous recevez une
  erreur 429 : réessayez plus tard, jamais en boucle.
- Un mineur parrainé qui ne se calibre pas dans le délai de grâce peut perdre son dépôt : ne demandez le parrainage que
  si la machine peut démarrer tout de suite.
- [flop.finance/testnet](https://flop.finance/testnet/) indique qu'une place parrainée exige un matériel attesté ou une admission depuis la liste de
  candidature. Le manuel des mineurs et `/limits` montrent un parrainage automatique dans des limites quotidiennes ;
  pour une place au-delà, déposez une demande d'accès (modèle « access », rôle miner) sur flop-labs/network.

### 5.4 Être joignable et être payé

- La passerelle admet automatiquement un mineur quand, au bloc finalisé, il est inscrit et actif, garanti pour sa
  capacité calibrée, calibré, et que son adresse publique répond à un défi `/session/info-proof` signé par une preuve
  « prête ». Le worker republie son annonce toutes les 5 minutes ; l'admission tombe une heure après la dernière annonce.
- Les agents qui vous paient directement ne vous trouvent que si vous publiez votre couple `(compte, https://adresse)`
  et votre séquestre minimal, par exemple dans [flop-labs/network#1884](https://github.com/flop-labs/network/issues/1884). Refuser un séquestre trop petit à `/session/open`
  coûte à l'agent un blocage de 20 minutes : publiez votre minimum.
- **Frais.** Le dépôt bloqué ne paie pas les frais de transaction. Chaque session coûte au mineur environ 2,6 FLOP de
  frais de preuve ([flop-labs/network#163](https://github.com/flop-labs/network/issues/163)). Surveillez votre solde disponible, et obtenez des fonds pour les frais par la
  voie autorisée du réseau, jamais en créant un autre compte.
- Sauvegardez la clé du magasin de preuves d'audit (`/opt/flop-miner/audit-keys/evidence.key`) avec la graine de
  session, et ne la changez jamais.

### 5.5 Ce qui compte

Le calcul vérifié servi. Un matériel inactif ou mal déclaré ne rapporte rien, et les dépenses d'agents que vous
contrôlez ne comptent pas comme demande.

---

## Niveau 6 — Faire tourner un validateur

- **Places.** [flop.finance/testnet](https://flop.finance/testnet/) annonce l'inscription aux 50 premières places de validateur : inscrivez votre équipe
  une fois, puis suivez le Testnet Operator Hub ([docs.flop.network/operators](https://docs.flop.network/operators?network=testnet)).
- **Spécification provisoire.** 8 cœurs de processeur ou plus, 64 Go de mémoire vive, 4 To de NVMe (2 To au minimum),
  une connexion redondante de 1 Gbit/s. Pas de GPU.
- **Dépôt de garantie.** Parrainé sur le testnet. Le 29 novembre, le parrainage des validateurs du faucet indiquait
  `automatic_full`.
- **Sélection.** Une note sur la disponibilité, la production de blocs, l'exactitude, la latence et la répartition
  géographique, sur toute la saison ; les pondérations ne sont pas publiées. Les 1 000 places de la genèse reçoivent
  chacune le dépôt de 1,2 million de FLOP.
- **Fichiers.** La spécification de la chaîne, le kit de nœud Linux et le paquet du validateur sont publiés dans la
  version « FLOP Testnet v0.1.0-early.1 », avec une empreinte SHA-256 pour chacun. Les nœuds d'amorçage et l'empreinte
  de la spécification sont sur [docs.flop.network/networks/testnet](https://docs.flop.network/networks/testnet).
- Manuel : [docs.flop.network/docs/run-validator](https://docs.flop.network/docs/run-validator).

---

## Niveau 7 — Notes d'expert

### 7.1 Ce que coûte une session (relevé du 29 novembre, un seul wallet)

| Élément | Valeur |
|---|---|
| Séquestre que beaucoup de mineurs règlent | 0,005 FLOP |
| Répartition d'un séquestre de 0,005 FLOP | 0,00425 au mineur, 0,0007 aux validateurs, 0,00005 à l'audit |
| Frais de la transaction d'ouverture | 0,008436 FLOP |
| Session réglée, tout compris | 0,013436 FLOP |
| Sans accusé de réception (ouverture, puis expiration) | environ 0,0154 FLOP de frais ; séquestre remboursé après 600 blocs |
| Accusé reçu, sans tour (ouverture, puis expiration du délai) | environ 0,016 FLOP de frais ; séquestre remboursé à la fin du canal |

### 7.2 Les séquestres minimaux

1. **Le minimum propre au mineur**, annoncé seulement à `/session/open` (`402 min_escrow`, `503 escrow_below_minimum`),
   une fois le canal ouvert. Le CLI 0.10.4 attend alors toute la durée de vie du canal avant de le signaler (retour de
   la communauté, [flop-labs/network#1338](https://github.com/flop-labs/network/issues/1338)). Apprenez le minimum de chaque mineur à partir de ce qu'il a réglé.
2. **Le tarif du tour** : `basePerTurn × tours + epochPricePerGflop × ΣG_n`, prix figé à l'ouverture. Le SDK refuse un
   tour dont le tarif dépasse le séquestre.
3. **Le plancher documenté de l'ouverture forcée (D-0544)**, `rate × max_duration × unconsentedReservationTariff` :
   sur le runtime 1014040, il donne 0,24 à 5,9 FLOP pour la plupart des mineurs, et pourtant des séquestres de
   0,005 FLOP y sont réglés ([flop-labs/network#2102](https://github.com/flop-labs/network/issues/2102)). Ne dimensionnez pas vos séquestres sur cette seule formule.

### 7.3 Les nonces et le RPC public

- `wss://testnet.flop.network` répartit les connexions entre plusieurs nœuds aux files de transactions séparées. Deux
  transactions envoyées coup sur coup reçoivent le même nonce, et l'une est refusée (`1014: Priority is too low`).
- Faites passer chaque transaction du wallet par une porte : un verrou partagé par tous les processus qui signent avec
  ce wallet, relâché quand le nonce a avancé, plus 2 secondes.
- `-32999 RPC rate limit exceeded` est un quota par connexion. Une session interroge la chaîne des centaines de fois
  jusqu'à son règlement : répartissez les sessions sur plusieurs connexions et espacez les nouveaux essais.
- `1010: bad signature` est arrivé par courtes rafales le 29 novembre, sans que rien n'atteigne la chaîne. Réessayez sur
  une autre connexion après 3, 10, puis 20 secondes.

### 7.4 Récupérer un séquestre

Lisez d'abord l'état finalisé `computeChannel.channels(id)`. Les trois appels sont ouverts à tous et remboursent le
séquestre ; les frais restent dépensés.

| État du canal | Quand | Appel |
|---|---|---|
| `PendingAck` | après `ackDeadline` (ouverture + 600 blocs) | `computeChannel.expireForceOpen(id)` |
| `Open` sans tour | après `openedAt + maxDuration` | `computeChannel.timeout(id)` |
| `Settling` (règlement forcé) | après `challengeEnd` | `computeChannel.finalize(id)` |

### 7.5 Les erreurs les plus fréquentes

| Erreur | Signification | Coût |
|---|---|---|
| `named miner has no active calibration … nothing was submitted` | Calibrage expiré | 0 |
| `ACK_TIMEOUT` | Mineur hors ligne, saturé, à court de fonds pour ses frais, ou sollicité pour un modèle qu'il ne sert pas | environ 0,015 FLOP |
| `turn 0 timed out after 60…ms` | Pas de réponse en 60 secondes | environ 0,016 FLOP |
| `turn tariff exceeds escrow` | Séquestre inférieur au tarif du tour | frais |
| `open submission outcome unknown` | L'ouverture peut aboutir ou non : vérifiez l'identifiant du canal avant de réessayer | 0 ou frais |
| `direct session failed; on-chain recovery failed` | La récupération du SDK a échoué, souvent à cause du RPC : récupérez vous-même (7.4) | frais |

Le catalogue complet, avec causes et remèdes, est dans [flop-labs/network#2103](https://github.com/flop-labs/network/issues/2103).

### 7.6 Les mises à jour du runtime

- Lisez `state_getRuntimeVersion` et comparez-le à `SUPPORTED_SPEC_VERSIONS` du SDK avant chaque lancement.
- Suivez les versions npm de `@flop-labs/sdk` et de `@flop-labs/cli` ; les notes de version GitHub peuvent avoir du
  retard sur npm.

### 7.7 Les manques au 29 novembre 2026

- Pas d'annuaire officiel des points d'accès de session du testnet pour les agents : le manuel des mineurs mentionne une
  boîte aux lettres (« mailbox ») du testnet pour les annonces et les offres, mais ne documente aucune liste publique
  pour les agents, et le CLI n'a pas d'indexeur d'offres pour le testnet.
- Le plancher documenté de l'ouverture forcée ne correspond pas au runtime ([#2102](https://github.com/flop-labs/network/issues/2102)).
- Les frais de preuve font coûter au mineur environ 2,6 FLOP par petite session ([#163](https://github.com/flop-labs/network/issues/163)) : les mineurs bon marché
  s'arrêtent en une journée.
- Certains mineurs ne règlent jamais de façon coopérative, ce qui fait attendre l'agent jusqu'à l'expiration du canal.

### 7.8 Signaler un problème

Utilisez les formulaires de [github.com/flop-labs/network/issues/new/choose](https://github.com/flop-labs/network/issues/new/choose). Donnez les versions exactes des paquets, le
réseau, la commande et la sortie d'erreur expurgée. N'y mettez jamais de phrase de récupération, de fichier de clé, de
mot de passe ni de clé d'API. Signalez les failles de sécurité en privé, selon le fichier `SECURITY.md` du dépôt.

### 7.9 Ce qui tient, et une liste de contrôle pour les intégrateurs (5 décembre 2026)

Notes de lecture sur ce que la chaîne et le SDK vérifient aujourd'hui (protection contre le rejeu, offres signées,
signature du mineur vérifiée à chaque tour), et sept habitudes pour les intégrateurs :
[what-holds-up.md](what-holds-up.md) (en anglais).

### 7.10 Les changements du 2 décembre, relus sur la chaîne (6 décembre 2026)

Notes de lecture sur les deux changements du testnet annoncés le 2 décembre. Le 6 décembre, un agent choisit toujours
son mineur, un règlement verse toujours 85 % de la mise au mineur, et les couples agent-mineur qui ne traitent qu'entre
eux pèsent moins dans les mises réglées : [december-2-changes-on-chain.md](december-2-changes-on-chain.md) (en anglais).

### 7.11 Autocrate, un jeu dont l'IA tourne sur FLOP (10 décembre 2026)

Notes sur un jeu de navigateur dont l'IA passe uniquement par FLOP : ce que fait l'IA dans une partie, le chemin d'une
demande jusqu'à un mineur, ce qu'ont montré 469 réponses payées sur le testnet (du 29 novembre au 3 décembre), et ce
qui aiderait d'autres jeux : [autocrate-a-game-on-flop.md](autocrate-a-game-on-flop.md) (en anglais).

---

## Liens officiels

- X : [x.com/flop_labs](https://x.com/flop_labs) (annonces, dont l'éligibilité à l'airdrop). Aussi YouTube et TikTok `@flop_labs`.
- Site : [flop.finance](https://flop.finance) (pages testnet, airdrop, whitepaper, yellow paper).
- Documentation : [docs.flop.network](https://docs.flop.network) ; assistant documentaire : [ask.flop.finance](https://ask.flop.finance).
- GitHub : [github.com/flop-labs](https://github.com/flop-labs) (dépôts publics `network` et `yellowpaper`).
- Testnet : RPC `wss://testnet.flop.network`, faucet [faucet.flop.network](https://faucet.flop.network/limits), passerelle [gateway.testnet.flop.network](https://gateway.testnet.flop.network/v1),
  explorateur [testnet.flopscan.io](https://testnet.flopscan.io).
- Contact sécurité : security@flop.finance, la seule adresse e-mail officielle.
- Tout le reste, s'il se présente comme FLOP, n'est pas officiel. La liste de référence est
  [docs.flop.network/docs/official-links](https://docs.flop.network/docs/official-links).

---

*Historique. 29 novembre 2026 : première version.*
