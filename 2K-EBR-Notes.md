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
* The pH_Meter and Conductivity_Meter are always BOE line items 100 and 101, respectively. This is because the CheckInEquipment phase has to point to a specific BOE reference number. 
* Transfer Line (in PR_TEMP_011 / Pool Adjustment) has a count of 4. 1 transfer line is checked in at a time (up to 4). 
    * Note in the CheckInEquipment phase to enable only 1 to be checked in (instead of the total quantity), no BOE line item is checked in the phase. This requires operations to select the transfer line equipment from the BOE list each time.

# BOT
* Not updated by Basecamp (it is fixed to the recipe)
* Retention Flag prints out a different label, and segregates sum of volumes in the sample collection phase (1 sum for retain, 1 sum for non-retain). 
* Not receiving sample data back, only taking the samples.

***
# BOM_OP (BILL OF MATERIALS)
## Function
* Get info from previous recipe. DisplayLotAttributes, then RecordLotAttributes with values which need to be carried over + new values to be entered (Pool volume).
* Verify each buffer -> record tank # -> record temp. This flow repeated for up to 4 buffers. There is PTL  in arrow to each which does not open if the BOM line item is "N/A"
## Notable Code
* Used in Verify Buffer Prereq, used to not open the phase if value is "N/A".
`(Accessor.StringVariable("@UP.BOMBase.Sequence.3.ItemID", "N/A") != "N/A"); `
* Used to update data lines with new / execution values
    ```
    PFC pfc = new PFC(Accessor.ParentGUID);
    pfc.UpdateInstructionDatalines(Accessor.DestinationGUID, Instr, false);
    ```
## Notes
* DisplayLotAttributes phase prereq input the material ID / item number into the phase. This is needed because the DisplayLotAttributes phase does not carry the item number (only the batch ID / container). 





