# ComponentData
````typescript
interface ComponentData {
    id: string
    uuid: string;
    type: string;
    name: string;
    img: string;
    quantity: number;
    itemType?: string;      //if it is of type item there is an itemType
    [key: string]: unknown; //this is system dependent information! do not relay on it. It is only needed for internal behavior e.g. isSame.

}
````
# Component
````typescript
interface Component extends ComponentData{
    isSame: (component:ComponentData)=>boolean
    getEntity: ()=>Promise<any>
}
````
# Currencies
````typescript
interface Currencies {
    [id: string]: number
}
````
# SkillConfig 
````typescript
interface SkillConfig {
    id: string,
    label: string,
    uuid?: string //system dependent if this is an item
}
````
# AbilityConfig
````typescript
interface AbilityConfig {
    id: string,
    label: string,
    uuid?: string //system dependent if this is an item
}
````
# CurrencyConfig
````typescript
interface CurrencyConfig {
    id: string,
    label: string,
    factor: number, //factor how often the lowest currency fits into this currency
    uuid?: string, //system dependent if this is an item
    [key: string]: unknown; //this is system dependent information! do not rely on it. It maybe used for internal behavior.
}
````