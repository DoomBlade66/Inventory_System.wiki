### inventorySearch(_id)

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

### inventoryAdd(_id)

```c

function inventoryAdd(_id){
	var _slot = inventorySearch(-1);
	
	if _slot != -1{
		global.INVENTORY[_slot] = _id;
		return;
	}
	return;
}
```

### inventoryRemove(_slot)

```c

function inventoryRemove(_slot){
	
	global.INVENTORY[_slot] = -1;
}
```

### inventoryRemoveType(_id,_amt)

```c

function inventoryRemoveType(_id,_amt){
	
	var _slot = inventorySearch(_id);
	
	for (var i = 0;i<_amt;i++){
		
		if _slot != -1{
			global.INVENTORY[_slot] = -1;
		}
	}
}
```