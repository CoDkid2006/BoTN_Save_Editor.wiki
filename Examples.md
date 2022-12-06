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
This is the most basic example. Loading and saving a save. Useful for checking bit similarity and new data blocks when the game updates
```
x=NephelymSaveEditor(save_in)
x.save(save_out)
```

## Example 2: Change Race, Sex, Name of player or Nephelym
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

x.save(save_out)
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

## Example 4: Listing all Nephelyms
Getting a list of Nephelyms easy as they are stored in a list, and the Nephelym class has a custom print function to help identify them. There are 2 blocks in the save struct that store Nephelyms. the palyermonster block and the offspringbuffer.
### PlayerMonster
This block contains all Nephelyms current in your possession and includes the breeder. Unless modified, the player is always the first index
```
x=NephelymSaveEditor(save_in)
for neph in x.nephelyms:
    print(neph)
```
### OffspringBuffer
This block contains all Nephelyms not yet born for pregnant Nephelyms. Everything about the Nephelym are determined at conception. This block may have more Nephelyms than your Current number of Pregnant Nephelyms if a pregnant Nephelym was released.
```
for neph in x.offspringbuffer:
    print(neph)
```

## Example 5: Exporting Nephelym to preset
This feature allows for the exportation of a Nephelym or Spiritform to a preset. The second argument for output_folder is optional, and leaving it black will export the preset to the same folder as the editor.
```
x = NephelymSaveEditor(save_in)
breeder = x.nephelyms[0]
output_folder = preset_folder # optional argument

# Export Breeder to Preset
nephelym_to_preset(breeder, output_folder) # export to output_folder

#Export Spiritform to Preset
nephelym_to_preset(x.playerspiritform) # export to editor location
```

## Example 6: Swapping Player default form
In the game the players default for is determined by the Guid specified in the save. To change the default all that is needed is to change the guid the game looks at. WARNING if using another Nephelym as your new base, do NOT delete it. Deletion will cause the game to crash on next instance of loading the nephelym.
```
x=NephelymSaveEditor(save_in)

# Change player to first Nephelym aqcuired
x.set_player_nephelym(x.nephelyms[1].guid)

x.save(save_out)
```

## Example 7: Adding Traits and Changing Stats
Normally the max number of traits a Nephelym can have up-to is 15. Additionally, the Breeder normally can not have traits. But we can change that. Rarity is determined by stat level and number of traits, when breeding. The inverse is true for wild Nephelym.
```
x=NephelymSaveEditor(save_in)

breeder = x.nephelyms[0]

# Big dick mode. Default is adding trait level 3
breeder.add_trait('hung')

# Give breeder busty level 2
breeder.add_trait('busty', '2')

# Change Rarity to Legendary
breeder.change_stat_level('rarity', 'A')

# Set fertility to max level
breeder.change_stat_level('fertility', 'S')

# Remove Traits, correct level will need to be specified.
breeder.remove_trait('slender')
breeder.remove_trait('feral')

# Changing Size has own function so only one size is used at a time. It's possible to have multiple but smallest is used for animations.
# Changing the Breeder size will not reflect in over world exploration. Additionally, game will softlock on some animations with wild/vagrant nephelyms.
# It Is Highly recommended to keep the player normal size
breeder.change_size('large')

x.save(save_out)
```
## Example 8: Optimizing Offspring Buffer
The Quickest way to raise world level is to release pregnant Nephelyms. However the game in it's current state doesn't remove the child from the offspring buffer when the pregnant mother is removed, either from releasing, quest completion, or ascending. This causes the save game to become bloated with Nephelyms being stuck in limbo, unable to be born and unable to be removed.
'''
x = NephelymSaveEditor(save_in)

#Create a list of all valid offspring ids
valid_offsprings = [parent.offspringid for parent in x.nephelyms]

#loop over offspring and check if id is still valid. A copy is used because modifying the size of a list inside of a loop causes issues.
for offspring in x.offspringbuffer.copy():
    if offspring.guid not in valid_offsprings:
        x.offspringbuffer.remove(offspring)

x.save(save_out)
'''
