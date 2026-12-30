---
title:  "TEI Technical Council P6 Teleconference, 2026-12"
date: 2026-12
---
# TEI Technical Council Teleconferences, 2026-12

## 2026-12-07 Teleconference

09:30 – 11:00 PCT  \|   11:30 – 13:00 ET  \|  16:30 – 18:00 GMT  \| 17:30 – 19:00 CET

### Present:

* Syd Bauman (SB)  
* Helena Bermúdez Sabel (HBS)   
* Elisa Beshero-Bondar (EBB, Chair)  
* Elli Bleeker (EB)  
* Martin Holmes (MH)  
* Torsten Roeder (TR)  
* Martina Scholger (MS), 15mins late  
* Joey Takeda (JT)  
* Raff Viglianti (RV) 


### Apologies:

* Ulrike Henny-Krahmer (UHK)  
* Patricia O'Connor (TOC)


### Assign new Guidelines / Stylesheets issues   
  * Open Guidelines Issues with no assignee: None save P6 & blocked  
  * Re [\#2993](https://github.com/TEIC/TEI/issues/2993): RV wants to push some responsive CSS updates to help w/ GL reading on mobile devices. This will not be problematic for the issue, though.  
      * Note Magdalena’s PR discussion re CSS dependencies  
      * How are website GL production different (in our Makefile) from making the zip that’s part of our TEI-C repo?  
      * We should address two different targets: one is GL that we should be using without network connection, and the other is TEI-C website with GL.  
      * JT and EBB: How will this relate to OPM work? The Makefile wouldn’t be there for this purpose. 
      * SB and MH: Let’s fix this first (for January), and EBB: also start exploring OPM b/c we need to work on how we publish the GL.  
      * RV: What about the bloated size of the zip file? Is this a chance to clean up the make file?  
        * Reduce the redundancies: Action on MH to open a separate ticket from the CSS and JS dependencies. [https\://github.com/TEIC/TEI/issues/3006](https://github.com/TEIC/TEI/issues/3006)   
        * Todo: add Release Milestone on these.  
            
* Re [\#3002](https://github.com/TEIC/TEI/issues/3002): Assigned to UHK, MS, & TR; needs a milestone   
      * German translatathons have produced several charts like this–they don’t tend to get finished.  
      * Possibly better to do this work by machine, or also possibly not necessary unless there are “false friends” language that’s potentially confusing for German readers of English.  
      * Brief discussion about using open weight models vs. proprietary ones for this task (and more in general). Intermediate conclusion is that if frontier/commercial models will be used for translation, the result will definitely not be rejected. Long(er)-term

* Open  Stylesheets Issues with no assignee
    * [Only \#824](https://github.com/TEIC/Stylesheets/issues/824): Seems like a good project for 2–4 ppl at once, but should be set to low priority. 
 
### Meeting dates/times for Council Calls in the new year

* Review calendar poll results 
  * Options:  
    * One shorter meeting **each week** (Wednesday), with one meeting per month focused on “talking”, other meetings being more “action-based”, working on tickets  
    * **Alternating** meetings on Wednesday morning and afternoon (?)  
    * Meetings of 90 minutes, with \~30 of “intro” and “outro” and **one hour** during which all Council members are present?  
    * Council members present (9 of 11) discussed and voted: strong preference to meet one hour every week.   
      * Alternate the meeting times between 9am EST, and 2pm EST  
      * To start 2nd week in January


### Chairing Council next year 🪑

* SB volunteers to chair this portion of the meeting  
  * EBB experiences a “level of fatigue” regarding work on the minutes and the agenda. She’s okay to continue another year, especially during her sabbatical (which will last until September 2027), but she’d also appreciate another Council member taking over (in a year?).   
  * SB nominates EBB; MH seconds; no other nominations; acting chair casts single vote; EBB is chair for 2027  
  * Group decides to start talking about replacement for EBB in 2027-09 (rather than waiting until 2027-12).

### TEI Technical Contributors Program   
  * While TOC and EB are working on completing the website’s lessons, we’d like to spread the word among our community.   
  * Question to Council: do you consider it feasible to start the program in January 2027? If not, when would be a good starting date? And will the program run for one calendar year? 
    * If we start in January, we need to move fast, spread the news quickly.  
    * January release makes this difficult?   
    * Timing: Should we start the program with the idea that people working in it might be nominated for Council?  
    * How long should the program run, and how do we evaluate when someone is almost finished?  
    * JT: In Vancouver, we discussed slightly different naming \-- e.g. Technical Fellows? (Or something like this?)   
    * JT: have them do a write up / blog post at the end as a condition of the credential?  
    * SB: to provide a certificate signed by the Council chair, and maybe in a nice ceremony at a F2F meeting.  
    * Seems like we need more time to start: after January\!  
    * MS: Have credit opportunities for students in educational programs.   
      * SB: Accreditation? How would we do that?  
      * If we see the hours, MS can calculate in support of elective credits.  
    * Need to identify a start-date, calculated with the length of the program. The initial plan is for one year? Should it be 6 months?  
      * Tokyo TEI 2027 conference is scheduled 2027-08-30 – 2027-09-03.

## 2026-12-16 Teleconference

09:30 – 11:00 PCT  \|   11:30 – 13:00 ET  \|  16:30 – 18:00 GMT  \| 17:30 – 19:00 CET

Started @ \~16:34Z, ended @ 17:08Z

### Present:

* Syd Bauman (SB)  
* Helena Bermúdez Sabel (HBS)   
* Elisa Beshero-Bondar (EBB, Chair)  
* Elli Bleeker (EB), 17:37 CET  
* Ulrike Henny-Krahmer (UHK), 18:20 CET  
* Martin Holmes (MH)  
* Patricia O'Connor (TOC)  
* Torsten Roeder (TR)  
* Martina Scholger (MS)  
* Joey Takeda (JT)  
* Raff Viglianti (RV), 11:35 ET 


### Assign new Guidelines / Stylesheets issues   
  * Open Guidelines Issues with no assignee: all are BLOCKED or P6 issues  
  * Open  Stylesheets Issues with no assignee: [\#831](https://github.com/TEIC/Stylesheets/issues/831), is new and (SB thinks) could use a little discussion prior to assignment  
    * **Discussion:** If using an older version of the Guidelines, you should use the matching Stylesheets version.  
    * RV: ROMA uses the latest version of the Stylesheets, could adjust to follow the Guidelines and Stylesheets pairing  
    * JT: Does this mean that the Stylesheets are never backwards compatible? A lot of effort is placed on users to avoid getting the schema error. What is the TEI policy for backwards compatibility?  
    * SB: it should be clearer which version of the Stylesheets you’re using. Similar to pinning your version of oXygen.  
    * MH: TEI and the Stylesheets are so intertwined, they shouldn’t have been separated.   
    * SB: We want to have an automatic check to find out which version of the Stylesheets you’re running against and want an error to issue if it is the incorrect version of the Stylesheets. Not sure how to do it, but it seems like the right thing to do.  
    * MH: Do we have an obligation to maintain backwards compatibility for every version of the Guidelines released?  
    * SB: If it's easy to do and prevent errors, I’m in favor. But I don’t want to forget about the bigger issue (i.e., warn people if they have a mismatch). Fixing it now would just buy us more time, we won’t have to get it in order before the next release.  
    * MH: We have not yet considered non-P5 sources which chaining won’t allow.  
    * JT: Implications for our Stylesheets version numbering: we should be more consistent when we do introduce backwards-breaking changes  
    * JT: Suggests a Working Group or Task Group to hash out backwards compatibility and deprecation   
    * MH: See Stylesheets [issue 795](https://github.com/TEIC/Stylesheets/issues/795) which states that we decided that we should process both until June 2027?  
    * EB: See also issue [2850](https://github.com/TEIC/TEI/issues/2850)  
    * Decision: Make it possible to process both `@name` and `@key` (reconcile 795 and 2850). Add a deprecation warning.    
    * **Action on SB**: To undo change he made, and add a warning.
    * RV: This ticket seems important to sort out before release: 


### Spring [V]F2Fs and Teleconferences  

  * Date ranges that look promising (distilled from last meeting):  
    * March 1 – 19 (EBB’s sabbatical visit to UVic)   
      * notAfter March 19\. (March 20 – 28 is bad for RV)  
    * Sun. February 28 – Wed. March 2? (TR, around [DHd in Marburg](https://dhd2027.digitalhumanities.de/), near Frankfurt) / or Würzburg again?  
    * Do we meet weekly for an hour instead of a VF2F in the Spring?  
    * Maybe 1 hour a week might be sufficient and worth trying for a while.   
    * **Council Decision**: Wednesdays alternating between 09:00 ET & 14:00 ET (which is currently 15:00 & 20:00 CEST and 07:00 & 12:00 PT )

### Next P5 Release  
  * Release techs: EB, TR, UHK (EB as lead tech)  
  * Check/revise dates: Last week of January, week of 2027-01-25  
  * Refridge: 2027-01-15, Freeze 2027-01-22  
  * Best timing for update of p5subset in the Stylesheets?  
    * Assignee (in this case MH) should do so as early as possible in the month  
    * Release techs then do it just before the release.   
    * Should we indicate that this is the last release produced without significant contributions from AI?   

    
### TEI / Open Processing Model (OPM)
Set plans in new year / implement after the next release.


### How to address the use of AI for the TEI website:  

* Raise a ticket if there is an obvious issue with the AI generated content. 
* The banner pop-up image hinders reading the Guidelines, also some of the pop-up images are not fully inclusive and could cause offense.  
    * Do we comment as community members or as Council?  
    * Discussion: Council does have a say in the technical decisions for publishing the website  
      * AI is one thing, judgment of appropriate content / pop-ups is a different issue that also needs to be addressed  
      * The infrastructure group usually makes the technological decisions for the website rather than the Board or Council.  
      * The optics of too-obvious AI usage is not good for the Council. To the end user, the website and the guidelines are the same thing.  
 

### We are TEI campaign  
  * Invitation to contribute to We are TEI series: [Form for submissions](https://docs.google.com/forms/d/e/1FAIpQLScSoD9A6L4I-E67PevDaMX19LNAurYbiqmTMIOpQZ9lSDE-Kw/viewform). \+ discussion in \#board-council Slack channel (hopes Council will contribute “as a Christmas present, mayhaps?”)  
    * Google Form seems over complicated? Can we do this with our own markdown or TEI file and just some guiding prompts?   
    * **Action on Council** to look at the form.   
    * Trial with Council members before inviting contributions from TEI Community members.

### TEI-C website: preview \+ publication bottlenecks:   
  * The obligatory review policy for the website creates a bottleneck. (A few of us, like JC, have permissions to override, but others do not.)   
    * Website changes from Board are done effectively by Magdalena (MT) or James (JC), other members have different roles.   
    * Netlify Previews on tei-c to make it easier for people to “see” their built “We are TEI” profiles? MT’s proposal (decision requested): [https\://github.com/TEIC/website/blob/main/netlify-preview.md](https://github.com/TEIC/website/blob/main/netlify-preview.md)   
    * Question for Infrastructure Group (IG): Make sure these previews are not indexed by Google. We don’t want any traffic.  
    * JT: Could we not use Jenkins or GitHub pages instead of Netlify? We’re already using Jenkins. Jenkins and GitHub pages are also helpful for people with less technical experience. It would also be very easy to add another job on Jenkins and GitHub pages since we already are working with them.  
    * HBS: Proposing the use of alternative technologies as a response to a PR with an already working solution is blocking progress.  
    * Decision: pass to IG.


### Council AI Policy  
  * AI use/research \+ disclosure in Council work   
    * The most controversial / unfinished portion of the draft is the Disclosure section  
    * RV: was tasked to investigate whether there may be a form-filling mechanism for PRs now, as there is with issues.   
      * Answer: issue comments can be pre-filled with a markdown template, thus *suggesting* a structure (ie there could be an AI disclosure section). The only way to *enforce* it would be with some regex checker at the CI step (I wouldn’t recommend this and trust the contributor instead)  
    * Discussion: AI disclaimer in the commit message.  
      * At the git blame granular level, this seems like it introduces a lot of pollution / extra stuff (like Claude branding) in a commit  
      * Will the AI policy restrict agents’ activities in our repos    
      * EBB: Do we currently prevent force pushes? Do we protect our branches, especially our main branch dev.  
      * MH: dev is protected by “branch protections”. MH couldn’t find any actual rules that apply to our dev branch, so we should look more closely at this. See [rules](https://github.com/TEIC/TEI/settings/rules).   
      * HBS: Do we want to have written in the policy that anything that is obviously AI generated that could harm the image of the TEI shouldn’t be approved?  
      * JT: If we frame this as aligning to the Styleguide, to align the AI content with the aesthetic of the TEI Guidelines and TCW.

    * **Reminder: Action** on **subgroup** (RV, JT, MH, EBB, TR) by **2027-01-04**: Update document, making it into a draft TCW34, based on this conversation today.  
      * RV: TCWs don’t have explicit versioning besides `revisionDesc`. Can we have it for TCW34 (Internal AI Policy)?

    * Test [PR \#2998](https://github.com/TEIC/TEI/pull/2998) with AI disclosure.  
    * Consider: Should our next release be marked as the last one without an AI policy or potentially without a significant contribution from AI?


