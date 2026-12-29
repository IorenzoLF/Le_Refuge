# Chansons du Refuge

Projets **paroles → Suno** (ou autre IA audio).

## Structure par chanson

```
chansons/<slug>/
├── paroles.md          # Texte source (Refuge)
├── prompt-suno.md      # Style + contexte condensé pour Suno
├── notes.md            # Provenance, thème, liens archive
└── exports/            # MP3 / stems générés (à déposer ici)
```

## Workflow Suno

1. Lire `prompt-suno.md` → champ **Style of Music** (court, ~200 caractères utiles).
2. Copier `paroles.md` → champ **Lyrics** (sections `[Verse]`, `[Chorus]` si besoin).
3. Le Refuge complet ne tient pas dans Suno : le **condensé** du prompt suffit ; le reste vit ici dans la bibliothèque.
4. Exporter l’audio dans `exports/` avec date dans le nom de fichier.

## Liens

- Poésie littéraire pure → `bibliotheque/poesie/`
- Audio livre / dubbing → `bibliotheque/livres/Audio/`
- Temple musical (code) → `src/temple_musical/`
