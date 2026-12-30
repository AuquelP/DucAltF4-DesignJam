# Créer une version cliquable

## Sans installer de logiciel

1. [Télécharge le ZIP du projet](https://github.com/AuquelP/DucAltF4-DesignJam/archive/refs/heads/main.zip). Sur Windows, ouvre le menu du fichier téléchargé et choisis **Extraire tout**.
2. Ouvre le dossier extrait. Double-clique sur **index.html**. La maquette doit s’ouvrir dans ton navigateur, sur l’accueil de Duca.
3. Duplique le fichier et nomme ta copie **ma-version.html**. Garde l’original pour comparer.
4. Si ton IA accepte les fichiers HTML, joins la copie et explique ce que tu aimerais modifier. Tu peux utiliser le [prompt pour une version cliquable](PROMPTS.md#je-veux-faire-une-version-cliquable). Si elle ne peut pas ouvrir le fichier, commence avec une capture ou utilise un assistant qui travaille dans le dossier décompressé.
5. Ouvre la version modifiée, puis clique sur le parcours que tu as changé. Si tu as modifié le fichier ouvert, actualise la page. Pour montrer le résultat sur Discord, poste une courte vidéo et joins ton fichier `.html`. Les étapes sont dans [Faire essayer ta maquette cliquable](CONTRIBUTING.md#faire-essayer-ta-maquette-cliquable).

Si tu utilises un téléphone, le plus simple est d’ouvrir [la maquette en ligne](https://ducaltf4-nocturne.auquelproductions.chatgpt.site/) et de travailler sur une capture. Les liens de GitHub montrent le code source. Le ZIP te donne les fichiers à ouvrir chez toi.

## Repères pour celles et ceux qui touchent au code

Le point d’entrée est `index.html`. Il n’y a rien à compiler. Le fichier contient les illustrations SVG, les données d’exemple, les styles et les interactions. La police DM Sans est chargée depuis Google Fonts si le navigateur le permet. Une police locale prend le relais hors connexion.

Cherche `id="mon-design"` pour trouver un emplacement volontairement vide après les autres styles. Colle par exemple cette règle entre les balises de ce bloc, en dehors du commentaire.

```css
#nh {
  --accent: #70e3ce;
  --cream: #e7fff9;
  --r: 5px;
}
```

| Tu veux modifier | Cherche dans le fichier |
|---|---|
| Le menu et le chemin des pages | `nh-mast`, `syncNavigation`, `visit`, `paths`, `go` |
| Le contenu de l’accueil | `id="nc-home"`, `renderHero`, `renderVote` |
| Le catalogue et les propositions | `id="nc-games"`, `gameCard`, `draw`, `proposeGame` |
| L’aperçu et la fiche détaillée | `gameView`, `openSheet`, `gamePage` |
| Le vote et le résultat | `votePage`, `pollPage`, `stagePage` |
| La régie et le bilan | `desk`, `proposals`, `report`, `tiers` |
| La communauté | `community`, `wheelPage`, `spin`, `events`, `media` |
| Le compte et les données de démo | `profile`, `const games`, `defaults`, `fresh`, `setupDemo` |

Les écrans dynamiques sont rendus dans `#ns`. Conserve les identifiants utilisés par le JavaScript ou adapte leurs références. Les chemins après `#/` gèrent les liens, le retour et l’avance dans le navigateur. Les essais sont mémorisés dans l’onglet via `sessionStorage` quand le navigateur le permet. Le bouton **Démo** remet les données à zéro.

## Avant de partager

- Ouvre ton fichier depuis un autre dossier pour repérer les images manquantes.
- Teste une action réelle dans la simulation, puis reviens en arrière. Vérifie que le choix effectué reste visible.
- Essaie **Démo → Mobile**, puis reviens au format normal. Si possible, regarde aussi le résultat sur un vrai téléphone.
- Vérifie les boutons au clavier et les textes sur les fonds clairs et sombres.
- Garde les opérations simulées et indique ce qui reste un simple aperçu.

[Partager ton projet](CONTRIBUTING.md) · [Retour au début](README.md)
