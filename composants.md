Nous allons dans ce wiki voir les différents composants dans notre application. 

Le composant **navigation_bar_component** est la bar de navigation. Elle est appelé dans toutes les vues la nécessitant. 

Le **button_component** est un widget simple d'un bouton. Il est appelé à diverses endroits et est personnalisable.


Le **message_component** contient lui la logique permettant d'écrire une date au bon format et de renvoyer une card associée à un message pour être appelé dans la vue **conversation_view** pour chaque message. 

Enfin, les **type_artisan_card_component**, **artisan_card_component** et **project_card_component** suivent une même logique. Par exemple, le widget artisan_card_component est utilisé dans la vue search_artisan_view de la même façon que le widget project_card_component est utilisé dans la vue project_view. Ils sont utilisés dans une listview Builder. 
![image](https://github.com/rkaawkaa/AlloTravaux/assets/88223901/e96ab6dd-e0bf-4bb1-8ff7-f4b4753fc9fc)