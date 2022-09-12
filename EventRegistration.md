# Class: EventRegistration<C\>

Registration to an EventEmitter

## Type parameters

| Name | Type |
| :------ | :------ |
| `C` | extends [`EventCallback`](../wiki/Exports#eventcallback) |

## Table of contents

### Constructors

- [constructor](../wiki/EventRegistration#constructor)

### Properties

- [callback](../wiki/EventRegistration#callback)

### Methods

- [cancel](../wiki/EventRegistration#cancel)
- [fire](../wiki/EventRegistration#fire)

## Constructors

### constructor

• **new EventRegistration**<`C`\>(`emitter`, `callback`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `C` | extends [`EventCallback`](../wiki/Exports#eventcallback) |

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `emitter` | [`EventEmitter`](../wiki/EventEmitter)<`C`\> | EventEmitter on which the registration is registered |
| `callback` | `C` | Function to call when an event is fired |

#### Defined in

[registration.ts:12](https://github.com/Vonage/js-nameless-events/blob/f540627/src/registration.ts#L12)

## Properties

### callback

• `Readonly` **callback**: `C`

#### Defined in

[registration.ts:14](https://github.com/Vonage/js-nameless-events/blob/f540627/src/registration.ts#L14)

## Methods

### cancel

▸ **cancel**(): `void`

Cancel the registration, it won't be call anymore by the emitter after that

#### Returns

`void`

#### Defined in

[registration.ts:28](https://github.com/Vonage/js-nameless-events/blob/f540627/src/registration.ts#L28)

___

### fire

▸ **fire**(`data`): `void`

Call the registration callback

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `data` | `Parameters`<`C`\> | Data to call with |

#### Returns

`void`

#### Defined in

[registration.ts:21](https://github.com/Vonage/js-nameless-events/blob/f540627/src/registration.ts#L21)
