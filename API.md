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

### Creating a faction
```php
Factions::create(string $id, string $name, string $description, array $members = [], array $flags = [], array $perms = [], array $data): Faction
```

**$id**: Should be at least one character up to 16 characters. Use ``Faction::createId()`` to generate random uid

**$name**: Name __should__ pass ``Faction::validateName(string $name)`` check
Example: 
```php
$errors = Faction::validateName($name);
if (($c = count($errors)) > 0) {
      foreach ($errors as $n => $error) {
           # Notify
      }
      return true;
}
# Create faction...
```

**$description**: Pass some random string, there is no rules for this, yet!

**$members**: Raw member data format looks like this:

```yaml
"leader": {
   "ChrisPrime"
},
"officer": {
   "Hugo",
   "Andreas"
},
"member": [],
"recruit": {
   "Ninja",
   "Tako",
   "Wuthang"
}
```
There is a method ``Factions::createMembersList()`` to format array in this format. Be sure to pass ``$leader``.
If ``$members`` won't contain any member under ``leader`` rank and faction isn't permanent then it will be disbanded or leader rank will be given to next member in case there is any.

Here is an example how to create a Faction.

```php
$faction = Factions::create(
	Faction::createId(),
	"Test",
	"Test Description", 
	Factions::createMembersList(
		Members::get("Dummy", true),
		["Hyena", "Hippo"],
		[],
		["Kugo"]
	),
	[
		Flags::getById(Flag::PERMANENT),
		"pvp" => false,
		Flag::OPEN => true
	],
	[
		Permissions::getById(Permission::STATUS),
		"build" => ["recruit", "leader"],
		Permission::PAINBUILD => ["officer", "member"]
	],
	$data = []
);
```
**NOTE: Faction must be attached to global store using ``Factions::attach()`` or else the faction will cause an errors and won't be saved/loaded.**



