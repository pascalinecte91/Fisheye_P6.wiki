
git # JAVASCRIPT

## Pour commentaire sur une seul ligne :  //

## Pour un commentaire sur plusieurs lignes:  

console.log("Hello");

## JavaScript est synchrone et mono-thread, cela signifie que chaque ligne de code sera exécutée l'une après l'autre en attendant la fin de l'exécution de la ligne précédente

Le JavaScript étant un langage non compilé, vous ne verrez les erreurs de syntaxe que lors de l'exécution du code concerné, un linter pourra aider à régler ces erreurs.
Egalement utile d'utiliser un minifier, un programme responsable de la minification de votre code. Il va rendre votre code plus léger en retirant les espaces et retours à la ligne inutiles, en renommant vos variables avec des noms plus courts, en supprimant le code non utilisé, en supprimant les commentaires, en optimisant certains bouts de code pour les réécrire avec une syntaxe plus légère, etc.
De la même manière qu'il est important d'avoir un code le plus léger possible, il faut alors réduire au maximum le nombre de fichiers qui composent votre code, c'est le rôle du bundler.
Enfin pour assurer la compatibilité avec tous les navigateurs, utliser un transpiler.

# VARIABLES

## Une variable est un objet repéré par son nom, pouvant contenir des données, qui pourront être modifiées lors de l'exécution du programme

Un nom de variables peut comporter des lettres, des chiffres et les caractères _ et & (les espaces ne sont pas autorisés!)
En JavaScript, les variables créées ne peuvent être vues ou utilisées qu'à l'intérieur du bloc de code dans lequel elles sont déclarées, Ce phénomène est appelé portée des variables ou block scope.
La bonne pratique en Javascript c'est le "kamelCase", un nouveau mot = majuscule, sauf le premier.  /!/ JS est sensible à la casse

## Ancienne façon d'écrire une variable avec "var" maintenant c'est "let"

let maBoite = "Contenu de ma boite";

console.log(maBoite);   On met pas de "" avec console.log

## Une fois déclaré, on l'appel directement pour changer sa valeur par exemple  

maBoite = "Nouveau contenu dans ma boite";

"" pour les chaines de caractéres

# CONSTANTES

## Une constante est similaire à une variable au sens où c'est également un conteneur pour une valeur

Cependant, à la différence des variables, on ne va pas pouvoir modifier la valeur d'une constante.  

```
const prenom = "Marine";
console.log(prenom);

prenom = "Mélodie" ##*  Ne marche pas car on peut pas redéfinir sa valeur
console.log(prenom); ##*  Affiche erreur 

```

# FONCTIONS

## Pour créez ou déclarez une fonction, il faut définir les paramètres de la fonction

Ensuite, à l'appel de la fonction, lui attribuer des valeurs pour ses paramètres. Les valeurs sont les arguments d'appel.
Enfin, la fonction peut donner un résultat : une valeur de retour. */

```
##  On définit la fonction
function afficherDeuxValeurs(valeur1, valeur2) {
console.log('Première valeur:' + valeur1);
console.log('Deuxième valeur:' + valeur2);
}
```

### On exécute la fonction

afficherDeuxValeurs(12, 'Bonjour');

### On obtient dans la console

### > Première valeur:12

### > Deuxième valeur:Bonjour

## Une "fonction récursive" est une fonction qui s'appelle elle-même d'une façon ou d'une autre

```
const binarySearch = (array, thingToFind, start, end) => {
    if (start > end) {
        return false;
    }
    
    let mid = Math.floor((start + end) / 2);
    if (array[mid] === thingToFind) {
        return true;
    }
    
    if (thingToFind < array[mid]) {
        return binarySearch(array, thingToFind, start, mid - 1);
    
    } else {
    
        return binarySearch(array, thingToFind, mid + 1, end);
    }
}
```

### Voila une fonction récursive, qui s'appelle elle-même, qui effectue une recherche d'élément dans un tableau trié, et qui renvoie "true"  si l'élément s'y trouve, ou "false"  s'il ne s'y trouve pas (grâce au base case)

ATTENTION ! Sans base case, les fonctions récursives peuvent causer des infinite loops et des stack overflows, car elles vont continuer à s'appeler à l'infini.
Cet algorithme s'appelle la recherche binaire*/

## Une "fonction CallBack" est la fonction passée en argurment

document.getElementById("Button1").addEventListener("click", function() {
    console.log("Clic Bouton");
    }, false);

### Dans cet exemple, un EventListener a été utilisé comme callback, qui est déclenché par un certain événement dans le cas présent, le clic sur le bouton ayant l’ID "Button1"

Dès que le bouton est cliqué et que les conditions pour la callback function sont remplies, la fonction est exécutée et le message "Clic Bouton" est affiché sur la console.
Pour assurer la compatibilité descendante avec les anciens navigateurs, le paramètre "false" a également été utilisé dans l’exemple donné.

# CLASS

## Une classe JavaScript est un type de fonction. Les classes sont déclarées avec le mot-clé class

```
class Book {
}
On créer un constructor pour que la classe accepte des arguments : 
class Book {
    constructor(title, author, pages) {
        this.title = title;
        this.author = author;
        this.pages = pages;
    }
}
```

### Ici, le mot clé   this  fait référence à la nouvelle instance. Donc, il utilise la notation dot pour attribuer les valeurs reçues aux clés correspondantes

Maintenant que la classe est terminée, vous pouvez créer des instances par le mot clé "new"
let myFavoriteBook = new Book("L'Histoire de Tao", "Will Alexander", 250);

## Une méthode d'instance est une fonction faisant partie d'une classe, et qui agit sur une instance de cette classe

La nouvelle méthode ci-dessus, déclarée par son nom suivi par  (), utilise le mot clé "this" pour accéder à la propriété  balance  de l'instance

```
class BankAccount {
    constructor(owner, balance) {
        this.owner = owner;
        this.balance = balance;
    }
    
    showBalance() {
        console.log("Solde: " + this.balance + " EUR");
    }
    
    deposit(amount) {
        console.log("Dépôt de " + amount + " EUR");
        this.balance += amount;
        this.showBalance();
    }
    
    withdraw(amount) {
        if (amount > this.balance) {
                 console.log("Retrait refusé !");
        } else {
            console.log("Retrait de " + amount + " EUR");
            this.balance -= amount;
            this.showBalance();
        }
    }
}
```

## Une méthode statique est une méthode qui n'agit pas sur des variables d'instance mais uniquement sur des variables de classe

Vous pouvez créer vos propres méthodes statiques par le mot clé "static"

```
class BePolite {
    
    static sayHello() {
        console.log("Hello!");
    }
    
    static sayHelloTo(name) {
        console.log("Hello " + name + "!");
    }
    
    static add(firstNumber, secondNumber) {
        return firstNumber + secondNumber;
    }
}
BePolite.sayHello(); ##*  imprime "Hello!""

BePolite.sayHelloTo("Will"); ##*  imprime "Hello Will!""

const sum = BePolite.add(2, 3); ##*  sum = 5
```

### Pas besoin d'ajouter un   constructor  à votre classe, car on ne va pas l'instancier

(Programmation orientée objet : Initialiser en programmation, à partir d'un espace mémoire réservé, un objet à partir d'un ensemble de caractéristiques, appelé « classe ».
De manière plus générale, fabriquer un exemplaire d'un élément à partir d'un modèle qui lui sert en quelque sorte de moule.)

# TYPES DE DONNEES

## Le Javascript dispose actuellement de 7 types de données dont 6 sont dits primitifs

## Number (les nombres)

let number = 100;

## String (les chaînes de caractères) NATIF

let string = "Je suis une chaine de caractère"

## Boolean (les booléens,opérateur logique, ne peuvent avoir que deux valeurs, true ou false) NATIF

let boolean = true;

## Array (tableau) NATIF

let guests = ["Sarah Kate", "Audrey Simon", "Will Alexander"];

### Vous pouvez ensuite accéder aux éléments de ce tableau par leur indice, en commençant par l'indice 0

```
let firstGuest = guests[0];   "Sarah Kate"
let thirdGuest = guests[2];   "Will Alexander"
let undefinedGuest = guests[12]   undefined
```

## La propriété "length" d'un tableau indique le nombre d'éléments qu'il contient

let howManyGuests = guests.length;   3

## Pour ajouter un élément à la fin d'un tableau, utilisez sa méthode "push"

guests.push("Tao Perkington");   ajoute "Tao Perkington" à la fin de notre tableau guests

Pour ajouter votre élément au début du tableau plutôt qu'à la fin, utilisez la méthode "unshift":
guests.unshift("Tao Perkington");   "Tao Perkington" est ajouté au début du tableau guests

Pour supprimer le dernier élément d'un tableau, appelez sa méthode "pop", sans passer aucun argument :

guests.pop();  supprimer le dernier élément du tableau

Object (Objet, peut contenir plusieurs variables de type différents)
Les objets JavaScript sont écrits en JSON (JavaScript Object Notation).
Ce sont des séries de paires clés-valeurs séparées par des virgules, entre des accolades.
Les objets peuvent être enregistrés dans une variable

```
let myBook = {
    title: 'The Story of Tau',
    author: 'Will Alexander',
    numberOfPages: 250,
    isAvailable: true
};
```

Une fois qu'un objet est enregistré dans une variable, vous pouvez accéder à ses données.
Pour cela, utilisez le nom de la variable qui contient l'objet, un point (  .  ), puis le nom de la clé dont vous souhaitez récupérer la valeur.

```
let bookTitle = myBook.title; "The Story of Tau"
let bookPages = myBook.numberOfPages   250
```

Pour accéder à un sous élément vous pouvez utiliser les brackets avec la valeur du sous élément.

```
bookTitle = myBook["title"];  
 "The Story of Tau"
bookPages = myBook["numberOfPages"];   250

Null(rien)
let null = null;

Undefined(pas défini) 
let undefined;
```

Symbol(disponible depuis ES6, un Symbol est un type de données unique et immuable.)
let symbol = Symbol();

typeof est un opérateur qui retourne une chaine qui indique le type d'une variable (ou d'une expression)
typeof number;
console.log(typeof number);

A savoir :
TYPEOF confond array et object  

## IF/ELSE

### L'instruction if exécute une instruction si une condition donnée est vraie ou équivalente à vrai

Si la condition n'est pas vérifiée, il est possible d'utiliser une autre instruction.
const numberOfSeats = 30;
const numberOfGuests = 25;

if (numberOfGuests < numberOfSeats) {
  autoriser plus d'invités
} else {
 ne pas autoriser de nouveaux invités
}

### Vous pouvez aussi chaîner les instructions   if  /  else  pour réagir à des conditions potentielles multiples

```
if (numberOfGuests == numberOfSeats) {
tous les sièges sont occupés
} else if (numberOfGuests < numberOfSeats) {
autoriser plus d'invités
} else {
ne pas autoriser de nouveaux invités
}
```

## Exception

Dès qu’il y a une erreur liée à un défaut d'exécution, une erreur est soulevée en JavaScript, on appelle cela une Exception. On le remarque souvent dans la console en rouge.
Une Exception contient des informations permettant de comprendre les raisons du problème, et on peut facilement récupérer cette Exception au sein du code pour faire un traitement personnalisé grâce au bloc "try { } catch(e){  }""  

```
try {
  code susceptible à l'erreur ici
} catch (error) {
 réaction aux erreurs ici
}
```

## SWITCH

## L'instruction switch évalue une expression et, selon le résultat obtenu et le cas associé, exécute les instructions correspondantes.*/

```
switch (firstUser.accountLevel) {
    case 'normal':
          console.log('You have a normal account!');
    
    break;
    case 'premium':
          console.log('You have a premium account!');
    
    break;
    case 'mega-premium':
          console.log('You have a mega premium account!');
    break;
    
    default:
          console.log('Unknown account type!');
    }
```

### Après le code à exécuter dans chaque instruction case  , ajoutez l'instruction break

Sinon JavaScript continuera l'exécution des cas suivants (en cascade) jusqu'à rencontrer une instruction  break  ou la fin de l'instruction

## Boucle FOR

### L'instruction for crée une boucle composée de trois expressions optionnelles séparées par des points-virgules et encadrées entre des parenthèses qui sont suivies par une instruction à exécuter dans la boucle

On choisi la boucle "for" , pour un nombre d'itérations fixe ;
for ([initialisation]; [condition]; [expression-finale])
  instruction

### Dans l'ex ci dessous, il faut embarquer 10 passagers, on utilise une boucle for  pour les embarquer un par un jusqu'à atteindre 10

```
  const numberOfPassengers = 10;
  for (let i = 0; i < numberOfPassengers; i++) {
     console.log("Passager embarqué !");
  }
  ```

### L'indice i sert de compteur pour le nombre d'exécutions de la boucle. C'est pour cette raison qu'elle démarrera à zéro, car on n'a pas encore parcouru la boucle

  La deuxième commande dans les parenthèses  for  est la condition de poursuite de la boucle : dès qu'elle s'évalue comme false (aprés 10), on quitte la boucle.

### La boucle for… in

La boucle  "for…  in"  effectue tout le travail d'itération

```
const passengers = [
    "Will Alexander",
    "Sarah Kate'",
    "Audrey Simon",
    "Tao Perkington"
]

for (let i in passengers) {
   console.log("Embarquement du passager " + passengers[i]);
}
```

### La boucle for… of

Pour les cas où l'indice précis d'un élément n'est pas nécessaire pendant l'itération, vous pouvez utiliser une boucle for… of

```
const passenger = [
    "Will Alexander",
    "Sarah Kate",
    "Audrey Simon",
    "Tao Perkington"
]

for (let passenger of passengers) {
   console.log("Embarquement du passager " + passenger);
}

```

## Boucle WHILE

## Une boucle   while  vérifie si une condition est vraie. Si c'est le cas, la boucle se poursuit ; sinon elle s'arrête

La boucle   while  , quand le nombre d'itérations nécessaires est inconnu.

```
let seatsLeft = 10;
let passengersStillToBoard = 8;
let passengersBoarded = 0;

while (seatsLeft > 0 && passengersStillToBoard > 0) {
    passengersBoarded++; 
    un passager embarque
    passengersStillToBoard--; 
    donc il y a un passager de moins à embarquer
    seatsLeft--; 
    et un siège de moins
}
```

console.log(passengersBoarded);
imprime 8, car il y a 8 passagers pour 10 sièges

## CONCATENATION

## Concaténer signifie littéralement « mettre bout à bout ». La concaténation est un mot généralement utilisé pour désigner le fait de rassembler deux chaines de caractères pour en former une nouvelle

En JavaScript, l’opérateur de concaténation est le signe +.
Faites bien attention ici : lorsque le signe + est utilisé avec deux nombres, il sert à les additionner. Lorsqu’il est utilisé avec autre chose que deux nombres, il sert d’opérateur de concaténation.

let monAge = 25;

let jeDeclareMonAge = "les courageux du p6 a " + monAge + " ans"
console.log(jeDeclareMonAge);

Peut également s'écrire avec `( pas besoin des "" ou + et la variable est appelée avec ${} )
let jeDeclareMonAgeBis =`les eleves du p6 a ${monAge} ans`;
console.log(jeDeclareMonAgeBis);

## OPERATEURS

### Les opérateurs sont des symboles qui permettent de manipuler des variables, c'est-à-dire effectuer des opérations, les évaluer,

## Les opérateurs de calcul

Les opérateurs de calcul permettent de modifier mathématiquement la valeur d'une variable

```
+  opérateur d'addition 
-  opérateur de soustraction 
*  opérateur de multiplication 
##  opérateur de puissance
/  opérateur de division 
=  opérateur d'affectation 
%  opérateur modulo 


let totalCDs = 67;
let totalVinyls = 34;
let totalMusic = totalCDs + totalVinyls;

## Les opérateurs d'affectation


+=   ajoute l'opérande de gauche par l'opérande de droite et stocke le résultat dans l'opérande de gauche.
-=  soustrait l'opérande de droite à l'opérande de gauche et stocke le résultat dans l'opérande de gauche.
*=  multiplie l'opérande de gauche par l'opérande de droite et stocke le résultat dans l'opérande de gauche.
/=  divise l'opérande de gauche par l'opérande de droite et stocke le résultat dans l'opérande de gauche.
%=  calcule le reste de la division entière de l'opérande de gauche par l'opérande de droite et stocke le résultat dans l'opérande de gauche.

let cookiesInJar = 10;
 manger deux cookies 
cookiesInJar -= 2;   il reste 8 cookies
 cuisson d'un nouveau lot de cookies 
cookiesInJar += 12;   il y a maintenant 20 cookies dans la boîte
```

## Les opérateurs d'incrémentation

Ce type d'opérateur permet de facilement augmenter ou diminuer d'une unité une variable. Ces opérateurs sont très utiles pour des structures telles que des boucles.

```
++ Incrémentation (Augmente d'une unité la variable)
-- Décrémentation (Diminue d'une unité la variable)

let numberOfLikes = 10;
numberOfLikes++;    cela fait 11
numberOfLikes--;   et on revient à 10...qui n'a pas aimé mon article ?
Les opérateurs de comparaison
==  Opérateur d'égalité (Compare deux valeurs et vérifie leur égalité)
5 == "5"   vrai

===  Opérateur d'identité (Vérifie l'identité de valeur et de type de deux valeurs)
5 === "5"  renvoie   false  , car on compare un   number  à une   string 

!=  Opérateur de différence (Vérifie qu'une variable est différente d'une valeur)

!== Opérateur de non identité (Vérifie la non identité de valeur et de type de deux valeurs, c'est-à-dire si les deux valeurs n'ont pas la même valeur ou bien sont de types différents)

< Opérateur d'infériorité stricte (Vérifie qu'une variable est strictement inférieure à une valeur)

<= Opérateur d'infériorité (Vérifie qu'une variable est inférieure ou égale à une valeur)

> Opérateur de supériorité stricte (Vérifie qu'une variable est strictement supérieure à une valeur)

>= Opérateur de supériorité (Vérifie qu'une variable est supérieure ou égale à une valeur)


## Les opérateurs logiques (booléens)
Ce type d'opérateur permet de vérifier si plusieurs conditions sont vraies 

|| OU logique (Vérifie qu'une des conditions est réalisée)
&& ET logique (Vérifie que toutes les conditions sont réalisées)
! NON logique (Inverse l'état d'une variable booléenne)

```

## POO

## Programmation orientée Objet (POO)

La programmation orientée objet est un paradigme (concept) de programmation qui consiste à définir et faire interagir des éléments qu’on appelle “objets”.
Un “objet” est un concept, une représentation, une idée qui se rattache au monde physique.
Par exemple, un livre, une page de livre, une lettre, etc.

## DOM Eléments

## Le DOM, qui signifie Document Object Model (c'est-à-dire "modèle d'objet de document", en français), est une représentation d’une page HTML, il permet d’accéder aux différents éléments de la page grâce au langage JavaScript

Le  "document", cet objet, auquel vous avez directement accès dans votre code JavaScript, est le point de départ du DOM. Il représente votre page (votre document) entière.

## document.getElementById()

C'est sûrement la méthode la plus utilisée pour retrouver un élément via son "id" (qui est unique).

## document.getElementsByClassName()

 Cette méthode fonctionne de la même manière que la précédente, mais fera sa recherche sur la "class" des éléments et retournera la liste des éléments qui correspondent.

## document.getElementsByTagName()

 Cette méthode recherche tous les éléments avec un nom de balise bien précis (par exemple tous les liens (  a  ), tous les boutons (  button  )...).

## document.querySelector()

Méthode plus complexe et puissante car elle permet de faire une recherche complexe dans le DOM, en mélangeant plusieurs procédés.
Il s'agit en fait d'un sélecteur qui permet de cibler certains éléments.
Par exemple,  document.querySelector("#myId p.article > a")  fera une recherche dans l'élément ayant pour id  #myId , les éléments de type  <p>  qui ont pour classe  article , afin de récupérer le lien (  <a>  ) qui est un enfant direct (pas des enfants de ses enfants).

## document.querySelectorAll()

## querySelector()

 ne renvoie pas une liste des résultats, mais le premier élément qui correspond à la recherche.
Pour retourner une liste de résultats il faudra utiliser la fonction  querySelectorAll  , qui fonctionne de la même manière.

 Il n'y a pas qu'avec "document" que l'on peut rechercher des éléments:

## element.children  

 Cette propriété nous retourne la liste des enfants de cet élément.

## element.parentElement  

Cette propriété nous retourne l'élément parent de celui-ci

## element.nextElementSibling  /  element.previousElementSibling  

 Ces propriétés nous permettent de naviguer vers l'élément suivant / précédent de même niveau que notre élément

## innerHTML  

 Demande à ce que vous entriez du texte représentant un contenu HTML. Cette propriété accepte les balises html

textContent

## Demande un simple texte qui ne sera pas interprété comme étant du HTML. */

## classList

Cette propriété fournit une série de fonctions permettant de modifier cette liste de classes. En voici quelques-unes :
elt.classList.add("nouvelleClasse");

### Ajoute la classe nouvelleClasse à l'élément

elt.classList.remove("nouvelleClasse");

### Supprime la classe nouvelleClasse que l'on venait d'ajouter

elt.classList.contains("nouvelleClasse");

### Retournera false car on vient de la supprimer

elt.classList.replace("oldClass", "newClass");

### Remplacera oldClass par newClass si oldClass était présente sur l'élément

## style

Récupére et modifie les différents styles d'un élément.
"style" est un objet qui a une propriété pour chaque style existant.
elt.style.color = "#fff";

### Change la couleur du texte de l'élément à blanche

elt.style.backgroundColor = "#000";

### Change la couleur de fond de l'élément en noir

elt.style.fontWeight = "bold";

### Met le texte de l'élément en gras

## setAttribute

### Pour définir ou remplacer les attributs d'un élément

Vous pouvez utiliser les fonctions getAttribute et removeAttribute pour avoir encore plus de contrôle sur les attributs.

### Voici quelques exemples avec "elt" faisant référence à un élément de type "input"

elt.setAttribute("type", "password");

### Change le type de l'input en un type password

elt.setAttribute("name", "my-password");

### Change le nom de l'input en my-password

elt.getAttribute("name");

### Retourne my-password

## document.createElement

### Permet de créer un nouvel élément du type spécifié

const newElt = document.createElement("div");

### Un élément créé avec cette fonction ne fait pas encore partie du document, vous ne le verrez donc pas sur votre page

Pour le voir, il va d'abord falloir l'ajouter en tant qu'enfant à un élément.

### appendChild

## Cette fonction permet d'ajouter un élément à la liste des enfants du parent depuis lequel la fonction est appelée

```
const newElt = document.createElement("div");
let elt = document.getElementById("main");
```

### elt.appendChild(newElt)

### Avec le code ci-dessus, nous venons de créer un nouvel élément de type "div" , mais qui n'est pas encore rattaché au DOM

Nous avons ensuite récupéré l'élément ayant pour id  main .
Enfin, nous avons ajouté notre nouvel élément dans les enfants de l'élément  #main .

## removeChild

### Supprimer élèment

## replaceChild

### Replacer un élèment
```
const newElt = document.createElement("div");
let elt = document.getElementById("main");
elt.appendChild(newElt);
```
## elt.removeChild(newElt)

### Supprime l'élément newElt de l'élément elt
```
elt.replaceChild(document.createElement("article"), newElt);
```
### Remplace l'élément newElt par un nouvel élément de type article

## DOM Evènements

### Un événement est une réaction à une action émise par l'utilisateur, comme le clic sur un bouton ou la saisie d'un texte dans un formulaire

Un événement en JavaScript est représenté par un nom ( click ,  mousemove ...) et une fonction que l'on nomme une  callback .

addEventListener()

### Cette fonction permet d'écouter tous types d'événements
```
element.addEventListener('click', function(e) {

 Do something here

});
```
### onClick  Est un événement qui est déclenché quand l'utilisateur clique sur le bouton

```
const elt = document.getElementById('mon-lien');
```

### On récupère l'élément sur lequel on veut détecter le clic

elt.addEventListener('click', function() {
On écoute l'événement click
elt.innerHTML = "C'est cliqué !";
On change le contenu de notre élément pour afficher "C'est cliqué !"
});

## preventDefault()

### Se charge d'empêcher le comportement par défaut qui aurait dû se manifester lorsqu'une action a eu lieu

### const elt = document.getElementById('mon-lien')

 On récupère l'élément sur lequel on veut détecter le clic
elt.addEventListener('click', function(event) {

 On écoute l'événement click, notre callback prend un paramètre que nous avons appelé event ici

```
    event.preventDefault();                         
      On utilise la fonction preventDefault de notre objet event pour empêcher le comportement par défaut de cet élément lors du clic de la souris
});
```

## stopPropagation()

### Empêche la propagation de l'événement vers d'autres éléments

elementInterieur.addEventListener('click', function(event) {
    event.stopPropagation();
    elementAvecMessage.innerHTML = "Message de l'élément intérieur";
});

### De cette manière, lorsque l'on clique sur l'élément intérieur, l'élément parent ne recevra plus le clic, et seul l'élément intérieur affichera son message

Par contre, en cliquant directement dans l'élément parent, sans être dans l'élément intérieur, l'élément parent recevra bien l'événement et affichera bien son message.

## mousemove

### Détecte le mouvement de la souris

Cet événement nous fournit un objet de type  "MouseEvent", qui contient les données sur le mouvement de la souris.

Voici, entre autres, ce que cet objet nous permet de récupérer:
clientX  /  clientY  

### position de la souris dans les coordonnées locales (contenu du DOM)

offsetX  /  offsetY  

### position de la souris par rapport à l'élément sur lequel on écoute l'événement

pageX  /  pageY  

### position de la souris par rapport au document entier

screenX  /  screenY  

### position de la souris par rapport à la fenêtre du navigateur

movementX  /  movementY  

### position de la souris par rapport à la position de la souris lors du dernier événement  mousemove

### elt.addEventListener('mousemove', function(event) {

    const x = event.offsetX;   Coordonnée X de la souris dans l'élément
    const y = event.offsetY;   Coordonnée Y de la souris dans l'élément
});

### Liste compléte évènement : https

### developer.mozilla.org/fr/docs/Web/Events

input  Evènement déclenché dès que le contenu du champ est modifié, même si l'utilisateur n'a pas encore fini de saisir ce qu'il souhaite.

input.addEventListener('input', function(event) {
    output.innerHTML = event.target.value;
});

## API

## L’API correspond à l’ensemble des demandes que l’on peut faire à un service web. Ces demandes sont appelées des requêtes

Les requêtes sont des données qui respectent le protocole de communication et qui sont envoyées au serveur.
Le protocole qui nous intéresse est le protocole nous permettant de communiquer avec l’API d’un site Internet : le protocole HTTP.
HTTP signifie HyperText Transfer Protocol.
Il va permettre de charger des pages HTML, des styles CSS, des polices de caractères, des images, etc. Mais il permet aussi d'envoyer des formulaires et de récupérer toutes sortes de données depuis ou vers un serveur.
La méthode. Il s’agit de l’action que l’on souhaite faire : récupérer une ressource, la supprimer, etc… Voici les méthodes HTTP les plus courantes :

GET : permet de récupérer des ressources, comme par exemple le temps actuel sur un service de météo ;
POST : permet de créer ou modifier une ressource, comme la création d'un nouvel utilisateur sur votre application ;
PUT : permet de modifier une ressource, comme le nom de l'utilisateur que vous venez de créer avec POST ;
DELETE : Permet de supprimer une ressource, comme un commentaire dans un fil de discussion.

L’URL. C’est l’adresse sur le service web que vous souhaitez atteindre. Un peu comme un identifiant unique afin que le web service comprenne ce que vous voulez
Les données. Lorsqu’on fait une requête pour enregistrer des données (par exemple un formulaire) il faut pouvoir envoyer ces données au service web.
ne fois votre requête envoyée et traitée par le service web, celui-ci va vous répondre avec, entre autres, les informations suivantes :

Les données. Les données que vous avez demandées : une page HTML, etc…
Le code HTTP. Il s’agit d’un code numérique qui vous indique comment s’est déroulée la requête. Voici les plus courants :

```
200 : indique que tout s’est bien passé
400 : indique que votre requête n’est pas conforme à ce qui est attendu
401 : indique que vous devez être authentifié pour faire cette requête
403 : indique que vous êtes bien authentifié mais que vous n’êtes pas autorisé à faire cette requête
404 : indique que la ressource demandée n’existe pas
500 : indique une erreur avec le service web*/
```

## FETCH

### L’API Fetch permet de faire des requêtes HTTP vers un service web de manière asynchrone

C'est à dire que cela permet d'exécuter du code (une requête ici), sans bloquer l'exécution de la page, en attendant la réponse du service web

La méthode fetch() prend en unique argument obligatoire le chemin de la ressource qu’on souhaite récupérer.

Une "Promise" est objet JavaScript dédié aux traitements asynchrones.
La Promise est un objet qui fournit une fonction "then" qui sera exécutée quand le résultat aura été obtenu, et une fonction "catch" qui sera appelée s’il y a une erreur qui est survenue lors de la requête.

```
returnAPromiseWithNumber2()
    .then(function(data) {
      Data is 2
        return data + 1;
    })
    .then(function(data) {
      Data is 3
        throw new Error('error');
    })
    .then(function(data) {
      Not executed  
    })
    .catch(function(err) {
        return 5;
    })
    .then(function(data) {
      Data is 5
      Do something
    });

 ```

 Dans l'exemple ci-dessus, la fonction  returnAPromiseWithNumber2  nous renvoie une  "Promise" qui va être résolue avec le nombre  2.

## Un service web peut choisir le format qu'il veut pour nous renvoyer des données, mais le plus courant et le plus simple est le format JSON

JSON signifie JavaScript Object Notation. Il s'agit d'un format textuel, se rapprochant en termes de syntaxe de celui des objets dans le langage JavaScript.

```
fetch(“https: mockbin.com/request”)
  .then(function(res) {
    if (res.ok) {
      return res.json();
    }
  })
  .then(function(value) {
    console.log(value);
  })
  .catch(function(err) {
      Une erreur est survenue
  });

```

### Le type de requête est "GET" (ce qui est le cas par défaut avec Fetch) car nous voulons récupérer les données

Ensuite nous appelons la fonction then()pour récupérer le résultat de la requête au format json en ayant vérifié au préalable que la requête s’était bien passée avec "res.ok.".
Ce résultat json étant lui aussi une "Promise", nous le retournons et récupérons sa vraie valeur dans la fonction then() suivante. */

### la méthode "GET" est seulement faite pour récupérer des données, alors que des méthodes comme "POST" et "PUT" sont faites pour en envoyer et en recevoir.*/

```
fetch("http: url-service-web.com/api/users", {
 method: “POST”,
 headers: { 
'Accept': 'application/json', 
'Content-Type': 'application/json' 
},
 body: JSON.stringify(jsonBody)
});
```

### Nous avons passé le contenu à envoyer au service web à notre fonction  "fetch()""

Étant donné que l'on souhaite envoyer du JSON à notre service web, nous avons d'abord besoin de transformer notre objet JavaScript en JSON.
Pour faire cette transformation, nous utilisons la fonction  "JSON.stringify(json)", pour prévenir le service web qu'il va recevoir du JSON.
Cela se fait grâce à des headers, qui sont des en-têtes envoyés en même temps que la requête pour donner plus d'informations sur celle-ci.
Les headers en question sont  : "Content-Type", avec la valeur  "application/json" et "Accept", avec la valeur "application/json" .
Ces options sont envoyées avec la requête grâce au second paramètre de la fonction "fetch()".
Ce paramètre est un objet qui permet de définir : la méthode HTTP, le body, c’est à dire les données qu’on souhaite envoyer
et les headers qui donnent un peu plus d’information sur notre requête.

## REGEX

## Les Regex peuvent être employées pour examiner, changer et manier du texte. 

```
first: /^[a-zA-Z é è à -]{2,30}$/,
last: /^[a-zA-Z é è à -]{2,30}$/,
email: /^([a-z\d\./_-]+)@([a-z\d-]+)\.([a-z]{2,8})(\.[a-z]{2,5})?$/,
birthdate: /^\d{4}(\-)(((0)[0-9])|((1)[0-2]))(\-)([0-2][0-9]|(3)[0-1])$/,
challenge: /^[0-9]{1,3}$/
```

### Depuis HTML, il est possible d'ajouter de la validation directement dans le code HTML

Pour cela, différents attributs sont ajoutés et permettent d'empêcher la soumission d'un formulaire si toutes les validations ne sont pas respectées.

Pour valider les informations saisies dans une balise  "input" , il est possible d'utiliser l'attribut  "type" .
L'attribut  "type"  de la balise  "input"  peut prendre comme valeurs "text, password, email, tel, URL, date" et bien d'autres.
Lorsque vous ajoutez un élément  input  avec un attribut  type="email" , le navigateur empêchera la soumission du formulaire si ce n'est pas une adresse email correcte. */

```
<input type="email"/>
```

 On peut utiliser différents attributs pour perfectionner votre validation ## :

min  /  max  : fonctionne avec des champs de type nombre ou date. Cela permet de définir une valeur minimum et une valeur maximum autorisées ;
required  : fonctionne avec à peu près tous les types de champs. Cela rend obligatoire le remplissage de ce champ ;
step  : fonctionne avec les dates ou les nombres. Cela permet de définir une valeur d'incrément lorsque vous changez la valeur du champ via les flèches ;
minlength  /  maxlength  : fonctionne avec les champs textuels (  text ,  url ,  tel ,  email ...). Cela permet de définir un nombre de caractères minimum et maximum autorisé.

## PATTERNS

### S'il est possible d'avoir une validation complexe grâce aux Regex en JavaScript

C'est aussi possible directement en HTML5 avec l'attribut "pattern" .
Il suffit de définir une Regex dans cet attribut, et obliger la valeur du champ correspondant à la respecter. */

```
<input type="text" pattern="[0-9]{,3}" > 
Empêchera un utilisateur d'entrer autre chose que des chiffres, et limitera leur nombre à 3 chiffres.
```

### DESIGN PATTERNS

### Les "design patterns", ou patrons de conception, en français, sont des solutions génériques à des problèmes spécifiques

On dit que ces solutions sont génériques car cela va être aux développeurs de coder cette solution.
C’est une différence majeure avec les frameworks qui eux, ont déjà la solution toute prête.

Un design pattern peut vous permettre de répondre à un problème de gestion de base de données, ou alors à la migration d’une API.

Il existe trois grands types de design patterns :
Les Creational Design Patterns qui représentent tous les design patterns liés à la création d’objets.
Les Structural Design Patterns qui représentent tous les design patterns liés à la gestion et à l’assemblage d’objets dans des structures plus grandes.
Les Behavioral Design Patterns qui représentent tous les design patterns liés à la communication entre les objets.

"this"  en JavaScript peut prendre différentes valeurs en fonction du contexte dans lequel il est appelé.

L’héritage permet, lors de la déclaration d’une nouvelle classe ou d’un nouvel objet, d’y inclure les caractéristiques d’une autre classe.

```
class Movie {
   constructor(title, releasedDate, duration) {
       this._title = title
       this._releasedDate = releasedDate
       this._duration = duration
   }
}

class TvShow {
   constructor(title, numberOfEpisodePerSeason, numberOfSeasons) {
       this._title = title
       this._numberOfEpisodePerSeason = numberOfEpisodePerSeason
       this._numberOfSeasons = numberOfSeasons
   }
}

```

### Ici j'instancie quelques classes de films

const PredatorMovie = new Movie("Predator", 1987, 107)
const TerminatorMovie = new Movie("Terminator", 1984, 107)
const AlienMovie = new Movie("Alien", 1979, 117)

### Ici j'instancie quelques séries

const FriendsTvShow = new TvShow("Friends", 23, 10)
const ScrubsTvShow = new TvShow("Scrubs", 20, 9)
const CougarTownTvShow = new TvShow("Cougar Town", 13, 5)

### Maintenant je créer une classe Media. Cette dernière contiendra la fonctionnalité pour lancer le film ou la série ; dans notre cas, la méthode s’appelle play

```
class Media {
   constructor(url) {
       this._url = url
   }

   play() {
       ## Ici, je ne lance pas le film, je fais simplement un console.log mais le résultat est le même */
        console.log(this._url)
    }
 }

 ##*  Puis j’adapte mon code existant pour que les classes  Movie  et  TvShow  puissent se servir de cette fonctionnalité :

 class Movie extends Media {
    constructor(url, title, releasedDate, duration) {
        super(url)
        this._title = title
        this._releasedDate = releasedDate
        this._duration = duration
    }
 }
 
 class TvShow extends Media {
    constructor(url, title, numberOfEpisodePerSeason, numberOfSeasons) {
        super(url)
        this._title = title
        this._numberOfEpisodePerSeason = numberOfEpisodePerSeason
        this._numberOfSeasons = numberOfSeasons
    }
 }
```

### L’utilisation du mot clé "extends" permet aux classes Movie et TvShow de pouvoir “récupérer” la fonctionnalité play

L’utilisation de "super()" dans le "constructor", permet de renseigner les propriétés de la classe héritée, ici en l'occurrence l’URL, à la classe  Media.

Il ne nous reste plus qu’à tester la feature :

### Je crée mon instance pour le film Predator et je renseigne bien l'URL

const PredatorMovie = new Movie("https##* www.google.com", "Predator", 1987, 107)

### Je lance Predator via la méthode play de la classe Media

PredatorMovie.play()

## L'EVENT LOOP

### Lorsque l'on demande à exécuter une fonction de façon asynchrone, la fonction en question est placée dans une sorte de file d'attente qui va exécuter toutes les fonctions qu'elle contient les unes après les autres

C'est ce qu'on appelle l'event loop. Un gros tunnel mono-thread dans lequel sont empilées des fonctions qui vont être exécutées les unes après les autres

setTimeout

### est la fonction la plus répandue lorsque l'on veut exécuter du code asynchrone sans bloquer le fil d'exécution en cours

### Cette fonction prend 2 paramètres

La fonction à exécuter de manière asynchrone (qui sera donc ajoutée à la file d'attente de l'event loop) ;
Le délai, en millisecondes, avant d'exécuter cette fonction.

```
## setTimeout(function() {
    console.log("I'm here!")
}, 5000);
```

console.log("Where are you?");

### Dans l'exemple ci-dessus, le texte  Where are you?  s'affichera avant  I'm here! , qui ne sera affiché qu'au bout de 5 secondes.*/

clearTimeout

### Pour annuler l'exécution asynchrone de la fonction avant qu'elle ne soit exécutée (pourquoi faire)

async  
await

### Permettent de gérer le code asynchrone, en bloquant l'exécution d'un code asynchrone jusqu'à ce qu'il retourne un résultat

```
async function fonctionAsynchrone1() { code asynchrone }
async function fonctionAsynchrone2() { code asynchrone }

async function fonctionAsynchrone3() {
 const value1 = await fonctionAsynchrone1();
 const value2 = await fonctionAsynchrone2();
 return value1 + value2;
}
```

### Dans cet exemple, nous avons un total de 3 fonction asynchrones :  fonctionAsynchrone1 ,  fonctionAsynchrone2 ,  fonctionAsynchrone3

Quand on utilise  "async"  et  "await" , une fonction asynchrone doit avoir le mot clé  "async"  avant la fonction.
Ensuite, dans le code, nous pouvons faire appel à des fonctions asynchrones et attendre leur résultat grâce au mot clé  "await"  que l'on met devant l'appel de la fonction. 
