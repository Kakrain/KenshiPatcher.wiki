
### Utility Functions

| Function | Description |
|---------|-------------|
| `GetField("field")` | Returns a value of a specific field  |
| `ToInt(x)`, `ToFloat(x)` | Type casting to float or to int. |
| `Min(array)`, `Max(array)` | gets the maximum or minimum value of an array example: [0,1] it would get 1 if maximum |
| `RandomFloat()` | random float between 0.0–1.0 |
| `RandomBetweenInts(a,b)` | Random integer between a and b|
| `ContainsCS(s1,s2)` | is s2 contained in s1? Case-sensitive |
| `ContainsCI(s1,s2)` | is s2 contained in s1? Case-insensitive |
| `StartsWith(s1,s2)` | if s1 starts with s2? Case-sensitive |
| `Count(A:group_record)` | how many records there are in A? |
| `Clone(A:group_record, n:int)` | A should have only 1 record, clones this record n times |
| `CherryPick(A:group_record,B:group_record,condition)` | from the records of A, get same amount of records of B, given that for each B[i], A[i] fullfils its condition with respect to B[i] |
| `CategorizeGivenField(A:group_record,field:string)` | return an array of groups of records, categorized in terms of a specific field |
| `FileExists(filepath:string)` | does this File exists? please use in combination GetRealPath |
| `GetRealPath(relative_path:string)` | get the real path of the relative path |
| `GetSkeletonLink(fullpath:string)` | open this mesh file, and searches for the skeleton link |
