# PTL Tips
* Can set variables to different levels when you define them. 'Accessor.SetVariable("Parent.Protein Concentration", sqlResult);' sets the variable "Protein Concentration" to the next operation (aka the parent operation). Inside the parent operation can just call the variable name, no need to use a prefix. 
* Special variables for automatically summing additions against a BOM line item. **[?] I thought this was for addition groups, is it?'
    * For example: 'Ref_2_TotalAddedQuantity' gets the total added quantity of reference 2. Can be found in PR_TEMP_011_PAA_OP, Additions Method.
* Good practice to initialize variables to 0 at start of operation, so future PTL does not return "null" if the variable is not used/updated. Example: PR_TEMP_011_PAA_OP, Additions Method (Forward Addition.Ref_2_TotalAddedQty)
* DateOnly variable type enforces only Date to be entered (without timestamp)


# PTL Examples / Snippets

## Used to update data lines with new / execution values
```csharp
PFC pfc = new PFC(Accessor.ParentGUID);
pfc.UpdateInstructionDatalines(Accessor.DestinationGUID, Instr, false);
```

## Used in Verify Buffer Prereq, used to not open the phase if value is "N/A".
`(Accessor.StringVariable("@UP.BOMBase.Sequence.3.ItemID", "N/A") != "N/A"); `
* This code is used instead of the standard catch statement "System.Diagnostics....". There is no chance that the variable will be anything other than N/A or not N/A, so this code covers all scenarios.

## The use of "Sequence" instead of "Reference" numbers minimizes potential errors. The Sequence Number is the order of addition to the BOM, so rarely changes. Reference Number is the sequence in the list, so can change if a line item is inserted/deleted.
```csharp
@UP.BOMBase.Sequence.2.ItemID
```
## Standard PTL for after an OperatorInstruction phase. Forces operator to repeat phase if "Select one of the following:" is chosen.
```csharp
return (Accessor.IsComplete() && Accessor.IntVariable("Parent.Transfer Lines Option.OperatorResponse")==1);
```
## ViewDocument phases for SOPs open at determined part of the operation and are repeatable until the operation closes. They use standard VB '.IsComplete()' PTL.

* To change the name of an attribute in the next RecordLotAttributes phase depending on a counter. From PR_TEMP_011_EQS_OP, Record TL Information.
**[?]Ask Martin why initialize as T31 Record TL info, and why use ^ in string format?**
```csharp
if(Accessor.IsComplete())
{
   string ptlLogicArea = "T31 Record TL Info";
   try
   {        
      int TLCount = Accessor.IntVariable("Parent.TL Counter", 1);
      string instrText = string.Format("Record values of the Transfer Line (TL{0}) parameters: 1. Log Unique Identifier.", TLCount);

      string strAttrDef = string.Format("3^TL{0} Log UI^^1", TLCount);  
      Accessor.SetObjectReference("Parent.Record TL Information.Attribute1", "String", strAttrDef); 

      instrText += " 2. Clean Expiration Date.";
      strAttrDef = string.Format("3^TL{0} Clean Exp Date^^4", TLCount);  
      Accessor.SetObjectReference("Parent.Record TL Information.Attribute2", "String", strAttrDef); 
      Accessor.SetObjectReference("Parent.Record TL Information.Instructions", "String", instrText); 

      PFC pfc = new PFC(Accessor.ParentGUID);
      pfc.UpdateInstructionDatalines(Accessor.DestinationGUID, instrText, false); 
  }
  catch(Exception exc)
  {
         System.Diagnostics.Trace.WriteLine(String.Format("Error in PTL Logic - {0}\n{1}", ptlLogicArea, exc.ToString()));
         return false;
  }
   return true;
}
else return false;
```
## To add to a counter
```
  {
     int TLCount = Accessor.IntVariable("Parent.TL Counter", 1);
     Accessor.SetVariable("Parent.TL Counter", TLCount + 1);
     return true;
  }
  else
     return false;
```
## Process summary code (From PR_TEMP_011_EQS_OP)
```csharp
/* Logic to establich paramters, pull from BOV. Setting up to a database insert*/
Action<IDbCommand, string, object> AddPar = (cmd, parID, val) =>  
{
   IDbDataParameter par = cmd.CreateParameter();
   par.ParameterName = ":" + parID;
   par.Value = val;
   par.DbType = DbType.String;
   cmd.Parameters.Add(par);
};
/* ????? */
   string PTLLogicArea = "Process Summary PTL Code";
   System.Diagnostics.Trace.WriteLine(String.Format("{0} ", PTLLogicArea));

/* header data, pull and set variables from UP / BOV */
   string Prod = Accessor.StringVariable("@UP.BOVBase.Item.Product.BaseCamp Variable.Target String","");
   string ComResDesc = Accessor.StringVariable("@UP.BOVBase.Item.Com Res Desc Ld Pool.BaseCamp Variable.Target String","");
   string LoadorPool = Accessor.StringVariable("@UP.BOVBase.Item.Load or Pool.BaseCamp Variable.Target String","");
   string ProdScale = Accessor.StringVariable("@UP.BOVBase.Item.Production Scale.BaseCamp Variable.Target String","");
   string HdrItem = Accessor.StringVariable("@UP.BOVBase.Item.Item.BaseCamp Variable.Target String","");

/* Create instruction line item */  

    string Instr = String.Format("Clinical {0} {1} {2} Adjustment ({3} L)\nItem Number: {4}", Prod, ComResDesc, LoadorPool, ProdScale, HdrItem);
    Accessor.SetObjectReference("Parent.Process Summary.Instructions", "String", Instr); 
    PFC pfc = new PFC(Accessor.ParentGUID);
    pfc.UpdateInstructionDatalines(Accessor.DestinationGUID, Instr, false); 

/* Setting variables to build SQL table? */
/* row 1 */
   string Op = "Pool " + Accessor.StringVariable("@UP.BOVBase.Item.1st Adj pH or Condo.BaseCamp Variable.Target String","") + " Adjustment";
   string Soln = Accessor.StringVariable("@UP.BOVBase.Item.Adj Titr Buf Desc 1.BaseCamp Variable.Target String","");
   string Item = Accessor.StringVariable("@UP.BOVBase.Item.Adj Titr Buf Item 1.BaseCamp Variable.Target String","");
   string Criteria =  Accessor.StringVariable("@UP.BOVBase.Item.1st Adj pH or Condo.BaseCamp Variable.Target String","") + " target: " + Accessor.StringVariable("@UP.BOVBase.Item.Adj Target 1.BaseCamp Variable.Target String","") + " Action limit(s): < " + Accessor.StringVariable("@UP.BOVBase.Item.1st Adj LAC.BaseCamp Variable.Target String","") + " or > " + Accessor.StringVariable("@UP.BOVBase.Item.1st Adj UAC.BaseCamp Variable.Target String","");

/* row 2 */
   string Op2 = "";
   string Soln2 = Accessor.StringVariable("@UP.BOVBase.Item.BAdj Titr Buf Desc 1.BaseCamp Variable.Target String","");
   string Item2 = Accessor.StringVariable("@UP.BOVBase.Item.BAdj Titr Buf Item 1.BaseCamp Variable.Target String","");
   string Criteria2 = "";

/* Dropping to clear out Database, then recreate */
try
{
using (Db db = new Db())
{
    IDbCommand cmdT;
  try {
    cmdT = db.Connection.CreateCommand();
    cmdT.CommandText = "DROP TABLE SSF_PS_011_PROCESS_SP CASCADE CONSTRAINTS ";
    cmdT.ExecuteNonQuery();
   System.Diagnostics.Trace.WriteLine(String.Format("Executed command {0} ", cmdT.CommandText));
     } catch {}
    cmdT = db.Connection.CreateCommand();
    cmdT.CommandText = "CREATE TABLE SSF_PS_011_PROCESS_SP ( OPERATION VARCHAR2(256 BYTE), REFNO NUMBER(38,9), SOLUTION  VARCHAR2(1023 BYTE), ITEM VARCHAR2(1023 BYTE), TRANS_CRITERIA   VARCHAR2(1023 BYTE) ) " ;
    cmdT.ExecuteNonQuery();

/* Insert into table. Add refno so can order it in the SQL */

IDbCommand cmd = db.Connection.CreateCommand();
cmd.CommandText = "INSERT INTO SSF_PS_011_PROCESS_SP (OPERATION, REFNO, SOLUTION, ITEM, TRANS_CRITERIA) VALUES (:operID, :refno, :soln, :item, :criteria)";
AddPar(cmd, "operID", Op);
AddPar(cmd, "refno", 1);
AddPar(cmd, "soln", Soln);
AddPar(cmd, "item", Item);
AddPar(cmd, "criteria", Criteria);
cmd.ExecuteNonQuery();

cmd.Parameters.Clear();
AddPar(cmd, "operID", Op2);
AddPar(cmd, "refno", 2);
AddPar(cmd, "soln", Soln2);
AddPar(cmd, "item", Item2);
AddPar(cmd, "criteria", Criteria2);
cmd.ExecuteNonQuery();

   }
}
catch(Exception exc)
{
    System.Diagnostics.Trace.WriteLine(String.Format("Error in {0} \r \n {1}", PTLLogicArea , exc.ToString()));
}
return true;


/* FOLLOWING PTL SPLIT UP INTO OTHER PFC LINE TO NOT EXCEED CHARACTER LIMIT */


/* ????? */
Action<IDbCommand, string, object> AddPar = (cmd, parID, val) =>  
{
   IDbDataParameter par = cmd.CreateParameter();
   par.ParameterName = ":" + parID;
   par.Value = val;
   par.DbType = DbType.String;
   cmd.Parameters.Add(par);
};

/* ????? */
   string PTLLogicArea = "Process Summary PTL Code";
   System.Diagnostics.Trace.WriteLine(String.Format("{0} ", PTLLogicArea));

/* Setting variables to build SQL table */
   string Op3 = "Pool " + Accessor.StringVariable("@UP.BOVBase.Item.2nd Adj pH or Condo.BaseCamp Variable.Target String","") + " Adjustment";
   string Soln3 = Accessor.StringVariable("@UP.BOVBase.Item.Adj Titr Buf Desc 2.BaseCamp Variable.Target String","");
   string Item3 = Accessor.StringVariable("@UP.BOVBase.Item.Adj Titr Buf Item 2.BaseCamp Variable.Target String","");
   string Criteria3 = Accessor.StringVariable("@UP.BOVBase.Item.2nd Adj pH or Condo.BaseCamp Variable.Target String","") + " target: " + Accessor.StringVariable("@UP.BOVBase.Item.Adj Target 2.BaseCamp Variable.Target String","") + " Action limit(s): < " + Accessor.StringVariable("@UP.BOVBase.Item.2nd Adj LAC.BaseCamp Variable.Target String","") + " or > " + Accessor.StringVariable("@UP.BOVBase.Item.2nd Adj UAC.BaseCamp Variable.Target String","");

   string Op4 = "";
   string Soln4 = Accessor.StringVariable("@UP.BOVBase.Item.BAdj Titr Buf Desc 2.BaseCamp Variable.Target String","");
   string Item4 = Accessor.StringVariable("@UP.BOVBase.Item.BAdj Titr Buf Item 2.BaseCamp Variable.Target String","");
   string Criteria4 = "";
try
{
using (Db db = new Db())
{
	/* Insert into table */
    IDbCommand cmd = db.Connection.CreateCommand();
    cmd.CommandText = "INSERT INTO SSF_PS_011_PROCESS_SP (OPERATION, REFNO, SOLUTION, ITEM, TRANS_CRITERIA) VALUES (:operID, :refno, :soln, :item, :criteria)";
     AddPar(cmd, "operID", Op3);
     AddPar(cmd, "refno", 3);
     AddPar(cmd, "soln", Soln3);
     AddPar(cmd, "item", Item3);
     AddPar(cmd, "criteria", Criteria3);
     cmd.ExecuteNonQuery();

     cmd.Parameters.Clear();
     AddPar(cmd, "operID", Op4);
     AddPar(cmd, "refno", 4);
     AddPar(cmd, "soln", Soln4);
     AddPar(cmd, "item", Item4);
     AddPar(cmd, "criteria", Criteria4);
     cmd.ExecuteNonQuery();

   }
}
catch(Exception exc)
{
    System.Diagnostics.Trace.WriteLine(String.Format("Error in {0} \r \n {1}", PTLLogicArea , exc.ToString()));
}

return true;
```

## Using Boolean Variables (BoolVariable). From PR_TEMP_011_SDC_OP
```csharp
if (Accessor.BoolVariable("Top.SAMPLING Take Samples Completed", false) &! Accessor.BoolVariable("Top.SAMPLING Samples Delivered", false))
```

## Set variable from previous FlexDataGrid query (from PR_TEMP_011_REP_OP, Calculate Max Load Volume)
```csharp
if (Accessor.IsComplete())
{
   string Product = Accessor.StringVariable("@UP.BOVBase.Item.Product.BaseCamp Variable.Target String","");
   string NextOpDesc = Accessor.StringVariable("@UP.BOVBase.Item.Next Operation Desc.BaseCamp Variable.Target String","");
   string NextOpItem = Accessor.StringVariable("@UP.BOVBase.Item.Next Operation Item.BaseCamp Variable.Target String","");

   DataTable sqlResultData = Accessor.GetVariable("Parent.Retrieve Protein Concentration.SQLResultData") as DataTable;
   if(sqlResultData == null || sqlResultData.Rows.Count == 0)
    {
      Accessor.SetObjectReference("Parent.Calculate Max Load Volume.Instructions", "String", "No QC Test Result found! Please enter manually.");
      return false;
    }
   string sqlResult = sqlResultData.Rows[0]["READING_NUMERIC"].ToString();

   string SampleID = Accessor.StringVariable("Parent.parent.BILL OF MATERIALS.Display Product Lot Data.LotAttributes[ATTRIBUTE='QC Sampling Number'][VALUE]", "");

   string Instr = String.Format("Calculate the maximum load volume of the next operation ({0} {1}, {2}).\nThe Protein Concentration retrieved from sample {3} was {4} g/L.", Product, NextOpDesc, NextOpItem, SampleID, sqlResult);

   Accessor.SetObjectReference("Parent.Calculate Max Load Volume.Instructions", "String", Instr);
   Accessor.SetVariable("Parent.Protein Concentration", sqlResult);

   return true;
}
return false;
```

## Get variable from database **[?] how does this code work again?** (from PR_TEMP_011_REP_OP, Calculate Removal Volume)
```csharp
if(Accessor.IsComplete())
{ 
   String Product = Accessor.StringVariable("@Batch.Product");
   String Lot = Accessor.StringVariable("@Batch.PredefinedLot");
   String Attr = "Pool Volume in L";
   String PoolVol = "";
   DataTable dtbReturn = new DataTable();
   using (Db db = new Db())
   {
     string whereClause = "LOT_ID = '" + Lot + "' AND MATERIAL_ID = '" + Product + "' AND ATTRIBUTE = '" + Attr + "'";
     dtbReturn = db.LotUdaValueDataCollection.GetAsDataTable(whereClause, ""); 
 
     if (dtbReturn == null || dtbReturn.Rows.Count == 0)
       {
          System.Diagnostics.Trace.WriteLine("Lot UDA Value Data Collection did NOT have the value using clause " + whereClause); 
          return false;
       } 
      else         
       {
         PoolVol = Convert.ToString(dtbReturn.Rows[0]["VALUE"]); 
         Accessor.SetVariable("Parent.Pool Volume in L", PoolVol);
         System.Diagnostics.Trace.WriteLine(string.Format("Lot UDA Value Data Collection returned the Value of {0} for {1}", PoolVol, Attr));
         return true;
     } 
   }
}
return false;
```
## Set different mix times depending if first pH adjustment or the subsequent ones (from PR_TEMP_011_CONB, Forward Mix Time)
```csharp
if (Accessor.IsComplete())
{
  try
    {
    int AddCount = Accessor.IntVariable("Parent.Forward Adjustment Complete.AddCount", 0);
    if (AddCount > 0)
      {
        double DevMin = 5;
        double DevMax = 15;
        string Instr = String.Format("Additions performed so far: {0}. Subsequent Additions Mix Time Action Limit(s): < 5 or > 15 minutes", AddCount);
        Accessor.SetObjectReference("Parent.Forward Mix Time.Instructions", "String", Instr); 
        Accessor.SetObjectReference("Parent.Forward Mix Time.Target Value", "Number", DevMin);
        Accessor.SetObjectReference("Parent.Forward Mix Time.Deviation Minimum", "Number", DevMin);
        Accessor.SetObjectReference("Parent.Forward Mix Time.Deviation Maximum", "Number", DevMax);

        PFC pfc = new PFC(Accessor.ParentGUID);
        pfc.UpdateInstructionDatalines(Accessor.DestinationGUID, Instr, false); 
 
        return true;
      }
    else
      {
        double DevMin = 15;
        double DevMax = 30;
        string Instr = String.Format("First Addition. Initial Addition Mix Time Action Limit(s): < 15 or > 30 minutes");
        Accessor.SetObjectReference("Parent.Forward Mix Time.Instructions", "String", Instr); 
        Accessor.SetObjectReference("Parent.Forward Mix Time.Target Value", "Number", DevMin);
        Accessor.SetObjectReference("Parent.Forward Mix Time.Deviation Minimum", "Number", DevMin);
        Accessor.SetObjectReference("Parent.Forward Mix Time.Deviation Maximum", "Number", DevMax);

        PFC pfc = new PFC(Accessor.ParentGUID);
        pfc.UpdateInstructionDatalines(Accessor.DestinationGUID, Instr, false); 
 
        return true;
      }

    }
    catch(Exception ex)
    {
    System.Diagnostics.Trace.WriteLine(String.Format("Error in PTL Logic - {0} \r \n {1}","PTLLogicArea",ex.ToString()));
    return false;
   }
}
return false;
``` 
## Create and pull from Data Table 
* **[?] What is the use of this?**
```csharp
if (Accessor.IsComplete())
{
  try
  { 
     double PoolVolBom = 0;

     double PoolVolRep = Accessor.NumberVariable("parent.parent.EXCESS POOL REMOVAL.Record Pool Remaining.RecordValue",0);
     System.Diagnostics.Trace.WriteLine(String.Format("Volume retrieved at start from REP is {0}", PoolVolRep));

     String Product = Accessor.StringVariable("@Batch.Product");
     String Lot = Accessor.StringVariable("@Batch.PredefinedLot");
     String Attr = "Pool Volume in L";

     DataTable dtbReturn = new DataTable();
     using (Db db = new Db())
       {
         string whereClause = "LOT_ID = '" + Lot + "' AND MATERIAL_ID = '" + Product + "' AND ATTRIBUTE = '" + Attr + "'";
         dtbReturn = db.LotUdaValueDataCollection.GetAsDataTable(whereClause, ""); 
 
         if (dtbReturn == null || dtbReturn.Rows.Count == 0)
           {
              System.Diagnostics.Trace.WriteLine("Lot UDA Value Data Collection did NOT have the value using clause " + whereClause); 
              return false;
           } 
          else         
           {
              PoolVolBom= Convert.ToDouble(dtbReturn.Rows[0]["VALUE"]); 
              System.Diagnostics.Trace.WriteLine(String.Format("Volume of {0} retrieved from BOM RLA.", PoolVolBom));
           } 
        }
 
     double PoolVol = 0;
     if (PoolVolBom >= PoolVolRep) {PoolVol = PoolVolRep;}  else {PoolVol = PoolVolBom;}

     Accessor.SetVariable("Parent.Pool Volume", PoolVol);

    string pHorCondo = Accessor.StringVariable("@UP.BOVBase.Item.1st Adj pH or Condo.BaseCamp Variable.Target String","");

    string Instr = String.Format("Calculate the {0} adjusted pool volume.", pHorCondo);

    Accessor.SetObjectReference("Parent.Calculate Pool Volume.Instructions", "String", Instr); 

    PFC pfc = new PFC(Accessor.ParentGUID);
    pfc.UpdateInstructionDatalines(Accessor.DestinationGUID, Instr, false); 

    return true;
  }
  catch(Exception exc)
  {
    System.Diagnostics.Trace.WriteLine(String.Format("Error in Calculating Pool Volume - {0}", exc.ToString()));
    return false;
  }
}
return false;
```