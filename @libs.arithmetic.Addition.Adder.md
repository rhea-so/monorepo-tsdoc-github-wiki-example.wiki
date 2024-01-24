# Class: Adder

[@libs/arithmetic](../wiki/@libs.arithmetic).[Addition](../wiki/@libs.arithmetic.Addition).Adder

Adds two number with a class.

## Table of contents

### Constructors

- [constructor](../wiki/@libs.arithmetic.Addition.Adder#constructor)

### Properties

- [x](../wiki/@libs.arithmetic.Addition.Adder#x)

### Methods

- [add](../wiki/@libs.arithmetic.Addition.Adder#add)

## Constructors

### constructor

• **new Adder**(`x`): [`Adder`](../wiki/@libs.arithmetic.Addition.Adder)

Creates an instance of Adder.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The first number. |

#### Returns

[`Adder`](../wiki/@libs.arithmetic.Addition.Adder)

#### Defined in

[add.ts:30](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ce1a1f9/libs/arithmetic/src/add.ts#L30)

## Properties

### x

• `Readonly` **x**: `number`

The first number.

#### Defined in

[add.ts:30](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ce1a1f9/libs/arithmetic/src/add.ts#L30)

## Methods

### add

▸ **add**(`y`): `number`

Adds the number to the instance number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `y` | `number` | The second number. |

#### Returns

`number`

The sum of the two numbers.

**`Example`**

```typescript
// Return 2:
new Adder(1).add(1);
```

#### Defined in

[add.ts:42](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ce1a1f9/libs/arithmetic/src/add.ts#L42)
