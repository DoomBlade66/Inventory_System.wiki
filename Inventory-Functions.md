## inventorySearch(_id)

### Overview

inventorySearch(_id) will look through the [INVENTORY](https://github.com/DoomBlade66/Inventory_System/wiki/Inventory-Variables) array, and see if there is a value equivalent to the _id parameter. If there is, it will return the index it was found, and if it can't find an index with the _id, it will return -1.

### Code
```c

function inventorySearch(_id){
	for (var i = 0;i < INVENTORY_SIZE;i += 1){
		if global.INVENTORY[i] = _id{
			return(i);
		}
	}
	return(-1);
}
```

## inventoryAdd(_id)

### Overview

inventoryAdd(_id) will first look for an [INVENTORY](https://github.com/DoomBlade66/Inventory_System/wiki/Inventory-Variables) array index with no items(-1) and if it finds it, it will replace that index's value with _id and return true. If it can't find an empty slot, it will simply return false.

### Code
```c

function inventoryAdd(_id){
	var _index = inventorySearch(-1);
	
	if _index != -1{
		global.INVENTORY[_index] = _id;
		return true;
	}
	return false;
}
```

## inventoryRemove(_index)

### Overview

inventoryRemove(_index) will simply replace the index's value with -1(no item).

### Code
```c

function inventoryRemove(_index){
	
	global.INVENTORY[_index] = -1;
}
```

## inventoryRemoveType(_id,_amt)

### Overview

inventoryRemoveType(_id,_amt) will loop through the [INVENTORY](https://github.com/DoomBlade66/Inventory_System/wiki/Inventory-Variables) array and remove (_amt)# of the _id from it.


### Code
```c

function inventoryRemoveType(_id,_amt){
	
	for (var i = 0;i<_amt;i++){
		var _index = inventorySearch(_id)
		
		if _index != -1{
			global.INVENTORY[_index] = -1;
		}
	}
}
```

## inventoryDraw(x_pos,y_pos)

### Overview

inventoryDraw(x_pos,y_pos) will draw the items of the inventory on the screen based on four things: the x_pos parameter, y_pos parameter, [global.SLOTSIZE](https://github.com/DoomBlade66/Inventory_System/wiki/Inventory-Variables), and the amount of slots in [global.INVENTORY](https://github.com/DoomBlade66/Inventory_System/wiki/Inventory-Variables).

### Code

```c

function inventoryDraw(x_pos,y_pos){
		for (var i = 0;i < INVENTORY_SIZE;i++){
		
		var xx = (i * global.SLOTSIZE)+x_pos;
		var yy = y_pos;
		
		if global.INVENTORY[i] != -1{
			draw_sprite(s_items,global.INVENTORY[i],xx,yy);
		}
	}
}
```