# Générateur de Personnage & Case BD — Documentation

Outil web qui aide à composer, **case par case**, des *prompts* (descriptions
textuelles) destinés à un générateur d'images (Midjourney, DALL·E, Stable
Diffusion, Leonardo, etc.), tout en **gardant les personnages cohérents** d'une
case à l'autre.

- **Fichier** : [`bd.html`](../bd.html)
- **Dépendances** : aucune. Tout (HTML, CSS, JavaScript, icônes) est contenu
  dans un seul fichier. Il fonctionne hors-ligne, il suffit de l'ouvrir dans un
  navigateur ou de le déposer sur un hébergement statique.
- **Langue des prompts** : français.

---

## 1. Le principe

Le problème classique quand on illustre une BD avec une IA : d'une case à
l'autre, les personnages changent de tête, de vêtements, de style… L'outil
sépare donc deux niveaux d'information :

| Niveau | Ce qu'il contient | Fréquence de changement |
|--------|-------------------|--------------------------|
| **L'ADN** (fixe) | Le style graphique + la description de chaque personnage (visage, cheveux, tenue) | On le définit **une fois** |
| **La case** (variable) | Qui est présent, le cadrage, les poses, l'action, l'éclairage, le texte | On le change **à chaque case** |

À chaque case, on repart de l'ADN (identique) et on ne modifie que la partie
« case ». Les descriptions fixes se retrouvent donc **mot pour mot** dans tous
les prompts → l'IA a beaucoup plus de chances de redessiner le même personnage.

---

## 2. L'interface, section par section

### 0. Style graphique BD *(global)*

Définit le rendu visuel commun à **toute la BD**.

- **Style de dessin principal** : un préréglage (Ligne claire franco-belge,
  Manga shonen, Comics américain rétro, Webtoon…) ou **Personnalisé…** pour
  écrire votre propre base de style.
- **Détails de style** : des cases à cocher cumulables (aquarelle, hachures,
  palette rétro, trames manga, papier grainé…). Cochez-en autant que voulu.
- **Autre détail complémentaire** : un champ libre pour ajouter une touche
  (ex. « effet peinture à l'huile, éclairage néon »).

### 1. ADN des personnages *(fixe)*

La fiche d'identité **permanente** de chaque personnage. Pour chacun :

- **Nom / Prénom**
- **Âge & Genre** (ex. « adolescent de 17 ans »)
- **Visage & Cheveux** (ex. « cheveux bruns ébouriffés, lunettes rondes »)
- **Tenue fixe** (ex. « manteau beige oversize, écharpe rouge »)

Boutons **Ajouter** / **Supprimer** pour gérer la distribution (au moins un
personnage requis).

> 💡 Plus les descriptions sont précises et **constantes**, plus les cases
> seront cohérentes. C'est le cœur de l'outil.

### 2. Configuration de la case *(variable)*

Ce qui change à chaque case :

- **Personnages présents** : cochez qui apparaît dans *cette* case. Seuls les
  personnages actifs sont inclus dans le prompt.
- **Plan / Cadrage** : Plan moyen, Gros plan, Plan d'ensemble, Plan à deux,
  Vue de dos, Contre-plongée, Plongée… Chaque option porte une **courte
  description entre parenthèses** rappelant son effet. L'option
  **Personnalisé…** fait apparaître un champ pour décrire librement votre
  cadrage (ex. « plan panoramique en légère contre-plongée, caméra à
  l'épaule »).
- **Expressions & poses par personnage** : pour chaque personnage présent, un
  champ pour sa pose / son émotion **dans cette case** (ex. « a l'air choqué,
  pointe la carte du doigt »).
- **Action & Décor** : ce qui se passe et où (ex. « debout dans une
  bibliothèque poussiéreuse »).
- **Éclairage / Lumière** : l'ambiance lumineuse (ex. « éclairage chaud »,
  « ombres dramatiques »).

#### Texte de la case *(optionnel)*

En cochant **Activer le texte**, deux éléments s'ajoutent :

- **Cartouche** : le récitatif de narration (ex. « Plus tard ce soir-là… »).
- **Bulles de dialogue** : une ou plusieurs répliques, chacune attribuée à un
  personnage présent (bouton **Dialogue** pour en ajouter).

> ℹ️ Les générateurs d'images gèrent le texte de façon inégale. Ces éléments
> décrivent le texte à afficher, mais le rendu final dépend du modèle utilisé.

---

## 3. Comment le prompt est assemblé

Le prompt se met à jour **en direct** dans l'encadré noir. Les éléments sont
concaténés dans cet ordre :

```
[Style complet]. [Personnage 1] ET [Personnage 2] …. [Cadrage]. [Action & décor]. [Éclairage]. [Cartouche]. [Bulles de dialogue].
```

Chaque personnage est décrit ainsi :

```
Nom, un(e) [âge] avec [visage & cheveux], portant [tenue], [expression/pose]
```

### Exemple

Avec les valeurs par défaut, on obtient :

> Case de bande dessinée, style ligne claire, BD franco-belge, traits d'encre
> nets, couleurs en aplat, hachures détaillées à l'encre, palette de couleurs
> rétro. Léo, un(e) adolescent de 17 ans avec cheveux bruns ébouriffés,
> lunettes rondes, portant manteau beige oversize, écharpe rouge, a l'air
> intrigué ET Maya, un(e) adolescente de 16 ans avec carré roux court, taches
> de rousseur, portant sweat à capuche jaune, veste en jean bleue, pointe
> quelque chose du doigt avec surprise. Plan moyen. debout dans une
> bibliothèque poussiéreuse avec des étagères en bois. éclairage chaud et
> chaleureux.

```mermaid
flowchart LR
    A["0. Style graphique<br/>(global, fixe)"] --> P["Prompt de la case"]
    B["1. ADN personnages<br/>(fixe)"] --> P
    C["2. Config de la case<br/>(variable)"] --> P
    P --> Q["Copier / Enregistrer<br/>dans la séquence"]
    Q --> R["Coller dans un<br/>générateur d'images"]
```

---

## 4. Séquence de cases

Un espace pour **construire une planche** case après case :

- **Enregistrer dans la séquence** : mémorise le prompt courant comme une case.
- **Tout copier** : copie l'ensemble des cases (numérotées) en une fois.
- **Télécharger en `.txt`** : exporte la séquence dans un fichier
  `sequence-bd.txt`.
- **Copier** (par case) : récupère le prompt d'une case précise.
- **Vider** : efface la séquence (avec confirmation).

Le flux de travail typique : on règle l'ADN une fois, puis pour chaque case on
ajuste la section 2, on **enregistre**, et on recommence. À la fin, on exporte
toute la planche.

---

## 5. Sauvegarde automatique

Tout l'état (personnages, dialogues, style choisi, cases enregistrées…) est
sauvegardé automatiquement dans le **`localStorage`** du navigateur. Fermer
puis rouvrir la page (sur le même navigateur) **restaure votre travail**.

> ⚠️ La sauvegarde est **locale au navigateur** : elle n'est pas synchronisée
> entre appareils, et une navigation privée ou un nettoyage des données du site
> l'efface. Pour conserver un travail important, utilisez **Télécharger en
> `.txt`**.

---

## 6. Conseils d'utilisation

- **Constance = cohérence** : ne modifiez pas l'ADN entre deux cases si vous
  voulez le même personnage.
- **Détails distinctifs** : donnez à chaque personnage un élément visuel fort
  et unique (lunettes rondes, écharpe rouge…) — l'IA s'y raccroche.
- **Meilleurs résultats en anglais** : la plupart des modèles d'images
  comprennent mieux l'anglais. Vous pouvez saisir vos descriptions directement
  en anglais dans les champs ; l'outil reprend votre texte tel quel.
- **Une action par case** : des prompts trop chargés brouillent le résultat.
- **Réutilisez le prompt comme base** : collez-le dans votre générateur, puis
  ajustez les paramètres propres à l'outil (ratio, seed, etc.).

---

## 7. Aspects techniques

- **Un seul fichier** `bd.html` : structure (HTML), styles (CSS maison, look
  « comic book »), logique (JavaScript) et icônes (sprite SVG en ligne) sont
  tous inclus. **Aucune requête réseau**, aucun CDN.
- **Sécurité de l'affichage** : le texte saisi est échappé avant d'être inséré
  dans la page (pas de casse ni d'injection si vous tapez `"`, `<`, `>`).
- **Presse-papiers** : utilise l'API Clipboard moderne, avec un repli
  automatique si le navigateur la restreint (ex. dans un aperçu en bac à
  sable).
- **Compatibilité** : navigateurs de bureau et mobiles récents (Chrome, Edge,
  Firefox, Safari).
- **Hébergement** : c'est une page statique. Déposez `bd.html` sur n'importe
  quel hébergement de fichiers (le site personnel, GitHub Pages, etc.).
  Depuis la page d'accueil `index.html`, la carte « Générateur de prompts BD »
  y renvoie.

---

## 8. Limites connues

- L'outil **ne génère pas d'images** : il produit uniquement le texte du prompt,
  à coller dans un générateur d'images tiers.
- Il **ne traduit pas** automatiquement : le texte que vous saisissez apparaît
  tel quel dans le prompt.
- La cohérence des personnages **dépend du modèle d'images** utilisé : le prompt
  met toutes les chances de votre côté, mais aucun modèle ne garantit un rendu
  identique à 100 %.
