---
title:  "TEI Technical Council P6 Teleconference, 2026-11"
date: 2026-11
---
# TEI Technical Council Teleconferences, 2026-11

##  2026-11-04 Teleconference

09:30 – 11:00 PCT  \|   11:30 – 13:00 ET  \|  16:30 – 18:00 GMT  \| 17:30 – 19:00 CET

### Present:

* Syd Bauman (SB)  
* Helena Bermúdez Sabel (HBS)   
* Elisa Beshero-Bondar (EBB, Chair)  
* Martin Holmes (MH)  
* Patricia O'Connor (TOC)  
* Martina Scholger  
* Joey Takeda (JT)  
* Raff Viglianti (RV) 


### Apologies:

* Elli Bleeker (EB)  
* Torsten Roeder (TR)  
* Ulrike Henny-Krahmer (UHK)



### TEI Technical Contributor Program

* See latest version of the [website](https://teic.github.io/Technical-Contributors/). TOC and EB created a GitHub project with a [Kanban Board](https://github.com/orgs/TEIC/projects/5) for work on the TCP website. Please check the project board and see if you can contribute to one or more individual lessons. We have taken the liberty to assign some tasks to council members, but feel free to re- or unassign yourself. We would like to have a first draft ready by the end of this month, so that we can circulate the call and hopefully(\!) get started in January 2027\.  
  * Possibly introduce this in January Community Call: usually third Tues. of the month. (RV and JT are trying to keep to the third Tues regularly.)


### Council meeting times

In December, revisit meeting dates / times for Council calls for the new year. 

### AI use/research \+ disclosure in Council work   
  * Discussion of first draft by subgroup (RV, JT, MH, EBB, TR). Influences on our emerging policy:
     * [PKP Policy on AI Contributions to Software](https://pkp.sfu.ca/pkp-policy-ai/)  
     * [AI-DECLARATION.md](https://ai-declaration.md/en/0.1.2/#schema)  
     * New under consideration: [W3C AI Content Disclosure for HTML](https://w3c-cg.github.io/ai-content-disclosure/#disclosure-values) (meta/@ai-disclosure)  
 * Internal vs external policy  
      * Main purpose for now is policy for how Council will use AI for Council work.  
      * Three guiding principles:  
          * If you use AI, say it.  
          * AI use must not be “extractive”: not too burdensome for humans to review  
          * You must be able to explain it and take responsibility for your contributions.  
        * But it is difficult to set a clear boundary for when disclosure is necessary.  
  * Shape of AI disclosure payload:   
        * This could be very formal (e.g. YAML format / markdown that goes into a commit, or it could just be a statement in the PR explanation.  
      * Placement of disclosure  
      * Placement of policy doc (TCW vs [Contributing.md](http://Contributing.md))

### Assign new Guidelines / Stylesheets issues   
  * [Open Guidelines Issues with no assignee](https://github.com/TEIC/TEI/issues?q=is%3Aissue%20state%3Aopen%20no%3Aassignee)   
    * Re [\#2993](https://github.com/TEIC/TEI/issues/2993): RV wants to push some responsive CSS updates to help w/ GL reading on mobile devices. This will not be problematic for the issue, though.
    * No new Stylesheets issues.


### Next P5 Release   
  * Release techs: EB, TR, UHK, lead tech to be determined. None were available for the call.  
  * Determine the dates: previously suggested the last week of January, week of 2027-01-25  
  * We will check w/ release leads on Slack and try to determine this by next Council call.

### High priority tickets needing discussion for the next release
  * (See [all TEI tickets marked for 4.13.0 release](https://github.com/TEIC/TEI/milestone/24))

  * TEI issue [\#2966](https://github.com/TEIC/TEI/issues/2966) \- \<altIdent\> is meaningless in several contexts:  
    * We don’t need a deprecation if we’re removing from locations where altIdent has never been processed at all. Removing it won’t affect anything.   
    * JT: Does deprecation help to share an explanation and educate anyone who might have attempted to apply altIdent in these contexts?  
    * SB: ODD files and processing contexts seem outside scope of concern for backwards compatibility.  
    * MH: Deprecation comes in when we’ve changed a clear decision from the past. This is a “corrigible error” because it’s an accident we’ve inherited.  
    * HBS: Deprecation will not have meaningful information or useful recommendation to guide the user if there was never any articulated purpose or actual processing for the “feature”.  
    * JT: We need better clarification about what is deprecatable and what is a corrigible error, as the current specification and definition is too loosely defined to be useful.  
    * **Action on JT by 2026-11-05:** Edit existing ticket in the Documentation repo [\#30](https://github.com/TEIC/Documentation/issues/30) to update the deprecation procedure to improve the definition of a corrigible error and clarify the specifications for the deprecation process.   
        
* [TEI issue \#2929](https://github.com/TEIC/TEI/issues/2929) \- Customization issue with `@mode` and `<valList>` inside `<content>`:  
    * We think the intention and expectation is that when `valList` is in content applied as a customization, the behavior will be that the entirety of the content is replaced by the new `valList`. (That is usually the default behavior elsewhere in our processing.)  [2026-11-04: MH added this to the ticket.]  
    * Need to add documentation in the Guidelines.   
    * Status Go to test to be sure it works as expected. If it does not work as expected, open a Stylesheets ticket to resolve the issue.  
        
* TEI issue [\#2877](https://github.com/TEIC/TEI/issues/2877) \- one and only one `<schemaSpec>` per customization ODD:  
    * SB: recommends removing the magic processing of just the first schemaSpec, and requiring that the customizer specify in a parameter which one is to be processed, otherwise an error is issued.   
      * RV: Roma will by default pick the first or follow the Stylesheets default processing. Roma probably cannot surface the exact error message coming from Garage/Stylesheets, so it should probably indicate that it’s only processing one schemaSpec (the tool should only support a single schemaSpec). (Perhaps add documentation to that effect.)  
    * May need to open a Stylesheets ticket for processing: just to see where it’s processed and requires adjustment.   

* [TEI PR \#2968](https://github.com/TEIC/TEI/pull/2968): (completed): make `<front>` and `<back>` content models identical (merged by North American subgroup on 2026-10-14).  

* [TEI issue \#2709](https://github.com/TEIC/TEI/issues/2709) : Better define `@rotate` with respect to nested zones and multiple surfaces  
    * See ticket for NA ticket subgroup recommendations for revisions.  
    * MH: Need to clarify the specifications of the offsets of the zones in relation to the reader.  
    * RV: In relation to a vector image, if you rotate an object it is actually the points that you are rotating.   
    * What is meant by `@rotate` is not defined currently in the Guidelines. Refer to Chapter 5 where [Text Rotation](https://tei-c.org/release/doc/tei-p5-doc/en/html/WD.html#WDWMTT) is discussed.  
    * Discussion: should `@rotate` distinctly refer to the orientation of text, and be distinguished from the `@points` value?   
    * We need to make sure we don’t have two different systems colliding for handling images vs. handling text  
    * Examples in WD (Ch. 5) were probably conceived before we had sourceDoc. We need to reconcile these approaches to encoding.   
    * Should `@rotate` be on `zone`? What we want is a good point system, and use CSS with style to indicate the rotation. We already have a mechanism for this.  
    * By the end of the discussion, it was clear that we don’t have a precise idea of what the meaning of `@rotate` is saying, and how it relates to the use of @points. One suggestion is that while `@points`, `@ulx` etc. define the physical location of the zone on the parent surface or zone, `@rotate` specifies the amount of rotation that would be required for the reader to read any text in the zone in its normal orientation; so while a square zone might have @urx and friends positioning it so that it appears like a diamond on the parent surface, its `@rotate` value might specify that the text on it is actually in a different orientation. But this would be a relatively novel interpretation. Much more thought and discussion needed.


##  2026-11-25 Teleconference

09:30 – 11:00 PCT  \|   11:30 – 13:00 ET  \|  16:30 – 18:00 GMT  \| 17:30 – 19:00 CET

### Present:

* Syd Bauman (SB)  
* Helena Bermúdez Sabel (HBS)   
* Elisa Beshero-Bondar (EBB, Chair)  
* Martin Holmes (MH)  
* Ulrike Henny-Krahmer (UHK) \[arrived late\]  
* Torsten Roeder (TR)  
* Martina Scholger  
* Raff Viglianti (RV) 


### Apologies:

* Elli Bleeker (EB)  
* Joey Takeda (JT)  
* Patricia O'Connor (TOC)



### Schedule Revisit meeting dates / times for Council in 2027

Please fill out calendar poll in Slack.


#### Spring Virtual F2F?
  
  * EBB's sabbatical, visit to Victoria, BC: March 1 – 19, 2027   
  * March 20 – 28 is bad for RV  
  * MH Coordinate small groups in related time zones   
  * SB: or both:-)   
    * Once in a while, meet for 2 or 3 meetings for SVF2F?   
    * Several small-group sessions, \+ 1 SVF2F? 
  * TR contemplates arranging a TEI meeting around Sunday 28 February – Wednesday March 2  
    * DHd will take place in Marburg (close to Frankfurt), Feb 1–5  
    * [https\://dhd2027.digitalhumanities.de/](https://dhd2027.digitalhumanities.de/)  
    * Feb 1 & 2 are workshop days  
    * TR is happy to host Council in Würzburg again (not far away from Marburg) or arrange something elsewhere in the region.

### OPM Meeting? 
  * Not scheduled  
* OPM: We did decide to work with it  
  * We should arrange the introductory meeting and invite Magdalena  
  * Project has been considered in parallel with ATOP  
  * Intention: GL would be built from an intermediary stage from ATOP and possibly OPM has anticipated that. We need to consult.   
  * Is PDF output part of OPM rendering? Yes, through Typst (similar but easier than LaTeX) and Print CSS.  
* MH: We should try to implement OPM immediately after the next release  
  * RV: Council needs to establish our policy on AI work. If we're allowed to use it in Council work, that could help us adapt OPM more quickly. TEI community members are already working with AI.


### Next P5 Release  
  * Release techs: EB, TR, UHK, lead tech to be determined. None were available for the call.   
  * Dates previously suggested the last week of January, week of 2027-01-25. Check with release leads on Slack and try to determine this by next Council call.   
  * Refridge: 2027-01-15, Freeze 2027-01-22


### Community Calls update:  
  * RV: November community call helped familiarize community w/ Infrastructure group activity after the recent outages.  
  * No call in December. Resume in January.  
  * JT & RV recently met with Sydney Lines; SL will use some of her hours from the TEI conf grant to help us with planning/improving CCs over the next few months  
    * Council extends its thanks to Ms Lines, agreeing this is a good use of her available time  
  * We will be considering some new formats as well as launching a survey in the next month   
  * Ideas for topics that can bring in beginners (like: how do you encode a personography?): Invite students from our networks to attend.   
  * Or come up with a complex situation and discuss complicated encoding possibilities: “How would you approach this problem?”  
  * Trying to make it exciting to get more people to come.  
  * EBB: Should these ideas be connected to the Technical Contributors Program?   
    * RV: Not so advanced because the new program is for maintainers of the TEI. The community call idea is for simpler content.  
    * EBB: Reach out to people who work w/ students / new learners of TEI to ask them to incentivize attendance of a Community Call.  
  * RV: Host a community call in Spanish, French, other languages. German and English are well represented.  
    * Kiyonori's regular East Asian SIG meetings: perhaps invite one to be a community call?   
    * SB: Deliberately schedule a CC at a mutually convenient time for Japan / East Asia and CC host time zone  
    * RV: Maybe better for it to just be scheduled at regular time for East Asian group: they schedule, we try to attend.  
    * MS: There was a PhD student with questions at the last call who did not speak up: Include in CC registration form an opportunity to enter a question. “Do you have any questions or issues you would like to see discussed?”

### AI use/research \+ disclosure in Council work   
  * Subgroup (RV, JT, MH, EBB, TR) draft work.
      * Discussion of how we disclose: Do we really need “Disclosures are structured according to the [AI-DECLARATION.md schema](https://ai-declaration.md/en/0.1.2/#schema).”  
        * Should we invent something in XML / TEI for this?  
        * MH: When we work with AI iteratively, back and forth discussion / correcting, revising, developing: It becomes difficult to pin down and more time than the actual work of the PR. Is there a payoff?  
        * Once we accept something in the code, perhaps best that we just own it.   
        * SB: Might be useful to know which parts of the code are writ by one of us vs. the AI?   
        * But the person who introduces the PR MUST be able to understand and defend the code even if AI wrote it.  
        * RV: It's like 'git blame': If it says RV was assisted by AI we might understand the code from a different angle: it might help us to scrutinize the code more carefully if we know if it was assisted by AI and how much.   
        * It's true that the human is responsible, but they used AI in some way, so we should know.   
        * EBB introduces example of NYT message to writers/editors to use an older version of Photoshop that does not subject work to AI processing.  
        * MH: Do we need to be so concerned w/ mainstream uses of AI like this, since our work is with code?  
          * Very shortly we'll be using AI whether we like it or not (it's baked into Google searches, etc.)  
          * GitHub CoPilot, etc. It will be harder to find the boundary between what we write and what AI writes.  
          * We may be overthinking this.  
        * MS agrees with MH: Even when we translate, we're using AI.  
          * We should look at our licensing of the data in more detail, when we feed our data to generative AI: Licensing and Citation page should be in line with use of generative AI if we're proceeding.  
        * TR: We should not be strict about AI inclusion rules b/c it is difficult to distinguish human from AI. But we can wish for some things: If you submit a PR, and you think it important to disclose, we could leave it to the discretion of the authors: Use a tag: I used a particular version of an AI model. This could help with fluid and open review of contributions.  
          * What will we do with agents?   
          * What if I request an agent to revise the Guidelines according to some rules, I provide the instructions but the agent opens the PR on the GL? Is that going to be acceptable?  
          * Could we wish for the disclosure of the prompts in such cases.  
        * RV: We have to disclose the use of AI in some way: "IF you feel like you should, than do, and do it in this way:  
          * Agentic AI is the use-case. Asking for suggestions and improving your own code is not much different from Stack Overflow consultation.  
          * Going to an AI which has access to the codebase and making a request is different.  
          * We can't bypass this distinction.  
          * Don't use GL for authoring text   
        * HBS: We should not have PRs exclusively drafted by AI. Humans need to draft the PR and the text explaining it.  
        * Council should carefully control the permissions our agents have to our repositories  
        * MS: Re disclosure of prompts: our work shifts from coding to reviewing. I hope we receive code that's carefully reviewed by the people who submitted it so we don't have to resort to using AI to understand the code submitted.  
        * MH: Agents should not submit PRs. Agents are personally nurtured and opinionated and don't have the same point of view as the people working with them. But we can only expect this of Council, not of our community.   
        * We need to care about the provenance of the commits.   
      * RV: Having a policy of what we expect, even if we can't enforce it, it will have an effect. Most will likely follow our requirements.  
        * Consequences: if we find out you used AI without disclosing it, do we ban future contributions? (Possibly too extreme)  
        * When we receive contributions outside Council, we *do* evaluate and merge them. The problem is labor.  
        * If we're inundated by gen AI contributions, we're bottlenecked w/ problematic contributions. Ultimately it's Council's responsibility to merge to dev.  
        * We need a policy to streamline our work.  
      * TR: What does it mean to make P6 be AI ready, as we've discussed in the past. Current policy is for P5, but it will need to be relevant for P6, too.   
        * Translations for example.  
        * RV: AI ready for AI use: We make sure that P6 is easily understood by AI scripts. We work on an MCP provider of our own, for example.  
        * P6 needs to be easily machine readable where customization options are more complex.  
        * When you don't know the TEI very well, the AI will know it for you, possibly incorrectly   
      * EBB: call for Modification of the AI draft based on this discussion  
      * MH: Maybe it's a Contribution Policy as well as an AI policy.   
        * RV: what's urgent is our control of ourselves  
        * Start a new document that's a Contribution policy  
      * RV: There may be a form-filling mechanism for PRs now, as there is with issues.  
        * Action on RV to investigate.

    * MH suggests we draw a clear line with some upcoming release (probably January) about it being the last release produced without the AI policy or significant contributions from AI  
    * **Action** on **subgroup** by **2027-01-04**: Update document, making it into a draft TCW34, based on this conversation today.  
    * Council should carefully review [PR \#2998](https://github.com/TEIC/TEI/pull/2998): example of AI use and disclosure.

