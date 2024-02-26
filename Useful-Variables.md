# Highest DPS
To obtain from Details the Highest DPS from the last fight:
```
function()
 local function GetDetailsDamage()
 local combat = Details:GetCurrentCombat()
 local damageContainer = combat:GetContainer (DETAILS_ATTRIBUTE_DAMAGE)
 local actorsAmount = GSE.NewTable()
 for i, actor in damageContainer:ListActors() do
 local amount = actor.total
 if (amount and amount >= 1) then
 local tempTable = GSE.NewTable()
 tempTable["name"] = actor:name()
 tempTable["total"] = amount
 tinsert(actorsAmount, tempTable)
 end
 end
 table.sort (actorsAmount, function(a,b) return a.total > b.total end)
 return actorsAmount
 end
 if GetNumGroupMembers() < 1 then
 return "@player"
 end
 -- Change the 2 in this next line to a 3 for Second Highest DPS
 local detailsUnitName = GetDetailsDamage()[2].name
 local unitName = detailsUnitName
 local prefix = IsInRaid() and "raid" or "party" 
 for k=1, GetNumGroupMembers() do
 local unit = prefix..tostring(k)
 local unitFullName = UnitName(unit)
 if not GSE.isEmpty(unitFullName) then
   if string.sub(unitName, 1, string.len(unitFullName)) == unitFullName then
    return "@" .. unit
   end
 end
end
 return "@player"
end
```

# Tank
Find first Tank in group/raid
```
function()
 if GetNumGroupMembers() < 1 then
 return "@player"
 end
 local prefix = IsInRaid() and "raid" or "party" 
 for k=1, GetNumGroupMembers() do
 local unit = prefix..tostring(k)
 if UnitGroupRolesAssigned(unit) == "TANK" then
 return "@" .. unit
 end
 end
end
```