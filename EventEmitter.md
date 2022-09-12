# Class: EventEmitter<C\>

Provide feature to register callbacks and call them when fired.

**`Example`**

Simple example :
```ts
const onSomethingHappen = new EventEmitter();
onSomethingHappen.register(()=>console.log('Fire'));
onSomethingHappen.fire();
```

Event with data:
```ts
const onSomethingHappen = new EventEmitter<(a:number, b:number)=>void>();
onSomethingHappen.register((a:number, b:number)=>console.log(a, b));
onSomethingHappen.fire(1, 2); // 1, 2
```

Asynchronous event:
```ts
const onSomethingHappen = new EventEmitter<()=>Promise<void>>();
onSomethingHappen.register(async ()=> await somethingAsynchronous());
onSomethingHappen.fireAsync(); // Promise<void>
```

Cancelling registration:
```ts
const onSomethingHappen = new EventEmitter();
const registration = onSomethingHappen.register(async ()=> console.log("will never being called"));
registration.cancel();
onSomethingHappen.fire(); // do nothing
```

## Type parameters

| Name | Type |
| :------ | :------ |
| `C` | extends [`EventCallback`](../wiki/Exports#eventcallback) = () => `void` |

## Table of contents

### Constructors

- [constructor](../wiki/EventEmitter#constructor)

### Properties

- [registrations](../wiki/EventEmitter#registrations)

### Methods

- [fire](../wiki/EventEmitter#fire)
- [fireAsync](../wiki/EventEmitter#fireasync)
- [register](../wiki/EventEmitter#register)
- [unregister](../wiki/EventEmitter#unregister)

## Constructors

### constructor

• **new EventEmitter**<`C`\>()

#### Type parameters

| Name | Type |
| :------ | :------ |
| `C` | extends [`EventCallback`](../wiki/Exports#eventcallback) = () => `void` |

## Properties

### registrations

• `Private` **registrations**: [`EventRegistration`](../wiki/EventRegistration)<`C`\>[] = `[]`

#### Defined in

[emitter.ts:38](https://github.com/Vonage/js-nameless-events/blob/f540627/src/emitter.ts#L38)

## Methods

### fire

▸ **fire**(...`data`): `void`

Fire an event, will call every registrations

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...data` | `Parameters`<`C`\> | Data to use while firing the event |

#### Returns

`void`

#### Defined in

[emitter.ts:66](https://github.com/Vonage/js-nameless-events/blob/f540627/src/emitter.ts#L66)

___

### fireAsync

▸ **fireAsync**(...`data`): `Promise`<`void`\>

Fire an event asynchronously, will call every registrations.
Promise will be resolved after each registration resolved their.
Registration will be call in order, and one after one.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `...data` | `Parameters`<`C`\> | Data to use while firing the event |

#### Returns

`Promise`<`void`\>

Promise resolved after every registration have being resolved

#### Defined in

[emitter.ts:79](https://github.com/Vonage/js-nameless-events/blob/f540627/src/emitter.ts#L79)

___

### register

▸ **register**(`callback`): [`EventRegistration`](../wiki/EventRegistration)<`C`\>

Register a function to be called when the emitter fire event

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `callback` | `C` | Function to call |

#### Returns

[`EventRegistration`](../wiki/EventRegistration)<`C`\>

Registration

#### Defined in

[emitter.ts:45](https://github.com/Vonage/js-nameless-events/blob/f540627/src/emitter.ts#L45)

___

### unregister

▸ **unregister**(`registration`): `void`

Remove a registration from this emitter, it won't be call anymore when the emitter fire an event

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `registration` | [`EventRegistration`](../wiki/EventRegistration)<`C`\> | Registration to remove |

#### Returns

`void`

#### Defined in

[emitter.ts:55](https://github.com/Vonage/js-nameless-events/blob/f540627/src/emitter.ts#L55)
