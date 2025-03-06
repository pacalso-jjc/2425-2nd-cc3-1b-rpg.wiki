---

```mermaid
classDiagram
    class Entity {
        +String name
        +int hp
        +int stamina
        +int mana
        +List~String~ skills
        +boolean hostility
        +int strength
        +Map~String, int~ stats
        +int level
        -int coins
        +int def
        +List~String~ items
        +List~String~ inventory
        +attack(entity): void
        -takeDamage(amountOfDamage): void
        #isAlive(): boolean
        +makeSound(): void
    }
