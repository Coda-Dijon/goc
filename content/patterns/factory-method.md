---
id: factory-method
number: 1
symbol: Fm
name: Factory Method
name_fr: Fabrique
aliases: [Virtual Constructor]
family: creational
scope: [class]
intent: "Laisser les sous-classes décider de la classe concrète à instancier."
authors: [verena-fournier-manoiline]
updated: 2026-12-08
status: published
related:
  - { id: abstract-factory }
source: https://refactoring.guru/fr/design-patterns/factory-method
---

## Problème

Une entreprise livre uniquement par la route, le code est donc adapté à la création de camions et leur utilisation. Cependant, le jour où l'entreprise se met à livrer par bateau, le code se remplit de tests :

```c
if (type == camion) {créer un camion}
else if (type == bateau) {créer un bateau}
```

Ces vérifications se retrouvent à plusieurs endroits du code, et le jour où l'on rajoute les avions, il faut repasser sur chacun de ces if pour rajouter le nouveau type. Si on oublie d'ajouter un type à un endroit, le code plante.

Dans cette situation, le code métier est donc directement dépendant des classes concrètes (Camion, Bateau, Avion...). Chaque nouveau transport oblige à modifier du code qui fonctionnait déjà, au risque d'y introduire un bug.

## Solution

Pour pallier ce problème, on utilise le pattern Factory Method, ou méthode de fabrique. On crée une classe parente, `Logistique`, qui déclare `creerTransport()` sans préciser ce qu'elle produit, et qui contient la logique métier, comme `planifierLivraison()`.

Chaque sous-classe redéfinit `creerTransport()` : la sous-classe `LogistiqueRoute` renvoie un `Camion`, `LogistiqueMer` renvoie un `Bateau`… Ces deux produits implémentent la même interface `Transport`.

`planifierLivraison()` appelle `creerTransport()`, puis `livrer()` sur le résultat. Elle ne sait pas ce qu'elle a reçu, et elle n'a pas besoin de le savoir, car tous les transports savent livrer. C'est du polymorphisme : `livrer()` produit un comportement différent selon l'objet utilisé.

Pour ajouter ensuite un avion, il suffit de créer deux classes : `Avion`, le produit, et `LogistiqueAir`, le créateur. Aucun autre code n'est à modifier.

## Structure

```mermaid
classDiagram
    accTitle: Structure du Factory Method
    accDescr: Logistique, classe abstraite, déclare creerTransport et l'utilise dans planifierLivraison. LogistiqueRoute crée un Camion et LogistiqueMer un Bateau, deux produits qui implémentent l'interface Transport.

    class Transport {
        <<interface>>
        +livrer() string
    }
    class Camion {
        +livrer() string
    }
    class Bateau {
        +livrer() string
    }
    class Logistique {
        <<abstract>>
        +creerTransport()* Transport
        +planifierLivraison() string
    }
    class LogistiqueRoute {
        +creerTransport() Transport
    }
    class LogistiqueMer {
        +creerTransport() Transport
    }

    Transport <|.. Camion
    Transport <|.. Bateau
    Logistique <|-- LogistiqueRoute
    Logistique <|-- LogistiqueMer
    Logistique ..> Transport : utilise
    LogistiqueRoute ..> Camion : crée
    LogistiqueMer ..> Bateau : crée
```

## Code

```ts group="exemple" title="Logistique.ts"
// Produit
interface Transport {
  livrer(): string;
}

// Produits concrets
class Camion implements Transport {
  livrer(): string {
    return "Livraison par camion.";
  }
}

class Bateau implements Transport {
  livrer(): string {
    return "Livraison par bateau.";
  }
}

// Créateur
abstract class Logistique {
  protected abstract creerTransport(): Transport;

  planifierLivraison(): string {
    const transport = this.creerTransport();
    return transport.livrer();
  }
}

// Créateurs concrets
class LogistiqueRoute extends Logistique {
  protected creerTransport(): Transport {
    return new Camion();
  }
}

class LogistiqueMer extends Logistique {
  protected creerTransport(): Transport {
    return new Bateau();
  }
}

function traiterCommande(logistique: Logistique): void {
  console.log(logistique.planifierLivraison());
}

traiterCommande(new LogistiqueRoute()); // Livraison par camion.
traiterCommande(new LogistiqueMer());   // Livraison par bateau.
```

## Quand l'utiliser

- Lorsque l'on ne connaît pas à l'avance tous les types d'objets à créer.
- Si des `if` ou des `switch` sur le type apparaissent à plusieurs endroits : le pattern ajoute une couche d'abstraction qui simplifie le code et le rend plus facile à faire évoluer et à maintenir.

## Avantages et limites

:::avantages
- La création des objets est regroupée à un seul endroit, au lieu d'être dispersée et répétée dans le code.
- On ajoute un nouveau produit sans modifier le code existant.
:::

:::limites
- On doit créer plus de classes : chaque nouveau produit demande aussi un nouveau créateur.
- Si les types se multiplient, le code deviendra beaucoup plus lourd avec les créateurs et produits.
:::
