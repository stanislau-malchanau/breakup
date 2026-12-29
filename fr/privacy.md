---
title: "Politique de confidentialité de No Contact: Breakup Reset"
lang: fr
---

# Politique de confidentialité de No Contact: Breakup Reset

*Ceci est une traduction. En cas de divergence avec la [version anglaise](../privacy), la version anglaise prévaut.*

Date d’entrée en vigueur : 2026-12-29

Cette politique explique comment No Contact: Breakup Reset (« No Contact » sur votre écran d’accueil, l’« App »), créée par Stanislau Malchanau (« nous »), traite vos informations. En bref : **rien de ce que vous écrivez dans l’App n’est envoyé à votre ex, à nous ni à personne d’autre. L’App n’a ni fonction d’envoi ni compte. Vos messages, notes et dates restent sur votre iPhone et, si vous utilisez iCloud, dans votre propre iCloud privé, où nous ne pouvons pas les voir. Le micro n’est utilisé que tant que vous maintenez ou activez son bouton, et le son n’est jamais enregistré.**

## 1. Données conservées par l’App

L’App conserve sur votre appareil :

- les messages que vous donnez à la poule au lieu de les envoyer, avec l’heure, la longueur et vos réponses à ses questions (ce que vous attendiez d’une réponse et, le matin, si vous voulez toujours l’envoyer) ;
- les moments que vous avez marqués : l’envie d’écrire, d’appeler ou de regarder un profil, et quand elle est passée ;
- les contacts que vous notez (on vous a écrit, une réponse pratique, vous avez regardé, vous avez envoyé quelque chose), avec l’heure et une note si vous en ajoutez une ;
- le jour à partir duquel vous comptez, et vos histoires précédentes si vous en avez terminé une et commencé une autre ;
- votre plan pour les heures difficiles, les mots que vous vous écrivez et les dates difficiles que vous ajoutez ;
- le nom et le numéro d’une personne de votre choix à appeler, seulement si vous l’ajoutez ;
- quand vous avez crié dans le micro, pendant combien de secondes et à quel volume approximatif (section 4) ;
- vos réglages, ce que l’App vous a déjà montré, et un message inachevé dans le champ.

L’App ne demande jamais votre nom ni celui de la personne à qui vous ne voulez pas écrire.

Si vous activez « Picorer pour de bon » dans l’App, le texte de chaque nouveau message est effacé deux minutes après que vous l’avez donné à la poule ; seules l’heure et la longueur restent.

Ces notes peuvent être sensibles. Nous n’avons aucun serveur qui les reçoit, nous n’y avons pas accès, et l’App ne les envoie jamais à un service d’IA en ligne.

## 2. iCloud

Si vous utilisez iCloud, l’App garde une copie de vos notes dans la base de données privée de votre propre compte iCloud, grâce à CloudKit d’Apple, pour qu’elles reviennent sur un nouvel iPhone et apparaissent sur votre deuxième appareil. Ce que vous écrivez (messages, notes, mots pour vous, plans, dates difficiles, nom et numéro) va dans des champs que CloudKit chiffre. Cette copie ne dépend pas d’un abonnement. Nous ne pouvons ni la voir ni la lire. Quand une note change, le service push d’Apple peut réveiller l’App pour qu’elle récupère la modification ; cette notification ne contient aucune de vos données. Vous pouvez désactiver cela pour l’App dans Réglages iOS > [votre nom] > iCloud. La sauvegarde iCloud de votre iPhone peut aussi inclure les données de l’App, selon les conditions d’Apple.

## 3. Mots sur la mort ou le mal que l’on se fait

Quand vous donnez un message à la poule, l’App le compare, sur votre iPhone, à une courte liste d’expressions sur la mort et le fait de se faire du mal. Si l’une correspond, une ligne calme vous propose une personne à appeler. La correspondance n’est pas enregistrée comme telle, n’est signalée à personne, ne bloque rien et ne fait pas partie de nos statistiques d’utilisation.

## 4. Micro et voix

Vous pouvez parler ou crier au lieu de taper. C’est facultatif, et iOS vous demande d’abord l’autorisation.

- Le micro n’écoute que tant que vous maintenez son bouton, ou après que vous l’avez activé d’un toucher, jusqu’au toucher suivant, et jamais plus d’une minute et demie d’affilée.
- Le son est mesuré pour son volume, transformé en texte sur l’iPhone même et disparaît aussitôt. Il n’est jamais enregistré, conservé ni envoyé, ni à nous ni à Apple.
- Les mots apparaissent dans le champ du message, comme si vous les aviez tapés.
- Si votre iPhone n’a pas encore le modèle de langue pour la reconnaissance vocale sur l’appareil, iOS le télécharge une fois auprès d’Apple, en Wi-Fi. Rien de ce que vous dites ne fait partie de ce téléchargement.
- Après un cri, l’App conserve l’heure, le nombre de secondes et les décibels approximatifs. Aucun son.

## 5. Notifications, widgets et activités en direct

Les rappels sont programmés sur votre iPhone, et seulement si vous autorisez les notifications. Leur texte ne contient jamais vos messages ; un rappel avant votre heure difficile peut reprendre le plan que vous avez écrit vous-même. Les widgets montrent le nombre de jours et la poule à partir des données de votre appareil ; le widget de l’écran verrouillé montre un nombre sans dire ce qu’il compte.

Pendant que la poule garde votre message, une activité en direct peut montrer une barre de deux minutes, sans un mot sur le message. Pour la retirer à temps quand l’App est fermée, l’App envoie à notre petit serveur relais le jeton push d’Apple de cette activité en direct et l’heure de sa fin. Aucun texte, nombre de jours, nom, e-mail, compte ni identifiant d’appareil n’est envoyé. Le serveur transmet la mise à jour au service push d’Apple et supprime aussitôt le jeton et l’heure. Il fonctionne sur Cloudflare Workers ; comme tout service Internet, Cloudflare voit l’adresse IP d’une requête en la livrant et peut conserver brièvement des journaux techniques pour la sécurité et la fiabilité, selon sa propre politique de confidentialité (https://www.cloudflare.com/privacypolicy/) ; nous ne conservons pas cette adresse. Si vous désactivez les activités en direct pour l’App dans les réglages iOS, rien n’est envoyé.

## 6. Achats

Les abonnements sont vendus et traités par Apple via l’App Store. Nous ne recevons pas vos informations de paiement. Apple indique à l’App si votre abonnement est actif, quelle formule vous avez choisie et son prix, si le renouvellement est activé et si une offre est disponible pour votre compte Apple. Apple indique aussi à notre serveur relais quand un abonnement est renouvelé, résilié, terminé ou remboursé ; nous ne l’utilisons que comme statistique. La section 7 dit ce qui en est transmis à nos statistiques d’utilisation.

## 7. Statistiques d’utilisation et rapports de plantage

Pour savoir ce qui aide et où l’App gêne, l’App envoie des signaux d’utilisation anonymes à TelemetryDeck, un service d’analyse de TelemetryDeck GmbH (Augsbourg, Allemagne) dont les serveurs sont dans l’UE. En dehors du moteur open source Godot, qui dessine le monde de la poule et n’envoie rien, son code est le seul de l’App qui ne vienne ni d’Apple ni de nous.

Un signal nomme une action dans l’App et rien de son contenu : par exemple, qu’une étape du premier lancement est terminée, qu’un message a été donné à la poule, qu’une étape importante a été atteinte, que le verrou a été activé, que l’écran d’abonnement ou une offre a été montré, qu’une formule a été choisie, ou qu’un abonnement a commencé, a été renouvelé, restauré, terminé ou remboursé, que l’App a demandé une note, ou, sous forme de code d’erreur court, que quelque chose n’a pas fonctionné, comme l’App Store qui ne répond pas. Il porte une heure arrondie et des détails techniques généraux : les versions de l’App et d’iOS, le modèle de l’appareil, la langue, la région et le fuseau horaire, et des réglages d’affichage et d’accessibilité comme le mode sombre ou la taille du texte. Quand un abonnement commence ou se renouvelle, son signal porte aussi la formule, son prix converti en dollars américains, la devise et le pays de votre App Store, pour que nous voyions quelles formules sont choisies.

Un signal ne contient jamais le texte ni la longueur d’un message, une date, votre nombre de jours, le type de contact noté, vos réponses à la poule, votre plan, vos mots pour vous, le fait qu’une aide vous a été proposée, votre nom, votre adresse e-mail, votre compte Apple ni votre position. Votre installation n’est identifiée que par un identifiant aléatoire que l’App sale et hache avant l’envoi, si bien que les signaux ne peuvent ni remonter jusqu’à vous ni être suivis d’une app à l’autre. TelemetryDeck ne conserve pas d’adresses IP et n’utilise pas de cookies. Nous ne regardons ces signaux que comme des statistiques pour améliorer l’App ; nous ne les vendons pas, ne les partageons pas avec des annonceurs et ne les utilisons pas pour vous suivre. L’App ne contient aucun code publicitaire ni de suivi et ne vous suit pas dans d’autres apps ou sites web.

Par ailleurs, si vous choisissez de partager des données d’analyse avec les développeurs dans Réglages iOS > Confidentialité et sécurité > Analyse et améliorations, Apple peut nous fournir des statistiques d’utilisation et des rapports de plantage agrégés et anonymes. Ils ne vous identifient pas.

## 8. Game Center

L’App compte des succès pour les jours sans contact et pour les jours avec l’App. Ils restent dans l’App tant que vous n’activez pas « Afficher dans Game Center ». Ensuite, si vous êtes connecté à Game Center, les succès obtenus sont transmis à Game Center d’Apple sous votre compte Game Center et traités selon la politique de confidentialité d’Apple (https://www.apple.com/legal/privacy/). Un succès dit seulement qu’une étape a été atteinte. Les amis avec qui vous partagez Game Center peuvent voir que vous utilisez l’App et ce que vous avez atteint ; cela se règle dans Réglages iOS > Game Center. Si vous désactivez l’option ou choisissez « Tout effacer », l’App demande à Game Center de les supprimer. Nous ne recevons pas votre identité Game Center.

## 9. Face ID, contacts et fichiers que vous envoyez

- **Face ID ou Touch ID.** Si vous verrouillez vos notes, c’est iOS qui vérifie votre identité et ne dit à l’App que oui ou non. L’App ne reçoit jamais les données de votre visage ni de vos empreintes.
- **Contacts.** L’App n’a pas accès à votre carnet d’adresses. Quand vous choisissez la personne à appeler, iOS montre sa propre liste et ne donne à l’App que la fiche que vous touchez. Un appel n’est passé que si vous le touchez.
- **Export.** Le fichier texte avec vos messages est créé sur votre appareil et ne va que là où vous l’envoyez depuis le menu de partage. Il contient ce que vous avez écrit : ne le partagez qu’avec des personnes de confiance.
- **Nous écrire.** « Nous écrire » ouvre votre app de messagerie avec un e-mail qui indique le modèle de l’appareil et les versions d’iOS et de l’App. Vous voyez tout avant de l’envoyer. Nous n’utilisons votre e-mail que pour vous répondre.

## 10. Ni une thérapie, ni une aide d’urgence

L’App est un outil pour ne pas envoyer un message. Ce n’est ni un dispositif médical, ni une thérapie, ni un service d’urgence. Si vous êtes en danger ou pensez à mettre fin à vos jours, appelez le numéro d’urgence de votre pays ou trouvez une ligne d’écoute sur https://findahelpline.com. Ce site est géré par d’autres et a sa propre politique de confidentialité ; l’App ne l’ouvre dans votre navigateur que si vous le touchez.

## 11. Ce que l’App ne fait pas

L’App ne lit pas vos messages, appels, photos, position, contacts ni données de santé ; elle ne sait pas qui est votre ex et ne peut pas le joindre ; et elle n’a ni compte, ni connexion, ni publicité, ni chat, ni fil public.

## 12. Enfants

L’App est faite pour les personnes de 13 ans et plus. Elle ne s’adresse pas aux enfants de moins de 13 ans et ne collecte sciemment d’informations personnelles auprès de personne, y compris des enfants de moins de 13 ans (ou de l’âge équivalent dans votre pays). Tout ce qu’une personne saisit reste sur son appareil et dans son propre iCloud.

## 13. Conservation et suppression des données

Les données restent aussi longtemps que vous les gardez. Vous pouvez à tout moment effacer le texte d’un message ou supprimer un contact, laisser les textes s’effacer seuls (« Picorer pour de bon ») et tout supprimer avec « Tout effacer » dans les réglages, ce qui retire les notes de cet iPhone et de votre iCloud. Supprimer l’App retire ses données de l’iPhone ; la copie dans iCloud peut être supprimée dans Réglages iOS > [votre nom] > iCloud > Stockage. Comme nous n’avons aucune copie, nous n’avons rien d’autre à supprimer. Les signaux d’utilisation sont anonymes et ne peuvent pas être reliés à vous, et notre serveur relais ne garde aucun jeton d’activité en direct après sa fin : il n’existe donc là non plus aucune donnée personnelle à rechercher ou à supprimer.

Pour qu’une note supprimée ne revienne pas depuis votre autre iPhone, une marque vide reste à sa place dans l’App et dans votre iCloud : un numéro aléatoire et l’heure de la suppression, rien de son contenu.

Ni la suppression de vos notes ni celle de l’App ne résilie un abonnement. Vous le résiliez dans Réglages iOS > [votre nom] > Abonnements.

## 14. Vos droits

Selon l’endroit où vous vivez (par exemple avec le RGPD dans l’UE, le UK GDPR, le CCPA/CPRA en Californie, l’APPI au Japon, la PIPA en Corée ou la LGPD au Brésil), vous pouvez avoir le droit d’accéder à vos données personnelles, de les corriger, de les supprimer ou de les transférer, et de vous opposer à leur traitement ou de le limiter. Comme nous n’avons pas vos données, vous exercez ces droits directement sur votre appareil et dans iCloud, comme décrit plus haut ; l’export vous donne vos messages dans un fichier texte. Vous pouvez aussi nous écrire pour toute demande ou question, et déposer une plainte auprès de votre autorité de protection des données.

Nous ne vendons ni ne partageons d’informations personnelles au sens du CCPA/CPRA.

## 15. Modifications

Si cette politique change, nous mettrons à jour la date ci-dessus et, pour les changements importants, nous vous le dirons dans l’App.

## 16. Contact

Stanislau Malchanau, Bélarus
E-mail : 7tam.official@gmail.com
