# Possibili Estensioni Future

Il progetto è stato progettato tenendo conto dell'estendibilità futura. Questa pagina raccoglie alcune direzioni di sviluppo coerenti con l'architettura attuale.

## Più boss e più frammenti

La narrazione stessa (il potere di Caius disperso in più frammenti/mostri) è pensata per supportare più boss in futuro. Con l'architettura attuale, 
basterebbe:
- Aggiungere nuove istanze di `Enemy` con `isBoss = true` in `EnemyFactory`
- Estendere `GameProgress`/`StoryChapter` per tracciare quale frammento è stato recuperato

## Nuove azioni di combattimento

Grazie al pattern `Action`, aggiungere nuove meccaniche di combattimento (ad esempio una "parata" che riduce il danno subito nel turno successivo, 
o abilità speciali con effetti diversi da danno/cura) richiede solo una nuova classe che implementa `Action`, senza modificare `BattleEngine`.

## Più tipi di oggetti

`Item` e `Usable` sono pensati per essere estesi: si potrebbero aggiungere oggetti equipaggiabili (armi, armature) tramite una nuova interfaccia, ad 
esempio `Equippable`, senza modificare le classi esistenti.

## Selezione dell'oggetto da usare in combattimento

Attualmente `UseItemAction` utilizza sempre il primo oggetto utilizzabile trovato in inventario. Con più tipi di pozioni o oggetti curativi disponibili, 
servirebbe un vero selettore (ad esempio una lista a comparsa) per scegliere quale oggetto usare.

## Persistenza di più salvataggi

Il sistema attuale gestisce un solo file di salvataggio fisso. `SaveRepository` è già astratto dietro un'interfaccia, quindi supportare più slot di salvataggio richiederebbe principalmente modifiche a `JsonSaveRepository` e alla UI, senza toccare il resto del codice.

## Test automatizzati

Il dominio e il layer applicativo sono stati progettati per essere testabili in isolamento, senza dipendenze da UI o persistenza concreta. Un'estensione 
naturale sarebbe l'aggiunta di test JUnit per `BattleEngine`, le varie `Action`, e la logica di level up in `Player`.