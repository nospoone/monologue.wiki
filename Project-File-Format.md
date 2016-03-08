Monologue's project file format is a simple, "one object" JSON file. It is split into multiple sections:

---

### Project
```json
"project" : {
	"name" : "Holobunnies",
	"state" : {
		"position" : {
			"X" : 0,
			"Y" : 0
		},
		"zoom" : 1,
		"currentTree" : 0
	},
	"variables" : [{
		"displayName" : "Variable 1",
		"origin" : "game",
		"validation" : "int",
		"set" : true,
		"get" : true,
		"id" : 0
	}],
	"customVariables" : [{
		"displayName" : "Custom Variable 1",
		"origin" : "custom",
		"validation" : "int",
		"set" : true,
		"get" : true,
		"id" : 0
	}],
	"languages" : [{
		"displayName" : "English (en-US)",
		"code" : "enUS"
	}, {
		"displayName" : "Français (fr-CA)",
		"code" : "frCA"
	}],
	"treeCategories" : [{
		"displayName" : "Tree Category",
		"id" : 0
	}],
	"characters" : [], //_Holobunnies_Specific
	"voices" : []      //_Holobunnies_Specific
}
```

#### Top Level

Property | Purpose
:---|:---
`name` | Project name. Used in the title bar.
`state` | Stores the state the editor is in (to load it back up when it restarts)
`variables` | Stores the game-defined variables
`customVariables` | Stores the project-defined variables
`languages` | Stores the languages available for the project
`treeCategories` | Stores the categories the trees can be sorted under.

#### `state`

Property | Purpose
:---|:---
`position` | Stores the X/Y position of the canvas
`zoom` | Stores the canvas zoom
`currentTree` | Stores which tree (its `id`) is currently visible

#### `variables` & `customVariables`

Property | Purpose
:---|:---
`displayName` | Stores the name the variable is shown as
`origin` | Used to categorize variables (_a bit Holobunnies specific - we have different types of variables that come from the game_)
`validation` | Used to determine the variable's type
`get` | Used to determined if the variable can be evaluated through a branch node
`set` | Used to determined if the variable can be set through a set node
`id` | Used to identify the variable

#### `languages`

Property | Purpose
:---|:---
`displayName` | Stores the language name
`code` | Used to identify the language

#### `treeCategories`

Property | Purpose
:---|:---
`displayName` | Stores the tree category name
`id` | Used to identify the tree category

### Trees
```json
"trees": [{
	"id": 0,
	"categoryId": 0,
	"displayName": "Test Tree",
	"nodes": [{
		"id": 0,
		"type": "text",
		"name": "NPC Name",
		"link": 2,
		"trueLink": 1,
		"falseLink": 4,
		"variable": "5",
		"condition": ">",
		"value": "12",
		"voice": "", //_Holobunnies_Specific
		"operation": "=",
		"editor": {
			"X": 0,
			"Y": 0
		}
	}]
}]
```

#### Top Level

Property | Purpose
:---|:---
`id` | Used to identify the tree
`categoryId` | Used to determine which category this tree belongs to
`displayName` | Stores the name the tree is displayed as
`nodes` | Stores nodes as an array

#### `nodes`

Property | Purpose
:---|:---
`id` | Used to identify the node
`type` | Used to determine of which type this node is. Can be `text`, `set` or `branch`.
`name` | Text field (_a bit Holobunnies specific: we use it to show the name above the dialog box_)
`link` | Which node (its `id`) this node is linked to
`trueLink` | Which node (its `id`) this node is linked to, if the statement evaluates to true (only for `branch`)
`falseLink` | Which node (its `id`) this node is linked to, if the statement evaluates to false (only for `branch`)
`condition` | Which condition to use for the comparaison (only for `branch`, can be `>`, `>=`, `<=`, `<` `==`, `!=`)
`operation` | Which operation to perform on the variable (only for `set`, can be `=`, `-`, `+`)
`variable` | Which variable (its `id`) this node affects (only for `branch` and `set`)
`value` | For `set`: Which value to set the variable to. For `text`: Text field (_we use it to store the dialog text_)
`voice` | (_Holobunnies specific: we use it to store the voice sounds played when showing the dialog_)
`editor` | Stores the X/Y position of the node, relative to the top left of the tree.

### Translations
```json
"translations": [{
	"enUS": [{
		"flag": "$T0N0",
		"content": "I like trains"
	}]
}, {
	"frCA": [{
		"flag": "$T0N0",
		"content": "J'aime les trains"
	}]
}]
```

#### Top Level

Property | Purpose
:---|:---
`{languageCode}` | Used to identify the language

#### `{languageCode}`

Property | Purpose
:---|:---
`flag` | Flag used when exporting the Firetongue TSVs
`content` | Content for the flag