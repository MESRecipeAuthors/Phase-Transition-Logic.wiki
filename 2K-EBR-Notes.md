# BOM
* Have to use actual water numbers (PW / WFI) for the BOM. Cant use addition groups. AddUtility phase needs to have hardcoded number to pull the drop list. 
* The "TEMP" line items in the BOM will be replaced by Basecamp values
* Limits in the template are left as wide open as possible 0.1-1-99999 (1 minimum for filters, since cant have fractional filters).
* "N/A" line items used in phases that aren't needed. Similar use in parameterized seed train recipes. 
* There are separate addition and flush BOM line items for the same material. This is because the FlexAddMaterial has an attribute which automatically sums all the additions under that addition group. This attribute is used in the recipe and needs to sum only the actual additions NOT the flushes. 

# BOV
* Only ever using the string attribute (not the target UOM or Value). This is to keep the precision (ex/ 7.90 would become 7.9 if a number, but stays 7.90 in a string). 
* Values in the templates are just test values.

# BOE

