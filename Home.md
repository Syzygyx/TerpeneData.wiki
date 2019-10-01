Terpedia.com
- Adminstrative account, user: developer, pass: Q&T@K&MyW!)lrMdMAjP@FD#R
- has Custom Post Type called ChemoVar
- ChemoVar has a Advanced Custom Field Group called Ingredients
- Ingredients has Terpenes, Cannabinoids and Other repeater fields (Ingredients).
- The Ingredients repeater field contains an post type of Ingredient and one for Quantity

[Cannabis Terpene Profile Data](https://github.com/MaxValue/Terpene-Profile-Parser-for-Cannabis-Strains)
- there is a file called results.csv, this should map into the ChemoVar type as above.

[EssOilDB Data](https://github.com/gilienv/EssOilDB)
- there are two files: info_c.csv and info_plant_22122015.csv
- they are related by a key field
- each key field is a ChemoVar
- info_plant has a field called "species" that will be the ingredient name
- info_c has a record for each ingredient in the ChemoVar
- each record in info_c has a compound (the ingredient), a percent (the quantity), 
- these ingredients will be of category "Essential Oil"

Ideally, I'd like a plugin that can parse these files with a button from where they are (by URL), so that I can populate other databases, or update as needed

Once the initial task of getting the ingredients/quantities are in place, we can parse the rest into appropriate records.