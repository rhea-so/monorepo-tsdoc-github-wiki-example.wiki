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

[calculator.ts:35](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ddcfe49/libs/calculator/src/calculator.ts#L35)

## Properties

### value

• **value**: `number`

The current value of the calculator.

**`Default`**

```ts
0
```

**`Example`**

```typescript
const calc = new Calculator();
console.log(calc.value); // 0
```

#### Defined in

[calculator.ts:18](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ddcfe49/libs/calculator/src/calculator.ts#L18)

## Methods

### add

▸ **add**(`x`): `void`

Adds a number to the calculator.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to add. |

#### Returns

`void`

**`Method`**

add [@libs/arithmetic!Addition~add](../wiki/@libs.arithmetic.Addition#add)

**`Example`**

```typescript
const calc = new Calculator();
calc.add(1);
console.log(calc.value); // 1
```

#### Defined in

[calculator.ts:51](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ddcfe49/libs/calculator/src/calculator.ts#L51)

___

### div

▸ **div**(`x`): `void`

Divides the calculator by a number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to divide by. |

#### Returns

`void`

**`Method`**

div [@libs/arithmetic!Division~div](../wiki/@libs.arithmetic.Division#div)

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

[calculator.ts:111](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ddcfe49/libs/calculator/src/calculator.ts#L111)

___

### mul

▸ **mul**(`x`): `void`

Multiplies the calculator by a number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to multiply by. |

#### Returns

`void`

**`Method`**

mul [@libs/arithmetic!Multiplication~mul](../wiki/@libs.arithmetic.Multiplication#mul)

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

[calculator.ts:89](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ddcfe49/libs/calculator/src/calculator.ts#L89)

___

### sub

▸ **sub**(`x`): `void`

Subtracts a number from the calculator.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The number to subtract. |

#### Returns

`void`

**`Method`**

sub [@libs/arithmetic!Subtraction~sub](../wiki/@libs.arithmetic.Subtraction#sub)

**`Example`**

```typescript
const calc = new Calculator();
calc.sub(1);
console.log(calc.value); // -1
```

#### Defined in

[calculator.ts:67](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ddcfe49/libs/calculator/src/calculator.ts#L67)
