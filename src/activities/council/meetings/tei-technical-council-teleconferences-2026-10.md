---
title:  "TEI Technical Council P6 Teleconference, 2026-10"
date: 2026-10
---
# TEI Technical Council Teleconferences, 2026-10

## 2026-10-07 Teleconference

9:30 – 11:00 PDT  \|   12:30 – 14:00 EDT  \|  17:30 – 19:00 BST \| 18:30 – 20:00 CEST

### Present:

* Syd Bauman (SB)  
* Elisa Beshero-Bondar (EBB, Chair)  
* Elli Bleeker (EB)  
* Ulrike Henny-Krahmer (UHK)  
* Martin Holmes (MH)  
* Patricia O'Connor (TOC)  
* Joey Takeda (JT)  
* Raff Viglianti (RV)   
* Torsten Roeder (TR)

### Apologies:

* Helena Bermúdez Sabel (HBS)   
* Martina Scholger (MS)

### Started @ \~16:39Z, ended @ \~18:10Z

## Agenda & notes:

* Ready Reference:  
* [All open PRs](https://github.com/TEIC/TEI/pulls)  
* [All open Guidelines issues](https://github.com/TEIC/TEI/issues?q=is%3Aissue%20state%3Aopen) 

* Assign new Guidelines / Stylesheets issues   
  * [Open Guidelines Issues with no assignee](https://github.com/TEIC/TEI/issues?q=is%3Aissue%20state%3Aopen%20no%3Aassignee)   
  * Note: all 5 are Reconsider for P6 or Blocked (as of 14 hours before meeting)

* TEI Processing Model (TEI PM, the specification) / Open Processing Model (OPM, the new implementation)  
  * Magdalena asks that you please respond to the scheduling poll in Slack for an Intro to TEI PM / OPM.  
  * EBB reports about the OPM for HBS (who’s on medical leave) and Magdalena. There’s a Slack [poll](https://tei-c.slack.com/archives/C06291YV55Y/p1791200052451349) about an extra meeting on the OPM.  
  * Discussion of significance of OPM and the role of Council.  
  * RV considers that the TEI PM only makes sense paired with a real implementation (such as OPM). And what should Council do for the OPM which is not created nor maintained by us?  
  * SB TEI PM has a significant community of users in both Europe (people working with eXist) and the US (e.g., the US State Department is a huge user).  
  * EBB should OPM be used to publish the official P5 Guidelines? Council had decided in the past to work with it.  
  * MH would vote against dependency on OPM (or any external group) for publishing the Guidelines. Any code that generates the static guidelines site should live inside the TEI infrastructure. The technology doesn’t matter, it’s about the external dependency.  
  * EBB suggests doing some historical digging to find out more about the Council's decision at the time.  
  * JT: Distinguish, these are two separate decisions: (1) how best can  TEI Council invest in the Processing Model as part of the infrastructure and (2) if we want to use the Processing Model for the TEI's own concerns, how do we want to implement it? (Our own implementation? OPM? Another one?)   
  * TEI should support multiple / competing implementations.   
  * RV: If we can customize the TEI PM to produce our own publication of the GL, then perhaps it’s worthwhile. But Council should decide that the TEI PM is worth implementing to get the same result that we want to support. Is this worth our efforts? Implementations like OPM should be swappable and obtain “idempotent” results  
    * Should we continue to better specify the TEI PM and take this on?  
    * JT: Determining whether the processing model is a core part of the TEI infrastructure  (and learning from, adapting recommendations from those who have already implemented it) or whether we consider implementation of the Processing Model as *extending* the TEI’s Stylesheets etc

* [Humanity AI grant](https://docs.google.com/document/d/1wJ9e_5DSnJcGKuDxOftZ-TJug1QJwsGkI_I8NVsFC_4/edit?tab=t.0) update  
  * First round is due Wed. 10/21  
  * [2026-HumanityAI-ProposalDraft](https://docs.google.com/document/d/1wJ9e_5DSnJcGKuDxOftZ-TJug1QJwsGkI_I8NVsFC_4/edit?tab=t.0)  
  * EBB is seeking permission from Board, just prodded them for approval…  
  * Check in with Chris Ruotolo (leader of AI SIG and new member of Board: workshop \+ symposium / roundtable on AI and TEI  
  * To what extent can it help us with P6  
    * Idea of preparing TEI Guidelines for use in an AI   
    * We’re the longest-standing standard for text encoding: how do we reckon with this, how are we ready for it.

* AI use/research \+ disclosure policy in Council work: drafting  
  * **Action on subgroup (RV, JT, MH, EBB, TR)**: draft something by 2026-10-07 meeting  
  * Can the development / refinement of this be part of the grant application?  
  * RV: Really, this policy is important for us on Council: Let’s start with us.

* TEI Technical Contributor Program Preparation (EB, TOC)  
  * Repo: [https\://github.com/TEIC/Technical-Contributors](https://github.com/TEIC/Technical-Contributors)   
  * Website: [https\://teic.github.io/Technical-Contributors/](https://teic.github.io/Technical-Contributors/)  
  * Syllabus: [Technical Contributor Program Syllabus DRAFT \- Google Docs](https://docs.google.com/document/d/1PlzKfTj7vvfSX1DNRoMxRUUjZKNcWvA86EpwMsFnR4k/edit?tab=t.0#heading=h.g4l0rpy0h6fv)   
  * \[Reminders of materials needed / tasks to do\]  
  * TOC: Website is updated with lesson descriptions  
  * How shall Council members contribute?   
    * Provide links on the GitHub repo rather than Slack.   
    * Open issues on the GitHub.  
    * Also, send a Slack message to TOC or EB to provide materials.  
  * SB: How do we volunteer?  
    * (Check F2F minutes/notes from Vancouver with syllabus)  
    * EB and TOC will create GH issues for topics that require more input and additionally tag Council members who may have more information.  
    * Projects on GitHub might be handy for managing volunteer instructors.  
  * **Action on EB and TOC by 2026-10-20:** to get in touch with Council members and ask us for specific help. Need to identify where they need help.

* Next P5 Release date / Techs?  
  * EB suggests after January 18, 2027  
  * January 28 is the 6-month mark (so ± a week or two from then).  
  * Release techs: EB, TR, UHK, lead tech to be determined.  
    * TR requests last week of January (week of January 25, 2027).  
  * Set the dates at the next P5 meetings.   
      
* P5 Issues and PRs   
  * High priority for the next release:  
    * [TEI issue \#2941](https://github.com/TEIC/TEI/issues/2941) — (see next item)  
    * [TEI PR \#2888](https://github.com/TEIC/TEI/pull/2888): Aiming to be part of next P5 release. See previous discussion of the review process for this at 2026-09-11 Council meeting — (SB to put these on agenda in place of ATOP meeting next week, unless he & MH kind find a different time to meet?)  
    * MS: Response from Susanne Haaf? 

    

  * Not technically tickets (yet?):  
    * Dealing with \<valList\> outside of \<content\> — [https\://tei-c.slack.com/archives/C06291YV55Y/p1790534989772989](https://tei-c.slack.com/archives/C06291YV55Y/p1790534989772989). Note that MS & EB have already gone ahead and implemented the opposite of \#2(b), deprecating macroSpec/valList and dataSpec/valList.  
      * They copied the steps taken to deprecate vallist from elementSpec  
      * It seems reasonable since we’d deprecated it on elementSpec   
      * We’d made this decision not to deprecate but just remove it b/c we didn’t think anyone used it in real life.   
      * Action on EB and MS to decide whether it’s necessary.   
    * Issues with the rendering of deprecation notice for valList in elementSpec: Deprecation should ideally be shown on elementSpec \*and\* valList.   
      * MH: Perhaps add useful remarks to make this clear.  
      * Investigate: What does the OPM do with deprecations?   
      * **Action on SB** to open a Stylesheets ticket on on 1b.  
      * Make next meeting (10/21) be Stylesheets to solve this.  
      * \`@except\` processing doesn’t work on anyElement  
      * Can we use \`@include\`?  (not available on anyElement  
        * Perhaps we add it?  
      * Perhaps we add a Schematron check?   
      * anyElement spec: \`@except\` takes a namespace or a QName  
      * Schematron might keep the Schematron leaner  
      * The meaning of \`anyElement\`: any element or any tree?    
        * But any element comes with its own content model …   
      * Action on those involved in this ticket to Investigate how we used to do this.


