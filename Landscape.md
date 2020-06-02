# Overview

###  There aren't much landscape for this CIV's first version, there are only land and water. 

# What does each land do?

## Land

![Landscape_Custom_land](https://github.com/juneyi3166/Scratch_SidMeier-sCiv/blob/master/Land_Costum_land.PNG)

  - Land is where settlers build the city
  - Land is how basic units travel
  - Land is where buildings are built

## Water

![Landscape_Custom_water](https://github.com/juneyi3166/Scratch_SidMeier-sCiv/blob/master/Land_Costum_water.PNG)

  - Basic unit cannot cross water
  - Buildings cannot be built on water

# Implementing

## Variables required

  - Floor stat : shows what kind of terrain the floor is (stored as a Integer; ex: 0 is land, 1 is water)
  - FloorID : shows what floor it is (stored as two Integer; ex: 1 2, 2, 5)
  - X for floor : X coordinate for floor
  - Y for floor : Y coordinate for floor

## Code #1

### The Code: 
  ![Landscape_Code1](https://github.com/juneyi3166/Scratch_SidMeier-sCiv/blob/master/Land_Code1.PNG)

## Implement/explanation

  ### Main idea

    - Set a x and y coordinates for floors
    - Make 285 copies of floor

  ### What does this code do?

    1. When flag is clicked
    2. Switch custom to land, then hide
    3. Set x for floor to -225 and y for floor to 175 then go to (-225, 175)
    4. Create 285 clones of floor

## Code #2

### The Code: 
  ![Landscape_Code2](https://github.com/juneyi3166/Scratch_SidMeier-sCiv/blob/master/Land_Code2.PNG)

## Implement/explanation

  ### Main idea

    - If x for floor is bigger than 225, change y for floor by -25 and set x for floor to -225

  ### What does this code do?

    1. When flag is clicked
    2. Repeat until y for floor is less then -175
    3. If x for floor is bigger than 225
    4. Change y for floor by -25 and set x for floor to -225

## Code #3

### The Code: 
  ![Landscape_Code3](https://github.com/juneyi3166/Scratch_SidMeier-sCiv/blob/master/Land_Code3.PNG)

## Implement/explanation

  ### Main idea

    - Randomly choose floor stat(whether the floor is going to be land or water)
    - Place a floor then give floor id

  ### What does this code do?

    1. When floor starts as a clone (when it's cloned)
    2. Set a floor stat between 0 to 2
    3. If floor stat is 1 or 2, set floor stat to 1
    4. If floor stat is 0, change floor to water
    5. Else, change it to land
    6. Place floor to (x for floor, y for floor)
    7. Set floor id by dividing x for floor and y for floor by 25 (example, if x for floor is 100 and y for floor is 100, 
    then id becomes 100/25 = 4, so id = 4 4)
    8. Show the cloned floor
    9. Change x for floor by 25