## Présentation du client
La cliente nommé Geraldine Durant, possède des connaissances avancées en développement web full stack et en cumule une dizaine d'année  d'expérience notamment avec des petites et très petites entreprises. Elle maitrise différente technologies telles que JavaScript pour le frontend, Node.js pour le backend et des framework comme Angular, React, Vue et Django.

Elle bénéfice de spécialisation dans le domaine de la mise en production avec l'aide de serveur dédiés ou même des VPS et autre types d'hébergement de type cloud. En fonction des exigences fixées, Elle peut s'occupé de la maintenance global du projet comme certaines mises a jours potentielle ou même gestion de panne.

## Contexte
La cliente souhaite un outil visant à améliorer l'efficacité de la surveillance de chaque site sous sa responsabilité, en réduisant le temps requis pour cette supervision. Cependant, la diversité des hébergeurs utilisés pour ces sites pose un défi considérable, l'empêchant d'explorer d'autres projets pour d'éventuels clients. Afin de respecter les contraintes de temps, elle préfère délégué la tâches de concevoir cet outils.

## Objectif
Il est impératif que le projet puisse gérer simultanément plusieurs sites distincts, offrant la faculté de visualiser leurs diverses états. En cas de problème sur l'un de ces sites, le système doit être en mesure de identifier les éventuelles causes de ce dysfonctionnement. Cette caractéristique est d'une importance vitale, car elle autorisera la cliente à consacrer plus de temps au développement de projets pour ses clients tout en assurant une surveillance efficace de ses sites actuels.

## Utilisateur
la seul utilisatrice de cet outils est la cliente, étant donné qu'elle possède de nombreux baguage en programmation. Elle est en mesure d'assurer le bonne usage de cet outils.

## Fonctionnalité
* Tableau de bord

L'utilisateur peut examiner la liste des sites sous sa responsabilité et leurs états actuelle. Si une intervention de l'utilisateur est nécessaire sur l'un des sites, un avertissement se déclenchera automatiquement. Cette fonction est d'une haute importance car elle assure la gestion proactive et efficiente des sites qui lui sont confiés.

* Ajout de sites

L'option d'intégration de nouveaux sites est à disposition de l'utilisateur, lui permettant de spécifier le type de site, les tests à exécuter, ainsi que les données critiques à conserver. Cette capacité est d'une importance vitale pour la réussite globale du projet, car elle favorise une adaptation fluide aux besoins évolutifs de l'utilisateur, garantissant ainsi une gestion souple et complète des sites sous sa responsabilités.

* Indicateur de performance

L'utilisateur peut vérifier l'état de chaque site en utilisant divers indicateurs qu'elle aura préalablement sélectionnés pour ceux-ci. En cas d'anomalie, le programme identifiera les causes possibles du dysfonctionnement, en affichant les messages d'erreur en fonction des indicateurs choisis, ainsi que l'option de consulter tous les indicateurs disponibles. Cette caractéristique est essentielle pour maintenir le bon fonctionnement des sites qui lui sont confiés, permettant une réponse rapide et efficace aux problèmes éventuels.

* Notifications automatiques

Des notifications automatiques seront déclenchées instantanément en cas de dysfonctionnement ou de modification de l'état d'un site. Par contre si un site est rencontre un problème tout en restant en fonction, ces alertes seront transmises pendant les heures de travail définies par l'utilisateur. Elles seront dirigées vers la station de travail de l'utilisateur et, si configuré de cette manière, envoyées par courrier électronique. Il convient de noter que, bien que cette fonctionnalité soit hautement bénéfique pour maintenir la qualité des sites, elle ne revêt pas une priorité absolue dans le cadre du projet.

* Accès aux sites via terminal

Il sera possible pour l'utilisateur d'accéder aux sites par le biais d'une ligne de commande. Cette fonctionnalité lui permettra d'effectuer des vérifications sur divers paramètres des sites et de procéder à des correctifs pour rétablir leur fonctionnement en cas de dysfonctionnement. De plus, elle offrira à l'utilisateur un accès direct à toutes les informations du site, sans dépendre de l'indicateur de performance, garantissant ainsi un accès rapide et efficace aux données indispensables pour maintenir les sites en état de marche.

## Contraintes 
Pour garantir une maintenance efficace du projet, il est crucial que le code soit codé en Python, assurant ainsi son bon fonctionnement même après le déploiement. Cette approche permettra à la cliente d'effectuer des opérations de maintenance de manière efficace. De plus, une interface en ligne de commande doit être intégrée au projet, simplifiant ainsi les éventuelles opérations de débogage que la cliente pourrait envisagée.

## Gestion de projet 
Le projet va être réaliser sur une durée de 5 semaines en différente phases.

* Phase 1 : Analyse et conception

Pendant cette première phase d'une semaine, l'accent sera mis sur l'analyse minutieux des exigences de l'utilisateur. Cet analyse en profondeur contribuera à la détermination des caractéristiques particulières nécessaires et à l'élaboration d'une conception détaillée du système, assurant ainsi une compréhension précise des buts du projet.

* Phase 2 : Développement et test 

Cette phase de 3 semaine vise au développement de l'outil. Les caractéristiques définies lors de la phase de conception seront concrétisées et soumises à des essais itératifs. Cette approche itérative fréquente assurera la qualité du code et garantira que le produit final satisfait les attentes de l'utilisateur. Des évaluations rigoureuses seront systématiquement réalisées à chaque étape pour détecter et résoudre promptement tout éventuel souci.

* Phase 3 : Déploiement et Évaluation Finale

Dans cette dernière phase de 2 semaine, le projet sera mis en service dans l'environnement de production. L'outil subira une évaluation approfondie de ses performances, de sa stabilité et de sa convivialité. Toute problématique persistante sera résolue, et des modifications finales seront apportées si nécessaire afin d'assurer une expérience utilisateur optimale. De plus, une évaluation finale du projet avec l'utilisateur sera réalisée pour vérifier que toutes les exigences ont été pleinement comblées.

## Validation du Project 
Pour la validation du projet jusqu'à son produit final, il est essentiel que toutes les fonctionnalités mentionnées précédemment soient intégrées et opérationnel.

## Prototype / MVP
Pour cette première version du développement, l'outils est en mesure d'offrir les fonctionnalités fondamentale destinée à surveiller l'état des sites. Chaque site sera doté d'un statut classifié de 2 manière, "opérationnel" (OK) ou "en panne". Cette classification sera actualisée en temps réel, se basant sur les données transmises par les sites.








