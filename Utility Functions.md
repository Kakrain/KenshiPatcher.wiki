### Utility Functions

| Function                                                                   | Description                                                                                                                        |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `GetField(field:string):any`                                               | Returns a value of a specific field                                                                                                |
| `ToInt(x)`, `ToFloat(x)`                                                   | Type casting to float or to int.                                                                                                   |
| `Min(array)`, `Max(array)`                                                 | gets the maximum or minimum value of an array example: [0,1] it would get 1 if maximum                                             |
| `RandomFloat():float`                                                      | random float between 0.0–1.0                                                                                                       |
| `RandomBetweenInts(a,b):int`                                               | Random integer between a and b                                                                                                     |
| `ContainsCS(s1:string,s2:string):bool`                                     | is s2 contained in s1? Case-sensitive                                                                                              |
| `ContainsCI(s1:string,s2:string):bool`                                     | is s2 contained in s1? Case-insensitive                                                                                            |
| `StartsWith(s1:string,s2:string):bool`                                     | if s1 starts with s2? Case-sensitive                                                                                               |
| `Count(A:record group):int`                                                | how many records there are in A?                                                                                                   |
| `Clone(A:record group, n:int):record group`                                | A should have only 1 record, clones this record n times                                                                            |
| `CherryPick(A:record group,B:record group,condition):record group`         | from the records of A, get same amount of records of B, given that for each B[i], A[i] fullfils its condition with respect to B[i] |
| `CategorizeGivenField(A:record group,field:string): Array of record group` | return an array of groups of records, categorized in terms of a specific field                                                     |
| `FileExists(filepath:string)`                                              | does this File exists? please use in combination GetRealPath                                                                       |
| `GetRealPath(relative_path:string)`                                        | get the real path of the relative path                                                                                             |
| `GetSkeletonLink(fullpath:string)`                                         | open this mesh file, and searches for the skeleton link                                                                            |
| `Any(A:array,f:lambda):bool`                                     			 | return true if for any A[i] of the array f(A[i]) is true otherwise false                                                           |
| `All(A:array,f:lambda):bool`                                     			 | return false if for any A[i] of the array f(A[i]) is false otherwise true                                                          |
| `RegexMatch(input:string, pattern:string):bool`                                     			 | return true if the string matches the regex pattern                                                          |
| `Replace(fullstring:string,search:string,replace:string,optional ignore_case:bool):string`      | return the fullstring but with all instances of search replaced by replace, if ignore_case is true, the replacement will be done ignoring case      |
