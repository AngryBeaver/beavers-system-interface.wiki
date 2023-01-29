# configSkills
- functionality: none
- return: a list of Skills available
````javascript
{
        id: string,
        label: string,
        uuid?: string //system dependent if this is an item
}[]
````
- usage 
```` javascript
const skillList= beaversSystemInterface.configSkills;
````
- bsa-x
```` javascript
get configSkills() {
 return ...
}
````
# configAbilities
- functionality: none
- return: a list of Abilities available
````javascript
{
        id: string,
        label: string,
        uuid?: string //system dependent if this is an item
}[]
````
- usage 
```` javascript
const abilityList= beaversSystemInterface.configAbilities;
````
- bsa-x
```` javascript
get configAbilities() {
 return ...
}
````
# configCurrencies
This is for the one! main currencySystem only e.g. do not mix Dollar and Euro.
- functionality: none
- return: a list of Currencies available.
````javascript
{
        id: string,
        label: string,
        factor: number, //factor how often the lowest currency fits into this currency
        uuid?: string, //system dependent if this is an item
        [key: string]: unknown; //this is system dependent information! do not rely on it. It maybe used for internal behavior.
}[]
````
- usage 
```` javascript
const currencyList= beaversSystemInterface.configCurrencies;
````
- bsa-x
the label returened should be language dependent !
```` javascript
get configCurrencies() {
 return ...
}
````
# configCanRollAbility
- functionality: none
- return: true when your system knows how to roll on an ability
````javascript
boolean
````
- usage 
```` javascript
const canRollAbility = beaversSystemInterface.configCanRollAbility;
````
- bsa-x
```` javascript
get configCanRollAbility() {
 return ...
}
````
# configLootItemType
- functionality: none
- return: the item type that is used for loot/money/treasure items.
````javascript
string
````
- usage 
```` javascript
const lootItemType= beaversSystemInterface.configLootItemType;
````
- bsa-x
```` javascript
get configLootItemType() {
 return ...
}
````
# actorRollSkill
- functionality: lets an actor roll on a skill
- return: the roll
````javascript
Promise<any>
````
- usage 
```` javascript
const roll = await beaversSystemInterface.actorRollSkill(actor,skillId);
````
- bsa-x
````javascript
async actorRollSkill(actor, skillId:sting) {
  return ...
}
````
- known problems: some modules change the outcome of a roll your module has to take care about that if it wants to support those modules.
# actorRollAbility
- functionality: lets an actor roll on an ability
- return: the roll
````javascript
Promise<any>
````
- usage 
```` javascript
const roll = await beaversSystemInterface.actorRollAbility(actor,abilityId);
````
- bsa-x
````javascript
async actorRollAbility(actor, abilityId:string) {
  return ...
}
````
- known problems: some modules change the outcome of a roll your module has to take care about that if it wants to support those modules.

# actorGetCurrencies
- functionality: transforms the actor currencies into a system independent representation of currencies
- return: system independent representation of currencies
````typescript
{
    [id: string]: number
}
````
- usage 
```` javascript
const currencies = await beaversSystemInterface.actorGetCurrencies(actor);
````
- bsa-x
````typescript
actorGetCurrencies(actor) {
  return ...
}
````
# actorCanAddCurrencies
Currencies can be negative.
- functionality: tests if an actor can currencies without any error e.g. result is not negative.
- return: true if the system allows this transaction.
````
boolean
````
- usage 
```` javascript
const canAddCurrencies = beaversSystemInterface.actorCanAddCurrencies(actor, currencies);
````
- bsa-x: not needed.
- typescript
````typescript
actorCanAddCurrencies:(actor, currencies: Currencies)=>boolean;
````
# actorAddCurrencies
Currencies can be negative.
- functionality: add Currencies to the actor
- return: void but may throw an error e.g. if result is not valid.
````
 Promise<boolean>
````
- usage 
```` javascript
await beaversSystemInterface.actorAddCurrencies(actor, currencies);
````
- bsa-x
````javascript
async actorAddCurrencies(actor, currencies: Currencies) {
...
}
````

````