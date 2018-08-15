
## 1. Part names, references, pack URIs, base URIs, resolution of relative references, and non-ASCII characters

The biggest motivation for revising OPC is to address issues around part names, references, pack URIs, base URIs, resolution of relative references, and non-ASCII characters.  Numbers/Preview/QuickLook of Apple did have a bug (see [this bug report](https://bitbucket.org/openpyxl/openpyxl/issues/677/cant-read-multi-sheet-file-in-macos)  for openpyxl) due to these issues.

### 1.1 Defect Reports

<table border=0 cellpadding=0 cellspacing=0>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0280.docx?cid=c8ba0861dc5e4adc">09-0280</a></td>
  <td>9-Sep-2009</td>
  <td>OPC: Non-ASCII
  characters in Part Names</span></td>
<td>Clause 4 and Annex A disallows non-ASCII characters in part names, while 9.1.1.1 allows them.</td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0283.docx?cid=c8ba0861dc5e4adc">09-0283</td>
  <td>9-Sep-2009</td>
  <td >OPC: Inconsistencies between
  Clause 9.1 and Annex A</span></td>
<td>There are duplications in §9.1 and §A. Furthermore, the terminology in §9.1 and that in §A are slightly different. For example, "Part IRI" and "Part URI" in §9.1 are never used in §A.</td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0284.docx?cid=c8ba0861dc5e4adc">09-0284</td>
  <td>9-Sep-2009</td>
  <td >OPC: part-URI and part-IRI grammar
  productions</span></td>
<td>It is not clear where in the BNFs in RFC 3986, RFC 3987, or Appendix A the non-terminals part-URI and part-IRI occur.  </td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0285.docx?cid=c8ba0861dc5e4adc">09-0285</td>
  <td>9-Sep-2009</td>
  <td >OPC: Use of Terms “Part URI” and
  “Part IRI”</td>
<td>The term "Part IRI" is very misleading. It sounds like a particular type of IRI, but it actually means those parts of IRIs which specify OPC part names. Likewise, the term "Part URI" is also misleading.</td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0286.docx?cid=c8ba0861dc5e4adc">09-0286</td>
  <td>9-Sep-2009</td>
  <td >OPC: The syntax of
  &quot;references&quot;</td>
<td>The syntax of "references" is never clearly stated. What is a reference? Is it a part of relative LEIRI, IRI, or URI references?</td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0291.docx?cid=c8ba0861dc5e4adc">09-0291</td>
  <td>9-Sep-2009</td>  <td >OPC: Use of term &quot;Unicode
  string&quot;</td>
<td>It is not clear why the term "Unicode string" has to be introduced here. Moreover, its syntax is quite unclear.</td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0292.docx?cid=c8ba0861dc5e4adc">09-0292</td>
  <td>9-Sep-2009</td>
  <td >OPC: Space characters in part names</td>
<td>It is not clear whether the space character is allowed as part of OPC part name.</td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2009/DR-09-0293.docx?cid=c8ba0861dc5e4adc">09-0293</td>
  <td>9-Sep-2009</td>
  <td >OPC: pack URI scheme</span></td>
<td>Although the pack URI scheme has been registered as a provisional scheme at IANA, its definition appears in an Internet Draft rather than an RFC. The latest Internet Draft has expired in August 2009.  Furthermore, the registration of the pack scheme at IANA has been changed from "provisional" to "historical" since the Internet Draft mistakenly allowed ":" as part of an authority.
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2010/DR-10-0015.docx?cid=c8ba0861dc5e4adc">10-0015</td>
  <td align=center>17-May-2010</td>
  <td>OPC: Relationship Markup</td>
<td>It is not clear how relative URIs (which are values of the Target attribute) are resolved.</td>
 </tr>
</table>

### 1.2 History

#### [Harmonizing OPC with Web Addresses and ZIP](https://isotc.iso.org/livelink/livelink?func=ll&objId=16691699&objAction=Open&viewType=1), SC34/WG4 N0148 (2010-09)

This personal contribution by Murata studies the use of non-ASCII characters in OOXML, IETF URI/IRI RFCs, and W3C LEIRI Note.

#### [Improving Part 2 in reply to DRs](https://isotc.iso.org/livelink/livelink?func=ll&objId=16688470&objAction=Open&viewType=1), SC34/WG4 N0207 (2011-09)

This Japanese national body contribution studied relevant DRs including those listed above and
asserted that a revision is needed for addressing them.

#### [Minutes of the Bellevue WG4 meeting](https://isotc.iso.org/livelink/livelink?func=ll&objId=16682967&objAction=Open&viewType=1) (2013-06-17/20)

In the Bellevue meeting (2013-06-17/20), WG4 extensively discussed
these DRs and even studied MS Office and .Net implementations.  Chris
Rae, John Haug,  Jim Thatcher, and original OPC designers were involved in this
discussion.  The current OPC draft is based on consensus in this meeting.


### 1.3 Difficulties

Why is this topic so hard?  There are several reasons:

- RFC 3986, RFC 3987, and WHATWG URL Spec are not as good as we hope.
- Relative references in non-Relationships parts and those in Relationships parts need different base URIs (when the target mode is not external).
- OOXML documents and XPS documents use different conventions for referencing parts.
- MS Office and .Net exhibit different behaviors.
- The first edition of ISO/IEC 29500-2 specifies behaviors different from any of those mentioned above.
- Non-ASCII characters were introduced after the DIS ballot in a hurry.

### 1.4 Solutions and Remaining Issues

WG4 has addressed most of the problems identified by the above DRs by thoroughly rewriting the clause for the Abstract Package Model.  In particular, 1) a new subclause "Resolving Relative References" has been added; 2) part Relationship parts and package Relationship parts are distinguished; 3) base IRIs are clearly defined for part Relationship parts and package Relationship parts depending on the target mode.  Pack URIs are defined in Clause 8 rather than an annex.

However, DRs 09-0286, 09-0291, and 09-0292 have not been completely addressed, since WG4 does not know the behaviors of all implementations of OPC.  09-0293 requires further work at IANA after the publication of the revised OPC.	

## 2. Addressing conformance issues (leftover from the BRM)

In the BRM, it was agreed that OPC conformance is purely syntactical.  However, for the lack of time, many requirements in  OPC were _not_ rewritten as requirements on data, as implied by this sentence in the published 29500-2: &ldquo;Conformance requirements written as requirements for package implementers (e.g., M1.1) are document conformance requirements&rdquo;.


### 2.1 Defect Reports 

<table border=0 cellpadding=0 cellspacing=0>

 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2013/DR-13-0002.docx?cid=c8ba0861dc5e4adc">13-0002</td>
  <td>4-Jan-2013</td>
  <td >OPC: Issues with Conformance
  Guidelines</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2014/DR-14-0001.docx?cid=c8ba0861dc5e4adc">14-0001</td>
  <td>17-Jan-2014</td>
  <td class=xl92>OPC: Annex H Cleanup</span></td>
 </tr>
</table>

### 2.2 Solutions

Wherever possible, WG4 has rewritten requirements on programs as those on data.

The informative annex for summarizaing guidelines for meeting conformance has been dropped.

The clause for conformance was moved from Clause 2 to Clause 6, since ISO/IEC editing directives require that Clause 2 be "Normative References".

## 3. Clarifications

### 3.1 Terminology

WG4 removed terms that are not used by any normative clauses and then reorganized the remaining terms by subclauses.

### 3.2 Physical Package Model

The clause for physical packages has been renamed as "Clause 9 Physical Package Model".  Its content has been improved by introducing interleaving before logical item names.  Percend-encoding and un-percent encoding of non-ASCII characters are explicitly introduced in Subclause 9.3.

### 3.3 Core Properties

WG4 replaced diagrams with normative prose, which clearly specifies requirements.

### 3.4 Digital Signatures

As part of this revision, the addition of XAdES digital signatures was planned.  However, WG4 finally decided that this revision does not introduce any new features.  Lots of clarifications were made though, as requested by DRs:


<table border=0 cellpadding=0 cellspacing=0>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2010/DR-10-0043.docx?cid=c8ba0861dc5e4adc">10-0043</td>
  <td>11-Oct-2010</td>
  <td >OPC: Non-ambiguity of DC
  identifiers</td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2010/DR-10-0048.docx?cid=c8ba0861dc5e4adc">10-0048</td>
  <td>11-Oct-2010</td>
  <td >OPC: Processing model for handling
  ZIP encryption</span></td>
 </tr>
 <tr>
  <td ><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2011/DR-11-0029.docx?cid=c8ba0861dc5e4adc">11-0029</td>
  <td>25-Sep-2011</td>
  <td >OPC: Do not copy text or schemas
  from W3C XML Signature</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2011/DR-11-0030.docx?cid=c8ba0861dc5e4adc">11-0030</td>
  <td>25-Sep-2011</td>
  <td >OPC: Obsolete version of W3C XML
  Digital Signature 1.0</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2011/DR-11-0031.docx?cid=c8ba0861dc5e4adc">11-0031</td>
  <td>25-Sep-2011</td>
  <td >OPC: Use official RELAX NG schemas
  from W3C</span></td>
 </tr>
 <tr>
  <td><a href="https://onedrive.live.com/view.aspx/Public%20Documents/2012/DR-12-0001.docx?cid=c8ba0861dc5e4adc">12-0001</td>
  <td>12-Jan-2012</td>
  <td >OPC: Correct Spelling of
  “relationship part”</span></td>
 </tr>
 <tr>
</table>

Note: The relationship type for digital signatures in MS Office documents and that in the currently-published 29500-2 are different.  The ongoing revision fixed this problem by updating the relationship type.

## 4. Misc

The clause for acronyms and abbriviations were dropped, since it does not make sense to for an ISO/IEC standard to define "ISO" and "IEC".

Schemas are not incoporated but rather referenced by URI.
