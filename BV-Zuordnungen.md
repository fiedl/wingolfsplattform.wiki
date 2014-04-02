Die Liste der BV-Zuordnung ist nicht vollständig. Manchmal muss eine PLZ-BV-Zuordnung nachgereicht werden.

Um **Adressen zu identifizieren, die keinen BV zugeordnet** sind, ist der folgende Task vorgesehen:

```
rake fix:bvs:list_addresses_without_bv
```

Um die **BV-Zuordnungen nachzureichen**, bitte den folgenden Task entsprechend modifizieren und ausführen:

```
rake import:bvs:additional_mappings
```

----

Trello: https://trello.com/c/VCeC7ne5/586-fehlende-bv-zuordnungen