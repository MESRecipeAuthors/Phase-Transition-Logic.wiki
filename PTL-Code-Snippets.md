* Used to update data lines with new / execution values
    ```csharp
    PFC pfc = new PFC(Accessor.ParentGUID);
    pfc.UpdateInstructionDatalines(Accessor.DestinationGUID, Instr, false);
    ```
* Used in Verify Buffer Prereq, used to not open the phase if value is "N/A".
    `(Accessor.StringVariable("@UP.BOMBase.Sequence.3.ItemID", "N/A") != "N/A"); `
    * This code is used instead of the standard catch statement "System.Diagnostics....". There is no chance that the variable will be anything other than N/A or not N/A, so this code covers all scenarios.

* The use of "Sequence" instead of "Reference" numbers minimizes potential errors. The Sequence Number is the order of addition to the BOM, so rarely changes. Reference Number is the sequence in the list, so can change if a line item is inserted/deleted.
    ```
    @UP.BOMBase.Sequence.2.ItemID
    ```
* Standard PTL for after an OperatorInstruction phase. Forces operator to repeat phase if "Select one of the following:" is chosen.
    ```
    return (Accessor.IsComplete() && Accessor.IntVariable("Parent.Transfer Lines Option.OperatorResponse")==1);
    ```



