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
  - buildings cannot be built on water

# Implementing

## Variables required

  - floor stat : shows what kind of terrain the floor is (stored as a Integer; ex: 0 is land, 1 is water)
  - floorID : shows what floor it is (stored as two Integer; ex: 1 2, 2, 5)
  - x for floor : X coordinate for floor
  - y for floor : Y coordinate for floor

## Code #1

### The Code: 
  ![Landscape_Code1](https://github.com/juneyi3166/Scratch_SidMeier-sCiv/blob/master/Land_Code1.PNG)

## Implement/explanation

  ### Main idea

    - set a x and y coordinates for floors
    - make 285 copies of floor

  ### What does this code do?

    1. when flag is clicked
    2. switch custom to land, then hide
    3. set x for floor to -225 and y for floor to 175 then go to (-225, 175)
    4. create 285 clones of floor