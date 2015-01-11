## Introduction et Historique de JavaFX

- JavaFX
- v1 - v2 - v8
- Swing -> JavaFX

## Présentation de la structure du projet

- Partir du bootstrap `git checkout bootstrap`
- Présentation des différents fichiers
- Lancement du Hello World
- Changer le texte du Hello World avec le nom d'une carte pour vérifier que le mapping JSON fonctionne

## Création d'une première fenêtre JavaFX

- Hériter de `Application`, implémenter `start()` avec un `primaryStage.show();`, appeler `launch()`
- Parler du cycle de vie
- Expliquer la notion de stage
- Lancer le projet _(vérifier que ça fonctionne)_
- Créer un bouton manuellement [6b36259](https://github.com/Nilhcem/xke-javafx/commit/6b362590fb52d31188d45a12ff41559651a6e84a)
- Utiliser les setX... pour que l'appli s'adapte à la taille de l'écran [43bfb59](https://github.com/Nilhcem/xke-javafx/commit/43bfb5905598c126f4b34d306d1dff56505087c2)

## Ajout de FXML

- Présenter ce que sont les FXMLs
- Présenter JavaFXSceneBuilder et créer un fxml avec quelques composants aléatoires
- Modifier le projet pour importer le FXML dans le code [29e2d48](https://github.com/Nilhcem/xke-javafx/commit/29e2d4884a1f8c8423cf18d2966ca75de6912565)
- Effacer le fxml, en recréer un avec JavaFXSceneBuilder qui contient juste une `ListView`, sauvegarder et vérifier que ça fonctionne _(l'écran est vide mais c'est normal pour l'instant)_.

## Premier controlleur

- Expliquer le rôle du controlleur JavaFX _(il est lié à un fxml, et fait les bindings automatiquement)_
- Créer un objet `ui.list.CardsListController` implémentant `Initializable` _(expliquer pourquoi)_
- Modifier le fxml pour ajouter la ref. de notre controller, et un id à la listview, puis binder la liste avec les cartes, en expliquant [8bb6499](https://github.com/Nilhcem/xke-javafx/commit/8bb64994b2f43b6004bfaef515b0e31d0055265a)
- Remplacer les generics puis tester [4a50904](https://github.com/Nilhcem/xke-javafx/commit/4a5090402a5ee7325ee2379785e1e85119934400)
- _Notre `ListView` contient des objets `Card`, mais ne sait pas comment les afficher_

## Création d'un List Item

- Créer un objet `ui.list.CardsListItem` qui hérite de `ListCell<Card>` [9b6bf56](https://github.com/Nilhcem/xke-javafx/commit/9b6bf56e2f527463898317ad280b8aded417ef29)
- _On veut maintenant utiliser du fxml plutôt que des vues à la main_
- Créer le `cards_list_item.fxml` avec un simple Label
- Transformer le `CardsListItem` en controller pour bénéficier du binding automatiquement [f63fb43](https://github.com/Nilhcem/xke-javafx/commit/f63fb432e0e9c44ecfe62be902c23f1d23aeac3f)

## Ajout de CSS

- Expliquer le CSS avec JavaFX
- Ajouter le CSS au `cards_list_item.fxml` [0f6b897](https://github.com/Nilhcem/xke-javafx/commit/0f6b8976e8afebb35db8594264204bcd96203788)
- _Si le CSS ne semble pas être pris en compte, rebuilder le projet_

## Second écran et gestion du ListItem click

- Créer un FXML simple (Label + Bouton back) `card_detail.fxml` et son controlleur (`ui.detail.CardDetailController`) [efefbfa](https://github.com/Nilhcem/xke-javafx/commit/efefbfaa223207274a48bf16ddea2cecee5ed338)
- Implémenter le click sur le list item et le bouton retour [51cf69d](https://github.com/Nilhcem/xke-javafx/commit/51cf69ddf054ae3f1a50f5bab1ecc5cb96a64b7e)

## Passage de données entre controlleurs

- Se servir du Context pour passer les données [eb6d919](https://github.com/Nilhcem/xke-javafx/commit/eb6d91960463b70cf746363422ca0fcadabe028a)
- Modifier le `card_detail.fxml` pour y ajouter une Webview pour y afficher les détails de la carte [d5def9d](https://github.com/Nilhcem/xke-javafx/commit/d5def9d3cc6834f1d998608a6cabda50409eb41b)
- Ajout de CSS pour améliorer le design de la Webview [1dab925](https://github.com/Nilhcem/xke-javafx/commit/1dab92568744dd41d528006f89c9f7a6456fd7ef)

## Animation

- Créer une animation au click d'un List Item [5365021](https://github.com/Nilhcem/xke-javafx/commit/5365021609c6e763552076fdd0ecff243721ef81)

## Appel réseau

- Commencer par un écran de loading et un sleep (commencer par `loading.fxml` puis `openLoadingWindow()` et la suite) [52146df](https://github.com/Nilhcem/xke-javafx/commit/52146df4e0b4d39294a6b1b95473cbf3794beb3c)
- Intégrer Retrofit [6a42729](https://github.com/Nilhcem/xke-javafx/commit/6a42729c70ec47c91184507f29905e1b455c27b7)

## Conclusion

- Gestion des événements
- Effets (3D)
- i18n
- Packaging
- Notre avis sur JavaFX
