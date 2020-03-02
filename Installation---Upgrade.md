# Download installation files
Healthcare HL7 XML supports only **InterSystems IRIS For Health** and **Health Connect**.

Go to [Releases](https://github.com/intersystems-ib/Healthcare-HL7-XML/releases) and download the latest version.

You can still download latest **deprecated** release [v.2.1](https://github.com/intersystems-ib/healthcare-hl7-xml/releases/tag/v2.1) (*Ensemble >= 2014* compatible)

# Unzip installation files
Unzip downloaded file in a temporary location (e.g. *C:\Temp*). 

# Load installer
1. Open an Ensemble Terminal session
2. In the Terminal session change to your namespace (e.g. *ENSEMBLE*) and load the installer.
```
USER>zn "ENSEMBLE"
 
ENSEMBLE>do $system.OBJ.Load("C:\Temp\ITB-master\cache\cls\ITB\Installer.xml","c")
 
Load started on 01/04/2016 15:23:08
Loading file C:\Temp\ITB-master\cache\cls\ITB\Installer.xml as xml
Imported class: ITB.Installer
Compiling class ITB.Installer
Compiling routine ITB.Installer.1
Load finished successfully.
```
# Run installer
Call the Run method of the installer from the Terminal session specifying the temporary directory where installation files were unzipped.

```
ENSEMBLE>do ##class(ITB.Installer).Run("C:\Temp\ITB-master\cache")
[2016-01-04 15:40:07] ITB Installer started
[2016-01-04 15:40:07] Install Files started
[2016-01-04 15:40:07] __Importing includes...done
[2016-01-04 15:40:07] __Importing classes...done
[2016-01-04 15:40:08] __Importing hl7 schema...done
[2016-01-04 15:40:10] __Importing lookup tables...done
[2016-01-04 15:40:10] __Importing documentation:
Loading: C:\Temp\ITB-master\cache\backup\DOCITB.xml
[2016-01-04 15:40:10] __Importing translations:
[2016-01-04 15:40:10] Install Files ended
[2016-01-04 15:40:10] ITB Checking started
[2016-01-04 15:40:10] __ITB.Info.VERSION=1.9
[2016-01-04 15:40:10] ITB Checking ended
[2016-01-04 15:40:10] ITB UnitTest
===============================================================================
Directory: C:\Temp\ITB-master\cache\cls\ITB\UnitTest\
===============================================================================
  cls\ITB\UnitTest begins ...
Load of directory started on 01/04/2016 15:40:10 '*.xml;*.XML'
 
Loading file C:\Temp\ITB-master\cache\cls\ITB\UnitTest\HL7XML.xml as xml
Imported class: ITB.UnitTest.HL7XML
 
Compilation started on 01/04/2016 15:40:10 with qualifiers ''
Compiling class ITB.UnitTest.HL7XML
Compiling routine ITB.UnitTest.HL7XML.1
Compilation finished successfully in 0.019s.
 
Load finished successfully.
 
    ITB.UnitTest.HL7XML begins ...
      TestBigField() begins ...
        AssertEquals:generated big stream of 6250 KB (passed)
        AssertStatusOK:er7->xml (passed)
        AssertStatusOK:xml->er7 (passed)
        AssertEquals:big stream with same size (passed)
        LogMessage:Duration of execution: .511923 sec.
      TestBigField passed
      TestER7ToXML() begins ...
        AssertStatusOK:Looping over *.hl7 files in C:\Temp\ITB-master\cache\backup/hl7\ (passed)
        AssertEquals:2.5_OBX5-ST.hl7: reference HL7 XML file exists (passed)
        AssertStatusOK:2.5_OBX5-ST.hl7: import er7 file (passed)
        AssertStatusOK:2.5_OBX5-ST.hl7: doctype=2.5:ORM_O01 (passed)
        AssertStatusOK:2.5_OBX5-ST.hl7: ER7ToXML (passed)
        AssertEquals:2.5_OBX5-ST.hl7: XML conversion (passed)
        AssertEquals:2.5_ORMO01.hl7: reference HL7 XML file exists (passed)
        AssertStatusOK:2.5_ORMO01.hl7: import er7 file (passed)
        AssertStatusOK:2.5_ORMO01.hl7: doctype=2.5:ORM_O01 (passed)
        AssertStatusOK:2.5_ORMO01.hl7: ER7ToXML (passed)
        AssertEquals:2.5_ORMO01.hl7: XML conversion (passed)
        AssertEquals:ITB_ADTA01-EscapeField.hl7: reference HL7 XML file exists (passed)
        AssertStatusOK:ITB_ADTA01-EscapeField.hl7: import er7 file (passed)
        AssertStatusOK:ITB_ADTA01-EscapeField.hl7: doctype=ITB:ADT_A01 (passed)
        AssertStatusOK:ITB_ADTA01-EscapeField.hl7: ER7ToXML (passed)
        AssertEquals:ITB_ADTA01-EscapeField.hl7: XML conversion (passed)
        AssertEquals:ITB_OBX5.hl7: reference HL7 XML file exists (passed)
        AssertStatusOK:ITB_OBX5.hl7: import er7 file (passed)
        AssertStatusOK:ITB_OBX5.hl7: doctype=ITB:ORM_O01 (passed)
        AssertStatusOK:ITB_OBX5.hl7: ER7ToXML (passed)
        AssertEquals:ITB_OBX5.hl7: XML conversion (passed)
        AssertEquals:ITB_ORUR01-FT.hl7: reference HL7 XML file exists (passed)
        AssertStatusOK:ITB_ORUR01-FT.hl7: import er7 file (passed)
        AssertStatusOK:ITB_ORUR01-FT.hl7: doctype=ITB:ORU_R01 (passed)
        AssertStatusOK:ITB_ORUR01-FT.hl7: ER7ToXML (passed)
        AssertEquals:ITB_ORUR01-FT.hl7: XML conversion (passed)
        LogMessage:Duration of execution: .03928 sec.
      TestER7ToXML passed
      TestXMLToER7() begins ...
        AssertStatusOK:Looping over *.hl7.xml files in C:\Temp\ITB-master\cache\backup/hl7\ (passed)
        AssertEquals:2.5_OBX5-ST.hl7.xml: reference HL7 ER7 file exists (passed)
        AssertStatusOK:2.5_OBX5-ST.hl7.xml: import er7 file (passed)
        AssertStatusOK:2.5_OBX5-ST.hl7.xml: doctype=2.5:ORM_O01 (passed)
        AssertStatusOK:2.5_OBX5-ST.hl7.xml: XMLToER7 (passed)
        AssertEquals:2.5_OBX5-ST.hl7.xml: ER7 conversion (passed)
        AssertEquals:2.5_ORMO01.hl7.xml: reference HL7 ER7 file exists (passed)
        AssertStatusOK:2.5_ORMO01.hl7.xml: import er7 file (passed)
        AssertStatusOK:2.5_ORMO01.hl7.xml: doctype=2.5:ORM_O01 (passed)
        AssertStatusOK:2.5_ORMO01.hl7.xml: XMLToER7 (passed)
        AssertEquals:2.5_ORMO01.hl7.xml: ER7 conversion (passed)
        AssertEquals:ITB_ADTA01-EscapeField.hl7.xml: reference HL7 ER7 file exists (passed)
        AssertStatusOK:ITB_ADTA01-EscapeField.hl7.xml: import er7 file (passed)
        AssertStatusOK:ITB_ADTA01-EscapeField.hl7.xml: doctype=ITB:ADT_A01 (passed)
        AssertStatusOK:ITB_ADTA01-EscapeField.hl7.xml: XMLToER7 (passed)
        AssertEquals:ITB_ADTA01-EscapeField.hl7.xml: ER7 conversion (passed)
        AssertEquals:ITB_OBX5.hl7.xml: reference HL7 ER7 file exists (passed)
        AssertStatusOK:ITB_OBX5.hl7.xml: import er7 file (passed)
        AssertStatusOK:ITB_OBX5.hl7.xml: doctype=ITB:ORM_O01 (passed)
        AssertStatusOK:ITB_OBX5.hl7.xml: XMLToER7 (passed)
        AssertEquals:ITB_OBX5.hl7.xml: ER7 conversion (passed)
        AssertEquals:ITB_ORUR01-FT.hl7.xml: reference HL7 ER7 file exists (passed)
        AssertStatusOK:ITB_ORUR01-FT.hl7.xml: import er7 file (passed)
        AssertStatusOK:ITB_ORUR01-FT.hl7.xml: doctype=ITB:ORU_R01 (passed)
        AssertStatusOK:ITB_ORUR01-FT.hl7.xml: XMLToER7 (passed)
        AssertEquals:ITB_ORUR01-FT.hl7.xml: ER7 conversion (passed)
        LogMessage:Duration of execution: .047092 sec.
      TestXMLToER7 passed
    ITB.UnitTest.HL7XML passed
  cls\ITB\UnitTest passed
 
Use the following URL to view the result:
http://172.24.102.67:57772/csp/sys/%25UnitTest.Portal.Indices.cls?Index=4&$NAMESPACE=ENSEMBLE
All PASSED
[2016-01-04 15:40:10] ITB UnitTest ended
[2016-01-04 15:40:10] ITB Installer ended
[2016-01-04 15:40:10] Status=OK
```