all your items need to go in items.lua (uGM/gamemode/database/items.lua)

`
uGM_items["table1"] = {
					name	= "A Normal Table",
					desc	= "The finest of ikea furnature",
					ent		= "item_basic",
					prices	= {
						buy		= 18,
						sell	= 8,
					},
					model	= "models/props_c17/FurnitureTable002a.mdl",

					use 	= 	function(ply, ent)
								end,

					spawn 	= 	function(ply, ent)
									ent:SetItemName("table")
									print("Hello!")
								end,
					skin = 0,
					buttonDist=130,`