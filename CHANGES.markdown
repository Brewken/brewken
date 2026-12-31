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
Bug fixes and new features.
Swedish translations have been updated by Jonatan Nyberg.
Also drop `Drop Fermentable::ibuGalPerLb` which is a rather obscure field that is more confusing than helpful.

### New Features
* Color bar now shows beer glass below, and is adjustable for glass width. [1175](https://github.com/Brewtarget/brewtarget/issues/1175)
* Plain number fields (eg taste rating, total hop oil) no longer show unnecessary trailing zeroes, and you can choose
  the maximum number of decimal places by right-clicking the field label (or column heading)
* New "Past Brews" sub-menu on the Recipe menu lists all the brew logs for the current recipe
* "Brew It!" on the toolbar and Recipe menu now always brews the recipe shown in the main window.  It also now asks for
  confirmation if the recipe is a snapshot rather than the latest version
* Opening a brew log now always switches to the recipe (or recipe snapshot) that was brewed
* Refractometer tool now applies a wort correction factor, which it can measure from a hydrometer reading, and offers a
  choice of Novotný and Terrill formulas for correcting readings during fermentation
  [1228](https://github.com/Brewtarget/brewtarget/issues/1228)
* Priming calculator can now prime with speise (unfermented wort) or krausen, takes its starting values from the current
  recipe, and uses more accurate formulas for residual CO₂ and dry malt extract
  [1229](https://github.com/Brewtarget/brewtarget/issues/1229)
* Yeasts now have an optional packet size (eg 11.5 g for a dry yeast sachet), saying what "1 packet" means when an
  amount of that yeast is measured in packets [731](https://github.com/Brewtarget/brewtarget/issues/731)
* Where a yeast has a packet size, the stock check and "Brew It!" convert between packets and mass or volume, so, eg,
  yeast bought by the gram can be used for a recipe that measures it in packets
* Stock purchases, and what was done with the stock, are now read from and written to dotBeer files.  To export
  particular stock purchases, right-click them in the inventory window and choose Export
* The File menu's "Export to File" is now three items: "Export Current Recipe to File" (which is what "Export to File"
  used to do), "Export Selected to File" (what's selected in the tree on the left) and "Export Everything to File" (the
  whole database, including stock purchases if exporting to dotBeer)
* Where a yeast's stock is measured in packets, "Brew It!" now takes whole packets (eg 2 packets for a recipe needing
  1.5), and the stock check rounds the number of packets to buy up to a whole number
* The recipe printout and brew day instructions show yeast amounts with their equivalent in packets, or in mass or
  volume, when the yeast has a packet size -- eg "2 packets (23 g)" or "23 g (2 packets = 25 g)"
* The pitch rate calculator now uses the current recipe's yeast: it shows how many of the yeast's packets are needed,
  uses the cell count from the recipe for liquid yeast, and compares what the recipe pitches with what is needed
* The stock purchase editor now requires a date ordered or a date received (or both).  Existing purchases with neither
  date are given today's date (as the date received if anything was received, otherwise as the date ordered)
* A stock purchase with nothing yet received (and no date received) now counts as "on order": it is shown as such in
  the stock check, and is not counted as stock on hand.  When you set the date received on such a purchase, the amount
  received is filled in from the amount ordered
* Better support for kettle souring [368](https://github.com/Brewtarget/brewtarget/issues/368): a "Souring Wort" mash
  step can now come after the sparge (including when the mash is worked out automatically), souring steps are no longer
  counted in the mash's total time, and the brewing instructions now say what to do for a souring step, including the
  target pH if set, and the souring culture if it's in the recipe (as a yeast added at the souring step).  A souring
  culture added in the mash or boil no longer affects the final gravity, and, with SMPH, a kettle souring step's end
  pH is used to estimate the post-boil pH if no boil step has one
* Warning symbol on the IBU label when the recipe is outside the conditions the chosen IBU formula was designed
  for (eg wort pH outside the range of the data SMPH is based on, or a kettle sour with a formula that ignores pH)
* Many more BeerXML files from other programs can now be imported.  Missing or empty fields, unusual spellings (eg
  "Whirlpool" for when to add a hop), wrong character encodings and various other errors no longer stop a file from being
  read.  Where a value is clearly in the wrong units (eg a specific gravity of 13, a mash temperature of 152, or an
  efficiency of 0.75), it is corrected in the same way as if you had typed it.  After the import, you are shown what was
  changed or ignored, so that you can check it
* If a BeerXML file can't be imported, the message now says what's wrong and on which line
* When a recipe with yeast measured in packets is exported to BeerXML, the amount is converted to mass or volume if the
  yeast has a packet size.  (BeerXML has no way to say "2 packets", so other programs would read it as 2 liters.)
* Top-up water (pre-boil and pre-fermentation) is now part of the recipe rather than
  the equipment, as the right amount depends on the recipe.  For recipes you already have, the amounts are copied from
  their equipment when you upgrade.  In a recipe with no mash, if you leave the pre-boil top-up blank, we assume you add
  enough water to reach the pre-boil volume.  BeerXML files are still read and written with top-up water as part of the
  equipment, but it is ignored on equipment that is not part of a recipe
* When top-up water is added to the fermenter, the Recipe tab now shows the gravity at the end of the boil as well as the
  OG, as the wort is stronger before it is diluted.  The brew day instructions also give this, and the gravity before
  pre-boil top-up water is added.  Top-up water is now on the recipe printout.  You can also record in the brew
  log how much top-up water you actually added.
  [1232](https://github.com/Brewtarget/brewtarget/issues/1232)
* The boiling point of water is now a setting (on the Formulas tab of the options), instead of having to be set on each
  equipment profile, as it depends on where you are rather than what equipment you have.  If you had changed it on your
  equipment, the value is copied when you upgrade
* Sparge temperature and sparge pH are no longer on the Legacy tab of the Mash Editor, as you can set them on the sparge
  step itself.  When you upgrade, they are copied to any sparge steps that are missing them.  When Auto-Adjust replaces
  sparge steps (eg because you changed from batch sparge to fly sparge), it now keeps their temperature
* Fermentables no longer have a supplier as well as a producer.  When you upgrade, the supplier becomes the producer,
  unless there already is one.  (If you want to record where you bought something, put it on the stock purchase.)  In
  BeerXML files, the producer is written as the supplier as well, as that's where other programs expect to find it
* Recipe tab: clearer labels under Batch Size.  "Target" and "Calculated" are now marked as volumes into the fermenter,
  and "Packaged" is now "Into bottles/kegs".  The tooltips say more about how the three relate to each other, and there
  is a warning symbol on the Calculated label when it is more than 5% away from the target
* Wheat is once again a type of yeast (for Hefeweizen, Witbier, etc), as it was in older versions.  Yeasts whose type was
  changed from Wheat to Other when you previously upgraded, or when they were read in from a BeerXML file, are changed back
  when you upgrade.  The wheat yeasts that come with the software now have this type, but any you already have as Ale are
  not changed [1170](https://github.com/Brewtarget/brewtarget/issues/1170)

* Mosher and Burch IBU formulas.  Mosher uses separate tables for whole hops and pellets, and Burch also estimates
  bitterness from dry hops added during fermentation or packaging [1213](https://github.com/Brewtarget/brewtarget/issues/1213)
* The Recipe tab now shows the total grain bill and how much of it is in the mash, and the Hops tab shows the total amount
  of hops, including how much is dry hops.  The totals, including for mash water, are also on the recipe printout and the
  brew day instructions [917](https://github.com/Brewtarget/brewtarget/discussions/917)
* The Mash tab now shows the strike water.  If it is missing, or doesn't suit the recipe (eg because the mash was set up for
  a different one), we suggest an amount and temperature [917](https://github.com/Brewtarget/brewtarget/discussions/917)

### Bug Fixes
* Prices in currencies that don't have 2 decimal places (eg Japanese yen, which has none, or Kuwaiti dinar, which has 3)
  were stored and shown wrongly.  Existing prices in these currencies are corrected when you upgrade.  Also corrected
  the currency codes for Sierra Leonean leone (SLE) and Zimbabwe Gold (ZWG), and added the Venezuelan digital bolívar
* Recipe taste rating - UI does not allow decimals [1186](https://github.com/Brewtarget/brewtarget/issues/1186)
* Creating new stock purchase - initial prompt for name is disconcerting [1207](https://github.com/Brewtarget/brewtarget/issues/1207)
* Recipe::tasteRating should be an optional field [1222](https://github.com/Brewtarget/brewtarget/issues/1222)
* Errors transferring data from SQLite to PostgreSQL are not reported in the UI
  [1127](https://github.com/Brewtarget/brewtarget/issues/1127).  If there is a problem transferring your data to a new
  database, you are now told what it is, nothing is left behind in the new database, and your settings are not changed,
  so you can fix the problem and try again
* Transferring data to PostgreSQL no longer needs any special permissions beyond being able to create tables, and "Test
  Connection" now checks for this
* Upgrading an existing PostgreSQL database no longer needs special permissions either.  Also fixed some errors that
  meant a PostgreSQL database from before version 4 of the software could not be upgraded at all
* When upgrading an old database (from version 2.x of the software), extracts and sugars in recipes were added to the
  mash instead of the boil, and misc ingredients measured by weight were changed to being measured by volume
* The link from one recipe snapshot to the one before it was sometimes not saved, so, if a recipe had more than one
  snapshot, the older ones were no longer connected to it the next time you ran the program
* Priming sugar (ie a fermentable added at packaging) was counted towards the OG and FG of the recipe, and towards the
  brewhouse efficiency of a brew log
* Yeasts you added to a recipe were missing from the brewing instructions and were, by default, shown as being added in
  the mash.  They are now added in fermentation by default, and yeasts in your existing recipes are moved from mash to
  fermentation, except for bacteria and mixed cultures (which could be for souring)
* A brew log no longer has a negative attenuation if the measured FG is higher than the measured OG.  If you exported
  such a brew log to a dotBeer file, the file could not be read back in
* A recipe's efficiency is now consistently the brewhouse efficiency (how much of the potential extract of the grain ends up
  in the fermenter), so it is the same thing as the brewhouse efficiency in a brew log.  Previously, OG was calculated as
  though it were the efficiency into the kettle and, for extract and sugar, the wort left behind in the kettle was deducted
  twice.
    - When you upgrade, the efficiency on each of your recipes is lowered to allow for this, eg from 70% to 64.8% for 25 L
      with 2 L of kettle losses.  This is so that OG, FG and ABV stay the same: your recipes haven't changed, just the way
      we show the efficiency.  The default efficiency for new recipes, and the efficiencies on the recipes we supply, are
      changed in the same way.  Existing brew logs still show the efficiency that was expected at the time
    - Extract and sugar don't depend on efficiency.  So, if you have kettle losses, recipes that use them will have a higher
      OG than before, because of no longer deducting the losses twice
    - If you copied a recipe's efficiency from the brewhouse efficiency in a brew log, it was right before and you should
      set it back to that figure.  (The recipe's OG was too low, and this will correct it.)
    - If you import a recipe that was exported by an older version, its efficiency is not changed, so its OG will be higher
      than before
* Gravity, color and IBUs did not properly allow for top-up water in the fermenter.  In particular, with SMPH, IBUs were not
  diluted at all; and, with Garetz and Daniels, the wort in the kettle was assumed to be weaker than it is
* The projected OG in a brew log did not allow for top-up water in the fermenter, so was far too high for a partial boil.
  Existing brew logs are corrected
* Top-up water now counts towards the water profile on the Water tab, where you can say how much of it is reverse osmosis
  water, and Auto-Adjust allows for it when working out salts.  The Water tab also now works for recipes without a mash,
  such as extract recipes, where the salts go in the kettle
* The projected OG in a brew log now allows for extract, sugar, etc that the recipe adds after the start of the boil
* The gravity correction tool assumed no water was added after the boil.  It now allows for this (and can suggest changing
  how much), as well as for wort left behind in the kettle, and for extract or sugar the recipe adds later on.  The amount
  of sugar it said to add was too low: about 17% for the same volume, though this was partly hidden by using the pre-boil
  volume instead of the final one.  It now gives separate amounts for sugar and dry malt extract
* In a brew log, results that were lower than expected were often shown in green instead of blue, and the projected OG was
  always green.  Results are now compared with what the recipe expected and, for gravities, the 5% margin applies to
  the gravity points rather than the whole number
* In a brew log, the efficiency into the boil kettle could be shown as too high (ie in red) even if everything had gone to
  plan, because it was compared with the efficiency into the fermenter
* The brew day instructions did not include the volume of extract and sugar when saying how much wort there should be at the
  end of the boil and in the fermenter
* The efficiency into the boil kettle in a brew log was calculated as a percentage of what the recipe expected, so was
  100% if everything went to plan.  As in versions before 5.2.0, it is now a percentage of all the sugar available from
  the fermentables, so you can compare it with the brewhouse efficiency.  Existing brew logs are corrected
* The ABV a brew log took from the recipe was overwritten as soon as you entered a measured OG (or printed the recipe).
  A brew log now shows both "Recipe ABV", which doesn't change, and "Projected ABV", which is based on the measured OG.
  The projected ABV now also allows for the mash profile (if the recipe does) and for unfermentable sugars such as
  lactose.  Existing brew logs are corrected
* A dotBeer file containing a brew log with an efficiency over 100% (eg because of an error in measuring the gravity or
  volume) can now be read back in
* Transferring data to a new database no longer results in being asked to add all the default ingredients etc again
* Noonan IBU formula gave wrong results for boil times over 60 minutes (eg nearly three times too many IBUs at 80
  minutes, and negative IBUs above about 92 minutes), and was missing one of Noonan's gravity bands.  It now uses
  Noonan's tables, as given by Michael Hall
* Water agents added after the brewing water is treated (eg salts in the kettle, acid in the fermenter, or acid during
  kettle souring) were counted towards the mash pH, and could be changed by the water Auto-Adjust, if the mash and
  sparge water were treated together.  They now count towards the final water profile only, and are left alone.  (This
  changes the predicted mash pH of recipes with such additions, eg BeerXML recipes with salts marked for the boil.)
* Every fermentable now has to have at least one of fine grind yield, coarse grind yield and potential yield (which can
  be 0, eg for rice hulls).  These fields are now on the first tab of the fermentable editor.  If a fermentable in a
  BeerXML or BeerJSON file has no yield, its yield is set to 0, and you are told about it if this looks like it might be
  wrong.  Existing fermentables with no yield are given a yield of 0, which does not change any recipes
  [1164](https://github.com/Brewtarget/brewtarget/issues/1164)
* The fermentable editor no longer accepts yields that cannot be right (eg a fine grind yield over 100%, or a potential
  yield of 37 instead of 1.037)
* Entering something that isn't a number in an optional field that has units (eg potential yield) now leaves the field
  blank instead of setting it to 0
* When you type an amount:
    - Many more ways of writing units are recognised, eg "10 grams", "2 lbs", "50 cl", "8 fl oz", "2 h", "12 °P",
      "10 °L"
    - If the units are not recognised (or are the wrong sort, eg litres for a mass), the amount is no longer accepted.
      Previously, the units were ignored, so, eg, "10 grams" was treated as 10 kg in a field showing kilograms
    - Amounts such as "1 lb 4 oz", "1h30" and "1 1/2 lb" now work.  Previously, everything after the first number and
      unit was ignored
    - You can use either "." or "," as the decimal separator, except where it would be a thousands separator in your
      country (eg "1,500" is still 1500 in the USA).  This is also true for prices
    - Minus signs are no longer ignored, so you can enter temperatures below zero.  Negative amounts are not accepted
      for things that cannot be negative
    - More typing shortcuts are recognised and corrected: 18 or 1018 for a specific gravity of 1.018, 52 for a pH of
      5.2, 0.75 for an efficiency, yield or attenuation of 75%, and 500 for a specific heat capacity of 500 J/kg·K in a
      field showing c/g·C.  This also works in tables now, not just in editors.  A number that is far too big for a
      gravity or pH, and that we can't make sense of, is no longer accepted
    - If you use metric units, "5 gal" now means US gallons.  Previously it meant Imperial gallons in most places, but
      US gallons in the unit converter.  Similarly for pints, fluid ounces, etc.  If your settings are for Imperial
      volumes then it means Imperial gallons, as before
* The unit converter can now convert between two units that are both different from your settings, eg from gallons to
  fluid ounces if you normally use litres
* The names of units, such as "days", are now shown in your language, and you can type them in either your language or
  English
* Corrected many old translations, including ones that stopped keyboard shortcuts such as Ctrl+Q from working in Chinese
  and Danish, and nouns losing their capital letters in some messages in German.  Also corrected currency names in
  Italian and Estonian, many of which were shown against the wrong currency.
* Carbonation by mass is now correctly labelled as g/L instead of mg/L (the amounts themselves were already in g/L)
* Souring mash steps are now exported to BeerXML as "Temperature" steps rather than "Decoction" (which means boiling
  part of the mash).  BeerXML has no way to record souring or pH, so use dotBeer or BeerJSON to keep these
* If something can't be saved to the database (eg because the disk is full), you now get a message about it.  And, if
  this happens after loading new default content, moving the new recipes to the right folder is tried again the next
  time you run the program [1244](https://github.com/Brewtarget/brewtarget/issues/1244)
* If there is a problem part-way through importing a file, nothing is now imported from it.  Previously, for dotBeer and
  BeerJSON files, everything before the item with the problem would be imported
* If a whole number in a dotBeer or BeerJSON file is far too big (eg a yeast's maximum number of reuses is 5 billion),
  you now get a message saying which field is wrong.  Previously, it could be imported as a completely different number,
  or make the program crash
* When importing a recipe, its boil or fermentation could be mistaken for an existing one with the same name, even if its
  times or temperatures were different, so the recipe ended up with the wrong boil time or fermentation temperature.
  Also, a recipe that differed from an existing one only in its fermentation was not imported
* Liquid yeast, and other ingredients measured by volume, in a BeerXML file from another program were imported as though
  they were measured by weight (eg 125 ml of yeast became 125 g)
* If a BeerXML file had a field we didn't recognise, then any errors after it (in the same recipe, hop, etc) were not
  noticed.  Eg, an alpha acid of "banana" was imported as 0
* BeerXML files we write are now valid in some cases where they weren't before: recipes with no miscellaneous ingredients,
  miscellaneous ingredients without a time, mash steps without a time or temperature
* The names of folders with characters not used in western European languages were lost when exporting to BeerXML
* Details that BeerXML only allows to be written as a comment (eg that a yeast is Kveik) are now read back in
* Numbers in dotBeer and BeerJSON files were rounded to 6 significant figures, so re-importing something you had
  exported could give you duplicates of, eg, equipment
* Importing a recipe you already had sometimes gave you a duplicate, if it had additions at the same time that were
  measured in different ways (eg calcium chloride by weight and lactic acid by volume), or if you originally got it from a
  different type of file (eg BeerXML instead of dotBeer).  Mashes and equipment created in the program could also be
  duplicated if exported to a dotBeer file and then re-imported
* Some things were lost when exporting to dotBeer: hop utilization (equipment); top-up water and aging details
  (recipe); alkalinity (water); and projected OG (brew log).  This also meant that you could get duplicates if you
  re-imported the file
* Corrected some of the recipes that come with the software.  The recipes from the Canadian Homebrewers Association had no
  sparge steps, so did not have enough water.  The "Bt: ... - Extract" recipes had the wrong addition times for all
  their hops, which, in some cases, more than doubled the IBUs, and not enough top-up water.  Two all-grain recipes with
  a lot of hops did not allow for the wort lost with them.  If you already have these recipes, they are corrected when
  you upgrade, except where you have locked the recipe, or changed the batch size or the things that need correcting
* A dotBeer file from exporting everything could not be read back in, because of mistakes in the default content: 103%
  farnesene for Marynka hops, and missing decimal points in the gravities for the IPA Argenta style.  Also corrected the
  maximum temperature for Spooky Saison yeast, which was 0°F.  All of these are corrected when you upgrade
* A BeerJSON file could not be read back in if it was exported with a mash or fermentation that had no steps
* When importing a recipe from BeerXML, the starting temperature and step names of its boil could come from a different
  recipe, if you had any recipes without a boil
* Accented characters were shown wrongly in some of the default styles, yeasts and fermentables, eg "Kï¿½lsch" instead of
  "Kölsch".  Existing records are corrected when you upgrade
* Exporting to BeerXML lost any characters not in the ISO-8859-1 character set, eg the first letter of "Žatec" or the
  star in the "New ⭐" folder
* Many Danish translations that had been lost in an earlier release have been restored
* Amounts in fluid ounces per ounce or gallons per ounce (eg for mash thickness, or grain or hop absorption) were
  converted wrongly: floz/oz by a factor of 64 and gal/oz by a factor of 256.  Also, in US units, these amounts were
  nearly always shown in floz/oz, instead of, eg, qt/lb for mash thickness
  [1248](https://github.com/Brewtarget/brewtarget/pull/1248).  **NB:** We can't tell which existing values are wrong, so
  please check any that you entered in floz/oz or gal/oz, or that came from a BeerJSON or dotBeer file using these units
* A dotBeer file containing a wheat yeast could not be read in
* Yeasts of type Other (eg for cider or mead) were exported to BeerXML as wheat yeasts
* Many of the hops that come with the software were missing their notes, and the BJCP 2021 styles were missing their
  numbers (eg 21A for American IPA).  If you already have these hops and styles, what's missing is filled in when you
  upgrade.  Anything you have entered or changed yourself is left alone
* The "Bt: ... - Extract" recipes that come with the software had mashes with no steps.  Now they have no mash.  (If you
  already have these recipes, their mashes are not changed.)
* If a recipe has no mash, but has some grain (to be steeped) and water to add to the kettle, then the calculated volumes
  now allow for the water that the grain absorbs
* Flaked cereals, rice hulls and other fermentables of type "Other Adjunct" in the mash were not counted as grain when
  working out how much water the mash needs, how thick it is, and how much wort you get from it.  If you have recipes that
  use these, their calculated volumes will be lower than before, and you might need to click Auto-Adjust in the mash editor
* If you chose which units to use for an individual field (eg quarts for batch size) and subsequently changed the default
  units (eg from US to metric), the software could crash.  Your choice is now ignored if it doesn't match the default units
* The mash hop and first wort hop adjustments in the Options dialog could be misread in some countries, including Germany,
  Italy, the Netherlands, Denmark, Portugal and Brazil.  Eg, with a mash hop adjustment of 12.5%, IBUs from mash hops were
  1,000 times too high.  If you live in one of these countries and changed these adjustments, please check they are correct
* Malts with no diastatic power (eg crystal and roasted malts) were shown as having -16 WK if you use Windisch-Kolbach
  units, and 0 WK in a file was imported as 4.6 Lintner.  We now convert values below 20 Lintner (54 WK) in a way that
  can't give negative numbers.  Higher values are not affected
* Removed the "Deleting a recipe" option from the Recipe Snapshots tab of the Options dialog, as it had no effect.  When
  you delete a recipe, its snapshots, and all their brew logs, always go too.  We now warn you about this before you
  confirm the deletion, and tell you how many there are.  We do the same if you delete a folder of recipes
* Deleting a folder deleted everything in it, including things that cannot be deleted on their own, ie locked items (eg
  the example mash profiles) and ingredients, styles etc that are used in recipes.  Such a folder is now left alone, and
  you are told what is in the way
* If your computer uses a language for which we don't have translations, clicking OK in the Options dialog changed the
  language to Basque
* The Delete button, menu item, key and context menu item are now greyed out when what is selected cannot be deleted,
  rather than letting you click Delete and then telling you we're not going to do it.  (This is for locked items, eg
  the example mash profiles, and for ingredients, styles etc that are used in recipes.  Delete stays available on a
  folder that holds such things, because it is the contents rather than the folder that are in the way, and we need to
  say so)
* Strike water tool gave a ridiculously large volume to add if the target mash temperature and the infusion water
  temperature were the same but entered in different units (eg 54°C and 129.2°F)
* Alcohol tool did not accept 0°C (or 32°F) as a temperature
* Clashing and mistranslated keyboard shortcuts in the main window
  [1246](https://github.com/Brewtarget/brewtarget/issues/1246):
    - The shortcut for the Yeasts window is now Ctrl+Shift+Y instead of Ctrl+Y, which stopped Redo from working on Windows
    - Shortcuts are now the same in all languages.  Previously, some translations changed them to ones that usually mean
      something else (eg, in Catalan, Ctrl+S closed the program).  This means some shortcuts have changed if you use the
      software in Catalan, Danish, Polish or Spanish
    - Where two items on the same menu had the same underlined letter, one of them now has a different letter.  This
      affected the View menu in English, and various menus in most other languages
    - Similarly, the underlined letters of Name, Style, Equipment and Efficiency on the Recipe tab no longer clash with
      those on the menu bar, which they did in most languages other than English
    - Pressing Alt and the underlined letter for Style or Equipment (Alt+S and Alt+Q in English) did nothing.  Now it
      takes you to the field, as it already did for Name and Efficiency
    - The underlined letters for the Tools menu in Chinese, Hops in Catalan and the strike water calculator in
      Portuguese were ones that could not be typed, so have been changed
    - Corrected some menu items in Chinese, including several where the ampersand that marks the underlined letter had
      been translated as "and"
    - Added underlined letters to menu items that did not have them in Catalan, Danish, German, Greek, Hungarian and
      Italian

### Release Timestamp
Wed, 23 Dec 2026 05:05:00 +0100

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