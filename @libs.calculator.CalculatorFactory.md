# Class: CalculatorFactory

[@libs/calculator](../wiki/@libs.calculator).CalculatorFactory

A factory for creating calculators.

## Table of contents

### Constructors

- [constructor](../wiki/@libs.calculator.CalculatorFactory#constructor)

### Methods

- [create](../wiki/@libs.calculator.CalculatorFactory#create)

## Constructors

### constructor

• **new CalculatorFactory**(): [`CalculatorFactory`](../wiki/@libs.calculator.CalculatorFactory)

#### Returns

[`CalculatorFactory`](../wiki/@libs.calculator.CalculatorFactory)

## Methods

### create

▸ **create**(`value?`): [`Calculator`](../wiki/@libs.calculator.Calculator)

Creates a new calculator.

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `value` | `number` | `0` | The initial value of the calculator. |

#### Returns

[`Calculator`](../wiki/@libs.calculator.Calculator)

A new calculator.

**`Static`**

**`Example`**

```typescript
const calc = CalculatorFactory.create();
console.log(calc.value); // 0
```

**`Example`**

```typescript
const calc = CalculatorFactory.create(1);
console.log(calc.value); // 1
```

#### Defined in

[factory/calculator-factory.ts:25](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/ce3feef/libs/calculator/src/factory/calculator-factory.ts#L25)
