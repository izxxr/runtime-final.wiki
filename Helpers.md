These are few helpers to aid specific use cases when dealing with final marked classes.

### `is_final(target)`
Indicates whether a class or method is final.

**Parameters:**
- target: The class or method to check for.

**Returns:** `bool`

### `get_final_methods(target)`
Gets the final methods of given class.

**Parameters:**
- target (`type`): The class or method to check for.

**Returns:** `tuple` (The tuple of function objects marked as final)