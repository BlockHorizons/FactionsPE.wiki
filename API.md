### Receiving IMember object
```php
/** @var $player IPlayer|string */
$member = Members::get($player);
```

### Receiving Faction object
#### Using faction's **uid** (unique identification string)
```php
/** @var $factionId string */
$faction = Factions::get($factionId);
```
Special faction IDs are
```php
var_dump(Faction::WARZONE); // warzone
var_dump(Faction::WILDERNESS); // wilderness
var_dump(Faction::SAFEZONE); // safezone
```

#### Using faction's **name** (**do not rely on this! As name can be changed**)
```php
$faction = Factions::getByName(Faction::NAME_SAFEZONE);
```



