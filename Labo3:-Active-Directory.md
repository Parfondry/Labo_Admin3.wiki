# 1.Gestion de l’AD avec la console ADUC : 

<details>
<summary>1. Création des "Organizational Units” (OU): </summary></br>

 - Lancer le serveur manager dans la VM windows server puis aller dans "tools" et cliquer sur "Active Directory Users and Computers". (ADUC) 

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178715902666092694/image.png?ex=657727ba&is=6564b2ba&hm=11cc2e178dc1b273254fc4d51c8197f9451f014dc956d9bf6f2ebd3c2301641f&)

 - Nous avons créés 3 OU. ( utilisateurs, groupes et ordinateurs) 

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178716614296866966/image.png?ex=65772864&is=6564b364&hm=a5b165270ad24d4591e6e0231d9a565ec725f5bfda57cf4a3fd2f91793513955&)

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178717245250211953/image.png?ex=657728fa&is=6564b3fa&hm=f9101aedad455a9227680782239e856a89c9f84c612eae6c0116e557917e5a4e&)


</details>

<details>
<summary>2. Création des groupes: </summary></br>

 - Nous avons créer un utilisateur à notre nom dans l’OU utilisateurs, puis un groupe “étudiants”
dans l’OU groupes. Puis Nous avons ajouté notre utilisateur dans le groupe “étudiants”.


![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178719214807294092/image.png?ex=65772ad0&is=6564b5d0&hm=5daa4b13b9ddd3e57d0a9117aa464f012efeedaf01f5930a06e9a8d9256ec711&)

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178719430503563304/image.png?ex=65772b03&is=6564b603&hm=b158a03eaffbb4c6857af8e8128937bcb006af84b6fb0217243af63fdf1e5c97&)

</details>

<details>
<summary>3. Ajout de la VM client : </summary></br>

 - On est retourné sur notre VM client windows -> on va dans les paramétres et on cherche Computer Names pour ajouter notre client au domaine.

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1178733206711832768/image.png?ex=657737d8&is=6564c2d8&hm=954113a0a462cb7a263a3e97b17c71b1d4b4f3c835dee297b8c10bd8cc8104f0&)

 - On revient ensuite sur le serveur, on verifie que notre client est bien apparu dans l'ADUC et on déplace le client dans l'OU "ordinateurs".

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179003200926392370/image.png?ex=6578334b&is=6565be4b&hm=168a1996d801b9ddb4869bc3129d7302d3db55bd25e5ff3ed23decc9bd547d19&)

</details>

# 2. Gestion de domaine : 

<details>

<summary>Mise en place des "Group polycy objects" (GPO) : </summary></br>

 - Nous avons en place plusieurs GPO (NTP, RDP et complexité de mots de passe) pour cela on lance "Group Policy Management" sur la VM serveur et on applique les GPO

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179003874443542600/image.png?ex=657833ec&is=6565beec&hm=bd242746d3da602708c9545db61a6e03f354a181cb940ae9959b8d55f9d5a970&)

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179004030735880262/image.png?ex=65783411&is=6565bf11&hm=9f1dd1a9c3381632feb0b8bd81d6f7e46232d30216e1c84eed128cf1b77e106c&)

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179005171355881472/image.png?ex=65783521&is=6565c021&hm=5d72902e1764ad1c85b745cc257d9c4a2379339dd801b1b43121759b90b91fb7&)

### NTP

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179006071738732554/image.png?ex=657835f8&is=6565c0f8&hm=464d1d983585b108d845fb21a8c58ec1f9b92d6f48f9ee0faedfc2db40a266f9&)

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179006253192720424/image.png?ex=65783623&is=6565c123&hm=fa729d5da56e8344fbb5c4487eab617a224f80620f507f48d0507fa1cd815626&)

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179006768542666772/image.png?ex=6578369e&is=6565c19e&hm=3faa1c10f6cd2b6489fd79b805bc1712633dc3a743dca5147e247b2a3108a552&)



### Mot de passe 

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179007117512933476/image.png?ex=657836f1&is=6565c1f1&hm=b9828451f691f39e394fac98061113fc99b778eca3d0f02c449c3b013652d92f&)

### RDP

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179007734390210560/image.png?ex=65783784&is=6565c284&hm=204af9a9c794bfeafbe13326e2ce4a28da0d319a94c0e5f273af4bfb6849582a&)

![Image](https://cdn.discordapp.com/attachments/1171106554657898517/1179008061709484062/image.png?ex=657837d2&is=6565c2d2&hm=fd253b7f1c332cf2c95e0466bc230e373b77e3a031e160f2edba82d6dbd9f2ea&)

</details>


# 3. Scripting : 

<details>
<summary></summary></br>

[![Image]()

</details>