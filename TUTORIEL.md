# Tutoriel : créer un suivi de tâches avec LibreOffice Calc

Ce guide utilise un fichier CSV fictif fourni dans
[`examples/suivi-taches.csv`](examples/suivi-taches.csv). Le fichier peut être
ouvert localement dans Calc; il ne nécessite ni compte ni service en ligne.

**Coût :** LibreOffice est un logiciel libre gratuit.  
**Vérification des liens et licence :** 2026-12-18.

## 1. Installer depuis la source officielle

1. Aller sur le [site officiel LibreOffice](https://www.libreoffice.org/download/).
2. Choisir la version stable correspondant au système et à l’architecture.
   Ne pas utiliser un site miroir non référencé.
3. Suivre les instructions propres au système. L’installation ne requiert
   aucun abonnement LibreOffice.
4. Pour un autre poste, la suite propose Writer, Calc, Impress, Draw, Base et
   Math; leurs usages sont présentés sur la [page officielle des applications](https://www.libreoffice.org/discover/).

## 2. Ouvrir le modèle de suivi

1. Télécharger le fichier CSV ou ouvrir sa copie locale directement dans
   LibreOffice Calc.
2. Dans l’import texte, vérifier l’encodage UTF-8 et choisir le point-virgule
   comme séparateur si les colonnes ne sont pas reconnues correctement.
3. Remplacer les exemples fictifs par vos tâches et supprimer les lignes
   d’exemple inutiles.
4. Conserver les dates au format `AAAA-MM-JJ` pour les trier sans ambiguïté.
   Utiliser un vocabulaire stable pour les statuts (`À faire`, `En cours`,
   `Terminé`) et les priorités.
5. Sélectionner la ligne d’en-tête et les lignes de données, puis choisir
   **Données > AutoFiltre**. Utiliser les menus des colonnes pour filtrer par
   statut ou priorité. Pour afficher toutes les lignes, réinitialiser le
   filtre dans le menu de la colonne.
6. Enregistrer une copie de travail au format ODS. Garder le CSV comme format
   d’échange seulement si nécessaire; les deux formats ont des capacités
   différentes.

## 3. Garder le fichier maîtrisable

- Ne pas saisir de mots de passe, données médicales, coordonnées privées ou
  autre information sensible dans un CSV partagé.
- Le CSV est du texte lisible sans mot de passe; contrôler son contenu avant
  de le transmettre.
- Faire une copie de sauvegarde avant les modifications importantes.
- Un filtre masque des lignes sans les supprimer; vérifier que toutes les
  tâches réapparaissent lorsqu’on enlève le filtre.
- Vérifier les dates, les colonnes et les accents après export/import.

## Sources officielles

- [Téléchargement LibreOffice](https://www.libreoffice.org/download/) — versions et plateformes, consulté le 2026-12-18.
- [Page LibreOffice Calc](https://www.libreoffice.org/discover/) — fonctions de tableur, consultée le 2026-12-18.
- [Aide LibreOffice : AutoFiltre](https://help.libreoffice.org/latest/en-US/text/scalc/guide/autofilter.html) — sélection de plage et filtres, consultée le 2026-12-18.
- [Licences LibreOffice](https://www.libreoffice.org/licenses/) — MPL 2.0 et composants sous licences distinctes, consultée le 2026-12-18.
