# Sistema di Persistenza

BeastQuest salva lo stato della partita in un file JSON, usando la libreria Gson.

## Cosa viene salvato

Il salvataggio è rappresentato dalla classe `SaveData`, che aggrega:

- Lo stato del `Player` (HP, livello, esperienza, inventario)

- Il `GameProgress` (capitolo narrativo corrente)

## Interfaccia e implementazione

La persistenza è astratta dietro l'interfaccia `SaveRepository`:

```java
public interface SaveRepository {
    void save(SaveData data);
    SaveData load();
    boolean saveExists();
}```

JsonSaveRepository è l'unica implementazione attuale, e usa Gson per serializzare/deserializzare

`SaveData` su un file `saves/savegame.json`. 

Il resto del codice (in particolare `GameSession`, nel layer application) dipende solo dall'interfaccia,

non dall'implementazione concreta;

ciò consente, in teoria, di sostituire il salvataggio JSON con un'altra tecnologia

(ad esempio un database) modificando solo questa classe.

## Il problema della deserializzazione polimorfica

Item è un'interfaccia con più implementazioni (Potion, TrophyItem). 

Gson, di base, non sa determinare quale classe concreta istanziare quando 

deserializza un campo di tipo `Item` da un JSON generico.


### Soluzione

1. Ogni implementazione di Item ha un campo ItemType type, valorizzato 
   nel costruttore e serializzato normalmente da Gson come qualsiasi altro campo

2. ItemDeserializer (un JsonDeserializer<Item> custom) legge questo campo 
   durante la deserializzazione e istanzia la classe concreta corretta

3. Il deserializer viene registrato nella configurazione di Gson, dentro 
   JsonSaveRepository:

```java
this.gson = new GsonBuilder()
        .registerTypeAdapter(Item.class, new ItemDeserializer())
        .setPrettyPrinting()
        .create();
```

Questa soluzione mantiene il dominio pulito: `Item` e le sue implementazioni non contengono nessuna logica specifica di Gson, 
il campo `type` è un dato di dominio legittimo utile anche per la UI, ad esempio per distinguere visivamente pozioni e trofei,
non un dettaglio tecnico di persistenza.
