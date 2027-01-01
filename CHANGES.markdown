# Brewken Changelog

This change log is for high-level user-visible changes to Brewken, intended for consumption by the typical end-user.
Note however that we also process it into a Debian-compliant text change log, so we need to keep the format consistent.
In particular, the Release Timestamp section is needed as part of this (and you need to be meticulous about the date
format therein, otherwise you'll get, eg, no-changelogname-tag error from rpmlint).  You get problems if you set the
release timestamp to be a date in the future, and I'm guessing nobody cares about the exact time of day a release
happens, so I'm now setting it to a slightly arbitrary time early in the morning.

## Forthcoming in future releases
* Shopping Lists
* We'll list other new features here...

## v5.5.0
New screens showing which recipes you can brew with the ingredients you have in stock.  Better importing of BeerXML files.  Various corrections to calculations, and lots of other bug fixes.  Swedish translations have been updated by Jonatan Nyberg.

NOTE: When you upgrade, some figures on your existing recipes will change.  In particular, the efficiency on many of them will be lower, though OG, FG and ABV will usually stay the same.  See the first few items under Bug Fixes for details.

### New Features
* **Brew-Ready Beers:** new window (on the Tools menu) listing which of your recipes you can brew with the ingredients you have in stock, and how many ingredients are missing for the others.
* **Stock Check:** new tab on the recipe, showing how much of each ingredient you have in stock and how much you would need to buy to brew one or more batches.  It can be printed with the recipe.
* **Assume always on hand:** tick this on an ingredient (eg water treatment salts) if you always have plenty, and don't want to track stock of it.
* **Stock purchases:**
  * Something you've ordered but not yet received is now shown as "on order", rather than being counted as stock.
  * You can now export stock purchases to, and import them from, dotBeer files.
* **Yeast packet size:** you can now say how much yeast is in a packet (eg 11.5 g), so that stock and recipes can use different measures (eg packets and grams) for the same yeast.  Amounts in printouts, brew day instructions and the pitch rate calculator are shown in packets too. [731](https://github.com/Brewtarget/brewtarget/issues/731)
* **Pitch rate calculator:** you can now say how many cells are in a packet of yeast, and the calculator will tell you how many packets your recipe needs.  If you don't, it now assumes dry yeast has 10 billion viable cells per gram, in line with what producers say, instead of 20 billion.  So it will suggest twice as much dry yeast as before.  New liquid yeast now counts as 100% viable, instead of 97%.
* **BeerXML import:** many more files from other programs can now be read in.  Common mistakes are corrected, and you are shown what was changed or ignored so you can check it.  If a file still can't be read, the message says what's wrong and on which line.
* **Exporting:** the File menu now has separate items for exporting the current recipe, whatever is selected in the tree, and everything in the database.
* **Top-up water** is now part of the recipe rather than the equipment, and is taken into account on the Water tab.  You can record in the brew log how much you actually added. [1232](https://github.com/Brewtarget/brewtarget/issues/1232)
* **Beer color:** more accurate color, now shown in a glass whose width you can adjust. [1175](https://github.com/Brewtarget/brewtarget/issues/1175)
* **Bitterness:** new Mosher and Burch IBU formulas.  There is also a warning symbol on the IBU label if the formula you've chosen isn't suited to the recipe (eg because of the pH). [1213](https://github.com/Brewtarget/brewtarget/issues/1213)
* **Kettle souring:** a "Souring Wort" mash step can now come after the sparge, and is properly covered in the brew day instructions. [368](https://github.com/Brewtarget/brewtarget/issues/368)
* **Totals and strike water:** the total amounts of grain and hops, and the strike water, are now shown on the recipe's tabs.  Totals are also on the printout and brew day instructions. [917](https://github.com/Brewtarget/brewtarget/discussions/917)
* **Refractometer tool:** now has a wort correction factor and a choice of formulas. [1228](https://github.com/Brewtarget/brewtarget/issues/1228)
* **Priming calculator:** can now prime with speise or krausen, and is more accurate. [1229](https://github.com/Brewtarget/brewtarget/issues/1229)
* **Typing in amounts:** many more ways of writing amounts are recognised, eg "10 grams", "1 lb 4 oz", "1 1/2 lb" and "1h30".  You can use either "." or "," as the decimal separator (except where it would be a thousands separator in your country).
  * If the units aren't recognised, the amount is no longer accepted.  Previously the units were ignored, so "10 grams" could be treated as 10 kg.
  * "gal", "pt", "fl oz", etc now mean US measures unless your settings are for Imperial.  Previously, if you used metric, they usually meant Imperial.
* **Units & Precision options:** now has a simple mode, where you set everything to Metric or US Customary in one go, as well as the detailed choices in advanced mode.
* **Merge selected:** when you merge duplicate ingredients, styles, etc, you can now choose which value to keep for each thing that differs (eg numbers from one and notes from another), and merge more than two at once.  Locked items are no longer deleted. [1260](https://github.com/Brewtarget/brewtarget/issues/1260)
* **Creating a recipe:** you can now choose its mash, boil and fermentation when you name it.
* **Past Brews:** new sub-menu on the Recipe menu, listing all the brew logs for the current recipe.
* **Wheat** is once again a type of yeast, as it was in older versions. [1170](https://github.com/Brewtarget/brewtarget/issues/1170)
* **Fields that have moved** (what you had before is copied when you upgrade):
  * The boiling point of water is now on the Formulas tab of the options, as it depends on where you are, not on your equipment.
  * Sparge temperature and pH are now only on the sparge step, not on the mash as well.
  * Fermentables have a producer, but no longer a supplier.  If you want to record where you bought something, put it on the stock purchase.
  * We've dropped the "Bitterness of pre-hopped extracts" field, as it was more confusing than helpful.

### Bug Fixes
* **Efficiency:** various corrections to how efficiency is defined and calculated.  We now consistently use brewhouse efficiency, ie the percentage of the grain's potential sugar that ends up in the fermenter.  Previously, a recipe's efficiency was sometimes treated as being into the kettle, and extract and sugar were counted in brew logs but not in recipes.
  * When you upgrade, the efficiency on each recipe whose equipment has kettle losses is lowered to allow for this, eg from 70% to 64.8% for 25 L with 2 L of losses.  This is so that OG, FG and ABV stay the same: your recipes haven't changed, just the way we show the efficiency.  The same goes for the default efficiency for new recipes, and the recipes we supply.  Existing brew logs still show the efficiency that was expected at the time.
  * Extract and sugar don't depend on efficiency.  So, if you have kettle losses, recipes that use them will have a higher OG than before, as we were deducting the losses twice.
  * If you copied a recipe's efficiency from the brewhouse efficiency in a brew log, and the recipe doesn't use extract or sugar, it was right before and you should set it back to that figure.  (The recipe's OG was too low, and this will correct it.)
  * In brew logs, brewhouse efficiency will be lower than before if the recipe uses extract or sugar.  It isn't shown if most of the sugar comes from these, as it isn't then a meaningful measure.  To keep things simple, brew logs no longer show the efficiency into the kettle.  "Projected OG" tells you how well the mash went.
  * If you import a recipe that was exported by an older version, its efficiency is not changed, so its OG will be higher than before.
* **Mash volumes:** flaked cereals, rice hulls and similar adjuncts are now counted as grain in the mash.  Recipes that use them will have lower calculated volumes than before, so you might need to click Auto-Adjust in the mash editor.
  * If your equipment doesn't say how much water the grain absorbs, we now assume 1.04 L/kg (0.5 qt/lb), rather than 1.09 L/kg.
* **Top-up water:** gravity, color and IBUs now properly allow for water added to the fermenter.
* **Priming sugar** no longer counts towards the OG and FG of a recipe.
* **Mash pH:** salts and acids added later than the mash (eg in the kettle) no longer count towards the mash pH.
* **IBUs:** the Noonan formula gave wrong results for boil times over 60 minutes.
* **Mash hop and first wort hop adjustments** could be misread in some countries, including Germany, Italy, the Netherlands, Denmark, Portugal and Brazil, making IBUs far too high.  If you live in one of these countries and changed these adjustments (on the Formulas tab of the options), please check they are correct.
* **Fluid ounces per ounce and gallons per ounce** (eg for mash thickness, or grain or hop absorption) were converted wrongly.  We can't tell which existing values are wrong, so please check any that you entered in these units, or that came from a BeerJSON or dotBeer file using them. [1248](https://github.com/Brewtarget/brewtarget/pull/1248)
* **Brew logs:** various corrections, including to projected OG, ABV, and which results are shown as higher or lower than expected.  Existing brew logs are corrected where possible.
* **Gravity correction tool:** the amount of sugar it said to add was too low.  It now also allows for top-up water, and for extract or sugar added later in the boil.
* **Yeast** is now added in fermentation by default, rather than in the mash, and is no longer missing from the brew day instructions.  Existing recipes are corrected, except for bacteria and mixed cultures (which could be for souring).
* **Supplied recipes, ingredients and styles:** corrected mistakes in several recipes (eg not enough water, or wrong hop addition times), filled in missing details for hops and styles, and fixed wrongly-shown accented characters.  If you already have these, they are corrected when you upgrade, but anything you have changed yourself is left alone.
* **Fermentable yields:** every fermentable now has to have a yield (which can be 0, eg for rice hulls), and yields that can't be right are no longer accepted. [1164](https://github.com/Brewtarget/brewtarget/issues/1164)
* **Reading and writing files:** various fixes to reading and writing BeerXML, BeerJSON and dotBeer files, to improve robustness and handling of edge cases.
  * Re-importing something you already have is now much less likely to give you a duplicate.
  * If there's a problem part-way through importing a file, nothing is imported from it.
  * Liquid yeast in BeerXML files from other programs was read in as a weight (eg 125 ml became 125 g), and an imported recipe could be given the boil or fermentation of another one with the same name.  You might want to check recipes you imported with an earlier version.
* **Deleting:** we now warn you if deleting a recipe or folder will also delete snapshots and brew logs.  A folder can no longer be deleted if it contains something that is locked, or an ingredient, style, etc that is used in a recipe.
* **Merging water profiles** could change the wrong one in a recipe.  If you have merged any, please check the base and target water of the recipes that used them.
* **Recipe snapshots:** older snapshots could lose their connection to the recipe when you restarted the program.
* **Keyboard shortcuts:** corrected ones that clashed or were mistranslated. [1246](https://github.com/Brewtarget/brewtarget/issues/1246)
  * The shortcut for the Yeasts window is now Ctrl+Shift+Y, as Ctrl+Y is Redo on Windows.
  * Shortcuts are now the same in all languages, so some have changed in Catalan, Danish, Polish and Spanish.
* **Translations:** corrected many old translations, and restored Danish ones that had been lost.  Units, such as "days", are now shown in your language.
* **Prices** in currencies that don't have 2 decimal places (eg Japanese yen or Kuwaiti dinar) were wrong.  Existing prices are corrected.
* **Taste rating** on a recipe can now have decimals, or be left blank. [1186](https://github.com/Brewtarget/brewtarget/issues/1186) [1222](https://github.com/Brewtarget/brewtarget/issues/1222)
* **Creating new items:** ingredients, stock purchases, etc now open directly in the editor, rather than asking you for a name first. [1207](https://github.com/Brewtarget/brewtarget/issues/1207)
* **PostgreSQL:** transferring and upgrading data is more reliable, no longer needs special permissions, and tells you if something goes wrong. [1127](https://github.com/Brewtarget/brewtarget/issues/1127)
* **Problems saving data** (eg because the disk is full) now give you an error message. [1244](https://github.com/Brewtarget/brewtarget/issues/1244)
* Various other minor fixes.

### Release Timestamp
Thu, 31 Dec 2026 05:05:00 +0100

## v5.4.1
Bug fix release

### New Features
None

### Bug Fixes
* Unsatisfied dependency for Brewtarget update in ubuntu 26.04.1 [1217](https://github.com/Brewtarget/brewtarget/issues/1217)

### Release Timestamp
Mon, 7 Dec 2026 05:04:01 +0100

## v5.4.0
Some new features from old issues.  Plus various bug fixes.

NOTE: There is one small breaking change in this release, but which we think does not affect many users.  If you have
      saved a recipe in .beer format with an earlier version of the software, and if that recipe used the "Daniels" IBU
      estimation method, then you will need to edit your file (in any text editor) to add an `s` to change
      `"ibu_estimate_formula": "Daniel"` to `"ibu_estimate_formula": "Daniels"` for the file to be readable in the
      current version of the software.

### New Features
* Snap builds working with strict confinement, ready for the Snap Store
* Various UI improvements inspired by suggestions in the old Brewtarget issue [193](https://github.com/Brewtarget/brewtarget/issues/193):
  - Tables
    - **Show and hide columns:** right-click any column header to get new **Columns** submenu. You can also rearrange columns by dragging their headers. Column choices are remembered between sessions.
    - **Various Extra columns in ingredient lists:** some shown by default, others can be switched on from the header menu.
    - **Last column stretches to fill the table**, so there's no empty strip on the right.
    - **Column widths now remembered** for more tables.
  - Buttons, menus and keyboard
    - **Buttons only active when they can do something**
    - **Right-click menus** on the recipe's ingredient tables and on the mash, boil and fermentation step tables.
    - **Delete key** now removes the selected ingredient or step when that table has focus.
  - Editors
    - **Warning before losing changes:** if you have unsaved edits, Cancel, Escape, closing the window or New will ask before discarding them.
    - **Shared equipment and styles:** Equipment and Style editors now show which recipes use the item.
    - **New Cancel icon:** looks less like a power button.
  - Recipe view: **Notes have their own tab**, with Notes and Taste Notes side by side.
  - Tools
    - **More calculators update as you type**
    - **More Problems are shown in the tool itself rather than in pop-ups**.
* A fermentable added part-way through the boil proper now counts proportionally towards boil gravity [1194](https://github.com/Brewtarget/brewtarget/issues/1194)
  * Most recipes will show slightly fewer IBUs with Tinseth, Rager, Noonan, Daniels or mIBU estimation methods.
  * Because evaporation is now counted, any recipe with a pre-boil size set will drop by about 2.5–3% for a typical 25 L → 20 L boil.
  * Recipes without a pre-boil size don’t change.
* Hop absorption: equipment now has rates for the wort lost with pellet and with leaf hops (Hop absorption (pellets) and Hop absorption (leaf) on the General tab of the Equipment editor).  Kettle hops count as an extra kettle loss, and a recipe's pre-boil volume follows its kettle hops (unless you have set a different pre-boil volume, or the boil is locked).  Existing equipment gets rates of zero, so your existing recipes don't change until you enter your own figures; new equipment, including equipment imported from BeerXML or BeerJSON files (which have no hop absorption fields), uses typical values (7 ml/g for pellets and 5 ml/g for leaf) unless you change them.  Dry hops reduce the packaged volume (see below).  Equipment files now use dotBeer 1.2.0. [616](https://github.com/Brewtarget/brewtarget/issues/616)
* Packaged volume: the recipe tab now shows the volume of beer you can expect to package (Packaged, under Batch Size), ie the batch size less the fermentor loss, what the dry hops hold, and the losses in any aging or packaging vessel (all set in the Equipment editor).  The priming calculator starts from this volume, and so does the final volume in a new brew log. [616](https://github.com/Brewtarget/brewtarget/issues/616)
* Hot liquor tank loss: if your equipment has a hot liquor tank (ie its volume is set in the Equipment editor), the "Heat water" brew day instruction now includes the extra water to allow for its loss.
* Missing translations filled in for all supported languages, so the user interface is now (almost) fully translated.  These new translations are machine-generated and marked for review, so corrections from native speakers are very welcome.
* Manual is now merged into the main code branch instead of hosted in a separate repository
* Water tab: new **Water Agents** choice between treating all the water together at the start of the brew (as before, and the default) and treating the mash and sparge water separately.  When treating separately, each salt or acid goes in the water its addition says (Mash with no step or a non-sparge step = mash water, Mash with a sparge step = sparge water, Boil = kettle), and only what's in the mash water counts towards the mash pH.  Auto-Adjust splits each salt between mash and sparge water in proportion to their volumes.  Recipe files now use dotBeer 1.2.0.
* Mash tun weight and specific heat are now held only on equipment (Mash Tun tab of the Equipment editor), so they are no longer on the Legacy tab of the Mash editor.  When you upgrade, if a recipe's equipment has a mash tun but is missing these figures, they are filled in from the recipe's mash, provided this doesn't change things for other recipes using the same equipment.  (Any mash figures that can't be kept are listed in the log file.)  Importing a BeerXML recipe does the same with TUN_WEIGHT and TUN_SPECIFIC_HEAT on its MASH. [962](https://github.com/Brewtarget/brewtarget/issues/962)

### Bug Fixes
* Compile error with latest versions of Qt
* Brew log volumes now match the recipe's target pre-boil volume and batch size, rather than showing less wort into the fermenter when the mash doesn't have enough water.  Instead, "Brew It" warns if the mash water won't give the target pre-boil volume, and Scale Recipe no longer empties the mash water. [534](https://github.com/Brewtarget/brewtarget/issues/534)
* PostgreSQL Driver not loaded [757](https://github.com/Brewtarget/brewtarget/issues/757)
* Batch size uses fermenter size not Target Batch Size [938](https://github.com/Brewtarget/brewtarget/issues/938)
* Drop-down lists of types, forms, stages etc (eg yeast type, hop form), and Yes/No values, were always shown in English, regardless of the language setting.  They now also update straight away when you change the language. (Part of [1040](https://github.com/Brewtarget/brewtarget/issues/1040))
* Changing the language now updates the whole user interface straight away, rather than only after a restart. [1040](https://github.com/Brewtarget/brewtarget/issues/1040)
* Logging level names on the Options dialog were always shown in English, regardless of the language setting.
* On Windows, Brewtarget fails to start with an error about libz-1.dll not being found [1198](https://github.com/Brewtarget/brewtarget/issues/1198)
* 5.3 Mac Version Crash [1201](https://github.com/Brewtarget/brewtarget/issues/1201)
* In dotBeer files, the "Daniels" IBU method was incorrectly recorded as "Daniel"
* Final volume was always shown as 0 for recipes without equipment.

### Release Timestamp
Sun, 6 Dec 2026 05:04:00 +0100

## v5.3.1
Bug fix release

### New Features

### Bug Fixes
* Taking a recipe snapshot causes a crash (null pointer) [1191](https://github.com/Brewtarget/brewtarget/issues/1191)

### Release Timestamp
Thu, 19 Nov 2026 05:03:01 +0100

## v5.3.0
Several new features, and bug fixes for some long-standing issues.

### New Features
* Remainder of work on: Enhancement - allow per-field selection of displayed decimal places [1098](https://github.com/Brewtarget/brewtarget/issues/1098)
* Additional methods for calculating IBU, including the SMPH IBU formula, which takes into account:
  * the boiling point set on the equipment (eg for brewing at altitude)
  * the expected clarity of the wort going into the fermenter (on the recipe's Boil tab)
  * what happens to the krausen (in the Fermentation Editor).
* We now calculate the IBU of steeped and flameout hops -- see [414](https://github.com/Brewtarget/brewtarget/issues/414) and [774](https://github.com/Brewtarget/brewtarget/issues/774)
* Wort clarity seen on brew day can be recorded in the brew log.
* New fields (eg as mentioned above) are saved in dotBeer files (new in dotBeer 1.1.0).
* Mash water amounts and temperatures (strike water, other infusions, decoctions and sparge water) can now be adjusted to suit the recipe in the Mash Editor, replacing the Mash Wizard and Mash Designer.  Individual amounts and temperatures can be pinned so that only the rest are adjusted.  Optionally, the mash can adjust automatically whenever the recipe changes.
* Mash steps (and mash fields) that don't make sense for the recipe are highlighted
* Remaining points from Mash Designer / Mash Wizard feedback [204](https://github.com/Brewtarget/brewtarget/issues/204):
  * When a mash is kept in sync with its recipe, changing a step temperature now adjusts the rest of the mash straight away.  Typing in an amount or infusion temperature pins it (so it is not overwritten) and adjusts the rest of the mash around it.
  * The Water:Grain column in the table of mash steps now shows the actual mash thickness for the recipe, and a new Mash Volume column shows the volume of the mash (grain plus water) in the tun at the end of each step.
  * The Mash Editor shows how full the mash tun gets and how much wort will be collected, each as a percentage of what the equipment and recipe allow for (including when that is more than 100%).
* Auto-Adjust on the Water tab works out the brewing salts needed to match the target water profile and, optionally, the acid needed to reach a target mash pH.  Optionally, the water agents can adjust automatically whenever the recipe changes.
* Clicking Auto-Adjust (for the mash or the water) can be undone and redone in one step
* Example mash profiles, which are locked so they can be shared between recipes
* Twelve style target water profiles (eg "Pale, Hoppy", "Black, Dry") that Auto-Adjust can match from RO water, and starting profiles for the tap water of eleven well-known cities
* Target mash pH is saved in dotBeer files (as `target_mash_pH` on recipes, new in dotBeer 1.1.0), and defaults to any pH set on the recipe's mash
* Estimated final gravity (and hence ABV etc) can now take account of the mash profile -- temperatures, rest times and ramps, over any number of steps -- using a published kinetic model of starch conversion (Brandam et al 2003), as well as the diastatic power of the grain bill and the mash thickness (see [344](https://github.com/Brewtarget/brewtarget/issues/344) and [779](https://github.com/Brewtarget/brewtarget/issues/779)).  Turn on "Use mash profile in FG calculation" on the recipe's Mash tab.  Existing recipes are unchanged; whether new and imported recipes use it is set in Options > Default Values.

### Bug Fixes
* Late Addition IBU calc wrong [438](https://github.com/Brewtarget/brewtarget/issues/438)
* Changes to equipment profile not picked up by recipes [531](https://github.com/Brewtarget/brewtarget/issues/531)
* Inventory updates don't show inside a recipe [756](https://github.com/Brewtarget/brewtarget/issues/756)
* Water profile adjustment tool issues [970](https://github.com/Brewtarget/brewtarget/issues/970)
* Mash Wizard can give negative temperatures [1039](https://github.com/Brewtarget/brewtarget/issues/1039)
* Removing a hop addition sometimes causes an assert [1113](https://github.com/Brewtarget/brewtarget/issues/1113)
* Input values with more than 1 decimal round to 1 place [1142](https://github.com/Brewtarget/brewtarget/issues/1142)
* Not intuitive how to create new mash on new recipe [1182](https://github.com/Brewtarget/brewtarget/issues/1182)
* Choosing equipment from the drop-down on the recipe tab now offers to set the recipe's batch size and pre-boil size to match it, as dragging the equipment onto the recipe already did (Brewtarget [531](https://github.com/Brewtarget/brewtarget/issues/531)).  Re-selecting the recipe's current equipment (or style, mash, etc) no longer adds an empty step to the undo history.
* Saving changes to equipment now offers to update the batch size and pre-boil size of recipes using it that still had the sizes it previously specified (Brewtarget [531](https://github.com/Brewtarget/brewtarget/issues/531)).  Previously, recipes' pre-boil sizes were changed without asking (even if the recipe's boil was locked or shared) and batch sizes were not changed at all.
* Closing the Mash, Boil or Fermentation Editor with Escape or the window's close button (or quitting with it open) no longer leaves behind the new, unsaved mash, boil or fermentation created by "Edit this mash" etc (Brewtarget [1182](https://github.com/Brewtarget/brewtarget/issues/1182))
* Clicking "New" in the Mash, Boil or Fermentation Editor while editing the new, unsaved one for a recipe now makes the new one for that recipe, rather than one not used by any recipe
* A whirlpool or hop stand step that stays above 81°C (eg 100°C → 92°C, or held at 92°C after a cooling step) is now treated as post-boil, rather than being counted as part of the boil (which made the boil time too long and treated hops added in it as boil additions).  The boil proper now ends as soon as the wort starts to cool, per the dotBeer 1.1.0 rules for boil steps, which also work at altitude.
* Editing a recipe's boil (eg the length of a boil step, the temperature of a hop stand, the pre-boil size, or adding or removing steps) now immediately updates the recipe's calculated volumes, gravities and IBUs.  Previously, these were only updated when something else in the recipe changed.  Also, changes to a boil, mash or fermentation created automatically for a new recipe are now picked up straight away, rather than only after restarting.
* Predicted mash pH on the Water tab was wildly wrong if the recipe had any lactic acid (or acidulated malt or phosphoric acid), as acid amounts were converted with the wrong units.  The mash pH model has also been corrected to scale by the weight of grain rather than mash thickness, and to count all specialty malts rather than just the last one.
* Water agent figures for gypsum (calcium overstated by about 26%), magnesium chloride (no chloride, and a possible crash) and pickling lime were wrong
* Water tab didn't update predicted mash pH when the grain bill changed, and could give wrong figures after switching between recipes

### Release Timestamp
Mon, 16 Nov 2026 05:03:00 +0100

## v5.2.3
More bug fixes.

### New Features
None

### Bug Fixes
* Fixed a regression in 5.2.2 that had the program looking in the wrong place for its config
* Second attempt at fixing "v5.2.0 not working on some older hardware" [1179](https://github.com/Brewtarget/brewtarget/issues/1179)

### Release Timestamp
Thu, 5 Nov 2026 05:02:03 +0100

## v5.2.2
Fix some key bugs in 5.2.0 release.  Start of work on improving decimal place handling.

### New Features
* Enhancement - allow per-field selection of displayed decimal places [1098](https://github.com/Brewtarget/brewtarget/issues/1098)

### Bug Fixes
* v5.2.0 not working on some older hardware [1179](https://github.com/Brewtarget/brewtarget/issues/1179)
* "Error Loading Data" and Recipe UI issue on 5.2.0 [1180](https://github.com/Brewtarget/brewtarget/issues/1180)

### Release Timestamp
Wed, 4 Nov 2026 05:02:02 +0100

## v5.2.1
Fix Mac packaging

### New Features
None

### Bug Fixes
* macOS release bundles fail to launch on clean Apple Silicon systems [1176](https://github.com/Brewtarget/brewtarget/issues/1176)

### Release Timestamp
Mon, 2 Nov 2026 05:02:01 +0100

## v5.2.0
This release changes the version numbering to match that of Brewtarget.  We include various fixes and enhancements, including:
* Improvements to inventory
* Equipment: new "Foundation Water" field for the mash tun, for the space below a false bottom or malt pipe (eg in
  all-in-one systems) that has to be filled before the grain is covered but which drains out with the wort
* Mash and lauter tun losses are now correctly allowed for in the mash wizard's total water
* BeerXML export and import now keep folders (via an extension tag)
* Importing a dotBeer file into a folder now keeps the subfolders given in the file
* When a recipe's pre-boil size is set from equipment whose default pre-boil volume was calculated (eg on import from
  dotBeer or BeerJSON), it is now adjusted for the recipe's boil time
* A boil step with no start/end temperature is now treated as being at boiling (Brewtarget
  [1165](https://github.com/Brewtarget/brewtarget/issues/1165))
* It is no longer possible to drag-and-drop a folder onto itself or one of its subfolders (Brewtarget
  [1157](https://github.com/Brewtarget/brewtarget/issues/1157))
* Exporting a hop, yeast or style with only one end of a range set (eg minimum but not maximum alpha acid) no longer
  creates a dotBeer or BeerJSON file that cannot be imported
* Yeast addition cell counts no longer need to be whole numbers

### Release Timestamp
Sat, 31 Oct 2026 05:02:00 +0100

## v2.0.0

Release 2.0
* Stock rotation support in inventory

### Release Timestamp
Fri, 12 Dec 2025 02:00:00 +0100

## v1.0.0

Release 1.0
* BeerJSON support

### Release Timestamp
Mon, 27 May 2024 05:30:01 +0100

## v0.1.0

New upstream release 0.1.0
* Initial release (Closes: #1)

### Release Timestamp
Sun, 28 Feb 2021 08:46:19 +0100