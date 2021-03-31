# Class: Calendar

## Constructors

### constructor

\+ **new Calendar**(): [*Calendar*](../wiki/Class:%20Calendar)

**Returns:** [*Calendar*](../wiki/Class:%20Calendar)

Defined in: [Calendar.ts:17](https://github.com/ByDSA/date-ops/blob/2be9708/src/Calendar.ts#L17)

## Methods

### addPublicHoliday

▸ **addPublicHoliday**(`yearMonthDay`: YearMonthDay \| YearMonthDayMultiple): [*Calendar*](../wiki/Class:%20Calendar)

#### Parameters:

Name | Type |
:------ | :------ |
`yearMonthDay` | YearMonthDay \| YearMonthDayMultiple |

**Returns:** [*Calendar*](../wiki/Class:%20Calendar)

Defined in: [Calendar.ts:24](https://github.com/ByDSA/date-ops/blob/2be9708/src/Calendar.ts#L24)

___

### addPublicHolidayDependsOfYear

▸ **addPublicHolidayDependsOfYear**(`f`: DependsOfYearFunc): [*Calendar*](../wiki/Class:%20Calendar)

#### Parameters:

Name | Type |
:------ | :------ |
`f` | DependsOfYearFunc |

**Returns:** [*Calendar*](../wiki/Class:%20Calendar)

Defined in: [Calendar.ts:44](https://github.com/ByDSA/date-ops/blob/2be9708/src/Calendar.ts#L44)

___

### isPublicHoliday

▸ **isPublicHoliday**(`__namedParameters`: YearMonthDay): *boolean*

#### Parameters:

Name | Type |
:------ | :------ |
`__namedParameters` | YearMonthDay |

**Returns:** *boolean*

Defined in: [Calendar.ts:50](https://github.com/ByDSA/date-ops/blob/2be9708/src/Calendar.ts#L50)

___

### isWorkday

▸ **isWorkday**(`__namedParameters`: YearMonthDay): *boolean*

#### Parameters:

Name | Type |
:------ | :------ |
`__namedParameters` | YearMonthDay |

**Returns:** *boolean*

Defined in: [Calendar.ts:81](https://github.com/ByDSA/date-ops/blob/2be9708/src/Calendar.ts#L81)
