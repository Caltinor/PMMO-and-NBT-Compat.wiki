# Basic Structure

The basic JSON components of all the requirement files consists of each item/block regsitryKey as a base node.  Under each node are required two keys:

* `"summative"` which determines if passing requirements add up (`true`) or only use the highest (`false`)
* `"values"` which is an array of elements.  each element is it's own unique evaluation

```json
{
	"examplemod:exampleitem": {
		"summative": false,
		"values": [
			{
				"type": "id",
				"key": "nbt_key",
				"predicate": 
				{
					"operator": "EQUALS", 
					"comparator": 0
				},
				"value": { "mining": 10, "smithing": 5 }
			},
			{
				"type": "compound",
				"key": "compound_key",
				"sub_reference": {
					"type": "id",
					"key": "nbt_key",
					"predicate":
					{
						"operator": "GREATER_THAN", 
						"comparator": 9
					},
					"value": { "mining": 10, "smithing": 5 }
				}
			},
			{
				"type": "list",
				"key": "list_key",
				"index": 0,
				"sub_reference": {
					"type": "id",
					"key": "subobject_key_or_item_value",
					"predicate":
					{
						"operator": "EXISTS"
					},
					"value": { "mining": 10, "smithing": 5 }
				}
			}	
		]
	}
}
```
# Base Elements

Values consist of base elements which consist of the following required components:

* `"type"` with acceptable values of `id`, `compound`, and `list`.  
* `"key"` which refers to the NBT compound key corresponding to the item

Depending on the type, certain additional keys are required:

* for `id`
>* `"predicate": {}` which defines how the value is to be evaluated
>* `"value": {}` which is PMMO's default values structure eg `{ "mining": 5 }`
* for `list`
>* `"index"` which points to a specific position in the list or, if `-1` is used, scans all elements
* for `compound` and `list`
>* `"sub_reference"` contains another base element that describes what is contained in the compound or list.  This is how nested structures can be isolated in your JSON

# Special Functions

## Predicate Key
The predicate key has one required key `"operator"` and one conditional key `"comparator"`

* Options for `"operator"` include 
>* `"EQUALS"`, `"GREATER_THAN"`, `"LESS_THAN"`, `"GREATER_THAN_OR_EQUAL"`, `"LESS_THAN_OR_EQUAL"`, `"EXISTS"`
* `"comparator"` is the value which is being compared to the value from the NBT key.  for example if the operator were `LESS_THAN` and the key were for `damage` and the comparator were 10, the values in the `value` key would only apply when the damage was below 10.
`"comparator"` is conditional in that is is required for all but `EXISTS`.  this operator returns true if the key in the JSON exists in the NBT at the nested location specified.

## Lists of Compounds
There may be cases where a compound is the sub_reference type of a list.  when this occurs, there are no keys.  

* use `""` as the `"key"` in list sub_references of type `compound`

# Break Exception
the json `req_break_nbt` has one difference from the other jsons.  Under the registryKey node but before the `summative` and `values` keys are two required keys `item` and `tile`.  See below for basic structure
```json
{
   "examplemod:exampleblock": {
      "item": {
         "summative": false,
         "values": []
      },
      "tile": {
         "summative": false,
         "values": []
      }
   }
}
```