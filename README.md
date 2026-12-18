
# Mon journal de veille

## 18/12/2026 - Les versions de Node.js : que veut dire LTS ?

**Source :**
https://nodejs.org/en/about/eol

**Ce que j'ai appris :**
Les versions majeures de Node.js entrent dans le statut de version actuelle pendant six mois » . Une version LTS « garantit généralement que les bugs critiques seront corrigés pendant un total de 30 mois » ; « Les applications de production ne doivent utiliser que les versions Active LTS ou Maintenance LTS » (OpenJS Foundation, s. d.-c). Dans le tableau, la v24 (Krypton) est LTS, comme la v22 et la v26 ; la v20 est EOL. Attention : la colonne du tableau s’appelle Dernière mise à jour ; elle ne donne pas une date de fin de support, ne la faites pas lire comme telle.


**LTS :** désigne le plus souvent un Long-Term Support (version logicielle maintenue sur une longue durée, généralement au moins deux ans, avec surtout des correctifs de bugs et de sécurité).


## 11/12/2026 - Avis de sécurité du CERT-FR d'un navigateur web

**Sources :**
https://www.hot-fix.fr/des-vulnerabilites-dans-google-chrome-le-cert-fr-recommande-2026-12-02/

Le probleme : Le CERT-FR signale la découverte de multiples vulnérabilités dans Google Chrome. D'après le résumé, ces failles permettent à un attaquant de provoquer un problème de sécurité non spécifié par l'éditeur. Il est donc important de prendre ces alertes au sérieux.

**Ce que j'ai appris :** 
Ces failles affectent spécifiquement les utilisateurs de Google Chrome Extended Stable. Il s'agit des versions antérieures à 156.0.8078.129, que ce soit sur les systèmes Windows ou sur les systèmes Mac.

Pour sécuriser votre installation, nous vous recommandons de suivre ces étapes :

- Vérifiez immédiatement la version de votre navigateur.
- Consultez le bulletin de sécurité de l'éditeur pour obtenir les correctifs nécessaires.
- Assurez-vous que Google Chrome est bien mis à jour pour bénéficier des correctifs.

**Pourquoi c'est utile pour un développeur web :** 
Cela nous permet de verifier les potentiels vulnérabilités des navigateurs que nous utilisons

**Ce que je vais faire ou vérifier :** 
Vérifier les dernières alertes de sécurité sur le site de CERT-FR.

## 4/12/2026 - Veille sur les données stockés du navigateur

**Sources :**
https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html


**Ce que j'ai appris :**
Il ne faut pas ranger d’informations sensibles ni d’identifiant de session (Do not store session identifiers in local storage). Une seule faille XSS permet de lire tout son contenu, et de le modifier. Il ne faut pas considérer ce que nous relisons comme fiable (à rappeler en semaine 10, quand les favoris seront relus depuis le navigateur). Privilégier sessionStorage si la persistance n’est pas nécessaire.

## 30/11/2026 - Veille sur L’injection et le XSS 

**Sources :**
https://top10.owasp.org/2025/A05_2025-Injection/

**Ce que j'ai appris :**
Une vulnérabilité d'injection est une faille d'application qui permet d'envoyer une entrée d'utilisateur non fiable à un interprète (par exemple, un navigateur, une base de données, la ligne de commande) et amène l'interpréteur à exécuter des parties de cette entrée en tant que commandes. 

L'injection : c’est une donnée envoyée par l’utilisateur qui est interprétée comme une commande (SQL, système, HTML ou JavaScript)


Le XSS : est une forme, dans le navigateur.

**Pourquoi c'est utile pour un développeur web :** 
c'est utile pour éviter des failles de securité si un champ se transforme en interpretateur de commande suite a une saisie executant un code malveillant.

**Ce que je vais faire ou vérifier :** 
suivre les conseils de l'owasp, clarifier et filtrer les données entrées sur des sites ou application.

## 20/11/2026 - Veille sur l'évolution de Javascript

**Sources :**
https://tc39.es/fr/ => site
https://tc39.es/process-document/ => site des étapes de son fonctionnement

**Ce que j'ai appris :**

Qui : Le TC39 d'Ecma International est un groupe de développeurs JavaScript, d'implémenteurs, d'universitaires et autres, qui collaborent avec la communauté pour maintenir et faire évoluer la définition de JavaScript.


Comment : Les changements apportés à la langue sont développés par le biais d'un processus qui fournit des directives pour faire évoluer un ajout d'une idée à une fonctionnalité entièrement spécifiée, avec des tests d'acceptation et plusieurs implémentations. Il y a six étapes: une étape de paille et cinq étapes de maturité. Le comité doit approuver des propositions de progression à chaque étape. 

**Pourquoi c'est utile pour un développeur web :** 
Si un développeur peut écrire nos propres fonctions, nous étudions et nous facilitons le travail avec les fonctions régulièrement utilisées.

**Ce que je vais faire ou vérifier :** 
Je dois apporofondir les exemples de nouvelles fonctions crées, et lire la documentation corellée au fonctions mis en place par les développeurs pour savoir si l'on souhaite l'intégrer dans nos bibliothèques.

**Ce que j'ai appris :**
Car ça permet de savoir qui vérifie le langage que nous utilisons quotidiennement.


## 13/11/2026 - Veille sur le mot Baseline

**Sources :**
https://developer.mozilla.org/fr/docs/Glossary/Baseline

**Description :**
Baseline identifie la disponibilité des fonctionnalités de la plateforme web dans les principaux navigateurs, y compris les API, les propriétés CSS et la syntaxe JavaScript. Baseline décrit les fonctionnalités web comme étant soit largement disponibles, soit nouvellement disponibles. Les fonctionnalités qui ne répondent pas aux critères Baseline sont considérées comme ayant une disponibilité limitée.


l'ANCIENNE : Les fonctionnalités indiquées comme largement disponibles bénéficient d'un historique de prise en charge cohérent dans chacun des navigateurs Baseline depuis au moins 2,5 ans.


LA NOUVELLE :Les fonctionnalités indiquées comme nouvellement disponibles fonctionnent au moins dans la dernière version stable de chacun des navigateurs Baseline, mais peuvent ne pas fonctionner avec des navigateurs ou appareils plus anciens.

**Pourquoi c'est utile pour un développeur**
Pour voir la comptabilité de notre site avec les navigateurs.


## 30/10/2026 - Veille sur les mots de passe

**Sources :**
https://www.cnil.fr/fr/mots-de-passe-recommandations-pour-maitriser-sa-securite Site de la "CNIL", pour maitriser sa sécurité.
https://haveibeenpwned.com/Passwords  Site pour verifier si son mot de passe n'a pas été piraté "Security.org"
https://www.security.org/how-secure-is-my-password/  Site pour verifier la sécurité du mot de pase "PWNED"

**Ce que j'ai appris :**
Je vais dorénavant changer plus souvent mes MDP et utiliser un gestionnaire de MDP.

**Pourquoi c'est utile pour developpeur web :**

**Ce que je vais faire ou verifier :**
Je vais également verifier si mes MDP n'ont pas été piraté chaque mois
