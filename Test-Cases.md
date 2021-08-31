| ID | Name                                   | Description                                                                  | Req. No. |
|----|----------------------------------------|------------------------------------------------------------------------------|----------|
| 1  | testAddRecipe()                        | Test add recipes to the coffee maker                                         | 2        |
| 2  | testAddRecipeMoreThanThree()           | Test add recipes more than 3                                                 | 2        |
| 3  | testAddDuplicateRecipe()               | Test add a duplicate recipe                                                  | 2        |
| 4  | testDeleteRecipe()                     | Test delete a recipe                                                         | 3        |
| 5  | testDeleteNonExistentRecipe()          | Test delete a recipe that doesn't exist                                      | 3        |
| 6  | testEditRecipe()                       | Test edit a recipe                                                           | 4        |
| 7  | testEditNonExistentRecipe()            | Test edit a recipe that doesn't exist                                        | 4        |
| 8  | testAddInventory()                     | Test add valid inventory to the coffee maker                                 | 5        |
| 9  | testAddInventoryException()            | Test add invalid inventory to the coffee maker                               | 5        |
| 10 | testCheckInventory()                   | Test check inventory and add valid inventory to see if its changed           | 6        |
| 11 | testCheckInventoryException()          | Test check inventory and add invalid inventory to see if its doesn't changed | 6        |
| 12 | testMakeCoffee()                       | Test making a beverage with a valid recipe                                   | 7        |
| 13 | testMakeCoffeeWithNotEnoughMoney()     | Test making a beverage with a valid recipe with not enough money             | 7        |
| 14 | testMakeCoffeeWithNotEnoughInventory() | Test making a beverage with a valid recipe with not enough inventory         | 7        |
| 15 | testMakeCoffeeWithNonExistentRecipe()  | Test making a beverage with an invalid recipe                                | 7        |