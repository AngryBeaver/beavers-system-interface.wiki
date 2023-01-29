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
# actorRollSkill
- functionality: lets an actor roll on a skill
````javascript
async function(actor, skillId:sting) {
#system specific implementation
}
````
- return: the roll
````javascript
Promise<any>
````
- usage 
```` javascript
const roll = await beaversSystemInterface.actorRollSkill(actor,skillId);
````
- known problems: some modules change the outcome of a roll your module has to take care about that if it wants to support those modules.

