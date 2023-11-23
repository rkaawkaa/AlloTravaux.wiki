Nous avons décide d'organiser notre code en plusieurs dossiers.

Le répertoire **assets** contient les différentes polices et icones utilisées dans l'application. 

Le répertoire **bloc** contient ensuite des sous-dossiers, chacun étant associé à la bloc dans un contexte particulier.(celui des projets par exemple.) Pour chaque sous-dossier, nous avons 3 fichiers bloc, l'un étant associé aux states, un autre aux events et le dernier à la logique des différentes fonctions, et qui étend des deux premières. 


Dans le dossier **ressources**, nous allons retrouver des configurations de styles qui nous réutilisons.

Dans le dossier **store**, nous avons des fichiers contenant la logique de récupération des donées à partir des documents de Firestore. (artisan, message, projet...)

Dans le dossier **constants**, nous avons définis des constantes associées par exemple à des chaines de caractères comme le titre de l'application que nous pouvons réutiliser à différents endroits.

Dans le dossier **provider** nous avons la logique permettant de faire le lien de notre application avec notre base de données FireStore FireBase. 

Finalement, nous avons dans le dossier **components** plusieurs components personnalisables selon les contextes et réutilisables. 

Dans le dossier **view**, nous avons les widgets liés à nos écrans. ( création de projets, les favoris, les messages etc.) Ils font appels à des widgets composants. 