# Download installation files
* If you have **Ensemble 2014 or greater**, use *master branch*. [Download](https://github.com/intersystems-ib/ITB/archive/master.zip)
* If you have **Ensemble 2013**, use *mant/v2013 branch*. [Download](https://github.com/intersystems-ib/ITB/archive/mant/v2013.zip)

# Unzip installation files
Blabla

# Load installer
1. Open an Ensemble Terminal session
2. In the Terminal session change to your namespace (e.g. ENSEMBLE) and load the installer.
```
USER>zn "ENSEMBLE"
ENSEMBLE>do $system.OBJ.Load("C:\Temp\ITB_1.9_2014\cls\ITB\Installer.xml","c")
```
# Run installer
Call the Run method of the installer from the Terminal session specifying the temporary directory where install files were
copied.

```
ENSEMBLE>do ##class(ITB.Installer).Run("C:\Temp\ITB_1.9_2014\")
[2015-10-30 10:59:54] ITB Installer started
[2015-10-30 10:59:54] Install Files started
[2015-10-30 10:59:54] __Importing includes...done
[2015-10-30 10:59:54] __Importing classes...done
[2015-10-30 11:00:14] __Importing hl7 schema...done
[2015-10-30 11:00:20] __Importing lookup tables...done
[2015-10-30 11:00:21] __Importing documentation:
Loading: C:\temp\ITB_1.9_2014\backup\DOCITB.xml
[2015-10-30 11:00:25] __Importing translations:
[2015-10-30 11:00:25] Install Files ended
[2015-10-30 11:00:25] ITB Checking started
[2015-10-30 11:00:25] __ITB.Info.VERSION=1.9
[2015-10-30 11:00:25] ITB Checking ended
[2015-10-30 11:00:25] ITB UnitTest
===============================================================================
Directory: C:\temp\ITB_1.9_2014\cls\ITB\UnitTest\
===============================================================================
cls\ITB\UnitTest begins ...
Load of directory started on 10/30/2015 11:00:25 '*.xml;*.XML'
Loading file C:\temp\ITB_1.9_2014\cls\ITB\UnitTest\HL7XML.xml as xml
Imported class: ITB.UnitTest.HL7XML
Compilation started on 10/30/2015 11:00:25 with qualifiers 'ck/nodisplay/display=log/display=error'
Compiling class ITB.UnitTest.HL7XML
Compiling routine ITB.UnitTest.HL7XML.1
Compilation finished successfully in 0.029s.
Installation/Upgrade • 5
Load finished successfully.
ITB.UnitTest.HL7XML begins ...
TestBigField() begins ...
AssertEquals:generated big stream of 6250 KB (passed)
AssertStatusOK:er7->xml (passed)
AssertStatusOK:xml->er7 (passed)
AssertEquals:big stream with same size (passed)
LogMessage:Duration of execution: 1.461376 sec.
TestBigField passed
TestER7ToXML() begins ...
AssertStatusOK:Looping over *.hl7 files in C:\temp\ITB_1.9_2014\backup/hl7\ (passed)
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
LogMessage:Duration of execution: .808882 sec.
TestER7ToXML passed
TestXMLToER7() begins ...
AssertStatusOK:Looping over *.hl7.xml files in C:\temp\ITB_1.9_2014\backup/hl7\ (passed)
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
LogMessage:Duration of execution: .138039 sec.
TestXMLToER7 passed
ITB.UnitTest.HL7XML passed
Installation/Upgrade • 6
cls\ITB\UnitTest passed
Use the following URL to view the result:
http://172.17.62.30:57773/csp/ensemble/%25UnitTest.Portal.Indices.cls?Index=2
[2015-10-30 11:00:27] ITB UnitTest ended
[2015-10-30 11:00:27] ITB Installer ended
[2015-10-30 11:00:27] Status=OK
```