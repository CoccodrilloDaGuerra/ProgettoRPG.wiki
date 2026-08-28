# Architettura

# Architettura

Beast Quest è organizzato in quattro layer , con l'obiettivo di mantenere il dominio del gioco indipendente dai dettagli di interfaccia grafica e persistenza, seguendo il principio di **Dependency Inversion**.

Struttura dei package:

it.unicam.beastquest/

├── domain/

│ ├── combatant/ → Combatant, AbstractCombatant, Player, Enemy, Inventory

│ ├── item/ → Item, Usable, Potion, TrophyItem, ItemType

│ └── progress/ → StoryChapter, GameProgress, SaveData

├── application/

│ ├── battle/ → Action, AttackAction, UseItemAction, FleeAction,

│ │ TurnResult, BattleEngine, EnemyFactory

│ └── session/ → GameSession

├── persistence/ → SaveRepository, JsonSaveRepository, ItemDeserializer

└── ui/

├── controllers/ → MainMenuController, IntroController, HubController,

│ BattleController

├── navigation/ → SceneManager

├── state/ → GameContext

└── util/ → AlertHelper

## Le dipendenze tra layer vanno in una sola direzione:
ui → application → domain
ui → persistence → domain

Il **domain **non dipende mai da application, persistence o ui. Questo significa, ad esempio, che Player, Enemy e Item non sanno nulla di 
come vengono salvati su disco o mostrati a schermo, sono JsonSaveRepository (persistence) e i vari Controller (ui) a dipendere dal dominio, mai il 
contrario.
Questa separazione rende il dominio:
- **Testabile in isolamento**, senza bisogno di avviare l'interfaccia grafica 
  o il sistema di persistenza
- **Riutilizzabile**, nel caso in futuro si volesse sostituire JavaFX con 
  un altro tipo di  interfaccia, o il salvataggio JSON con un database

## Layer nel dettaglio

### Domain
Contiene le entità di gioco pure: combattenti, oggetti, stato narrativo. Nessuna logica di orchestrazione (es. come si svolge un turno di combattimento) 
è presente, c'è solamente il comportamento di ogni entità (es. takeDamage() sa come calcolare e applicare un danno, ma non sa *quando* viene chiamato 
né *da chi*).

### Application
Contiene i servizi che orchestrano la logica di gioco: BattleEngine gestisce lo svolgimento di un turno di combattimento, EnemyFactory genera i nemici e GameSession coordina salvataggio e caricamento. Questo layer dipende dal dominio, ma non conosce dettagli di UI o persistenza concreta.

### Persistence
Si occupa di trasformare lo stato di gioco (SaveData) in un formato persistente (JSON) e viceversa. Espone un'interfaccia (SaveRepository) che il resto del codice usa senza conoscere l'implementazione concreta (JsonSaveRepository), rendendo il sistema di salvataggio sostituibile.
 
### UI
Contiene i controller JavaFX, le viste FXML e le classi di supporto per la navigazione (SceneManager) e lo stato condiviso della sessione (GameContext). I controller dipendono da application e domain, mai il contrario.


