# Formation Claude — le guide pratique

Guide de formation interne à **Claude** (Anthropic), destiné aux collaborateurs non-techniciens.

**→ [Consulter le guide](https://vbouin.github.io/formation-claude/)**

---

Deux niveaux, accessibles par les onglets en haut de page.

## Niveau 1 — Les bases (`index.html`)

| Module | Sujet |
|---|---|
| 01 | Comprendre l'outil — conversation vs agent, choisir son moteur, régler l'effort |
| 02 | Les compétences et les connecteurs |
| 03 | Briefer — les cinq ingrédients d'une consigne qui marche |
| 04 | Fichiers, données et sources de vérité |
| 05 | Artefacts et automatisations |
| 06 | Contrôle qualité — rester le chef |
| 07 | Le changement de posture métier |
| 08 | Crédits, limites d'usage et productivité |
| 09 | Sécurité, confidentialité et limites |

Plus : un catalogue de cas d'usage filtrable, quatre outils interactifs (sélecteur de moteur, générateur de brief, quiz de validation, checklist), et un mémo imprimable.

## Niveau 2 — Avancé (`claude-code.html`)

Pour ceux qui l'utilisent déjà quotidiennement. Le sujet n'est plus la consigne, mais le **contexte** : ce que Claude a réellement sous les yeux quand il répond.

| Chapitre | Sujet |
|---|---|
| 01 | Les six couches du contexte |
| 02 | Pourquoi la qualité se dégrade quand la conversation s'allonge |
| 03 | Le cycle agentique — un agent boucle, il ne répond pas |
| 04 | Les trois gestes : vider, compacter, rembobiner |
| 05 | `CLAUDE.md` — donner une mémoire au projet |
| 06 | Interroger un corpus : quatre approches |
| 07 | Capitaliser une méthode en compétence réutilisable |
| 08 | Hygiène : le contexte comme surface d'attaque |
| 09 | Synthèse et premiers gestes |

## Outils interactifs

- **Le sélecteur de moteur** — quatre questions, une recommandation de modèle et de niveau d'effort.
- **Le générateur de brief** — un formulaire en cinq champs qui assemble une consigne prête à coller.
- **Le catalogue de cas d'usage** — des prompts éprouvés, filtrables par famille de tâche.
- **Le quiz de validation** — douze questions pour vérifier ce qui est acquis.
- **La checklist** — cochable, mémorisée dans le navigateur.

## Technique

Deux pages autonomes, sans dépendance à installer : `index.html` et `claude-code.html`.
Seules ressources externes : Tailwind CDN et Google Fonts. Tous les schémas sont des SVG inline, tous les visuels d'interface sont des reconstitutions en HTML/CSS — aucune image n'est chargée.

Fonctionne hors-ligne une fois la page chargée. Deux boutons en bas à droite : **mode présentation** (plein écran, navigation aux flèches) et **export PDF**.

### Lancer en local

```bash
python3 -m http.server 4835 --directory .
```

## Crédits

Réalisé par [Exoflow](https://exoflow.fr). Le contenu est issu de sessions de formation internes et recoupé avec la documentation officielle d'Anthropic, dont les liens figurent tout au long du guide.

Le niveau avancé est une version dépersonnalisée et anonymisée d'une note interne : le diagnostic d'usage individuel, les conseils de positionnement et les noms de clients en ont été retirés avant publication.

Les copies d'écran de l'interface sont des reconstitutions graphiques, pas des captures : elles restent lisibles à l'impression et ne vieillissent pas au rythme des mises à jour du produit.
