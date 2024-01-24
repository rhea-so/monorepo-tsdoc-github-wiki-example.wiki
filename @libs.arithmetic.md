# Module: @libs/arithmetic

Arithmetic module for basic arithmetic operations.

## Table of contents

### Functions

- [add](../wiki/@libs.arithmetic#add)
- [div](../wiki/@libs.arithmetic#div)
- [mul](../wiki/@libs.arithmetic#mul)
- [sub](../wiki/@libs.arithmetic#sub)

## Functions

### add

▸ **add**(`x`, `y`): `number`

Adds two numbers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The first number. |
| `y` | `number` | The second number. |

#### Returns

`number`

The sum of the two numbers.

**`Example`**

```typescript
// Return 2:
add(1, 1);
```

**`Example`**

```typescript
// Return 4:
add(3, 1);
```

#### Defined in

[arithmetic.ts:17](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/711977c/libs/arithmetic/src/arithmetic.ts#L17)

___

### div

▸ **div**(`x`, `y`): `number`

Divides two numbers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The first number. |
| `y` | `number` | The second number. |

#### Returns

`number`

The quotient of the two numbers.

**`Example`**

```typescript
// Return 1:
div(1, 1);
```

**`Example`**

```typescript
// Return 3:
div(3, 1);
```

**`Example`**

```typescript
// Return -0.3333333333333333:
div(1, -3);
```

#### Defined in

[arithmetic.ts:92](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/711977c/libs/arithmetic/src/arithmetic.ts#L92)

___

### mul

▸ **mul**(`x`, `y`): `number`

Multiplies two numbers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The first number. |
| `y` | `number` | The second number. |

#### Returns

`number`

The product of the two numbers.

**`Example`**

```typescript
// Return 1:
mul(1, 1);
```

**`Example`**

```typescript
// Return 3:
mul(3, 1);
```

**`Example`**

```typescript
// Return -3:
mul(1, -3);
```

#### Defined in

[arithmetic.ts:67](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/711977c/libs/arithmetic/src/arithmetic.ts#L67)

___

### sub

▸ **sub**(`x`, `y`): `number`

Subtracts two numbers.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `x` | `number` | The first number. |
| `y` | `number` | The second number. |

#### Returns

`number`

The difference of the two numbers.

**`Example`**

```typescript
// Return 0:
sub(1, 1);
```

**`Example`**

```typescript
// Return 2:
sub(3, 1);
```

**`Example`**

```typescript
// Return -2:
sub(1, 3);
```

#### Defined in

[arithmetic.ts:42](https://github.com/rhea-so/monorepo-tsdoc-github-wiki-example/blob/711977c/libs/arithmetic/src/arithmetic.ts#L42)
