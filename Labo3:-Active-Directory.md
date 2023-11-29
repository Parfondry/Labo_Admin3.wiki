# 1.Gestion de l’AD avec la console ADUC : 

<details>
<summary>1. Création des "Organizational Units” (OU): </summary></br>

 - Lancer le serveur manager dans la VM windows server puis aller dans "tools" et cliquer sur "Active Directory Users and Computers". (ADUC) 

[![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178715902666092694/image.png?ex=657727ba&is=6564b2ba&hm=11cc2e178dc1b273254fc4d51c8197f9451f014dc956d9bf6f2ebd3c2301641f&)

 - Nous avons créés 3 OU. ( utilisateurs, groupes et ordinateurs) 

[![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178716614296866966/image.png?ex=65772864&is=6564b364&hm=a5b165270ad24d4591e6e0231d9a565ec725f5bfda57cf4a3fd2f91793513955&)

[![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178717245250211953/image.png?ex=657728fa&is=6564b3fa&hm=f9101aedad455a9227680782239e856a89c9f84c612eae6c0116e557917e5a4e&)


</details>

<details>
<summary>2. Création des groupes: </summary></br>

 - Nous avons créer un utilisateur à notre nom dans l’OU utilisateurs, puis un groupe “étudiants”
dans l’OU groupes. Puis Nous avons ajouté notre utilisateur dans le groupe “étudiants”.


[![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178719214807294092/image.png?ex=65772ad0&is=6564b5d0&hm=5daa4b13b9ddd3e57d0a9117aa464f012efeedaf01f5930a06e9a8d9256ec711&)

[![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178719430503563304/image.png?ex=65772b03&is=6564b603&hm=b158a03eaffbb4c6857af8e8128937bcb006af84b6fb0217243af63fdf1e5c97&)

</details>

<details>
<summary>3. Ajout de la VM client : </summary></br>

 - On est retourné sur notre VM client windows -> on va dans les paramétres et on cherche Computer Names pour ajouter notre client au domaine.

[![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178733206711832768/image.png?ex=657737d8&is=6564c2d8&hm=954113a0a462cb7a263a3e97b17c71b1d4b4f3c835dee297b8c10bd8cc8104f0&)

 - On revient ensuite sur le serveur, on verifie que notre client est bien apparu dans l'ADUC et on déplace le client dans l'OU "ordinateurs".

[![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179003200926392370/image.png?ex=6578334b&is=6565be4b&hm=168a1996d801b9ddb4869bc3129d7302d3db55bd25e5ff3ed23decc9bd547d19&)

</details>

# 2. Gestion de domaine : 

<details>

<summary>3. Ajout de la VM client : </summary></br>



[![Image]()

</details>

# 3. Scripting : 

