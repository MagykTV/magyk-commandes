# 🧹 À nettoyer dans Streamer.bot

Ce document liste **tout ce qu'il faut nettoyer ou corriger** dans Streamer.bot.

---

## 🔴 Commandes à SUPPRIMER

### Doublons / vieilles versions

| Commande | Raison | Action |
|---|---|---|
| `!bouh` (action `NUL`) | Doublon — l'autre `!bouh` (action `BOUH`) marche | Supprimer celle qui pointe vers `NUL` |
| `!lurk` (groupe `nutty.gg`) | Doublon — vieille version | Supprimer (garder celle de `LURKS & SB`) |
| `!lurk` (action `LURK` sans groupe) | Doublon | Supprimer |
| `!didi` x2 | 2 commandes vides sans action liée | Supprimer (garder celle qui pointe vers `DISCORD`) |
| `!gambel` | Typo (groupe `COMMANDES`) | Supprimer ou fusionner avec `!gamble` |

### Plus utilisées

| Commande | Raison |
|---|---|
| `!bast` / `!baste` | Overlay baston foiré |
| `!illyria` / `!illiria` / `!iliria` | VIP n'est plus sur la chaîne |
| `!8ball` | Pas utile |
| `!fortune` | Pas utile |
| `!translate` | Pas utile |
| `!so` / `!shoutout` | Marche pas |
| `!scene` | Plus utile |

---

## 🔧 Action à CORRIGER

### `!wheel` — refaire l'action C#

**Comportement actuel (cassé)** :
- Tire un viewer random au hasard
- Lance la roue pour ce viewer SANS prélever de PO

**Comportement attendu** :
1. Le viewer qui tape `!wheel` doit avoir 10 000 PO minimum
2. Lui prélever 10 000 PO
3. Lancer la roue Magyk pour LUI (en mode "channelpoints")
4. Lui appliquer le gain/perte selon la case

**Code suggéré** :

```csharp
using System;

public class CPHInline
{
    public bool Execute()
    {
        string user = args["user"].ToString();
        string userId = args["userId"].ToString();
        long cost = 10000;
        
        // Lecture solde via tawmae LOYALTY POINTS
        // (à adapter selon ta var globale)
        long balance = 0;
        var balRaw = CPH.GetTwitchUserVarById<string>(userId, "points", true);
        long.TryParse(balRaw, out balance);
        
        if (balance < cost)
        {
            CPH.SendMessage($"@{user} Il te manque des PO ! Coût : 10 000 PO, ton solde : {balance:N0}.");
            return true;
        }
        
        // Lance ROUE MAGYK - LOGIQUE en mode channelpoints
        CPH.SetArgument("mode", "channelpoints");
        CPH.SetArgument("targetUser", user);
        CPH.SetArgument("targetUserId", userId);
        CPH.SetArgument("subMultiplier", "1");
        
        // Note : le coût de 10K sera prélevé par !wheel,
        // la roue applique ensuite gain/perte sur le résultat
        // (le coût est juste pour empêcher le spam, le gain peut être 0 ou plus)
        
        CPH.RunAction("ROUE MAGYK - LOGIQUE");
        return true;
    }
}
```

⚠️ Tu peux ajuster selon ce que tu veux exactement (le coût est-il "perdu d'office" ou "récupéré si gain" ?).

---

## ⚠️ Conflits d'alias à régler

| Alias en double | Garder dans | Virer dans |
|---|---|---|
| `!roulette` | `!gamble` (LOYALTY POINTS) | `!russianroulette` (nutty.gg) |
| `!points` | `!po` (Get Points Balance) | `!plus` (Plus Program) |
| `!enter` | `!baston` (Rumble) | `!raffle` (Tombola) — utilise `!raffle` |
| `!back` | `!retour` (Lurk End) | `!previous` (Spotify) — pas grave d'après toi |

---

## 📋 Comment supprimer une commande dans SB

1. Onglet **Commands**
2. Click droit sur la commande → **Delete**
3. Confirme

⚠️ La suppression de la commande **ne supprime pas l'action liée**. Si tu veux aussi virer l'action, va dans **Actions** et delete séparément.

---

## ✅ Après nettoyage

Une fois les ~13 suppressions et la correction de `!wheel` faites :
1. Re-exporte tes commandes via SB
2. Envoie-moi le nouveau export
3. Je régénère le site avec les commandes propres

---

## 📊 État final attendu

- **143 commandes** dans SB actuellement
- **~130 commandes** après nettoyage
- **124 commandes** affichées sur le site (certaines sont fusionnées en alias)

**Le site est déjà à jour avec la version "propre" donc pas besoin de régénérer après nettoyage SB sauf si tu veux mettre à jour le compte de commandes.**
