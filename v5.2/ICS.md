# Namespace: ICS

## Table of contents

### ICS

- [IEvent](../wiki/ICS.IEvent)
- [VCALENDARClose\_Text](../wiki/ICS#vcalendarclose_text)
- [VCALENDAROpen\_Text](../wiki/ICS#vcalendaropen_text)
- [Header](../wiki/ICS#header)
- [ICS\_Text](../wiki/ICS#ics_text)
- [VEVENT\_Text](../wiki/ICS#vevent_text)

## ICS

• **IEvent**: `Object`

#### Defined in

[ICS.ts:15](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/ICS.ts#L15)

### VCALENDARClose\_Text

• `Const` **VCALENDARClose\_Text**: ``"END:VCALENDAR\n"``

#### Defined in

[ICS.ts:57](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/ICS.ts#L57)

___

### VCALENDAROpen\_Text

• `Const` **VCALENDAROpen\_Text**: ``"BEGIN:VCALENDAR\nVERSION:2.0\nCALSCALE:GREGORIAN\n"``

#### Defined in

[ICS.ts:50](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/ICS.ts#L50)

___

### Header

▸ **Header**(`filenameNoExtension?`): `Object`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `filenameNoExtension` | `string` | `'calendar'` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `Content-Disposition` | `string` |
| `Content-Type` | `string` |

#### Defined in

[ICS.ts:40](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/ICS.ts#L40)

___

### ICS\_Text

▸ **ICS_Text**(`event`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`IEvent`](../wiki/ICS.IEvent) |

#### Returns

`string`

#### Defined in

[ICS.ts:125](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/ICS.ts#L125)

___

### VEVENT\_Text

▸ **VEVENT_Text**(`event`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`IEvent`](../wiki/ICS.IEvent) |

#### Returns

`string`

#### Defined in

[ICS.ts:70](https://github.com/SolidBasisVentures/IntelliWakeTSFoundation/blob/07249ec/src/ICS.ts#L70)
