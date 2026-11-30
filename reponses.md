# TP1 — SOAP et WSDL
## Lire un contrat, construire des messages et des Faults

**Matière :** Architecture SOA & Web Services  
**Établissement :** Institut Supérieur du Numérique (SupNum)  
**Année universitaire :** 2026–2027

---

# PARTIE A — CODE-FIRST

## Étape 1 — Créer et lancer le service

### Question 1 : Quelle annotation fait de EmpruntService un service Web ? Quelle annotation fait de LivreIndisponibleException une erreur déclarée dans le contrat ?

**Réponse :**

- `@WebService` transforme la classe EmpruntService en service Web SOAP.
- `@WebFault` permet de déclarer une exception comme une erreur SOAP dans le contrat WSDL.

### Question 2 : Pourquoi les classes de données doivent-elles avoir un constructeur vide ?

**Réponse :**

Les classes de données doivent avoir un constructeur vide parce que JAXB l'utilise pour créer les objets Java lorsqu'il transforme les données XML en objets Java.

Cela facilite la conversion entre XML et Java.

![Capture 1 : serveur code-first lancé et WSDL généré (localhost:8080/bib/EmpruntService?wsdl)](captures/01-wsdl-codefirst-serveur.png)

*Capture 1 : serveur code-first lancé et WSDL généré (localhost:8080/bib/EmpruntService?wsdl)*


---

## Étape 2 — Lire le WSDL généré

### Question 1 : Quelle est l'URL du service ? Quelles sont les deux opérations et leurs messages d'entrée et de sortie ?

**Réponse :**

L'URL du service est :

`http://localhost:8080/bib/EmpruntService`

Les deux opérations sont :

**1. emprunterLivre**

- Entrée : idAdherent et isbn.
- Sortie : emprunt contenant le numéro d'emprunt et la date de retour.
- Erreur possible : LivreIndisponibleException.

**2. rendreLivre**

- Entrée : numeroEmprunt.
- Sortie : penalite de type BigDecimal.

### Question 2 : Quel style et quel use le binding déclare-t-il ? Est-ce du SOAP 1.1 ou 1.2 ?

**Réponse :**

Le binding utilise normalement :

- Style : Document.
- Use : Literal.
- Version SOAP : SOAP 1.1.

### Question 3 : Quel type XSD a été généré pour isbn et pour dateRetour ? La règle de format de l'ISBN apparaît-elle ?

**Réponse :**

Dans le projet Code-first :

- isbn est de type `xs:string`.
- dateRetour est de type `xs:string`.

La règle de format ISBN n'apparaît pas automatiquement dans le XSD, car elle est vérifiée dans le code Java avec une expression régulière (Pattern).

### Question 4 : Dans la requête SoapUI, les paramètres idAdherent et isbn portent-ils un préfixe d'espace de noms ?

**Réponse :**

Les éléments XML peuvent porter le préfixe `bib`, qui représente l'espace de noms du service :

`http://supnum.mr/bib`

Exemple :

`<bib:idAdherent>A-117</bib:idAdherent>`

`<bib:isbn>978-1-234-5678-9</bib:isbn>`

Le préfixe est un nom choisi pour représenter l'espace de noms.


![Capture 2 : requête et réponse emprunterLivre dans SoapUI](captures/02-soapui-emprunterLivre.png)

*Capture 2 : requête et réponse emprunterLivre dans SoapUI*

### Question 5 : Dans l'onglet Raw, où voyez-vous HTTP, XML et SOAP ? Quel rôle joue chacun de ces standards, et quel rôle joue le WSDL ?

**Réponse :**

- HTTP : visible dans les informations de la requête, comme POST et les en-têtes HTTP. Il transporte les messages.
- XML : visible dans le corps de la requête et de la réponse. Il représente les données.
- SOAP : visible dans la structure Envelope, Header et Body. Il définit le format des messages échangés.
- WSDL : décrit le service Web, ses opérations, ses paramètres et les messages échangés.

---

## Étape 3 — Envoyer des messages SOAP

### Question 1 : Pourquoi la requête utilise-t-elle POST, même pour lire une information ?

**Réponse :**

La méthode POST est utilisée parce que le client envoie un message SOAP au serveur dans le corps de la requête HTTP.

SOAP utilise généralement POST pour transmettre les enveloppes XML, même lorsque l'opération demandée consiste à lire une information.


![Capture 3 : envoi de 01-emprunter.xml avec curl, réponse HTTP 200](captures/03-curl-emprunter-200.png)

*Capture 3 : envoi de 01-emprunter.xml avec curl, réponse HTTP 200*

### Question 2 : Le bloc jeton du Header a-t-il empêché le traitement ? Pourquoi ?

**Réponse :**

Non, le bloc jeton n'empêche pas automatiquement le traitement.

Le serveur ne vérifie pas le contenu de cet en-tête dans notre implémentation. Comme il n'est pas marqué comme obligatoire avec mustUnderstand="1", le serveur peut l'ignorer.

### Question 3 : Que répond le service au message SOAP 1.2 ? Expliquez avec le binding lu à l'étape 2.

**Réponse :**

Le service retourne une erreur de version SOAP, car le binding du service est configuré pour SOAP 1.1.

Le message envoyé utilise SOAP 1.2, ce qui provoque une incompatibilité entre la version utilisée par le client et celle acceptée par le serveur.

### Question 4 : Listez les cinq erreurs du dernier message et leur correction. Certaines ne déclenchent aucune erreur côté serveur : lesquelles, et pourquoi ?

**Réponse :**

Les cinq erreurs sont :

1. Mauvaise casse de la balise Envelope : `soap:envelope` doit devenir `soap:Envelope`.
2. Mauvais espace de noms : `http://supnum.mr/bibliotheque` doit devenir `http://supnum.mr/bib`.
3. Mauvais nom du paramètre : `numero` doit devenir `numeroEmprunt`.
4. Mauvais ordre des éléments : Header doit être placé avant Body.
5. Mauvaise correspondance de casse entre la balise d'ouverture et la balise de fermeture de Envelope.

Certaines erreurs peuvent être détectées directement par le parseur XML ou le moteur SOAP. D'autres peuvent être ignorées ou ne pas être détectées si le serveur ne valide pas strictement le contenu du message.

---

## Étape 4 — Provoquer et construire des Faults

### Question 1 : Pour les cas 1 et 2, quels faultcode et faultstring recevez-vous, et quel code HTTP ?

**Réponse :**

**Cas 1 : ISBN mal formé**

Le service génère une SOAP Fault Client parce que l'ISBN ne respecte pas le format attendu.

- faultcode : `Client`
- faultstring : ISBN mal formé.
- Code HTTP : généralement 500 pour cette Fault SOAP 1.1.

**Cas 2 : Livre indisponible**

Le service déclenche une exception déclarée `LivreIndisponibleException`.

- faultstring : Livre indisponible.
- Le faultcode est déterminé par JAX-WS lors de la génération de la Fault. Il faut relever sa valeur exacte dans la réponse reçue.
- Code HTTP : généralement 500.


![Capture 4 : cas 1, ISBN 978-2-10, Fault Client, HTTP 500](captures/04-fault-isbn-invalide.png)

*Capture 4 : cas 1, ISBN 978-2-10, Fault Client, HTTP 500*

![Capture 5 : cas 2, livre indisponible, Fault avec detail (isbn, retourPrevu), HTTP 500](captures/05-fault-livre-indisponible.png)

*Capture 5 : cas 2, livre indisponible, Fault avec detail (isbn, retourPrevu), HTTP 500*

### Question 2 : Dans le cas 2, que contient detail ? Où sa structure est-elle décrite dans le WSDL ?

**Réponse :**

L'élément detail contient les informations concernant le livre indisponible :

- isbn : le numéro ISBN du livre.
- retourPrevu : la date à laquelle le livre sera disponible.

La structure est décrite dans le WSDL dans la partie types, à travers le schéma XSD qui définit les données de l'exception.

### Question 3 : Quel code JAX-WS a-t-il choisi pour le livre indisponible ? Est-ce une erreur du client ou du serveur ? Qu'auriez-vous choisi ?

**Réponse :**

Le code exact doit être vérifié dans la réponse SOAP Fault obtenue.

Le livre indisponible est une situation fonctionnelle connue du service et déclarée dans le contrat avec `@WebFault`.

J'aurais choisi une erreur de type Client, car le client demande un livre qui n'est pas disponible. Cependant, cette situation est une erreur métier et non une erreur technique du serveur.

### Question 4 : Que se passe-t-il avec mustUnderstand="1" ? Et avec "0" ?

**Réponse :**

- Avec `mustUnderstand="1"`, le destinataire doit comprendre et traiter l'en-tête. S'il ne le comprend pas, il retourne une Fault MustUnderstand.
- Avec `mustUnderstand="0"`, le traitement de l'en-tête n'est pas obligatoire. Le serveur peut l'ignorer.


![Capture 6 : mustUnderstand="1" sur le bloc jeton, Fault MustUnderstand](captures/06-fault-mustunderstand.png)

*Capture 6 : mustUnderstand="1" sur le bloc jeton, Fault MustUnderstand*

![Capture 7 : rendreLivre avec un numéro invalide, Fault Client](captures/07-fault-rendreLivre-numero-invalide.png)

*Capture 7 : rendreLivre avec un numéro invalide, Fault Client*

### Question 5 : Quelle différence voyez-vous entre votre Fault 1.2 et les Faults 1.1 reçues ?

**Réponse :**

SOAP 1.1 et SOAP 1.2 utilisent des structures différentes pour les Faults.

SOAP 1.1 utilise notamment :

- faultcode
- faultstring
- detail

SOAP 1.2 utilise :

- Code
- Reason
- Detail

SOAP 1.2 utilise également des sous-éléments comme Sender et Receiver pour préciser la catégorie de l'erreur.

![Capture 8 : validation de 03-fault-sender-12.xml avec xmllint (aucune erreur)](captures/08-xmllint-fault-12.png)

*Capture 8 : validation de 03-fault-sender-12.xml avec xmllint (aucune erreur)*


---

# PARTIE B — CONTRACT-FIRST

## Étape 5 — Générer le code depuis le WSDL

### Question 1 : Dans ce WSDL, retrouvez l'opération, son message de fault et l'action SOAP à envoyer.

**Réponse :**

L'opération est :

`emprunterLivre`

Le message de Fault est :

`LivreIndisponibleFault`

L'action SOAP à envoyer est :

`http://supnum.mr/bib/emprunterLivre`


![Capture 9 : mvn generate-sources (BUILD SUCCESS) et classes générées par wsimport](captures/09-wsimport-arborescence.png)

*Capture 9 : mvn generate-sources (BUILD SUCCESS) et classes générées par wsimport*

### Question 2 : Quelle est la signature de emprunterLivre dans EmpruntPortType ?

**Réponse :**

La méthode emprunterLivre reçoit deux paramètres :

- idAdherent de type String.
- isbn de type String.

Elle retourne un objet `EmpruntType` et peut déclencher une exception `LivreIndisponibleFault`.

### Question 3 : Quel type Java a été généré pour dateRetour ? Comparez avec la partie A.

**Réponse :**

Dans le projet Contract-first, dateRetour est de type :

`XMLGregorianCalendar`

Il correspond au type XML `xs:date`.

Dans le projet Code-first, dateRetour est de type String et correspond à `xs:string`.

La différence vient du contrat WSDL qui définit explicitement le type `xs:date` dans le projet Contract-first.

### Question 4 : Quel est le nom de la classe d'exception générée, et d'où vient ce nom dans le WSDL ?

**Réponse :**

La classe générée est :

`LivreIndisponibleFault`

Elle provient de la déclaration de l'opération Fault dans le WSDL, notamment du message `LivreIndisponibleFault` et de l'opération `LivreIndisponible`.

---

## Étape 6 — Implémenter et comparer

### Question 1 : Le WSDL publié est-il celui que vous avez fourni ? Contient-il le motif de l'ISBN et le type xs:date ?

**Réponse :**

Avec la propriété `wsdlLocation`, le service référence le contrat WSDL fourni.

Le contrat original contient :

- Le motif de validation de l'ISBN dans `IsbnType`.
- Le type `xs:date` pour dateRetour.

Il faut comparer le WSDL publié avec le fichier original pour confirmer que ces éléments sont conservés.


![Capture 10 : serveur contract-first lancé](captures/10-contractfirst-serveur.png)

*Capture 10 : serveur contract-first lancé*

![Capture 11 : WSDL publié avec le motif IsbnType et le type xs:date](captures/11-wsdl-contractfirst-publie.png)

*Capture 11 : WSDL publié avec le motif IsbnType et le type xs:date*

### Question 2 : Avez-vous dû modifier 01-emprunter.xml pour qu'il fonctionne ici ? Pourquoi ?

**Réponse :**

Oui, il faut adapter l'en-tête HTTP SOAPAction.

Dans le projet Contract-first, le WSDL définit une action SOAP précise :

`http://supnum.mr/bib/emprunterLivre`

Le client doit donc envoyer cette valeur dans l'en-tête SOAPAction.


![Capture 12 : 01-emprunter.xml avec SOAPAction, HTTP 200](captures/12-curl-soapaction-200.png)

*Capture 12 : 01-emprunter.xml avec SOAPAction, HTTP 200*

![Capture 13 : ISBN 978-2-10-074444-4, Fault livre indisponible](captures/13-contractfirst-livre-indisponible.png)

*Capture 13 : ISBN 978-2-10-074444-4, Fault livre indisponible*

### Question 3 : Sans @SchemaValidation, l'ISBN 978-2-10 est-il refusé ? Et avec ? Quelle Fault obtenez-vous ?

**Réponse :**

Sans `@SchemaValidation`, la validation automatique du message par rapport au schéma XSD n'est pas activée.

Avec `@SchemaValidation`, le message est validé selon le schéma du WSDL. L'ISBN `978-2-10` ne respecte pas le motif défini dans `IsbnType` et doit donc être rejeté.

Une SOAP Fault de validation est alors retournée.


![Capture 14 : avec @SchemaValidation, ISBN 978-2-10 rejeté (faultcode S:Client, motif non respecté)](captures/14-schemavalidation-fault.png)

*Capture 14 : avec @SchemaValidation, ISBN 978-2-10 rejeté (faultcode S:Client, motif non respecté)*

### Question 4 : Retirez wsdlLocation de l'annotation et redémarrez : qu'est-ce qui change dans le WSDL publié ?

**Réponse :**

Lorsque `wsdlLocation` est supprimé, le service ne référence plus explicitement le fichier WSDL fourni dans l'annotation.

Le WSDL publié peut alors être généré à partir de l'interface Java et de ses annotations.

Il faut comparer les deux WSDL pour observer les changements dans les types, les opérations et les éléments du contrat.

![Capture 15 : WSDL publié sans wsdlLocation (schéma importé via ?xsd=1)](captures/15-wsdl-sans-wsdllocation.png)

*Capture 15 : WSDL publié sans wsdlLocation (schéma importé via ?xsd=1)*


---

# CONCLUSION — CHOISIR ET RENDRE

### Question 1 : Citez deux différences que vous avez observées entre le WSDL de la partie A et celui de la partie B.

**Réponse :**

Première différence :

Dans Code-first, le WSDL est généré automatiquement à partir des classes Java.

Dans Contract-first, le WSDL est écrit avant le code Java.

Deuxième différence :

Dans Code-first, dateRetour est représenté par `xs:string`, tandis que dans Contract-first, il est défini comme `xs:date`.

Le projet Contract-first permet également de définir directement des restrictions comme le motif de validation de l'ISBN dans le schéma XSD.

### Question 2 : Si on renomme le champ dateRetour dans le code, quel projet voit son contrat changer ? Quel risque pour les clients ?

**Réponse :**

Dans le projet Code-first, le contrat WSDL peut changer automatiquement lorsque le champ dateRetour est renommé dans le code Java.

Dans le projet Contract-first, le contrat reste défini par le fichier WSDL et ne change pas automatiquement à cause d'un simple renommage dans l'implémentation.

Le risque pour les clients est une incompatibilité avec le nouveau contrat. Les applications qui utilisent l'ancien nom du champ peuvent ne plus fonctionner correctement.

### Question 3 : Quelle approche choisiriez-vous pour le service Paiement, appelé par Scolarité (.NET), Bibliothèque (PHP) et le portail (Node.js) ? Et pour un prototype interne de deux jours ?

**Réponse :**

Pour le service Paiement, je choisirais l'approche Contract-first.

En effet, plusieurs applications utilisant des langages différents doivent communiquer avec le même service. Le WSDL permet de définir un contrat commun que toutes les équipes peuvent utiliser.

Pour un prototype interne de deux jours, je choisirais Code-first parce qu'il est plus rapide à développer et permet de créer rapidement un service Web à partir du code Java.

---

# CONCLUSION GÉNÉRALE

Ce TP nous a permis de comprendre le fonctionnement des services Web SOAP et le rôle du WSDL.

Nous avons appris à créer un service Web avec deux approches :

- Code-first : le développement commence par le code Java et le WSDL est généré automatiquement.
- Contract-first : le développement commence par le contrat WSDL et les classes Java sont générées à partir de ce contrat.

Nous avons également appris à construire des messages SOAP, à utiliser SoapUI et curl pour tester les services, et à gérer les erreurs avec SOAP Fault.

Enfin, nous avons compris que le choix entre Code-first et Contract-first dépend du projet. Code-first est adapté aux prototypes rapides, tandis que Contract-first est préférable lorsque plusieurs applications et équipes doivent partager un contrat stable.
