## Command Handlers
- Command Handlers nehmen `UserCommand`s entgegen, validieren diese mit ihren Vorbedingungen und emittieren persistierbare `PersistentEvent`s. Im Idealfall sind diese Events Insert-, Update- und Delete-Events.
- Die emittierten Events werden persistiert.

## EntityStoreView bzw. Insert-, Update-, Delete, AktionenService (Level1)
- `Actor`s dieses Typs reagieren auf `PersistentEvent`s aus dem `EventStream`.
- Auf diesem Level sind mittels entsprechendem Repository Inserts, Updates und Deletes möglich.

## DBEventEntityListeners (Level2)
- `Actor`s dieses Typs verarbeiten `CRUDEvent`s des `EventStream`s.
- Auf diesem Level sind nur Updates möglich.
- Updates an Entitäten führen zu weiteren Verarbeitungen innerhalb `DBEventEntityListener`s.

## Vereinfachte Darstellung des Ablaufs
```
+----------------+          +---------------+                   +------------------------+
| CommandHandler |          | Level1        |                   | Level2                 |
+-+--------------+          +---------------+                   +------------------------+
  |                         | InsertService |                   |                        |
  +->PersistentEvent{1,}+---> UpdateService +->CRUDEvent{1,}+---> DBEventEntityListeners |
                            | DeleteService |      ^            |                        |
                            | (Actions)     |      |            +-+----------------------+
                            +---------------+      |              |
                                                   +--------------+
```

