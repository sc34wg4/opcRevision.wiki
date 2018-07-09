# Rationales of the OPC revision

## Part names, references, pack URIs, base URIs, resolution of relative references, and non-ASCII characters

The biggest motivation for revising OPC is to address issues around part names, references, pack URIs, base URIs, resolution of relative references, and non-ASCII characters.

### History

#### Defect Reports

<table border=0 cellpadding=0 cellspacing=0>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0280.docx?cid=c8ba0861dc5e4adc">09-0280</a></td>
  <td>9-Sep-2009</td>
  <td>OPC: Non-ASCII
  characters in Part Names</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0283.docx?cid=c8ba0861dc5e4adc">09-0283</td>
  <td>9-Sep-2009</td>
  <td >OPC: Inconsistencies between
  Clause 9.1 and Annex A</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0284.docx?cid=c8ba0861dc5e4adc">09-0284</td>
  <td>9-Sep-2009</td>
  <td >OPC: part-URI and part-IRI grammar
  productions</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0285.docx?cid=c8ba0861dc5e4adc">09-0285</td>
  <td>9-Sep-2009</td>
  <td >OPC: Use of Terms “Part URI” and
  “Part IRI”</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0286.docx?cid=c8ba0861dc5e4adc">09-0286</td>
  <td>9-Sep-2009</td>
  <td >OPC: The syntax of
  &quot;references&quot;</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0291.docx?cid=c8ba0861dc5e4adc">09-0291</td>
  <td>9-Sep-2009</td>  <td >OPC: Use of term &quot;Unicode
  string&quot;</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0292.docx?cid=c8ba0861dc5e4adc">09-0292</td>
  <td>9-Sep-2009</td>
  <td >OPC: Space characters in part names</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0293.docx?cid=c8ba0861dc5e4adc">09-0293</td>
  <td>9-Sep-2009</td>
  <td >OPC: pack URI scheme</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2010/DR-10-0015.docx?cid=c8ba0861dc5e4adc">10-0015</td>
  <td align=center>17-May-2010</td>
  <td >OPC: Relationship Markup</span></td>
 </tr>
</table>

#### [Harmonizing OPC with Web Addresses and ZIP](https://isotc.iso.org/livelink/livelink?func=ll&objId=16691699&objAction=Open&viewType=1), SC34/WG4 N0148 (2010-09)

This personal contribution by Murata studies the use of non-ASCII characters in OOXML, IETF URI/IRI RFCs, and W3C LEIRI Note.

#### [Improving Part 2 in reply to DRs](https://isotc.iso.org/livelink/livelink?func=ll&objId=16688470&objAction=Open&viewType=1), SC34/WG4 N0207 (2011-09)

This Japanese national body contribution studied relevant DRs including those listed above and
asserted that a revision is needed for addressing them.

#### [Minutes of the Bellevue WG4 meeting](https://isotc.iso.org/livelink/livelink?func=ll&objId=16682967&objAction=Open&viewType=1) (2013-06-17/20)

In the Bellevue meeting (2013-06-17/20), WG4 extensively discussed
these DRs and even studied MS Office and .Net implemetnations.  Chris
Rae, John Haug,  Jim Thatcher, and original OPC designers were involved in this
dicussion.  The current OPC draft is based on consensus in this meeting.


### Difficulties

Why is this revision so hard?  There are several reasons:

- RFC 3986, RFC 3987, and WHATWG URL Spec are not as good as they should.
- OOXML documents and XPS documents use different conventions for
  referencing parts.
- MS Office and .Net exhibit different behaviors.
- The first edition of ISO/IEC 29500-2 specifies behaviours different from all of these 
mentioned above.
- Pack URIs have been frowned at and eventually rejected by IETF.
- Non-ASCII characters were introduced after the DIS ballot.
- The first edition of ISO/IEC 29500-2 was very unclear.


## 1. Addressing Discrepancies
### 1.1 Discrepancies with MS Office documents

The relationship type for digital signatures in MS Office documents and that in the currently-published 29500-2 are different.  The ongoing revision fixed this problem by updating the relationship type.

### 1.2 Discrepancies with Microsoft Office and IETF MIME RFCs

The procedure for resolving relative references is described in Annex A of the currently-published 29500-2, but it is problematic.  First, it is different from what MS Office does.   Second, it is different from what IETF MIME RFCs specify.

The current draft attempts to address these problems.  First, it separates OPC-specific preprocessing and the procedure common to IETF MIME RFCs.  Second, it neither mandates nor recommends the preprocessing.  But there is still a question why this preprocessing is needed.

## 2. Improving confusing text around part names (leftover from the BRM)

## 3. Addressing conformance issues (leftover from the BRM)

## 4. Clarifications

### 4.1 Terminology

### 4.2 Base URI clarification

### 4.3 Digital Signature Clarification

### 4.4 Abstract package model clarficiation

### 4.5 Physical package model clarficiation

### 4.6 Physical package model clarficiation

<table border=0 cellpadding=0 cellspacing=0>
  <col>
   <col>
 <col span=4>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0280.docx?cid=c8ba0861dc5e4adc">09-0280</a></td>
  <td>9-Sep-2009</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Request for clarification</td>
  <td>OPC: Non-ASCII
  characters in Part Names</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0283.docx?cid=c8ba0861dc5e4adc">09-0283</td>
  <td>9-Sep-2009</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Technical defect</td>
  <td >OPC: Inconsistencies between
  Clause 9.1 and Annex A</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0284.docx?cid=c8ba0861dc5e4adc">09-0284</td>
  <td>9-Sep-2009</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Request for clarification</td>
  <td >OPC: part-URI and part-IRI grammar
  productions</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0285.docx?cid=c8ba0861dc5e4adc">09-0285</td>
  <td>9-Sep-2009</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Request for clarification</td>
  <td >OPC: Use of Terms “Part URI” and
  “Part IRI”</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0286.docx?cid=c8ba0861dc5e4adc">09-0286</td>
  <td>9-Sep-2009</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Request for clarification</td>
  <td >OPC: The syntax of
  &quot;references&quot;</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0291.docx?cid=c8ba0861dc5e4adc">09-0291</td>
  <td>9-Sep-2009</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Request for clarification</td>
  <td >OPC: Use of term &quot;Unicode
  string&quot;</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0292.docx?cid=c8ba0861dc5e4adc">09-0292</td>
  <td>9-Sep-2009</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Technical defect</td>
  <td >OPC: Space characters in part names</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0293.docx?cid=c8ba0861dc5e4adc">09-0293</td>
  <td>9-Sep-2009</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Technical defect</td>
  <td >OPC: pack URI scheme</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2010/DR-10-0015.docx?cid=c8ba0861dc5e4adc">10-0015</td>
  <td align=center>17-May-2010</td>
  <td>GB</td>
  <td>Alex Brown</td>
  <td>Technical defect</td>
  <td >OPC: Relationship Markup</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2010/DR-10-0043.docx?cid=c8ba0861dc5e4adc">10-0043</td>
  <td>11-Oct-2010</td>
  <td>GB</td>
  <td>　</td>
  <td>Request for clarification</td>
  <td >OPC: Non-ambiguity of DC
  identifiers</td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2010/DR-10-0048.docx?cid=c8ba0861dc5e4adc">10-0048</td>
  <td>11-Oct-2010</td>
  <td>GB</td>
  <td>Murata-san</td>
  <td>Request for clarification</td>
  <td >OPC: Processing model for handling
  ZIP encryption</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2011/DR-11-0029.docx?cid=c8ba0861dc5e4adc">11-0029</td>
  <td>25-Sep-2011</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Technical defect</td>
  <td >OPC: Do not copy text or schemas
  from W3C XML Signature</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2011/DR-11-0030.docx?cid=c8ba0861dc5e4adc">11-0030</td>
  <td>25-Sep-2011</td>
  <td>JP</td>
  <td>Rex Jaeschke</td>
  <td>Technical defect</td>
  <td >OPC: Obsolete version of W3C XML
  Digital Signature 1.0</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2011/DR-11-0031.docx?cid=c8ba0861dc5e4adc">11-0031</td>
  <td>25-Sep-2011</td>
  <td>JP</td>
  <td>Murata-san</td>
  <td>Technical defect</td>
  <td >OPC: Use official RELAX NG schemas
  from W3C</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2012/DR-12-0001.docx?cid=c8ba0861dc5e4adc">12-0001</td>
  <td>12-Jan-2012</td>
  <td>Ecma</td>
  <td>Rex Jaeschke</td>
  <td>Editorial defect</td>
  <td >OPC: Correct Spelling of
  “relationship part”</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2013/DR-13-0002.docx?cid=c8ba0861dc5e4adc">13-0002</td>
  <td>4-Jan-2013</td>
  <td>Editor</td>
  <td>Rex Jaeschke</td>
  <td>Editorial defect</td>
  <td >OPC: Issues with Conformance
  Guidelines</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2014/DR-14-0001.docx?cid=c8ba0861dc5e4adc">14-0001</td>
  <td>17-Jan-2014</td>
  <td>Ecma</td>
  <td>Rex Jaeschke</td>
  <td>Editorial defect</td>
  <td class=xl92>OPC: Annex H Cleanup</span></td>
 </tr>
</table>