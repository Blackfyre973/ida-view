# IDA View

Outil web qui transforme un listing de désassemblage (format **Ghidra** ou **objdump -d**)
en un document façon **IDA Pro** : vue désassemblée colorée et vue graphe des blocs de base
avec les branches (vraie / fausse / saut).

Fait pour étudier des binaires lors de TP de rétro-ingénierie.

## Utilisation

Ouvrir `index.html` dans un navigateur, coller un listing dans la zone de gauche,
puis cliquer **Convertir**. Boutons :

- **Convertir** — analyse le listing collé
- **Exemple** — charge un exemple (fonction `main`)
- **Copier** — copie le document désassemblé en texte brut

### Formats reconnus

- Listing **Ghidra** : `adresse  octets  MNEMONIQUE  opérandes`
- Sortie **`objdump -d`**

## Vues

- **IDA View-A** — désassemblage coloré (adresses, mnémoniques, registres, chaînes, labels)
- **Graph view** — graphe de flux : vert = branche vraie, rouge = branche fausse, bleu = saut / chute

Page statique, un seul fichier, aucune dépendance.
