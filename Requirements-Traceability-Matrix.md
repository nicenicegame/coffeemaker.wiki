Pass = An assertion passed

Fail = An assertion failed (not being fulfilled)

Error = An exception was thrown, error during execution

| Req. No. | Req. Description  | Test case ID   |                         Status                         |
|----------|-------------------|----------------|:------------------------------------------------------:|
| 1        | Waiting State     |                |                                                        |
| 2        | Add a Recipe      | 1, 2, 3        |          1 - Pass <br />2 - Fail<br />3 - Pass         |
| 3        | Delete a Recipe   | 4, 5           |                 4 - Fail<br />5 - Fail                 |
| 4        | Edit a Recipe     | 6, 7           |                 6 - Pass<br />7 - Fail                 |
| 5        | Add Inventory     | 8, 9           |                 8 - Error<br />9 - Pass                |
| 6        | Check Inventory   | 10, 11         |                10 - Error<br />11 - Pass               |
| 7        | Purchase Beverage | 12, 13, 14, 15 | 12 - Pass<br />13 - Pass<br />14 - Pass<br />15 - Pass |