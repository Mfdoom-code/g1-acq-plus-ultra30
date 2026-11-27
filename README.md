# g1-acq-ultra30 — G1 ACQ Plus v9.6.0 patché (template Ultra 30TB ₺2.949,99)

Patch de [`Dgkncn/g1-acq-plus`](https://github.com/Dgkncn/g1-acq-plus) **v9.6.0**
(fork de [`crhywun/g1-acq`](https://github.com/crhywun/g1-acq)) qui ajoute deux
templates dans la console locale `https://one.google.com/g1-sku-report` :

| Template | Effet |
|---|---|
| **🇹🇷 土区 Ultra 30TB (20x) · ₺2,949.99 · 仅 30TB** (`tr-ultra-30tb-only`) | `replaceAll: true` — **efface** les autres règles et n'installe que `g1.ios.30tb.ai.pro.m` → `g1.ios.30tb.m` |
| **🇹🇷 土区 Ultra 30TB (20x) · ₺2,949.99 · 保留现有规则** (`tr-ultra-30tb-plus-pro`) | `replaceAll: false` — **ajoute** la règle 30 TB **en gardant** les autres (ex. « 1 元开 Pro ») |
| **🇹🇷 土区 Ultra 30TB (20x) · ₺2,949.99 · 自动前缀（覆盖所有变体）** (`tr-ultra-30tb-auto`) | **préfixe** `g1.ios.30tb.` → `g1.ios.30tb.m` — couvre **toutes** les variantes 30 TB envoyées par l'app (`.ai.pro.m`, `.ai.pro.m.v2`, `.ai.pro.month`…) |
| **🇹🇷 土区 Ultra 20TB (5x) · ₺1,989.99 · 自动前缀** (`tr-ultra-20tb-auto`) | **préfixe** `g1.ios.20tb.` → `g1.ios.20tb.m` — idem pour le 20 TB |

## Installation

### Module (recommandé)

Dans Shadowrocket : `Configuration` → `Modules` → `+` → ajouter l'URL :

```
https://raw.githubusercontent.com/Mfdoom-code/g1-acq-plus-ultra30/main/g1-acq-v9.6.0-ultra30.sgmodule
```

Puis **activer** le module, **décocher** l'ancien « G1 ACQ Plus v9.6.0 », et **reconnecter**.

> Les `script-path` du module sont **épinglés sur un commit SHA** : les scripts ne
> changeront pas sous vos pieds, même si `main` evolve.

### Sans hébergement (30 secondes)

La console v9.6.0 d'origine a déjà un **éditeur de règles manuel** :

1. Safari → `https://one.google.com/g1-sku-report`
2. Gestion des règles → **ajouter** :
   - source : `g1.ios.30tb.ai.pro.m`
   - cible : `g1.ios.30tb.m`
   - type : `exact`
   - activé : ✔
3. **Désactiver** la règle `g1.ios.20tb.m.v2` → `com.google.gemini.2tb.ai.m.3month_ip_99p`
   (sinon les deux règles se disputent le même plan).
4. Enregistrer → reconnecter Shadowrocket → quitter complètement l'app Google → rouvrir.

## Utilisation

1. Console → section **预制映射模板** → **应用模板** sur le template voulu.
2. Reconnecter Shadowrocket, tuer complètement l'app Google, rouvrir Google One 管理.
3. Sur la page d'upgrade, cliquer la carte **「Ultra 20x (30 TB)」**
   (c'est elle qui porte le SKU source `g1.ios.30tb.ai.pro.m`).
4. Lire le récapitulatif App Store : produit **Google AI Ultra**, devise **TRY**,
   montant (公开报价 ₺2.949,99/mois), renouvellement.
5. Refermer le sheet **sans valider** si le montant ne convient pas.

## Vérification

```sh
node verify.cjs
```

Contrôle : les 2 templates apparaissent dans la page, `applyPreset` enregistre la
bonne règle (HTTP 303), le script de réponse réécrit bien
`g1.ios.30tb.ai.pro.m` → `g1.ios.30tb.m`, le mode « conserve les règles » ajoute
sans écraser, et les réponses hors `/ai?` restent intactes.

Non-régression : la suite d'origine du repo donne **13 pass / 18 fail avant et après**
le patch (les 18 échecs sont les assertions héritées de la v7.6, pas des régressions).

## Avertissement

₺2.949,99 est le **prix public turc** du Google AI Ultra (30 TB) — ce n'est pas une
promotion, mais un ancien SKU Apple Store jamais revalorisé en Turquie. Le montant
réel, la période et l'éligibilité ne sont garantis que par le récapitulatif App Store.
Google peut retirer ces SKU à tout moment ; le fil linux.do 3216273 montre des
utilisateurs ayant obtenu un remboursement Apple après achat sur un SKU retiré.

## Crédits

- `crhywun/g1-acq` — architecture d'origine, moteur de règles, collecte passive.
- `Dgkncn/g1-acq-plus` v9.6.0 — namespace `com.google.gemini`, presets de sonde 10 slots.
- `@cehomecambodia-lang` (PR #3) et `@duwqijlk` (PR #8) — mappings Ultra et « 1 元开 Pro ».
