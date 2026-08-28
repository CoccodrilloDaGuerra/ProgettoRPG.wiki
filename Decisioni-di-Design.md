#  # DECISIONI DI DESIGN
  Questa pagina documenta le scelte architetturali più rilevanti prese durante lo sviluppo di Beast Quest, spiegando il ragionamento dietro ognuna di esse.

## 1. Combattenti: interfaccia + classe astratta, non solo ereditarietà

 'Player' e 'Enemy' condividono molti attributi (HP, attacco,difesa) e comportamenti (subire danno, curarsi, verificare se sono vivi).
 Per evitare la duplicazione del codice, il progetto usa:
- ** Combatant **: interfaccia che definisce le caratteristiche minime di un combattente.
- ** AbstractCombatant **: classe astratta che implementa la logica comune (il calcolo del danno netto, il clamp degli hp)
- ** Player/Enemy **: estendono AbstractCombatant , aggiungendo solo ciò che è specifico (livello/esperienza/inventario per Player, loot/xpReward
     per Enemy)

Questo rispetta il Liskov Substitution Principle: nessuna delle due sottoclassi altera il comportamento dei metodi ereditati, quindi ogni Combatant 
è intercambiabile in qualsiasi punto del codice si aspetti quel tipo.


## 2. Le azioni di combattimento sono classi separate, non metodi del motore

Attaccare, usare un oggetto e fuggire sono implementati in classi separate che implementano l'interfaccia 'Action' , invece di essere dei metodi dentro 'BattleEngine'. Questo garantisce l'Open/Closed Principle: per aggiungere una nuova azione basta una nuova classe 'Action' , senza modificare 'BattleEngine', che resta stabile.

'BattleEngine' si limita a orchestrare: riceve un'Action , la esegue e gestisce le conseguenze di sistema (assegnazione Xp e loot a fine battaglia) che non competono alla singola azione. 


## 3. 'TurnResult' come oggetto immutabile con factory methods

Ogni azione di combattimento produce un TurnResult : un oggetto immutabile (tutti i campi final , costruttore private) che comunica al chiamante (in questo caso, l'interfaccia grafica) cosa è successo durante il turno come danno inflitto, esito, messaggio descrittivo.

Si è scelto di esporre la creazione tramite metodi factory statici ('attackResult', 'itemUseResult' , 'fleeResult') invece di un costruttore pubblico generico, per rendere esplicito , dal  nome del metodo, il contesto in cui l'oggetto viene creato evitando un costruttore con molti parametri posizionali di difficile lettura.

## 4. Deserializzazione polimorfica degli Item con Gson

Item è un interfaccia con più implementazioni concrete (Potion, TrophyItem).
Gson, di default, non è in grado di determinare quale classe concreta istanziare durante la deserializzazione di un interfaccia. Per risolvere questo, il progetto:
- Aggiunge un campo 'ItemType type' esplicito a ciascuna implementazione di Item, serializzato normalmente da Gson come qualsiasi altro campo
- Implementa  un 'JsonDeserializer<Item>' custom ('ItemDeserializer') che legge quel campo e delega la deserializzazione alla classe concreta corretta

Questa soluzione mantiene la persistenza disaccoppiata dal dominio: 'Item' non sa nulla  di come viene salvato, è solo 'JsonSaveRepository' (nel layer persistence) a  conoscere questo dettaglio.

## 5. Stato condiviso della UI tramite 'GameContext'

Ogni cambio di schermata JavaFx istanzia un nuovo controller, senza continuità automatica di dati tra un controller e l'altro. Per condividere lo stato della sessione di gioco (player attivo, progresso narrativo, nemico corrente) tra le diverse schermate, il progetto usa GameContext una classe con campi e metodi statici, accessibile da qualsiasi controller.

**Nota sul compromesso**: questo pattern (stato condiviso tramite campi statici) è una scelta adottata per un progetto di questa scala, non la soluzione più corretta dal punto di vista SOLID. Un vero sistema di dependency injection eviterebbe lo stato globale, ma introdurrebbe una complessità eccessiva per un progetto di questa dimensione.


## 6. Boss come dato, non come sottoclasse

Inizialmente si è considerata l'idea di rappresentare i boss con una sottoclasse Boss extends Enemy, invece si è scelto un semplice campo booleano isBoss su Enemy, perché l'unica differenza tra un nemico comune e un boss (nome proprio, statistiche più alte, loot garantito) è di dato, non di comportamento, quindi creare una sottoclasse solo per questo avrebbe aggiunto complessità inutile. Se in futuro i boss avessero comportamenti di combattimento realmente diversi (attacchi multipli, fasi),una sottoclasse tornerebbe ad essere giustificata.

