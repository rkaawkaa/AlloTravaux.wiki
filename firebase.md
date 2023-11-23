Afin d'avoir des données enregistrées et persistantes, nous avons choisi d'utiliser Firebase et précisement une database Firestore. 

En effet, lorsque notre utilisateur crée des projets, il faut les enregistrer. Les artisans qui ont crée un compte et renseigné des informations sur notre site doivent être enregistrés également. Lorsque des particuliers décident de mettre en favoris des artisans, ces données doivent également persister et enregistrer. La logique est la même pour les conversations et les messages envoyées.  



Ainsi, Firestore DB était une bonne solution à mettre en place. Lorsque notre utilisateur crée un projet par exemple, nous l'enregistrons dans Firebase au moment où il le valide.
  
![image](https://github.com/rkaawkaa/AlloTravaux/assets/88223901/eca28a42-4bd8-44a7-9378-2ef62b75f39b)

![image](https://github.com/rkaawkaa/AlloTravaux/assets/88223901/8bdd1325-bf31-497d-b5e9-ce50f8301124)
  
  
  

Ainsi, dans Firestore, nous avons plusieurs collections associées à un type de données précis. Pour chaque collection, nous avons plusieurs documents. Pour la collection des types d'artisans par exemple, nous avons une quinzaine de documents, chacun représentant un type d'artisan ( plombier, carreleur...).
![image](https://github.com/rkaawkaa/AlloTravaux/assets/88223901/153efc0d-7a31-41a9-b3de-4e9e12560afe)
  
  

Certaines collections ont des documents qui contiennent plusieurs champs. Ces champs sont parfois modifiées à la suite de certaines actions de notre utilisateur sur l'application, comme par exemple le changement d'état d'un projet passant de "en attente" à "terminé".
![image](https://github.com/rkaawkaa/AlloTravaux/assets/88223901/41fe1b5f-575b-4825-a811-52ca08e96621)
![image](https://github.com/rkaawkaa/AlloTravaux/assets/88223901/b9f8c547-4480-4987-a6ae-56f1c37531f6)
![image](https://github.com/rkaawkaa/AlloTravaux/assets/88223901/e077b769-bab9-499e-90a3-7826277b44d5)

  
  

Voici la liste de nos collections :   
  
![image](https://github.com/rkaawkaa/AlloTravaux/assets/88223901/2d05fd1e-8a74-44d1-ac4b-8e2b6fda7aa5)

