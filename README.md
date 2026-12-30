# Présentation interactive : structures de données probabilistes

Toute la soutenance (30 min, les 22 diapos du PowerPoint et leurs notes) se fait depuis cette page : diapositives reveal.js, simulateurs, votes, et **zones de code qui s'exécutent vraiment** (Python dans le navigateur, commandes Redis sur le conteneur).

Page React construite comme le projet `learning` : Vite, Tailwind CSS v4 avec le plugin typography, police Fira Sans, et un contenu écrit en **MDX**.

Le dépôt contient deux choses indépendantes, chacune avec son propre conteneur Redis :

| | À quoi ça sert | Conteneur |
| --- | --- | --- |
| [La démo interactive](#lancer-la-démo) | présenter dans le navigateur | `redis-proba`, port 6390 |
| [Le workplan](#utiliser-le-workplan) | refaire le banc d'essai de la vidéo à la main, dans un terminal | service `redis` de `demo/compose.yaml`, aucun port exposé |

## Lancer la démo

**Prérequis :** Docker Desktop démarré, et Node.js 22.12 ou plus récent.

Toutes les commandes se tapent dans le dossier qui contient ce README.

1. Démarrer Redis Stack (pour les consoles Redis et la mesure en direct) :

   ```bash
   docker run -d --name redis-proba -p 6390:6379 redis/redis-stack-server
   ```

   Les fois suivantes, le conteneur existe déjà : `docker start redis-proba` suffit.

2. Installer les dépendances (la première fois seulement) :

   ```bash
   npm install
   ```

3. Lancer la page, puis ouvrir http://localhost:3000 :

   ```bash
   npm run dev
   ```

   Le jour J, de préférence : `npm run build` puis `npm run preview` (même adresse).

4. Pour arrêter : `Ctrl+C` dans le terminal, puis `docker stop redis-proba`.

Les commandes Redis passent par le serveur Vite (`server/redisApi.ts`) : un simple `dist/` ouvert sans serveur n'exécute que le Python. Pour utiliser un autre Redis, définir la variable `REDIS_URL` (par défaut `redis://localhost:6390`).

Python tourne avec Pyodide, copié dans `public/pyodide` au lancement (`npm run dev` ou `npm run build`) : une fois les dépendances installées, aucune connexion Internet n'est nécessaire.

### En cas de problème

| Message | Solution |
| --- | --- |
| « Redis injoignable » | démarrer Docker Desktop, puis `docker start redis-proba` |
| le nom `redis-proba` est déjà utilisé | le conteneur existe déjà : `docker start redis-proba` |
| la page n'est pas sur le port 3000 | le port est occupé : ouvrir l'adresse affichée par Vite dans le terminal |

## Utiliser le workplan

[`demo/workplan.md`](demo/workplan.md) est le déroulé de la démonstration filmée : les commandes à copier, dans l'ordre, pour comparer SET, HyperLogLog et filtre de Bloom sur les mêmes identifiants. Il ne demande que Docker, ni Node.js ni la page web.

1. Depuis PowerShell, démarrer Redis 8 et entrer dans le conteneur :

   ```powershell
   cd demo
   docker compose up -d --wait
   docker compose exec redis bash
   ```

2. **Dans le conteneur**, copier les blocs du workplan section par section :

   | Section | Ce qu'on y fait |
   | --- | --- |
   | 0. Préparation | générer les identifiants (`ids.txt`) et les absents (`absents.txt`) |
   | 1. SET | insérer, relever la mémoire |
   | 2. HyperLogLog | insérer, relever la mémoire et l'erreur d'estimation |
   | 3. Filtre de Bloom | insérer, comparer les faux positifs mesurés à la théorie |
   | 4. Tableau final | afficher la mémoire des trois structures |
   | 5. Essai à 5 millions | facultatif : même essai avec des clés `…5m`, puis comparaison 1 M / 5 M |

3. Pour finir (section 6) : `exit`, puis `docker compose down` depuis PowerShell. Les données de l'essai sont supprimées.

À savoir :

- **Suivre l'ordre.** Les sections 1 à 3 utilisent le fichier créé en section 0, et l'erreur du HyperLogLog se calcule par rapport au SET.
- **Rester dans le même terminal.** Les variables (`N`, `N5`…) disparaissent si l'on quitte le conteneur. En y revenant, refaire `cd /tmp` et `N=1000000` ; les fichiers et les clés sont conservés jusqu'à `docker compose down`.
- **Pour recommencer**, reprendre à la section 0 : elle efface les anciennes clés. Sans cela, `BF.RESERVE` échoue car le filtre existe déjà.
- **Les taux varient** légèrement à chaque essai, car les identifiants sont aléatoires. Le tableau de la section 4 donne des résultats de référence.

## Présenter

Cliquez sur la diapo, puis :

| Touche | Effet |
| --- | --- |
| Espace, → | étape suivante (fragment ou diapo) |
| ← | retour |
| F | plein écran |
| S | vue présentateur : notes, minuteur, diapo suivante |
| Échap | vue d'ensemble |

Le bouton « Notes sous la diapo » affiche les notes du présentateur sous la diapo, sans seconde fenêtre. Dans une diapo, simulateurs, votes et zones de code gardent les proportions de la page (texte de 16 px) et sont agrandis d'un seul facteur, jusqu'à ×2,2 ; ce facteur baisse automatiquement si la diapo déborde ou si une ligne de code serait coupée. Une zone de code seule sur sa diapo affiche le code à gauche et la sortie à droite. Si cela ne suffit pas, toute la diapo est réduite ; pour l'éviter, raccourcissez-la dans le MDX.

## Écrire les diapos

Tout est dans `src/content/demo.mdx`, entre `:::::deck` et `:::::`. La syntaxe est celle de learning :

```mdx
# Les quatre structures          ← nouvelle partie (diapo de section)

## Bloom Filter                  ← nouvelle diapo et son titre

Texte toujours visible.

. . .

Apparaît au clic suivant.

:::incremental
- un point par clic
- puis un autre
:::

::::columns
:::column
Colonne gauche
:::
:::column
Colonne droite
:::
::::

:::notes
[2:00 → 3:00 · 1 min] Ce que je dis à l'oral.
:::
```

Pour des colonnes de largeurs différentes (par exemple un simulateur à côté d'un texte court) : `::::columns{ratio="3:2"}`.

`---` crée une diapo sans titre. `<Deck.Standout>` crée une diapo de transition sur fond sombre.

### Zones de code exécutables

````mdx
<Python title="Bloom en Python">

```python
print("Ctrl+Entrée pour exécuter")
```

</Python>

<RedisConsole title="Le même filtre dans RedisBloom">

```redis
BF.RESERVE bf:ip 0.01 1000000
BF.ADD bf:ip 10.0.0.1
BF.EXISTS bf:ip 10.0.0.1
```

</RedisConsole>
````

Laissez une ligne vide autour du bloc de code. Le code reste modifiable pendant la présentation ; « Code d'origine » le rétablit. La console Redis a aussi une invite `redis>` pour taper une commande à la main.

### Autres éléments interactifs

- `<Vote id="debut" choices={{ A: '…', B: '…' }} />` : comptage à main levée ; `compare="debut"` affiche un vote précédent.
- `<LiveBench />` : lance SET, HyperLogLog et Bloom sur Redis à l'instant (10 k à 1 M identifiants) et affiche la mémoire mesurée.

## Où modifier quoi

| Je veux changer…                         | Fichier                                   |
| ---------------------------------------- | ----------------------------------------- |
| les diapos, leurs notes, le texte          | `src/content/demo.mdx`                    |
| le lecteur de diapos (touches, notes, ajustement) | `src/components/Deck.tsx`, `deck.css` |
| les zones Python et Redis                | `src/components/code.tsx`, `server/redisApi.ts` |
| un simulateur (Bloom, Cuckoo, HLL, CMS)  | `src/demos/*.tsx`                         |
| les graphiques et le tableau des mesures | `src/demos/Measures.tsx`                  |
| les exercices (choix multiple, sondage, association) | `src/components/exercises.tsx` |
| les encadrés Définition, Remarque…       | `src/components/Environment.tsx`          |
| la barre du haut, la table des matières  | `src/components/Layout.tsx`, `Page.tsx`   |
| les couleurs des structures, la police   | `src/style.css`                           |

## Écrire dans le MDX

Le MDX est du Markdown dans lequel on peut placer des composants.

Encadrés, comme dans learning :

```mdx
:::remark[Un titre facultatif]
Le texte de la remarque.
:::
```

Types disponibles : `definition`, `example`, `remark`, `exercise`, `question`, `info`, `measure`.

Exercices :

```mdx
<Sequence>
  <MultipleChoice choices={{ A: 'Certaine', B: 'Probable' }} answer="A" explanation="Un bit vaut 0.">
    Le filtre répond « absent ». Que vaut cette réponse ?
  </MultipleChoice>
  <Poll id="vote" choices={{ A: 'Oui', B: 'Non' }}>Votre avis ?</Poll>
</Sequence>
```

Simulateurs et leurs réglages : `<BloomFilter m={32} k={3} />`, `<HyperLogLog b={6} />`, `<CountMinSketch d={4} w={12} stream="..." />`.

Valeurs mesurées dans le texte : `{bytes(last.hll)}`, `{nf(last.n)}` (importées en haut du fichier).
