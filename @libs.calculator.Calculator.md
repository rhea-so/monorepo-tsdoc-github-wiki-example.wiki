# Class: Calculator

[@libs/calculator](../wiki/@libs.calculator).Calculator

Calculator class for basic arithmetic operations.

## Table of contents

### Constructors

- [constructor](../wiki/@libs.calculator.Calculator#constructor)

### Properties

- [value](../wiki/@libs.calculator.Calculator#value)

### Methods

- [add](../wiki/@libs.calculator.Calculator#add)
- [div](../wiki/@libs.calculator.Calculator#div)
- [mul](../wiki/@libs.calculator.Calculator#mul)
- [sub](../wiki/@libs.calculator.Calculator#sub)
- [test](../wiki/@libs.calculator.Calculator#test)

## Constructors

### constructor

• **new Calculator**(`value?`): [`Calculator`](../wiki/@libs.calculator.Calculator)

Creates a new calculator.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `number` | `0` | The initial value of the calculator. |

#### Returns

[`Calculator`](../wiki/@libs.calculator.Calculator)

**`Example`**

```typescript
const calc = new Calculator();
console.log(calc.value); // 0
```

**`Example`**

```typescript
const calc = new Calculator(1);
console.log(calc.value); // 1
```

#### Defined in

[calculator.ts:19](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/e4d2691/libs/calculator/src/calculator.ts#L19)

## Properties

### value

• **value**: `number`

The current value of the calculator.

#### Defined in

[calculator.ts:4](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/e4d2691/libs/calculator/src/calculator.ts#L4)

## Methods

### add

▸ **add**(`x`): `void`

Adds a number to the calculator.  \
[@libs/arithmetic!Addition~add](../wiki/@libs.arithmetic.Addition#add) is used to add the number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to add. |

#### Returns

`void`

**`Example`**

```typescript
const calc = new Calculator();
calc.add(1);
console.log(calc.value); // 1
```

#### Defined in

[calculator.ts:37](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/e4d2691/libs/calculator/src/calculator.ts#L37)

___

### div

▸ **div**(`x`): `void`

Divides the calculator by a number.  \
[@libs/arithmetic!Division~div](../wiki/@libs.arithmetic.Division#div) is used to divide the calculator.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to divide by. |

#### Returns

`void`

**`Example`**

```typescript
const calc = new Calculator();
calc.div(2);
console.log(calc.value); // 0
```

**`Example`**

```typescript
const calc = new Calculator(1);
calc.div(2);
console.log(calc.value); // 0.5
```

#### Defined in

[calculator.ts:94](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/e4d2691/libs/calculator/src/calculator.ts#L94)

___

### mul

▸ **mul**(`x`): `void`

Multiplies the calculator by a number.  \
[@libs/arithmetic!Multiplication~mul](../wiki/@libs.arithmetic.Multiplication#mul) is used to multiply the calculator.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to multiply by. |

#### Returns

`void`

**`Example`**

```typescript
const calc = new Calculator();
calc.mul(2);
console.log(calc.value); // 0
```

**`Example`**

```typescript
const calc = new Calculator(1);
calc.mul(2);
console.log(calc.value); // 2
```

#### Defined in

[calculator.ts:73](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/e4d2691/libs/calculator/src/calculator.ts#L73)

___

### sub

▸ **sub**(`x`): `void`

Subtracts a number from the calculator.  \
[@libs/arithmetic!Subtraction~sub](../wiki/@libs.arithmetic.Subtraction#sub) is used to subtract the number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to subtract. |

#### Returns

`void`

**`Example`**

```typescript
const calc = new Calculator();
calc.sub(1);
console.log(calc.value); // -1
```

#### Defined in

[calculator.ts:52](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/e4d2691/libs/calculator/src/calculator.ts#L52)

___

### test

▸ **test**(`input`): `void`

Tests the calculator.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `input` | [`TestInput`](../wiki/@libs.calculator.TestInput) | The input for the test. |

#### Returns

`void`

**`Example`**

```typescript
const calc = new Calculator();
calc.test({ value: 1 });
```

#### Defined in

[calculator.ts:106](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/e4d2691/libs/calculator/src/calculator.ts#L106)
