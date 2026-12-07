# WoW Forever sous Linux (Lutris + Battle.net) : réparer les touches 2, 7, 8, 9, 0 en AZERTY

> 🇬🇧 *English summary at the bottom.*

Tu joues à **World of Warcraft: Forever** sous Linux avec **Lutris** et **Battle.net**, et tu as un clavier **AZERTY** ? Il arrive que certaines touches de la rangée du haut ne fassent rien dans la barre d'action, alors qu'elles fonctionnent pour écrire dans le chat. Ce guide explique pourquoi, et comment le corriger.

## Symptôme

- Les touches **2 (é)**, **7 (è)**, **8 (_)**, **9 (ç)** et **0 (à)** de la rangée du haut ne déclenchent pas les sorts de la barre d'action.
- Les touches **1 (&)**, **3 (")**, **4 (')**, **5 (()** et **6 (-)** fonctionnent normalement.
- Le pavé numérique fonctionne.

## Configuration testée

| Élément | Version |
|---|---|
| Jeu | World of Warcraft: Forever (dossier `_forever_`), lancé par Battle.net |
| Lanceur | Lutris, runner Wine |
| Wine | `wine-staging-wow64` 11.16 |
| Bureau | KDE Plasma, session **X11** |
| Clavier | Français AZERTY (`fr`, variante `azerty`) |
| Méthode de saisie | IBus (`XMODIFIERS=@im=ibus`) |

## Les deux causes

### 1. IBus capte les touches accentuées (cause principale)

IBus, l'outil qui gère la saisie des caractères spéciaux, intercepte les touches qui produisent un caractère accentué (é, è, ç, à). Wine reçoit alors une touche **vide** (code 0) au moment de l'appui, et la vraie touche seulement au relâchement. WoW déclenche les sorts à l'appui, donc rien ne se passe.

On le voit avec le journal clavier de Wine (`WINEDEBUG=+key`) :

```
X11DRV_KeyEvent type 2, window ..., state 0x0000, keycode 0     <- appui : touche vide
X11DRV_KeyEvent type 3, window ..., state 0x0012, keycode 11    <- relâchement : vraie touche
```

### 2. Wine ne connaît pas la variante « azerty »

Si la disposition du clavier est réglée sur « Français (AZERTY) » (`fr` + variante `azerty`), Wine ne la reconnaît pas :

```
fixme:keyboard:klid_from_xkb_layout Unknown variant "azerty"
```

Il fabrique alors sa propre table de touches au lieu d'utiliser la vraie disposition française de Windows. Avec la disposition **Français** standard (`fr` sans variante), Wine utilise la bonne table (`klid 0000040c`). C'est ce qui a réparé la touche 8.

## La correction

### Étape 1 : désactiver IBus pour Battle.net (dans Lutris)

Dans Lutris : clic droit sur Battle.net → **Configurer** → onglet **Options système** → **Variables d'environnement**, ajouter :

| Clé | Valeur |
|---|---|
| `XMODIFIERS` | `@im=none` |
| `LC_ALL` | `fr_FR.UTF-8` |

Ou directement dans le fichier de la fiche Lutris (`~/.config/lutris/games/battlenet-<id>.yml`) :

```yaml
system:
  env:
    LC_ALL: fr_FR.UTF-8
    XMODIFIERS: '@im=none'
```

IBus est désactivé **uniquement** pour Battle.net et WoW. Le reste du système continue de l'utiliser.

> `LC_ALL` ne règle pas le problème à lui seul, mais une valeur vide (`LC_ALL: ''`, mise par défaut par certains scripts d'installation) n'est pas conseillée.

### Étape 2 : utiliser la disposition « Français » standard

Les touches restent exactement au même endroit, seule l'étiquette change.

**Sous KDE :** Configuration du système → Clavier → Dispositions → cocher « Configurer les dispositions » → ajouter **Français** (sans « (AZERTY) ») et retirer « Français (AZERTY) » → Appliquer.

**Pour tout le système (Fedora, Arch…) :**

```bash
sudo localectl set-x11-keymap fr pc105 "" ""
```

**Pour tout le système (Debian, Ubuntu et dérivées)** : `localectl` y répond « Setting X11 and console keymaps is not supported in Debian ». Il faut modifier `/etc/default/keyboard` à la place, puis se déconnecter et se reconnecter :

```bash
sudo sed -i 's/^XKBVARIANT=.*/XKBVARIANT=""/' /etc/default/keyboard
```

**Pour tester sans rien changer de façon permanente** (perdu au redémarrage) :

```bash
setxkbmap -layout fr -variant ""
```

### Étape 3 : tout relancer

Les réglages ne s'appliquent qu'au démarrage de Battle.net, car WoW les reprend de Battle.net :

1. Quitter WoW.
2. Quitter complètement Battle.net (logo en haut à gauche → Quitter).
3. Relancer Battle.net depuis Lutris, puis WoW Forever.

## Vérifier que c'est bien appliqué

Pendant que WoW tourne :

```bash
tr '\0' '\n' < /proc/$(pgrep -x Wow.exe)/environ | grep -E '^(XMODIFIERS|LC_ALL)='
```

Résultat attendu :

```
XMODIFIERS=@im=none
LC_ALL=fr_FR.UTF-8
```

## Diagnostiquer soi-même

Pour voir ce que Wine reçoit à chaque frappe, ouvrir un Bloc-notes dans le préfixe Wine avec le journal clavier, taper les touches de la rangée du haut, puis lire le journal :

```bash
WINEPREFIX=~/Games/battlenet WINEDEBUG=+keyboard,+key \
  ~/.local/share/lutris/runners/wine/<version-wine>/bin/wine notepad > kbd.log 2>&1
grep -E 'X11DRV_KeyEvent type|Unknown variant' kbd.log
```

- Une ligne `type 2 ... keycode 0` signifie qu'une méthode de saisie (IBus, Fcitx…) intercepte la touche → étape 1.
- `Unknown variant "azerty"` signifie que la disposition n'est pas reconnue → étape 2.

## Astuce : lancer WoW Forever en ligne de commande

Le code produit de WoW Forever pour Battle.net est `WoWF` :

```bash
WINEPREFIX=~/Games/battlenet \
  ~/.local/share/lutris/runners/wine/<version-wine>/bin/wine \
  "C:\\Program Files (x86)\\Battle.net\\Battle.net.exe" --exec="launch WoWF"
```

## Autres conseils trouvés pour WoW + Lutris

Ce sont des retours de joueurs, non testés ici :

- Si Battle.net plante ou si la connexion pose problème : désactiver **Esync** et **Fsync** dans les options du runner.
- Utiliser DirectX 11 ou 12 dans le jeu. DirectX 9 ne fonctionne plus.
- Toujours mettre à jour le jeu par Battle.net, ne pas lancer `Wow.exe` directement.

---

## 🇬🇧 English summary

**Problem:** WoW Forever on Linux (Lutris + Battle.net, Wine 11, X11) with a French AZERTY keyboard: the top-row keys 2 (é), 7 (è), 8 (_), 9 (ç) and 0 (à) don't trigger action bar slots.

**Causes and fixes:**
1. **IBus swallows the key press** for accented keys: Wine gets `keycode 0` on press. Fix: add `XMODIFIERS=@im=none` to the Battle.net game's environment variables in Lutris.
2. **Wine doesn't recognize the xkb variant `azerty`** (`Unknown variant "azerty"`). Fix: use the plain `fr` layout (no variant), e.g. `sudo localectl set-x11-keymap fr pc105 "" ""`, or on Debian/Ubuntu set `XKBVARIANT=""` in `/etc/default/keyboard`.

Then fully quit and restart Battle.net so WoW inherits the new environment.

---

`#wow-forever` `#world-of-warcraft` `#lutris` `#wine` `#battlenet` `#linux` `#azerty` `#clavier` `#keyboard` `#ibus`
