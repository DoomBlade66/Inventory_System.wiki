### How it works?
The inventory system starts by creating a size and then creating an array with that size.
```c

//Inventory

#macro INVENTORY_SIZE 9

global.INVENTORY = array_create(INVENTORY_SIZE,-1);
```
That would be the same as:
```c
global.INVENTORY = [-1,-1,-1,-1,-1,-1,-1,-1,-1]
```

### Items

Using an enum, we can create a list of integers that hold the 'id' of an item.

```c

//Items correspond with image_index of o_item_pickup
enum items{
	ball,
	paper,
}
```
this is similar to saying:

```c
ball = 0;
paper = 1;
```
**NOTE:** enums and macros can not be edited after they are first created at runtime. for documentation, look [here](https://manual.gamemaker.io/monthly/en/#t=GameMaker_Language%2FGML_Overview%2FVariables%2FConstants.htm&rhsearch=enums&rhhlterm=enums)

Also, for documentation on global variables, look [here](https://manual.gamemaker.io/monthly/en/#t=GameMaker_Language%2FGML_Overview%2FVariables%2FGlobal_Variables.htm&rhsearch=global&rhhlterm=global)


