# PR_TEMP_011 (Pool Adjustment)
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
## Notes
* DisplayLotAttributes phase prereq input the material ID / item number into the phase. This is needed because the DisplayLotAttributes phase does not carry the item number (only the batch ID / container). 

# EQS_OP (EQUIPMENT PREP)
## Function
* Allows for recording of information for 0->4 transfer lines
* Signoffs for fit for use and pre-use activity. View SOPs aligned with each of these activities.
* In CheckInEquipment phase, no line items are selected in order for operators to be able to enter "custom" quantity (up to 4). [Refer to BOE section](https://github.com/MESRecipeAuthors/Phase-Transition-Logic/wiki/2K-EBR-Notes/_edit#boe)
* RecordLotAttribute phases is used to record the Log UI and Clean Exp Date. 
## Notes
* There is PTL to update the attribute names being recorded every time the transfer line loop is repeated. 

# PS_OP (PROCESS SUMMARY)
## Function
* Displays variable recipe data in a user friendly way. The PTL pulls in variables and creates a SQL table, which the FlexibleDataGrid phases pull from and display as needed. 
## Notes
*PTL is split over multiple lines, due to the character limitation of a single PTL block

# SDC_OP (CONFIRM SAMPLE DELIVERY)
## Function
* Operation only opens if BOV variable "QCIP Pool Samp Req" == "IS". This operation is performed AFTER the QPLS_OP (QC POOL SAMPLING)
* There are Boolean variables "SAMPLING Take Samples Completed" and "SAMPLING Samples Delivered" variables which switch from false to true depending on the actions done. Once samples are delivered, the operation ends. **[?] What is the function of the End Sample Delivery**

# REP_OP (EXCESS POOL REMOVAL)
## Function
* Operation only opens if BOV variable "Excess Pool Removal" == "IS"
* Retrieves Protein concentration from LIMS tables (code inside the FlexDataGrid SQL)
    *PM_IPT_SAMPLE (LIMS)
    *MM_LOT_UDA_ST (POMS)
* Uses Protein Concentration to calculate maximum load volume
* Gets Pool Volume from data table **[?] Where does the Pool Volume in L come from?**
* Label and store excess pool (if necessary)

PAA_OP (PH ADJUSTMENT)
## Function
* First PTL initializes variables
* Option to install additions filter or not
* Choose titrant option and do Forward (base) addition or Back (acid addition). Can repeat additions as needed
* There is PTL to enforce first addition is 15-30 mix time, but subsequent additions are 5-15min mix. 
    * Example: PR_TEMP_011_PAA_OP, Forward Mix Time
**[?] What is the function of PTL before Calculate Pool Volume**

# CON_OP (WATER CONDO ADJUSTMENT)
## Function
* Optional filter steps depending on Addition Method **[?] Why is Additions Method and Operator instruction if not updated the drop down (only the Instructions?)**
* Has standard Exception loop for port steaming temperature check **[?] Look into PTL for setting room temperature / 2-8C expiration and retest, in last row of PFC**
## Notes

# CONB_OP (BUFFER CONDO ADJUSTMENT)
## Function
* Similar to WATER CONDO ADJUSTMENT

# QPLS_OP (QC POOL SAMPLING)
## Function
* OP only opens if BOV variable set to IS
* **[?] what is the difference between SampleCollection and ComplexSampleCollection?
* "SAMPLING Take Samples Completed" variable changed to "true" after Take Samples phase

# PV_OP (POOL VOLUME)
## Function
* Paths with or without Level Indicator. If "No", then use scale to get volume
* **[?] Why use data table for prereq to Calculate Pool Weight?

***
# PR_TEMP_002 (Single Bind and Elute Chromatography)
# SS1_OP (SKID SETUP1)
## Function
* Choose water quality, determines rinse phase that opens
* Choose sampling or not (asks if first run of the campaign or not)
** If first run, bypass sample / mock equilibration steps **[?] Why?**
* **[?] Why update dataline 8 before take sample phase?
* **[?] Why is SKID SETUP2 dynamic and 1 and 3 are not?

# SS3_OP (SKID SETUP3)
## Function
* Choose water selection directly (WFI or PW)
* Load/initiate automation recipe
* Prime Buffer FlexAddMaterial steps, skips phase if corresponding BOM sequence number is "N/A"

# DF_OP (DEPTH FILTER)
## Function
* Only opens if 'Load Pref Item' variable is not "N/A"
* Choose if using Load Filter along or along with Depth Filter **[?] Why is there a non-depth filter option in the "DEPTH FILTER operation"**
    * **[?]Why have 2 options if both 2 and 3 follow the same path**
* Automated or Offline flows for Housing flushes
* **[?] why update the data lines in Record Flow Rate OP **

# PRI_OP (PRIMING)
## Function
* Prime all filter housings and column inlet

# EQUI_OP (EQUILIBRATE)
## Function
* Check-in and standardize pH and Condo meters
    * Opens Create Exception phases if operator enters in expired expiration date
* **[?] If 3 VB arrows go into 1, is this equivalent to an AND or an OR statement?**
* Only do Sample Equilibration if 2nd run or greater of the campaign (per choice made in SKID SETUP1) **[?] Why?**
 
# QLS_OP (QC LOAD SAMPLING)
## Function
* Start mixing, then take sample

# LSU_OP (LOAD SETUP)
## Function
* Choose if load line needs to be drained or not
* If "Pool Bag Item" BOV variable is "N/A", then vent tank. **[?]Why?**

# LPRE_OP (LOAD PREP)
## Function
* OP only opens if "Pool Bag Item" BOV variable is not "N/A" **[?] How does the recipe proceed if it is "N/A"?**

# LWE_OP (LOAD WASH ELUTION)



