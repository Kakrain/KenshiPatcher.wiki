
### Boolean Functions For Records 

| Function | Description |
|---------|-------------|
| `true` | true |
| `false` | false |
| `FieldExist(field:string)` | true if Field exists |
| `isExtraDataOfAny(A,"category")` | Record is an ExtraData item of any in group record A |
| `FieldIsNotEmpty("field")` | Field exists and is not empty |
| `hasAnyAsExtraData(A,"category")` | Record has any record in A as ExtraData |
| `allExtraDataIsWithin(A,"category")` | All ExtraData of this record belongs to ExtraData of A |
| `isRemoved()` | is this Record removed or not |
| `isAllChildrenUntil(condition1,condition2,optional category:string,optional maxVisits:int, optional leaveEarly:bool)`| is this Record or all of its children fulfilling condition1, searching all children until condition2 or until maxVisits or 50000 across the specified category  or "lines", and stopsEarly assumes no dialogue is changed by another mod|
| `isAnyChildUntil(condition1,condition2,optional category:string,optional maxVisits:int, optional leaveEarly:bool)` | is this Record or all of its children fulfilling condition1, searching all children until condition2 or until maxVisits or 50000 across the specified category  or "lines", and stopsEarly assumes no dialogue is changed by another mod|
| `isLoop(optional category:string,optional maxVisits:int, optional leaveEarly:bool)` | search whether this Record is part of a loop until maxVisits or 50000 across the specified category or "lines", and stopsEarly assumes no dialogue is changed by another mod |
