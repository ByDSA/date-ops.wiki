# date-ops - v2.2.0

## Table of contents

### Enumerations

- [Month](../wiki/Enum:%20Month)
- [MonthJS](../wiki/Enum:%20MonthJS)
- [TimeUnit](../wiki/Enum:%20TimeUnit)
- [WeekDay](../wiki/Enum:%20WeekDay)
- [WeekDayJS](../wiki/Enum:%20WeekDayJS)

### Classes

- [Calendar](../wiki/Class:%20Calendar)

## Functions

### daysBetween

▸ **daysBetween**(`start`: DateTime, `end`: DateTime): *number*

#### Parameters:

Name | Type |
:------ | :------ |
`start` | DateTime |
`end` | DateTime |

**Returns:** *number*

Defined in: [Between.ts:11](https://github.com/ByDSA/date-ops/blob/2be9708/src/Between.ts#L11)

___

### destructJSDate

▸ **destructJSDate**(`date?`: Date): *object*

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

Defined in: [DestructDate.ts:21](https://github.com/ByDSA/date-ops/blob/2be9708/src/DestructDate.ts#L21)

___

### destructJSDateUTC

▸ **destructJSDateUTC**(`date?`: Date): *object*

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

Defined in: [DestructDate.ts:1](https://github.com/ByDSA/date-ops/blob/2be9708/src/DestructDate.ts#L1)

___

### easterOf

▸ **easterOf**(`year?`: *number*): DateTime

#### Parameters:

Name | Type |
:------ | :------ |
`year` | *number* |

**Returns:** DateTime

Defined in: [DateRetrieval.ts:104](https://github.com/ByDSA/date-ops/blob/2be9708/src/DateRetrieval.ts#L104)

___

### getTimestamp

▸ **getTimestamp**(`date`: DateTime): *string*

#### Parameters:

Name | Type |
:------ | :------ |
`date` | DateTime |

**Returns:** *string*

Defined in: [Timestamp.ts:21](https://github.com/ByDSA/date-ops/blob/2be9708/src/Timestamp.ts#L21)

___

### getTimestampNow

▸ **getTimestampNow**(): *string*

**Returns:** *string*

Defined in: [Timestamp.ts:37](https://github.com/ByDSA/date-ops/blob/2be9708/src/Timestamp.ts#L37)

___

### isWeekend

▸ **isWeekend**(`date?`: *DateTime*): *boolean*

#### Parameters:

Name | Type |
:------ | :------ |
`date` | *DateTime* |

**Returns:** *boolean*

Defined in: [Utils.ts:5](https://github.com/ByDSA/date-ops/blob/2be9708/src/Utils.ts#L5)

___

### lastWeekDay

▸ **lastWeekDay**(`dateTime`: DateTime, `weekDay`: [*WeekDay*](../wiki/Enum:%20WeekDay)): DateTime

#### Parameters:

Name | Type |
:------ | :------ |
`dateTime` | DateTime |
`weekDay` | [*WeekDay*](../wiki/Enum:%20WeekDay) |

**Returns:** DateTime

Defined in: [DateRetrieval.ts:18](https://github.com/ByDSA/date-ops/blob/2be9708/src/DateRetrieval.ts#L18)

___

### millisBetween

▸ **millisBetween**(`start`: DateTime, `end`: DateTime): *number*

#### Parameters:

Name | Type |
:------ | :------ |
`start` | DateTime |
`end` | DateTime |

**Returns:** *number*

Defined in: [Between.ts:4](https://github.com/ByDSA/date-ops/blob/2be9708/src/Between.ts#L4)

___

### mothersDayOf

▸ **mothersDayOf**(`year?`: *number*): DateTime

#### Parameters:

Name | Type |
:------ | :------ |
`year` | *number* |

**Returns:** DateTime

Defined in: [DateRetrieval.ts:96](https://github.com/ByDSA/date-ops/blob/2be9708/src/DateRetrieval.ts#L96)

___

### nextWeekDay

▸ **nextWeekDay**(`dateTime`: DateTime, `weekDay`: [*WeekDay*](../wiki/Enum:%20WeekDay)): DateTime

#### Parameters:

Name | Type |
:------ | :------ |
`dateTime` | DateTime |
`weekDay` | [*WeekDay*](../wiki/Enum:%20WeekDay) |

**Returns:** DateTime

Defined in: [DateRetrieval.ts:6](https://github.com/ByDSA/date-ops/blob/2be9708/src/DateRetrieval.ts#L6)

___

### nthWeekDayInMonth

▸ **nthWeekDayInMonth**(`year`: *number*, `month`: [*Month*](../wiki/Enum:%20Month), `weekDay`: [*WeekDay*](../wiki/Enum:%20WeekDay), `nth`: *number*): DateTime \| *undefined*

#### Parameters:

Name | Type |
:------ | :------ |
`year` | *number* |
`month` | [*Month*](../wiki/Enum:%20Month) |
`weekDay` | [*WeekDay*](../wiki/Enum:%20WeekDay) |
`nth` | *number* |

**Returns:** DateTime \| *undefined*

Defined in: [DateRetrieval.ts:30](https://github.com/ByDSA/date-ops/blob/2be9708/src/DateRetrieval.ts#L30)

___

### nthWeekDayInMonthBack

▸ **nthWeekDayInMonthBack**(`year`: *number*, `month`: [*Month*](../wiki/Enum:%20Month), `weekDay`: [*WeekDay*](../wiki/Enum:%20WeekDay), `nth`: *number*): DateTime \| *undefined*

#### Parameters:

Name | Type |
:------ | :------ |
`year` | *number* |
`month` | [*Month*](../wiki/Enum:%20Month) |
`weekDay` | [*WeekDay*](../wiki/Enum:%20WeekDay) |
`nth` | *number* |

**Returns:** DateTime \| *undefined*

Defined in: [DateRetrieval.ts:63](https://github.com/ByDSA/date-ops/blob/2be9708/src/DateRetrieval.ts#L63)

___

### thanksGivingDayOf

▸ **thanksGivingDayOf**(`year?`: *number*): DateTime

#### Parameters:

Name | Type |
:------ | :------ |
`year` | *number* |

**Returns:** DateTime

Defined in: [DateRetrieval.ts:100](https://github.com/ByDSA/date-ops/blob/2be9708/src/DateRetrieval.ts#L100)
