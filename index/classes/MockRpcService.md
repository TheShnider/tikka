[**Tikka SDK v0.1.0**](../../README.md)

***

[Tikka SDK](../../modules.md) / [index](../README.md) / MockRpcService

# Class: MockRpcService

Defined in: [network/mock-rpc.service.ts:13](https://github.com/TheShnider/tikka/blob/96b0c3a96aa354498171d31d750314e515427f04/sdk/src/network/mock-rpc.service.ts#L13)

## Constructors

### Constructor

> **new MockRpcService**(): `MockRpcService`

#### Returns

`MockRpcService`

## Methods

### configure()

> **configure**(`behavior`): `void`

Defined in: [network/mock-rpc.service.ts:16](https://github.com/TheShnider/tikka/blob/96b0c3a96aa354498171d31d750314e515427f04/sdk/src/network/mock-rpc.service.ts#L16)

#### Parameters

##### behavior

[`MockRpcBehavior`](../interfaces/MockRpcBehavior.md)

#### Returns

`void`

***

### getTransaction()

> **getTransaction**(`hash`): `Promise`\<`any`\>

Defined in: [network/mock-rpc.service.ts:39](https://github.com/TheShnider/tikka/blob/96b0c3a96aa354498171d31d750314e515427f04/sdk/src/network/mock-rpc.service.ts#L39)

#### Parameters

##### hash

`string`

#### Returns

`Promise`\<`any`\>

***

### sendTransaction()

> **sendTransaction**(`_tx`): `Promise`\<`any`\>

Defined in: [network/mock-rpc.service.ts:28](https://github.com/TheShnider/tikka/blob/96b0c3a96aa354498171d31d750314e515427f04/sdk/src/network/mock-rpc.service.ts#L28)

#### Parameters

##### \_tx

`any`

#### Returns

`Promise`\<`any`\>

***

### simulateTransaction()

> **simulateTransaction**(`_tx`): `Promise`\<`any`\>

Defined in: [network/mock-rpc.service.ts:20](https://github.com/TheShnider/tikka/blob/96b0c3a96aa354498171d31d750314e515427f04/sdk/src/network/mock-rpc.service.ts#L20)

#### Parameters

##### \_tx

`any`

#### Returns

`Promise`\<`any`\>
