---
id: mediator
number: 17
symbol: Md
name: Mediator
name_fr: Médiateur
aliases: [Controller]
family: behavioral
scope: [object]
intent: "Centraliser les échanges entre objets pour réduire leur couplage."
authors: [lucas-milliere]
updated: 2026-11-30
status: published
related:
  - { id: observer }
source: https://refactoring.guru/fr/design-patterns/mediator
---
# Article Mediator pattern

Le Mediator pattern est un patron de comportement qui réduit les dépendances entre les objets, les communications directes entre les objets et force à collaborer via un objet médiateur.

## Exemple

Dans un aéroport, si tous les avions communiquaient directement entre eux, les requêtes serait surchargé et l’organisation désordonné pour savoir qui doit atterrir et où ?

Pour remédier à cela, la tour de communication se charge de la gestion des demandes des avions et prends tous les appels et demandes afin d’éviter de surcharger les communications.

## Problème

J’ai un premier formulaire qui possède des données, puis un deuxième formulaire qui a besoin d’une donnée dans le premier formulaire. Je vais récupérer la donnée dans celui-ci mais je vais en réalité récupérer toutes les données du formulaire alors que j’en avais besoin d’une seule. Conséquences: mes requêtes vont être très lourdes, surcharger, et couplé les données.

## Solution

Avec la pratique du Mediator pattern, les composants collaborent indirectement en utilisant un objet (spécial médiateur) qui redirige les appels vers les composants appropriés pour que les composants n’utilise qu’une classe médiateur au lieu d’être couplés.

## Structure

```mermaid
classDiagram
  accTitle: Diagramme de classes du patron Médiateur
  accDescr: Relations entre Component, Mediator, AuthenticationDialog et les composants Button, Textbox et Checkbox

  class Component {
    #Mediator dialog
    +Component(dialog)
    +click()
    +keypress()
  }

  class Mediator {
    <<interface>>
    +notify(sender: Component, event: string)
  }

  class AuthenticationDialog {
    -string title
    -bool loginOrRegister
    -Textbox loginUsername
    -Textbox loginPassword
    -Textbox regUsername
    -Textbox regPassword
    -Textbox regEmail
    -Button ok
    -Button cancel
    -Checkbox rememberMe
    +AuthenticationDialog()
    +notify(sender, event)
  }

  class Button
  class Textbox

  class Checkbox {
    +check()
  }

  Component <--> Mediator : dialog
  Button --|> Component
  Textbox --|> Component
  Checkbox --|> Component
  AuthenticationDialog ..|> Mediator
  AuthenticationDialog *-- Button
  AuthenticationDialog *-- Textbox
  AuthenticationDialog *-- Checkbox
  ```

### Sans Mediator pattern

```typescript
class Checkbox {
  public checked = false;
  public usernameInput!: TextInput;
  public submitButton!: Button;

  toggle() {
    this.checked = !this.checked;
    // La checkbox doit connaître le champ texte et le bouton
    this.updateButtonState();
  }

  private updateButtonState() {
    this.submitButton.disabled = !(this.checked && this.usernameInput.value.length > 0);
  }
}

class TextInput {
  public value = "";
  public termsCheckbox!: Checkbox;
  public submitButton!: Button;

  type(text: string) {
    this.value = text;
    // Le champ texte doit aussi connaître la checkbox et le bouton
    this.updateButtonState();
  }

  private updateButtonState() {
    this.submitButton.disabled = !(this.termsCheckbox.checked && this.value.length > 0);
  }
}

class Button {
  public disabled = true;
}

// --- Utilisation (câblage complexe) ---
const input = new TextInput();
const checkbox = new Checkbox();
const button = new Button();

input.termsCheckbox = checkbox;
input.submitButton = button;
checkbox.usernameInput = input;
checkbox.submitButton = button;

input.type("Lucas");
console.log("Bouton désactivé ?", button.disabled); // true (CGU non cochées)

checkbox.toggle();
console.log("Bouton désactivé ?", button.disabled); // false (Tout est valide)
```

### Avec Mediator Pattern

```typescript
// Interface du Mediator
interface FormMediator {
  notify(sender: Component, event: string): void;
}

// Classe de base pour les composants
abstract class Component {
  constructor(protected mediator: FormMediator) {}
}

// Composants indépendants (réutilisables partout)
class TextInput extends Component {
  public value = "";

  type(text: string) {
    this.value = text;
    this.mediator.notify(this, "input_changed");
  }
}

class Checkbox extends Component {
  public checked = false;

  toggle() {
    this.checked = !this.checked;
    this.mediator.notify(this, "checkbox_toggled");
  }
}

class Button extends Component {
  public disabled = true;
}

// Le Mediator concret : le seul qui connaît tout le monde
class SignupFormDialog implements FormMediator {
  public usernameInput: TextInput;
  public termsCheckbox: Checkbox;
  public submitButton: Button;

  constructor() {
    this.usernameInput = new TextInput(this);
    this.termsCheckbox = new Checkbox(this);
    this.submitButton = new Button(this);
  }

  // Toute la logique d'interaction est centralisée ici
  notify(sender: Component, event: string): void {
    if (event === "input_changed" || event === "checkbox_toggled") {
      const isFormValid =
        this.usernameInput.value.trim().length > 0 &&
        this.termsCheckbox.checked;

      this.submitButton.disabled = !isFormValid;
    }
  }
}

// --- Utilisation (propre et encapsulée) ---
const dialog = new SignupFormDialog();

dialog.usernameInput.type("Lucas");
console.log("Bouton désactivé ?", dialog.submitButton.disabled); // true

dialog.termsCheckbox.toggle();
console.log("Bouton désactivé ?", dialog.submitButton.disabled); // false
```

## Avantages :

* Communications entre les composants au même endroit $\rightarrow$ code plus facile et maintenable
* On peut ajouter des objets médiateurs sans modifier les composants existants
* Diminue le couplage entre les différents composants

## Inconvénients :

* Médiateur peut évoluer en Objet Omniscient
* Si besoin, je ne peux pas récupérer toutes les informations

## Possibilité d’application :

* Pour modifier certaines classes fortement couplées avec d’autres
  * Le médiateur extrait toutes les relations entre les classes dans une autre classe, isole les modifications à un composant spécifique
* Quand on ne peut pas réutiliser un composant ailleurs, car il est dépendant d’autres composants
  * Après la mise en place du médiateur, les composants individuels n’ont plus de visibilité entre eux, ils peuvent communiquer mais indirectemment par le médiateur, pour utiliser un composant on n’a besoin que de son médiateur

## Compatibilité

Le Mediator Pattern est applicable dans tout les langages.

## Limites

Les limites du Mediator Pattern est que il ne peut recupérer que certaines données et si l’on veut récupérer l’intégralité des données alors on se penchera plutôt vers le SingleTone pattern.
