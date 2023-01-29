# actorComponentFind
- functionality: find a component on Actor
- return: Component with quantity amount found on actor
  - [Component](https://github.com/AngryBeaver/beavers-system-interface/wiki/Types#component)
- usage:
```` javascript
await beaversSystemInterface.actorComponentFind(actor, component: ComponentData);
````
- bsa-x: not needed.
- typescript
````javascript
actorComponentFind:(actor,component: ComponentData)=>Component;
````

# actorComponentListAdd
Component can be negative
- functionality: Add components to actor
- return: void can throw Error e.g. when result is negative
  - ``Promise<void>``
- usage:
```` javascript
await beaversSystemInterface.actorComponentListAdd(actor, componentList);
````
- bsa-x: not needed.
- typescript
````javascript
actorComponentListAdd:(actor,componentList: Component[])=>Promise<void>;
````

# actorCurrenciesAdd
Currencies can be negative.
- functionality: add Currencies to the actor
- return: void but may throw an error e.g. if result is not valid.
  - ``Promise<void>``
- usage:
```` javascript
await beaversSystemInterface.actorCurrenciesAdd(actor, currencies);
````
- bsa-x: optional when default implementation is not for your system
- default: only works if your system uses items for currencies
````javascript
actorCurrenciesAdd(actor, currencies: Currencies): Promise<void> {
            const actorCurrencies = beaversSystemInterface.actorCurrenciesGet(actor);
            const actorValue = beaversSystemInterface.currenciesToLowestValue(actorCurrencies);
            const addValue = beaversSystemInterface.currenciesToLowestValue(currencies);
            const result = actorValue+addValue;
            if (result < 0) {
                throw new Error("negative money");
            }
            const resultCurrencies = beaversSystemInterface.currencyToCurrencies(result);
            actor = await fromUuid(actor.uuid);
            const deleteItems:string[] = []
            const createItems:any[] = [];
            //delete all previous currency items
            beaversSystemInterface.configCurrencies.forEach(
                currency => {
                    const actorCurrencyComponent = beaversSystemInterface.actorComponentFind(actor,currency.component);
                    if(actorCurrencyComponent.quantity > 0){
                        deleteItems.push(actorCurrencyComponent.id);
                    }
                }
            )
            //add currency
            for(const [key, value] of Object.entries(resultCurrencies)){
                const configCurrency = this.configCurrencies.find(c=>c.id === key);
                if(configCurrency === undefined){
                    throw new Error("currency" +key+ " not valid");
                }
                const item = await beaversSystemInterface.uuidToDocument(configCurrency.uuid);
                const itemData = item.toObject();
                itemData[beaversSystemInterface.itemQuantityAttribute] = value;
                if(itemData[beaversSystemInterface.itemQuantityAttribute] > 0) {
                    createItems.push(itemData);
                }
            }
            await actor.deleteEmbeddedDocuments("Item", deleteItems);
            await actor.createEmbeddedDocuments("Item", createItems);
        }
````

# actorCurrenciesCanAdd
Currencies can be negative.
- functionality: tests if an actor can currencies without any error e.g. result is not negative.
- return: true if the system allows this transaction.
  - ``boolean``
- usage: 
```` javascript
const canAddCurrencies = beaversSystemInterface.actorCurrenciesCanAdd(actor, currencies);
````
- bsa-x: not needed.
- typescript
````javascript
actorCurrenciesCanAdd:(actor, currencies: Currencies)=>boolean;
````

# actorCurrenciesGet
- functionality: transforms the actor currencies into a system independent representation of currencies
- return: system independent representation of currencies
  - [Currencies](https://github.com/AngryBeaver/beavers-system-interface/wiki/Types#currencies)
- usage: 
```` javascript
const currencies = await beaversSystemInterface.actorCurrenciesGet(actor);
````
- bsa-x: optional when default implementation is not for your system
- default: only works if your system uses items for currencies
````javascript
actorCurrenciesGet(actor): Currencies {
            const result:Currencies = {};
            beaversSystemInterface.configCurrencies.forEach(
                currency => {
                    const actorCurrencyComponent = beaversSystemInterface.actorComponentFind(actor,currency.component);
                    result[currency.id] = actorCurrencyComponent.quantity;
                }

            )
            return result;
}
````

# actorRollAbility
- functionality: lets an actor roll on an ability
- return: the roll
  - ``Promise<any>``
- usage: 
```` javascript
const roll = await beaversSystemInterface.actorRollAbility(actor,abilityId);
````
- bsa-x:
````javascript
async actorRollAbility(actor, abilityId:string) {
  return ...
}
````
- known problems: some modules change the outcome of a roll your module has to take care about that if it wants to support those modules.

# actorRollSkill
- functionality: lets an actor roll on a skill
- return: the roll
  - ``Promise<any>``
- usage: 
```` javascript
const roll = await beaversSystemInterface.actorRollSkill(actor,skillId);
````
- bsa-x:
````javascript
async actorRollSkill(actor, skillId:sting) {
  return ...
}
````
- known problems: some modules change the outcome of a roll your module has to take care about that if it wants to support those modules.

# actorSheetAddTab
- functionality: Adds a Tab to the actorSheet
- return: void
  - ``void``
- usage:
```` javascript
const sheet=app //provided by SheetApp sheet==app
const html //provided by SheetApp
const actor //actor of the Sheet
const tabData={
  id:string //identity of your tab
  label: string // name presentation of your tab
  html: string // html representation of your tab e.g. <i class="fa-light fa-rocket"></i>
}
const tabBody=$(await renderTemplate());( //the content of your tab usually something your rendered
await beaversSystemInterface.actorSheetAddTab(sheet, html, actor, tabData, tabBody);
````
- bsa-x: 
````javascript
actorSheetAddTab(sheet, html, actor, tabData: { id: string, label: string, html: string }, tabBody:string): void {

}
````

# configAbilities
- functionality: none
- return: a list of Abilities available
  - [AbilityConfig](https://github.com/AngryBeaver/beavers-system-interface/wiki/Types#abilityconfig)[]
- usage: 
```` javascript
const abilityList= beaversSystemInterface.configAbilities;
````
- bsa-x:
```` javascript
get configAbilities() {
 return ...
}
````

# configCanRollAbility
- functionality: none
- return: true when your system knows how to roll on an ability
  - ``boolean``
- usage: 
```` javascript
const canRollAbility = beaversSystemInterface.configCanRollAbility;
````
- bsa-x:
```` javascript
get configCanRollAbility() {
 return ...
}
````

# configCurrencies
This is for the one! main currencySystem only e.g. do not mix Dollar and Euro.
- functionality: none
- return: a list of Currencies available.
  - [CurrencyConfig](https://github.com/AngryBeaver/beavers-system-interface/wiki/Types#currencyconfig)[]
- usage: 
```` javascript
const currencyList= beaversSystemInterface.configCurrencies;
````
- bsa-x:
the label returened should be language dependent !
```` javascript
get configCurrencies() {
 return ...
}
````

# configLootItemType
- functionality: none
- return: the item type that is used for loot/money/treasure items.
  - ``string``
- usage: 
```` javascript
const lootItemType= beaversSystemInterface.configLootItemType;
````
- bsa-x:
```` javascript
get configLootItemType() {
 return ...
}
````

# configSkills
- functionality: none
- return: a list of Skills available
  - [SkillConfig](https://github.com/AngryBeaver/beavers-system-interface/wiki/Types#skillconfig)[]
- usage: 
```` javascript
const skillList= beaversSystemInterface.configSkills;
````
- bsa-x:
```` javascript
get configSkills() {
 return ...
}
````
# componentCreate
can be also be used to clone Components 
- functionality: creates a Component from given data
- return: Component
  - [Component](https://github.com/AngryBeaver/beavers-system-interface/wiki/Types#component)
- usage:
```` javascript
await beaversSystemInterface.componentCreate(data);
````
- bsa-x: not needed
- typescript
````javascript
componentCreate:(data) => Component;
````

# componentDefaultData
- functionality: none 
- return: default component data for this system e.g. defines any special keys
  - [ComponentData](https://github.com/AngryBeaver/beavers-system-interface/wiki/Types#componentdata)
- usage: you mostlikley wont use it directly
```` javascript
componentData = mergeObject(beaversSystemInterface.componentDefaultData, data, {insertKeys: false});
````
- bsa-x: optional if you need to define special keys
````javascript
get componentDefaultData(): ComponentData {
  return {
                id: "invalid",
                uuid: "invalid",
                img: "invalid",
                type: "invalid",
                name: "invalid",
                quantity: 1,
                itemType: undefined,
            }
}
````

# componentFromEntity
- functionality: creates a Component from foundry document
- return: Component
  - [Component](https://github.com/AngryBeaver/beavers-system-interface/wiki/Types#component)
- usage:
```` javascript
const item = fromUuid(itemUuid);
await beaversSystemInterface.componentFromEntity(item );
````
- bsa-x: optional if you need to define special keys
````javascript
componentFromEntity(entity: any): Component {
  const data = {
                id: entity.id,
                uuid: entity.uuid,
                img: entity.img,
                name: entity.name,
                type : entity.documentName,
                quantity: entity[beaversSystemInterface.itemQuantityAttribute] || 1,
                itemType: entity.documentName === "Item" ? entity.type : undefined,
  }
  return beaversSystemInterface.componentCreate(data);
}
````

# componentIsSame
- functionality: checks if two components are same not identical (e.g. uuids are not required to match)
- return: true if they are detected the same
  - ``boolean``
- usage: usually this is used inside of Component.isSame
```` javascript
beaversSystemInterface.componenentIsSame(componentA,ComponentB);
//or simplified: componentA.isSame(componentB);
````
- bsa-x: optional if you need to define a special rule
- default: two components are identical when they match in name, type and itemType
````javascript
componentIsSame(a: ComponentData, b: ComponentData): boolean {
            const isSameName = a.name === b.name;
            const isSameType = a.type === b.type;
            const isSameItemType = a.itemType === b.itemType;
            return isSameName && isSameType && isSameItemType;
}
````

# currenciesToLowestValue
- functionality: transform Currencies to number representation of lowest value.
- return: void
  - ``void``
- usage:
```` javascript
await beaversSystemInterface.currenciesToLowestValue(currencies);
````
- bsa-x: not needed
- typescript
````javascript
currenciesToLowestValue: (currencies: Currencies)=>number;
````

# currencyToCurrencies
- functionality: transform number representation of lowest value Currency to Currencies
- return: Currencies upcasted to the highest Currency value possible
  - [Currencies ](https://github.com/AngryBeaver/beavers-system-interface/wiki/Types#currencies)
- usage:
```` javascript
await beaversSystemInterface.currenciesToLowestValue(currencies);
````
- bsa-x: not needed
- typescript
````javascript
currencyToCurrencies: (lowestValue: number)=>Currencies;
````

# itemPriceAttribute
- functionality: none
- return: attribute path to find price on item
  - ``string``
- usage:
```` javascript
const price = item[beaversSystemInterface.itemPriceAttribute];
````
- bsa-x: 
````javascript
get itemQuantityAttribute(): string {
  ...
}
````

# itemQuantityAttribute
- functionality: none
- return: attribute path to find quantity on item
  - ``string``
- usage:
```` javascript
const price = item[beaversSystemInterface.itemQuantityAttribute];
````
- bsa-x: 
````javascript
get itemQuantityAttribute(): string {
  ...
}
````

# uuidToDocument
- functionality: get the Document to an uuid //same as fromUuid() but works on Compendiums too
- return: entity
  - ``Promise<foundry.abstract.Document<any, any>>``
- usage:
```` javascript
const entity = await beaversSystemInterface.uuidToDocument(uuid);
````
- bsa-x: not needed
- typescript
````javascript
 uuidToDocument: (string)=>Promise<foundry.abstract.Document<any, any>>
````

# objectAttributeGet
- functionality: gets an attribute on an object (works also for doted attributes)
- return: attributeValue
  - ``any``
- usage:
```` javascript
const entity = { system: {quantity: 10}};
const value = beaversSystemInterface(entity,"system.quantity"); //10
````
- bsa-x: not needed
- typescript
````javascript
objectAttributeGet:(obj:any, attribute:string)=>any,
````

# objectAttributeSet
- functionality: sets an attribute on an object (works also for doted attributes)
- return: void
  - ``void``
- usage:
```` javascript
const entity = { a: {b: "c"}};
beaversSystemInterface(entity,"a.d","e"); // {a:{b:"c",d:"e"}}
````
- bsa-x: not needed
- typescript
````javascript
objectAttributeSet:(obj:any, attribute:string, value)=>void,
````