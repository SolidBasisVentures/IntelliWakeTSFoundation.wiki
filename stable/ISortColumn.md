# Interface: ISortColumn<T\>

An interface that defines a primary and secondary sort.

Use SortColumnUpdate() to automatically move the primary sort to the secondary

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `Record`<`string`, `any`\> |

## Table of contents

### Properties

- [primaryAscending](../wiki/ISortColumn#primaryascending)
- [primaryEmptyToBottom](../wiki/ISortColumn#primaryemptytobottom)
- [primarySort](../wiki/ISortColumn#primarysort)
- [secondaryAscending](../wiki/ISortColumn#secondaryascending)
- [secondaryEmptyToBottom](../wiki/ISortColumn#secondaryemptytobottom)
- [secondarySort](../wiki/ISortColumn#secondarysort)

## Properties

### primaryAscending

• **primaryAscending**: `boolean`

#### Defined in

[SortSearch.ts:66](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/SortSearch.ts#L66)

___

### primaryEmptyToBottom

• **primaryEmptyToBottom**: [`TSortColumnToBottom`](../wiki/Exports#tsortcolumntobottom)

#### Defined in

[SortSearch.ts:67](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/SortSearch.ts#L67)

___

### primarySort

• **primarySort**: keyof `T`

#### Defined in

[SortSearch.ts:65](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/SortSearch.ts#L65)

___

### secondaryAscending

• **secondaryAscending**: `boolean`

#### Defined in

[SortSearch.ts:69](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/SortSearch.ts#L69)

___

### secondaryEmptyToBottom

• **secondaryEmptyToBottom**: [`TSortColumnToBottom`](../wiki/Exports#tsortcolumntobottom)

#### Defined in

[SortSearch.ts:70](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/SortSearch.ts#L70)

___

### secondarySort

• **secondarySort**: ``null`` \| keyof `T`

#### Defined in

[SortSearch.ts:68](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/SortSearch.ts#L68)
