# Chrono-Tactics — 5DN1L Review v3 Tracking

## Checklist

| # | Area | 5DN1L Feedback | Status |
|---|------|----------------|--------|
| 1 | Wood 3 Early End | Document or remove Wood 3 premature early-end check | Done (removed from Wood 3 so all leagues run full 120 turns unless eliminated) |
| 2 | Tactical Push (Wording) | `"same turn:"` → `"same turn."`, remove `"Because all pushes are validated before effects are applied, if"` | Done |
| 3 | Tactical Push (Mechanics) | Clarify displaced/stunned push execution & cancelled `PUSH`/`BOMB` on elimination | Done |
| 4 | Chrono-Storm Formula | Simplify `min(width, height) / 2 - 2` → `height / 2 - 2` | Done |
| 5 | Beacon Capture Timing | Add `"At the end of each turn"` before beacon capture | Done |
| 6 | Unexecutable Actions | Reword to `"multiple movement commands or multiple special actions"`, remove brackets, split into 2 paragraphs | Done |
| 7 | Input Scores (Optional) | Consider adding current scores to input | Kept unchanged (optional) |
| 8 | Source Code Section | Remove `"starter bots"` → `"referee and viewer"` | Done |
| 9 | Viewer (`demo.js`) | Regenerate demo games with updated fonts | Done |
| 10 | Viewer (Storm Box) | Widen black box behind `"CHRONO-STORM COMPLETE (INNER SANCTUARY SAFE)"` | Done (`660px` → `860px`) |
| 11 | Referee Logs | Remove red `formatErrorMessage` on out-of-bounds `MOVE` and green `formatSuccessMessage` on Chrono-Storm | Done |
| 12 | Default AI (Deadlocks) | Avoid movement deadlocks between colliding/swapping Boss units | Done (stall detection + 2-turn detour + Wood 3 targets enemy beacons) |

---

## Response to 5DN1L (English)

Thanks again for the detailed review! I have applied all the points:

- **Wood 3 early end**: Removed the mathematical early-termination check from Wood 3 so all divisions run the full 120 turns unless a squad is eliminated.
- **Tactical Push**: Updated the wording and clarified that a surviving unit's validated `PUSH` still executes even if displaced or stunned by an earlier push (stun only adds cooldown), while any unit eliminated during Step 3 has its remaining `PUSH` or `BOMB` cancelled.
- **Statement clarifications**: Simplified the Chrono-Storm formula to `height / 2 - 2`, added `"At the end of each turn"` to Beacon Capture, reformatted the Unexecutable Actions intro into two paragraphs without brackets (`"multiple movement commands or multiple special actions"`), and updated the Source Code line to mention the referee and viewer. I kept current scores out of the turn input for now.
- **Viewer & logs**: Widened the Chrono-Storm status box so the complete message fits inside, regenerated the default demo replay with the updated font styling, and removed the red/green formatting from the out-of-bounds `MOVE` and Chrono-Storm log lines.
- **Default AI**: Updated the boss AIs to detect stalled units and take short detours (and let Wood 3 contest opponent beacons) to avoid movement deadlocks.

---

## Réponse à 5DN1L (Français)

Merci encore pour ce retour détaillé ! J'ai appliqué tous les points :

- **Fin anticipée en Bois 3** : Suppression de l'arrêt mathématique anticipé en Bois 3 ; toutes les divisions vont désormais jusqu'aux 120 tours sauf élimination complète d'une escouade.
- **Poussée tactique** : Formulation corrigée et précision ajoutée : le `PUSH` validé d'une unité survivante s'exécute même si une poussée antérieure l'a déplacée ou étourdie (l'étourdissement ne fait qu'augmenter le `cooldown`), tandis que si une unité est éliminée pendant l'étape 3, son `PUSH` ou son `BOMB` restant est annulé.
- **Clarifications de l'énoncé** : Formule de Tempête Temporelle simplifiée en `height / 2 - 2`, ajout de « À la fin de chaque tour » pour la capture des balises, reformulation de l'introduction des actions inexécutables en deux paragraphes sans parenthèses (« plusieurs commandes de déplacement ou plusieurs actions spéciales »), et mise à jour de la section Code Source (arbitre et viewer). Les scores courants ne sont pas ajoutés en entrée pour le moment.
- **Viewer & journaux** : Élargissement de la boîte de statut de la Tempête Temporelle pour contenir tout le texte, régénération de la démo avec les nouvelles polices, et retrait du formatage rouge/vert sur les messages de `MOVE` hors grille et de dégradation d'anneau.
- **IA par défaut** : Ajout d'une détection de blocage avec détour temporaire sur les IA des boss (et ciblage des balises adverses en Bois 3) pour éviter les interblocages de déplacement.
