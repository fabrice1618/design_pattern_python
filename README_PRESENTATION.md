# Présentation MARP - Design Patterns en Python

## 📄 Fichiers générés

### `presentation.md`
Fichier source MARP (Markdown) contenant la présentation complète.

### `presentation.pdf` ✅ 
Présentation au format PDF prête à l'affichage.

**Caractéristiques:**
- **50 pages** bien structurées
- **189 KB** - Format compact
- **Format**: 960x540 (16:9)
- **Thème**: Dark (invert)
- **Pagination**: Activée

## 📊 Contenu de la présentation

### Sections (53 slides)

1. **Introduction** (slides 1-7)
   - Définition et histoire des patterns
   - Importance et principes SOLID

2. **Classification** (slides 8-10)
   - Patterns de création (5)
   - Patterns structurels (7)
   - Patterns de comportement (11)

3. **Tableaux récapitulatifs** (slides 11-16)
   - Vue d'ensemble détaillée de tous les patterns

4. **Patterns détaillés avec code** (slides 17-35)
   - Singleton, Factory, Abstract Factory, Builder, Prototype
   - Decorator, Adapter, Facade, Proxy
   - Observer, Strategy, Command, State, Template Method

5. **Patterns Pythonic** (slides 36-40)
   - Décorateurs
   - Context managers
   - Générateurs
   - Protocols
   - Dataclasses

6. **Exercices pratiques** (slides 41-46)
   - Singleton, Factory, Observer, Decorator, Strategy
   - Contexte: Système de bibliothèque

7. **Conclusion** (slides 47-50)
   - Checklist, ressources, remerciements

## 🚀 Comment utiliser

### Afficher la présentation

**Option 1: Lecteur PDF classique**
```bash
# Linux
evince presentation.pdf

# macOS
open presentation.pdf

# Windows
start presentation.pdf
```

**Option 2: En ligne (navigateur)**
- Glisser-déposer `presentation.pdf` dans votre navigateur
- ou utiliser un lecteur PDF en ligne

**Option 3: Mode présentation (diaporama)**
```bash
# Avec un lecteur PDF modernes (Okular, Adobe Reader)
# Appuyer sur F ou Ctrl+L pour le mode diaporama
```

### Régénérer le PDF

```bash
# Si vous modifiez presentation.md
npx marp presentation.md -o presentation.pdf
```

## 🎨 Formats disponibles

MARP CLI peut générer plusieurs formats:

```bash
# HTML
npx marp presentation.md -o presentation.html

# PowerPoint (PPTX)
npx marp presentation.md -o presentation.pptx

# PNG (une image par slide)
npx marp presentation.md -o presentation.png

# PDF (utilisé ici)
npx marp presentation.md -o presentation.pdf
```

## ✨ Spécifications du PDF

| Propriété | Valeur |
|-----------|--------|
| Version PDF | 1.7 |
| Résolution | 960x540 pts (16:9) |
| Titre | Les Design Patterns en Python |
| Créateur | Marp |
| Chiffrement | Non |
| Optimisé | Non (mais lisible) |

## 📝 Notes

- La présentation est optimisée pour la projection
- Les couleurs du thème "dark" conviennent bien aux salles de présentation
- Chaque pattern inclut des exemples de code Python concis
- Les exercices ciblent un système de bibliothèque cohérent

## 🔧 Technologie

- **MARP**: Framework pour créer des présentations en Markdown
- **Version**: @marp-team/marp-cli (dernière version)
- **Chromium**: Utilisé pour la conversion en PDF

---

Généré le: 2026-05-27
Taille du fichier: 189 KB
Nombre de pages: 50
