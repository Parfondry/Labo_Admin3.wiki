Contributeurs : Blervaque Thomas, Geonet Antoine, Parfondry Mickaël

# Introduction
Le but du labo consiste à mettre en place une machine virtuelle Windows Server et préparer notre Active Directory.

# Mise en place de la machine virtuelle 



<details>
<summary>1. Connexion à Proxmox et à la VM : </summary></br>

On se connect a Proxmox via le navigateur web.

Il faut ensuite se connecter avec ses identifiants et choisir le bon realm.
Attention c’est case sensitive.

![Image](https://i.goopics.net/d8b2fc.png)

On arrive ensuite sur la page d'accueil de Proxmox.

On peut sélectionner et démarrer notre machine physique via cette interface.

A présent il faut faire configurer une adresse IPv4 statique pour y accéder avec l’interface esxi sur un navigateur web.

Il faut s’authentifier avec les identifiants de la machine pour pouvoir modifier les paramètres.

Configure management Network → IPv4 configuration → IPv4 address

[![Image](https://i.goopics.net/v0hgqu.png)](https://goopics.net/i/v0hgqu)

On accède à l’interface esxi en mettant l’adresse statique configurée:

[![Image](https://i.goopics.net/vin64w.png)](https://goopics.net/i/vin64w)

 Une fois connecté, on arrive sur la page d'accueil d'ESXI client: 

[![Image](https://i.goopics.net/cngjst.png)](https://goopics.net/i/cngjst)

</details>

<details>
<summary>3. Démarrer le service TSM-SSH: </summary></br>

On active le service ssh pour pouvoir se connecter avec une console en ssh

Manage → Service → Sélectionner le service TSM-SSH → Start

[![Image](https://i.goopics.net/9xle09.png)](https://goopics.net/i/9xle09)

</details>

<details>
<summary>4. Connexion en ssh sur l'hote ESX : </summary></br>

[![Image](https://i.goopics.net/76rhgk.png)](https://goopics.net/i/76rhgk)

</details>

<details>
<summary>5. Changement Hostname et iqn : </summary></br>

Le hostname dans notre cas est 3TL1-8

[![Image](https://i.goopics.net/7gpe9k.png)](https://goopics.net/i/7gpe9k)

</details>

<details>
<summary>6. Modification ID Vlan : </summary></br>

Menu Networking → Port groups → Sélectionner VMs → Edit settings → VLAN ID

[![Image](https://i.goopics.net/4wxtj3.png)](https://goopics.net/i/4wxtj3)

</details>

<details>
<summary>7. Configuration du VMKernel : </summary></br>

Menu Networking → VMkernel NICs → Sélectionner celui qui correspond au port group SAN → Edit settings → IPv4 settings → Address

[![Image](https://i.goopics.net/552a8s.png)](https://goopics.net/i/552a8s)

</details>

<details>
<summary>8. Création datastore sur le TrueNas : </summary></br>

[![Image](https://i.goopics.net/co3prv.png)](https://goopics.net/i/co3prv)

</details>

<details>
<summary>9. Création VM windows Server : </summary></br>

Menu virtual machines → Create / Register VM

C’est ici qu’on peut créer une nouvelle machine virtuelle. Il est important de lui donner un nom correct ainsi que de choisir le système d’exploitation et sa version.

[![Image](https://i.goopics.net/3nea61.png)](https://goopics.net/i/3nea61)

C’est également ici qu’on l’on configure les ressources que l’on alloue à cette vm, c’est-à-dire le nombre de coeurs, de mémoire vive etc.

[![Image](https://i.goopics.net/9uugqd.png)](https://goopics.net/i/9uugqd)

Ensuite le système d’exploitation est configuré et il suffit qu’il s’installe.

[![Image](https://i.goopics.net/ygx55y.png)](https://goopics.net/i/ygx55y)

[![Image](https://i.goopics.net/7aydi3.png)](https://goopics.net/i/7aydi3)

[![Image](https://i.goopics.net/z4igdi.png)](https://goopics.net/i/z4igdi)

</details>


# Configuration de la machine virtuelle (pour labo suivant)

Maintenant que le serveur windows est installé et lancé, on peut ouvrir Server Manager pour configurer notre serveur:

![image](https://github.com/Parfondry/Labo_Admin3/assets/94972132/055ab10e-9baf-400b-99f9-a58251ead96d)

On clique sur 'add roles and features' pour ajouter des fonctionnalités à notre serveur.

Nous ajoutons ici les rôles suivants:
- Active Directory Domain Service
- DNS
- DHCP
- File Sharing

Il faut ensuite promouvoir le serveur en tant que Domain Controller:

![image](https://github.com/Parfondry/Labo_Admin3/assets/94972132/297add41-0854-4a08-b9b9-2e9632c804d7)

Nous avons nommé notre domain name selon les conventions de nommage du cours:

![image](https://github.com/Parfondry/Labo_Admin3/assets/94972132/e0331e08-27b0-4282-b35b-a452430f533c)

Mis un mot de passe:

![image](https://github.com/Parfondry/Labo_Admin3/assets/94972132/8bce8f76-e619-4e65-a8fb-ed38248f73f8)

Et de nouveau notre nom de groupe:

![image](https://github.com/Parfondry/Labo_Admin3/assets/94972132/b7a60a09-204f-4ab3-be63-f610d028a80a)

![image](https://github.com/Parfondry/Labo_Admin3/assets/94972132/1b42640f-1d10-4ccb-b9c8-416b0f1d7099)

Une fois que tout cela est fait, il faut redémarrer le serveur windows pour finaliser la configuration

Quand on tape la commande 'dcdiag' en console, on peut ainsi tester la configuration du serveur windows:

![image](https://github.com/Parfondry/Labo_Admin3/assets/94972132/1561034c-0439-4a95-932f-53f8b4488023)

![image](https://github.com/Parfondry/Labo_Admin3/assets/94972132/fd8c3ce8-43d3-40bd-9471-60211a93eb1a)

![image](https://github.com/Parfondry/Labo_Admin3/assets/94972132/aba7fe07-33e8-4f32-9d20-197afd7b8940)


# Questions : 

<details>
<summary>1. Qu’est ce qu’une Organisational Unit (OU)? A quoi ça sert? : </summary></br>

Une Organisational Unit (OU) est une composante d'un annuaire informatique (AD), utilisée pour organiser des objets et des ressources de manière logique. Elle permet de gérer les autorisations, d'appliquer des stratégies de groupe (GPO), de refléter la structure organisationnelle et de simplifier la recherche et la maintenance des ressources informatiques au sein d'une entreprise ou d'une organisation. En résumé, les OUs servent à structurer et à gérer efficacement les données et les ressources au sein d'un système d'annuaire.

</details>

<details>
<summary>2. Qu’est-ce qu’une GPO? A quoi ça sert? : </summary></br>

Une GPO (Group Policy Object) est un outil de gestion essentiel dans les environnements Windows d'entreprise. Elle permet de configurer, contrôler et gérer de manière centralisée les paramètres et les configurations sur de nombreux ordinateurs et utilisateurs. Les GPO servent à définir des politiques de sécurité, gérer des logiciels, personnaliser l'environnement utilisateur, contrôler l'accès aux ressources, automatiser des tâches, et plus encore. Elles garantissent la cohérence et la sécurité du réseau Windows en entreprise.

</details>

<details>
<summary>3. Dans les User Groups, quelle est la différence entre un Security Group et un
Distribution group? Quels sont les scopes possible d’un Security Group et à quoi
correspond chaque scope? : </summary></br>

### Security Group  :

**But principal :** Les Security Groups sont principalement utilisés pour gérer les autorisations et les droits d'accès aux ressources. Ils sont utilisés pour contrôler l'accès aux fichiers, dossiers, imprimantes, etc. Les utilisateurs peuvent être ajoutés à un Security Group pour définir quelles ressources ils sont autorisés à utiliser.

**Scope :** Les Security Groups peuvent avoir différents scopes, qui déterminent la portée de leur utilisation. Les scopes possibles sont :

- Domain Local : Restreint aux ressources d'un seul domaine.
- Global : Peut être utilisé pour gérer des ressources dans plusieurs domaines au sein d'une forêt.
- Universal : Peut être utilisé pour gérer des ressources dans toutes les forêts de l'environnement Active Directory.

### Distribution Group  :

**But principal :** Les Distribution Groups sont principalement utilisés pour l'envoi de courriels ou la distribution de messages au sein d'un groupe d'utilisateurs. Ils sont couramment utilisés pour envoyer des e-mails à un groupe de personnes sans avoir à spécifier individuellement chaque destinataire.

**Scope :** Les Distribution Groups ont un scope différent des Security Groups. Ils peuvent avoir les scopes suivants :

- Global : Utilisé pour des groupes de distribution dans un seul domaine.
- Universal : Peut être utilisé pour des groupes de distribution dans plusieurs domaines au sein de la forêt.

</details>