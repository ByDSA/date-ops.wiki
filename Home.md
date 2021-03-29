# date-ops - v1.0.0

## Table of contents

### Enumerations

- [Month](../wiki/Enum:%20Month)
- [WeekDay](../wiki/Enum:%20WeekDay)

## Functions

### daysBetween

▸ **daysBetween**(`startDate`: Date, `endDate`: Date): *number*

#### Parameters:

Name | Type |
:------ | :------ |
`startDate` | Date |
`endDate` | Date |

**Returns:** *number*

Defined in: [TimeUtils.ts:9](https://github.com/ByDSA/date-ops/blob/e4c5d9d/src/TimeUtils.ts#L9)

___

### destructDate

▸ **destructDate**(`date?`: Date): *object*

#### Parameters:

Name | Type |
:------ | :------ |
`date` | Date |

**Returns:** *object*

Name | Type |
:------ | :------ |
`day` | *number* |
`dweek` | *number* |
`hours` | *number* |
`minutes` | *number* |
`month` | *number* |
`seconds` | *number* |
`year` | *number* |

Defined in: [DestructDate.ts:21](https://github.com/ByDSA/date-ops/blob/e4c5d9d/src/DestructDate.ts#L21)

___

### destructDateUTC

▸ **destructDateUTC**(`date?`: Date): *object*

#### Parameters:

Name | Type |
:------ | :------ |
`date` | Date |

**Returns:** *object*

Name | Type |
:------ | :------ |
`day` | *number* |
`dweek` | *number* |
`hours` | *number* |
`minutes` | *number* |
`month` | *number* |
`seconds` | *number* |
`year` | *number* |

Defined in: [DestructDate.ts:1](https://github.com/ByDSA/date-ops/blob/e4c5d9d/src/DestructDate.ts#L1)

___

### getTimestamp

▸ **getTimestamp**(`date`: Date): *string*

#### Parameters:

Name | Type |
:------ | :------ |
`date` | Date |

**Returns:** *string*

Defined in: [Timestamp.ts:1](https://github.com/ByDSA/date-ops/blob/e4c5d9d/src/Timestamp.ts#L1)

___

### getTimestampNow

▸ **getTimestampNow**(): *string*

**Returns:** *string*

Defined in: [Timestamp.ts:17](https://github.com/ByDSA/date-ops/blob/e4c5d9d/src/Timestamp.ts#L17)

___

### utcToLocal

▸ **utcToLocal**(`date`: Date): Date

#### Parameters:

Name | Type |
:------ | :------ |
`date` | Date |

**Returns:** Date

Defined in: [TimeUtils.ts:1](https://github.com/ByDSA/date-ops/blob/e4c5d9d/src/TimeUtils.ts#L1)
