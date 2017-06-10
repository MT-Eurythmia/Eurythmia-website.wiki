# Écrire un article sur le blog

(Note: ce qui suit requiert le droit d'accès en écriture au dépôt)

Pré-requis:
* Un clone à jour du dépôt.
* [Jekyll](http://jekyllrb.com) (*à jour*).

# 1. Écrire l'article au format MarkDown.

Ajouter ce front matter en haut du fichier:

Pour un article en français:
```markdown
---
layout: post_fr
title: <titre>
author: <nom de l'auteur>
---
```

Pour un article en anglais:
```markdown
---
layout: post
title: <titre>
author: <nom de l'auteur>
---
```

# 2. Enregister le fichier dans le dossier `_posts`

Il doit être nommé selon ce format:
```
ANNÉE-MOIS-JOUR-TITRE.md
```
Exemples:
```
2011-12-31-new-years-eve-is-awesome.md
2012-09-12-how-to-write-a-blog.md
```

# 3. Recompiler

```
jekyll build
```

# 4. Envoyer sur le dépôt

```
git add . && git commit && git push origin master
```