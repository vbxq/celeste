# Signaler un bug

*Cette page traduit la [version anglaise](../bug_reports.md), qui l'emporte en cas de différence, dans la mesure où la loi le permet.*

Celeste reproduit le comportement d'une grande plateforme existante d'assez près pour que les clients, bots et applications faits pour Discord y fonctionnent. Cela veut dire des bugs : des cas limites, des données erronées, des bizarreries de la passerelle. Si vous en avez trouvé un, merci, voici quoi en faire.

---

### D'abord : est-ce un problème de sécurité ?

S'il touche des données privées, l'authentification, les permissions, les sessions, l'accès aux comptes, ou quoi que ce soit qui affecte d'autres utilisateurs et ne doit pas être public avant d'être corrigé, ne le publiez pas ici. Suivez la [Politique de divulgation des vulnérabilités](./vulnerability_disclosure_policy.md) et écrivez à `security@celeste.gg`. La version lisible par machine se trouve à https://celeste.gg/security.txt.

Si vous n'êtes pas sûr, traitez-le comme un problème de sécurité. Un événement de la passerelle qui atteint le mauvais utilisateur ressemble d'abord à un bug ordinaire, et nous préférons de loin recevoir un bug ordinaire en privé que voir une vulnérabilité publiée.

---

### Ce qui compte comme un bug

Tout ce qui n'est pas voulu et qui rend Celeste moins agréable à utiliser ou casse la compatibilité : un point d'accès qui renvoie de mauvaises données, un événement de la passerelle manquant, en double, mal formé ou en retard, un bot qui marche sur Discord et échoue ici, un contenu intégré cassé, un réglage qui ne s'enregistre pas, des mentions, des compteurs de non-lus ou des états de lecture faux, un client qui plante sur des données auxquelles il ne s'attendait pas.

Il n'est pas nécessaire que ce soit spectaculaire. Si quelque chose vous semble anormal, signalez-le.

---

### Ce qui ne compte pas

Une fonctionnalité qui n'est pas encore construite. Si elle est indiquée comme prévue ou manquante sur la [feuille de route](https://github.com/vbxq/celeste/issues/33), elle n'est pas faite.

De minuscules différences que personne ne peut voir, comme l'ordre des clés JSON, une valeur par défaut qui ne change rien ou un décalage d'un pixel.

Un rapport que nous ne pouvons pas reproduire. « Ça ne marche pas » ne nous donne rien à corriger.

---

### Où et comment signaler

Ouvrez un ticket sur https://github.com/vbxq/celeste/issues. Cherchez d'abord parmi les tickets ouverts et fermés. Si le vôtre y est déjà, ajoutez vos détails en commentaire.

Dites-nous :

- ce que vous attendiez et ce qui s'est passé ;
- les étapes exactes pour le reproduire ;
- quel client vous avez utilisé, et sa version ;
- si cela arrive à chaque fois ;
- si Discord fait la même chose.

Les captures d'écran, les journaux et les données échangées aident. Pour un bug de l'API ou de la passerelle, donnez le point d'accès, la méthode, le code de statut, la requête et la réponse, le nom de l'événement et la bibliothèque. Les tickets sont publics : retirez d'abord les jetons, les cookies, les messages privés et les données personnelles.

---

### Ce que vous pouvez tester

Le bug doit se produire sur un client que nous prenons en charge :

- Celeste dans un navigateur, à https://celeste.gg/app
- l'application Android
- l'application iPhone
- l'application pour ordinateur, sous Windows, macOS et Linux

Les modifications du client faites par la communauté ne sont pas prises en charge. Reproduisez-le d'abord sur un client non modifié.

Vous pouvez créer des comptes de test. Pour les messages, serveurs, mentions, permissions, amis ou blocages, vous en avez souvent besoin. Nommez-les clairement, par exemple `testuser_yourname_01`.

N'inondez pas les points d'accès ou la passerelle et ne créez pas d'objets en masse. Si une route semble ne pas avoir de limite de requêtes, dites-le-nous. Vous n'avez pas besoin de la marteler pendant une heure pour le prouver.

---

### Ce qui n'a pas sa place ici

- Problèmes de sécurité : `security@celeste.gg`
- Signalements de personnes ou de contenus : Signaler dans l'application, ou `legal@celeste.gg`
- Bannissements et appels : Statut du compte dans l'application, ou `appeals@celeste.gg`
- Demandes de fonctionnalités : la [feuille de route](https://github.com/vbxq/celeste/issues/33)

Nous ne pouvons pas corriger les bugs qui viennent de bots tiers, de modifications du client comme Vencord, BetterDiscord ou OpenAsar, ou de réseaux, VPN et proxys instables.

---

### Badges

Il y en a deux :

- Green Bug Hunter, pour les bugs confirmés du produit, de la compatibilité, de l'API ou de la passerelle signalés ici.
- Golden Bug Hunter, pour les découvertes de sécurité valables signalées selon la [Politique de divulgation des vulnérabilités](./vulnerability_disclosure_policy.md). Il est plus rare, parce que ce travail est plus difficile et compte davantage.

Ils ne s'achètent pas. Nous décidons de bonne foi qui en reçoit un, et ils ne sont dus à personne. Envoyer beaucoup de rapports maigres pour faire monter un compteur joue contre vous. Un bug que personne d'autre n'a vu, ou un bug décrit si clairement que la correction prend une heure, vaut plus que cinquante de ceux-là.
