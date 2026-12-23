# Overlord's Labyrinth — 5DN1L Review v4 Tracking

## Checklist

| # | Area | 5DN1L Recommendation | Status |
|---|------|----------------------|--------|
| 1 | Viewer (`demo.js`) | Update the initial demo replay so it uses the new Neutral Pentagram colors | Done |
| 2 | Viewer (Contrast) | Make Neutral Pentagrams stand out more clearly against the board background | Done |
| 3 | Default AI (Wood 3 / 2 / 1) | Assign persistent per-minion targets (neutral/enemy Pentagrams, defend allied Pentagrams, attack Sanctum) | Done |
| 4 | Default AI (Anti-stall) | Detect stalled/blocked minions (no progress for 2 turns) and let them switch targets | Done |
| 5 | Default AI (Variety) | Prioritize non-central neutral Pentagrams with decaying probability (~50% early -> ~20% late) | Done |

---

## Response to 5DN1L (English)

Thanks for the follow-up review. I have applied all three adjustments:

- **Initial demo**: Regenerated the default demo replay so it reflects the updated Neutral Pentagram colors.
- **Neutral Pentagram visibility**: Added a dark backing disc behind each Pentagram, increased the aura opacity and ring thickness, and slightly darkened the floor tiles so Neutral Pentagrams stand out clearly against the grid.
- **Default AI (Wood 3 / Wood 2 / Wood 1)**: Updated the boss AIs to assign persistent objectives per minion (neutral or enemy Pentagrams, defending threatened allied Pentagrams, or attacking the enemy Sanctum), detect when a minion is stalled/blocked for 2 turns so it can pick a new target, and start with a higher probability (~50%) of targeting non-central neutral Pentagrams that gradually decays to ~20% later in the game.

---

## Réponse à 5DN1L (Français)

Merci pour ce nouveau retour. J'ai appliqué les trois ajustements :

- **Démo initiale** : Le replay de démonstration initial a été régénéré pour afficher les nouvelles couleurs des Pentagrammes neutres.
- **Visibilité des Pentagrammes neutres** : Ajout d'un disque de fond sombre derrière chaque Pentagramme, augmentation de l'opacité de l'aura et de l'épaisseur du contour, et léger assombrissement des dalles du plateau pour bien détacher les Pentagrammes neutres de la grille.
- **IA par défaut (Wood 3 / Wood 2 / Wood 1)** : Les IA des boss assignent désormais un objectif persistant à chaque sbire (capture d'un Pentagramme neutre ou ennemi, défense d'un Pentagramme allié menacé, ou attaque du Sanctuaire ennemi), détectent les blocages sur 2 tours pour changer de cible, et privilégient les Pentagrammes neutres non centraux avec une probabilité décroissante (~50 % en début de partie vers ~20 % en fin de partie).
