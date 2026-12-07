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
updated: 2026-12-07
status: published
related:
  - { id: observer }
source: https://refactoring.guru/fr/design-patterns/mediator
---

Le Mediator pattern est un patron de comportement qui réduit les dépendances entre les objets : il supprime leurs communications directes et les force à collaborer via un objet médiateur.

## Exemple

Dans un aéroport, si tous les avions communiquaient directement entre eux, les échanges seraient surchargés et l’organisation désordonnée : qui doit atterrir, et où ?

Pour remédier à cela, la tour de contrôle se charge de la gestion des demandes des avions et prend tous les appels et demandes afin d’éviter de surcharger les communications.

## Problème

J’ai un premier formulaire qui possède des données, puis un deuxième formulaire qui a besoin d’une donnée dans le premier formulaire. Je vais récupérer la donnée dans celui-ci mais je vais en réalité récupérer toutes les données du formulaire alors que j’en avais besoin d’une seule. Conséquences : mes requêtes vont être très lourdes, surchargées, et les données couplées.

## Solution

Avec la pratique du Mediator pattern, les composants collaborent indirectement en utilisant un objet spécial, le médiateur, qui redirige les appels vers les composants appropriés. Chaque composant ne dépend plus que du médiateur au lieu d’être couplé aux autres.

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

## Avantages et limites

:::avantages
* Les communications entre les composants sont au même endroit → code plus simple et plus facile à maintenir
* On peut ajouter de nouveaux médiateurs sans modifier les composants existants
* Diminue le couplage entre les différents composants
:::

:::limites
* Le médiateur peut devenir un objet omniscient (« God Object ») qui concentre toute la logique
* Il devient un point central : s’il est mal conçu, tous les composants en pâtissent
:::

## Possibilité d’application

* Quand des classes sont fortement couplées et difficiles à modifier
  * Le médiateur extrait toutes les relations entre les classes dans une classe à part, ce qui isole les modifications d’un composant
* Quand on ne peut pas réutiliser un composant ailleurs, car il dépend d’autres composants
  * Après la mise en place du médiateur, les composants ne se voient plus entre eux : ils communiquent indirectement, par le médiateur. Pour réutiliser un composant, on n’a besoin que de son médiateur

## Compatibilité

Le Mediator pattern est applicable dans tous les langages orientés objet.

## Limites

La principale limite du Mediator pattern est le risque de tout centraliser : à force d’y ajouter des règles, le médiateur grossit et devient difficile à maintenir. Pour l’éviter, on peut découper la logique en plusieurs médiateurs plus petits. Si les composants doivent seulement être prévenus d’un changement, sans coordination entre eux, le pattern [[Observer]] est souvent plus léger.
