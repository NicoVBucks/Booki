# Booki

Page d'accueil d'une agence de voyage, intégrée en HTML et CSS à partir d'une
maquette fournie. Troisième projet du parcours développeur web OpenClassrooms
(RNCP38145, niveau 5).

![Aperçu de la page Booki](apercu.png)

## Le projet

L'exercice consistait à reproduire une maquette Figma en HTML et CSS, sans
bibliothèque ni framework, sans JavaScript. La page présente un moteur de
recherche d'hébergements, une grille de logements filtrable, une colonne des
hébergements les plus populaires et une section d'activités.

263 lignes de HTML, 440 lignes de CSS.

## Technologies

HTML sémantique, CSS, Flexbox, CSS Grid, variables CSS, attributs ARIA.

Deux ressources externes sont chargées depuis un CDN : la police Raleway
(Google Fonts) et les icônes Font Awesome.

## Choix techniques

**Structure.** Le document s'appuie sur les éléments correspondant au rôle de
chaque bloc : `header`, `nav`, `main`, `section`, `article`, `footer`. La
hiérarchie de titres est continue de `h1` à `h3`, sans niveau sauté. Le champ
du formulaire de recherche est associé à son `label`.

**Mise en page.** Flexbox pour les alignements et la répartition (17
occurrences), CSS Grid pour la zone des hébergements (3 occurrences). La
propriété `order` réagence certains blocs à l'écran sans toucher à l'ordre du
document, de sorte que la lecture au clavier et au lecteur d'écran reste celle
du HTML.

**Couleurs et espacements.** Les valeurs récurrentes passent par des variables
CSS déclarées sur `:root` : `--main-color`, `--main-bg-color`,
`--filter-bg-color`.

**Accessibilité.** Un texte alternatif sur chacune des 15 images. Les 45 icônes
décoratives portent `aria-hidden="true"`, ce qui les retire de l'arbre
d'accessibilité au lieu de les faire annoncer comme du contenu par un lecteur
d'écran.

## Limites connues

La page ne contient aucune media query. La mise en page est prévue pour un
écran large et ne se réagence pas sur mobile, alors que le cahier des charges
du projet demandait une version responsive. C'est le manque principal de ce
rendu, laissé tel qu'il a été remis.

## Consulter le projet

Aucune dépendance, aucune étape de compilation.

```
git clone https://github.com/NicoVBucks/Booki.git
cd Booki
```

Puis ouvrir `index.html` dans un navigateur.

## Crédits

La maquette, les photographies et le logo ont été fournis par OpenClassrooms
dans le cadre du projet. Le code HTML et CSS de ce dépôt est de moi.
