# Sistema di Combattimento

Il combattimento in BeastQuest è a turni, 1 contro 1 (Player contro Enemy),e si basa sul pattern **Command** applicato alle azioni disponibili al giocatore.

## Le azioni disponibili

Ogni turno, il giocatore sceglie una tra tre azioni, ciascuna rappresentata da una classe che implementa l'interfaccia `Action`:

```java
public interface Action {
    TurnResult execute(Player player, Enemy enemy);
}
```

- **`AttackAction`**: il player attacca il nemico; se il nemico sopravvive,contrattacca automaticamente
- **`UseItemAction`**: il player usa un oggetto (attualmente solo pozioni curative); il nemico attacca comunque, indipendentemente dall'esito dell'uso 
  dell'oggetto
- **`FleeAction`**: il player tenta di fuggire, con una probabilità di successo del 50%; se la fuga fallisce, il nemico attacca

## Calcolo del danno

Il danno inflitto corrisponde all'attacco dell'attaccante, ridotto dalla difesa del bersaglio, con un minimo di zero:

```java
int netDamage = Math.max(0, amount - defense);
```

Questo calcolo avviene dentro `AbstractCombatant.takeDamage()`, che ritorna il danno netto effettivamente applicato — non l'attacco grezzo — così le 
`Action` possono comunicare al giocatore, tramite `TurnResult`, il valore realmente inflitto.

## Orchestrazione: `BattleEngine`

`BattleEngine` riceve un'`Action`, la esegue, e gestisce le conseguenze "di sistema" che non competono alla singola azione:

```java
public TurnResult executeTurn(Action action, Player player, Enemy enemy) {
    TurnResult result = action.execute(player, enemy);

    if (result.isEnemyDefeated()) {
        player.gainExperience(enemy.getXpReward());
        if (enemy.hasLoot()) {
            player.getInventory().addItem(enemy.getLoot());
        }
    }

    return result;
}
```

Questa separazione (l'azione gestisce il combattimento, il motore gestisce le conseguenze) rispetta il Single Responsibility Principle: ogni `Action` 
si occupa solo del proprio comportamento specifico, senza doversi preoccupare di esperienza, loot o level up.

## Generazione dei nemici: `EnemyFactory`

I nemici comuni (Goblin, Troll, Scheletro) sono generati casualmente ad ogni scontro tramite `EnemyFactory.getRandomEnemy()`, mentre il boss è ottenuto 
tramite `getBoss()`, disponibile solo quando `isBossAvailable(player, progress)` ritorna vero — condizione soddisfatta al raggiungimento del capitolo narrativo `FINAL_BOSS` oppure di un livello minimo del player.

Ogni chiamata a questi metodi crea una **nuova istanza** di `Enemy`, evitando di riutilizzare oggetti già danneggiati da combattimenti precedenti.