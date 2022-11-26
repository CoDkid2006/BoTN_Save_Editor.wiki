# EXAMPLES
This page goes over some examples of things to do when programming this save editor.

Examples assume that editor is placed inside of the save game directory.

### Common variables
These are string that will be reused in later examples.
```
save_in       = r'0.sav'
save_out      = r'0_.sav'
preset_folder = r'..\CharacterPresets'
```

## Example 1: Bit Similarity
This is the most basic example. Loading a save and Saving it. Useful for checking bit similarity and new data blocks when the game updates
```
x=NephelymSaveEditor(save_in)
x.save(save_out)
```

## Example 2: Change Race, Sex, Name or player or Nephelym
The Nephelym class have built-in functions for changing theses values easily. All Nephelyms and players are stored in a list, The player is by default the first nephelym in the list. Easiest way to change values is to use string inputs. Invalid combinations in sex and race are automatically fixed. 
```
x = NephelymSaveEditor(save_in)
#All Nephelyms are stored in a list. First index is normally the breeder.
breeder = x.nephelyms[0]

#name: Accepts strings or another nephelym.name as input
breeder.change_name('New name')

#race: Accepts strings or another nephelym.variant.race as input.
breeder.change_race('goblin')

#sex: Accepts strings or another nephelym.variant.sex as input.
breeder.change_sex('futa')
```

## Example 3: Save conversions
As the game matures, older saves become unusable. Save usually can be salvage quite easily, but sometimes you just have to lose all story progress and keep only the old Nephelyms. Worse comes to worse, you can always use cheats.

save_in_new is a save from the current/newer version of the game
```
old_save = NephelymSaveEditor(save_in)
new_save = NephelymSaveEditor(save_in_new)
```

### Option 1: replace header data
This usually works but some things may be broken in the save, like quests.
```
# Copy header data from new save to old save
old_save.header.gvas = new_save.header.gvas

old_save.save(save_out)
```

### Option 2: transfer Nephelyms
Some times the changes are too drastic for a simple header swap. One things to try is just transferring the entire Nephelym block to the new save.
```
# Replace Nephelym block in new save with old save
new_save.nephelyms = old_save.nephelyms

new_save.save(save_out)
```
