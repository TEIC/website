---
title:  "TEI Technical Council P6 Teleconference, 2026-09"
date: 2026-09
---
# TEI Technical Council Teleconferences, 2026-09

*Since April 2026, the Technical Council began meeting twice per month, and later decided to meet on a weekly basis in 2027. 
For ease of posting and review of Council activities on the TEI-C website, from these September 2026 minutes onward, Council's multiple meetings for a given month are now combined in a single markdown file for each month. --EBB (2026-12-19)*

## 2026-09-11 Teleconference

8:30 – 10:00 PDT  \|   11:30 – 13:00 EDT  \|  16:30 – 18:00 BST \| 17:30 – 19:00 CEST

Started @ \~15:35Z

### Present:

* Syd Bauman (SB)  
* Elisa Beshero-Bondar (EBB, Chair)  
* Martin Holmes (MH)  
* Patricia O'Connor (TOC)  
* Martina Scholger (MS)  
* Joey Takeda (JT)  
* Raff Viglianti (RV)   
* Torsten Roeder (TR)

### Apologies:

* Helena Bermúdez Sabel (HBS)   
* Elli Bleeker (EB)  
* Ulrike Henny-Krahmer (UHK)


### Topic of the next September meeting: Stylesheets or P6?  
  * Discussion: If we work on ATOP tickets, we'll make it easier to maintain P5 while working on P6.  
  * What's going to be the equivalent of tagdocs / tagdocs processing for P6?  
  * SB and MH: Clearly specifying ODD for P5 will give us a better starting point for P6. 
  * See [TCW 33: Formal Specification for ODD and ODD Processing
](https://tei-c.org/documentation/tcw33/)  which needs to be developed.
  * RV: can we split next meeting to ATOP/Stylesheets and P6?  
  * SB: Clarification: they're not the same thing: Stylesheets is about processing GL.  
  * Plan: Council's next meeting will be split ATOP & P6; meeting after that (P5) split GLs & Stylesheets  
  	* **Action on SB, HBS, MH:** To triage Stylesheets issues ahead of next (P5) Council meeting  
  	* RV: ATOP work may be orthogonal to P6: work that we can solve on Stylesheets that we can complete will help us save time to work on P6.  
  * **Decision**: The next P6 meeting can start with ATOP and then we move on to P6 discussion, with a focus on what will replace ODD.**

### Assign new Guidelines / Stylesheets issues   
  * [Open Guidelines Issues with no assignee](https://github.com/TEIC/TEI/issues?q=is%3Aissue%20state%3Aopen%20no%3Aassignee)   
  * [Latest new Stylesheets Issue](https://github.com/TEIC/Stylesheets/issues?q=is%3Aissue%20state%3Aopen%20no%3Aassignee%20sort%3Aupdated-desc%20created%3A%3E2026-01-01) (opened in May by community member)  
    * [\#813](https://github.com/TEIC/Stylesheets/issues/813) has a PR ([\#814](https://github.com/TEIC/Stylesheets/issues/813)) that can probably just be merged —SB  
  * Are any of these high priority for the next release?  
    * [\#2965](https://github.com/TEIC/TEI/issues/2965) — JT  
    * [\#2963](https://github.com/TEIC/TEI/issues/2963) — TOC  
    * [\#2962](https://github.com/TEIC/TEI/issues/2962) — blocked  
    * [\#2957](https://github.com/TEIC/TEI/issues/2957) — P6  
    * [\#2941](https://github.com/TEIC/TEI/issues/2941) — SB & MH  **add to October P5 Agenda**  
    * [\#2932](https://github.com/TEIC/TEI/issues/2932) — EBB and JT  
    * [\#2894](https://github.com/TEIC/TEI/issues/2894) — P6  
    * [\#2875](https://github.com/TEIC/TEI/issues/2875) — P6  
    * [\#2843](https://github.com/TEIC/TEI/issues/2843) — P6  
    * [\#1417](https://github.com/TEIC/TEI/issues/1417) — blocked  
    * Stylesheets [\#813](https://github.com/TEIC/Stylesheets/issues/813) — linked with this PR: [https\://github.com/TEIC/Stylesheets/pull/814](https://github.com/TEIC/Stylesheets/pull/814)  CLOSED  
    * Stylesheets [\#817](https://github.com/TEIC/Stylesheets/issues/817) — HBS


### Presentation about P6 at Editopia

  * Review / discussion of Council members' presentation (MS, UHK, TR)
  * TR: proceedings? (also in regard to Vancouver panel / jTEI)  
  * Overview: Positive response from the audience.   
    * 3 parts: What we don’t like in P5, what we want from P6, discussion of the TEI conference P6 panel  
    * People were in favour of the abstract model, but the issue of backwards compatibility was controversial. Some wanted to maintain compatibility, while others were in favour of moving forward without it.   
    * We (Council) are still uncertain about blueprints: what they will be / how they will be implemented.  
    * Most agreed about P5's difficulty, that difficulties should be removed in P6.  
    * MH: what do people mean, or think they mean, by “backwards compatibility”?  
      * a P5 document is valid against P6?  
      * a P6 document is valid against P5?  
      * Is it about having software to convert? (like XSLT to translate from one to the other?)  
      * TR: The question reveals divergent understandings of this concept in the audience.   
      * RV: Maybe we need something in P6 to clarify how it's different from P5. P6 isn't just invalid P5. E.g. a different namespace.  
    * Poll circulated at TEI 2026 conference: should we continue to use it and collect responses? Deferred to next meeting.  

### Editopia and JTEI Proceedings 

  * Will the Council prepare separate articles for Editopia vs. JTEI?  
        * A1: No, Council will not submit article on P6 panel for jTEI  
        * A2: Up to Editopia presenters if they want to submit an article for those proceedings  
          * Editopia was a debate structure, and could be represented as "current state of the debate" keeping things open-ended.   
          * To be determined: how much of Council is involved as authors of Editopia proceedings piece.  
  * JTEI: Council will not be submitting anything yet, but JT / TEI organizers are preparing a comics page about the P6 panel in the proceedings--but more of a high-level summary.

### TEI Technical Contributor Program Preparation (EB, TOC)  
  * Repo: [https\://github.com/TEIC/Technical-Contributors](https://github.com/TEIC/Technical-Contributors)   
  * \[Reminders of materials needed / tasks to do\]  
  * Deferred to next Council meeting  
      
### AI and the Guidelines 

* Improving the P5 Guidelines for automatic translation and AI 
  * AI tools can help us with i18n. When we draft a new section of the GL, we can test it with AI tools for translation.  
  * MS: Trialled this before for meetings and workshops, consistency needs to be prioritised especially regarding the translation of terms. 

* Use of AI on the Guidelines  
  	* RV: Using Gen AI for the Guidelines: Tested with Claude and it has been useful for parsing the content. Caveat: RV knows the GL very well already, we need to have documentation in place to guide TEI members on how best to apply AI to the Guidelines.  
    * Can we put together guidelines on how to use gen AI with the Guidelines? 
    * JT: Good thing for the AI SIG\! See [https\://llmstxt.org/](https://llmstxt.org/) to prepare exactly what we want.  
    * Can we have a bot blocker in place?  
    * EBB: Do we need to be preparing local AI resources that we can endorse using?   
    * TR: Do we need a disclaimer for these AI translations? GL language are complicated for translation and may be misinterpreted: Should we provide Council approval on translations? Translations checked by Council members?   
    * At TOC's work they use machine-translations and prepare a machine-translation disclaimer added to start of such documents. Having a statement that distinguishes Council or TEI members confirming correctness would be helpful.  
      * Recommends preparing glossaries to ensure that translations are correctly using key terms. Compiling a glossary for TEI Guidelines would be helpful.  
  * MH: We don't want to waste work on too much preparation of centralized documents for AI consumption. Perhaps one plain text document is best. Perhaps the glossary is too much work. What about when the meaning of a term is defined in a context?  
  * EBB: giving small, open-weight AI models proper (XML-stack) parsing tools to read the base format for the Guidelines: improve what's generally available for AI to access GL precisely.    
  * RV: maybe it's too much work for Council to be preparing specialized resources?  
  * Implications for P6: does gen AI stand to help, can we prepare the TEI for AI use?
  * SB: We should probably be considering use of the [Internationalization Tag Set](https://www.w3.org/TR/its/)

### P5 Tickets and PRs   
* [TEI PR \#2855](https://github.com/TEIC/TEI/pull/2855) — oddDecl elements only in ODD stuff — Merged


* [TEI PR \#2888](https://github.com/TEIC/TEI/pull/2888): [proposed att.linguistic.dependency class for lightweight dependency syntax description](https://github.com/TEIC/TEI/pull/2888#top)  
  * This has to win some kind of record for most commits on a PR?
  * MH hopes we can prepare this for the next release. Is this particular feature set very specific to one small community, or does it have broad enough application to be worth including in P5? This site [https\://universaldependencies.org/](https://universaldependencies.org/), especially the history of the development of their guidelines, suggests this is well supported and widely used. 
  	* SB: No opinion on breadth of applicability, MH. I have been meaning to get to this for some time now, but its size is a bit of an impediment. 
    * Let's find one other person with linguistics expertise to review before merging.  
      * Plan for this to be included in the next P5 release. Ask someone from the Linguistics SIG to make sure it's as they like it? **Action on MS by 9/18** to contact Susanne Haaf. – done, 2026-09-11.

     
* [TEI PR \#2959](https://github.com/TEIC/TEI/pull/2959): MH believes this is ready to be merged; SB’s requested changes have been made; SB agrees.   
    * Take another look after the conflict is addressed.   
    * Ready for JT to merge after that. 
      
* [TEI PR \#2958](https://github.com/TEIC/TEI/pull/2958): Merged.  
    * **Action on EBB by 9/18:** To open a ticket as an example / to think about in the P6 Sandbox. \[EBB: DONE 9/15: Opened [https\://github.com/TEIC/p6-sandbox/issues/6](https://github.com/TEIC/p6-sandbox/issues/6)\]  

* [TEI PR \#2882](https://github.com/TEIC/TEI/pull/2882): This is labelled Draft, but it looks like it’s working just fine.  
    * MH writing comment to ask James to provide an example, etc.  
    * Removed Draft label.  

* [TEI Issue \#2938](https://github.com/TEIC/TEI/issues/2938): This just needs a decision from Council: should we continue to avoid using `<valDesc\>` in P5 (and therefore remove the only three instances of it), or is there no reason for the injunction to avoid it (in which case we need to figure out when to use \<remarks\> and when to use \<valDesc\>).  
    * JT: We could get rid of `<valDesc/>`  
    * SB: maybe just remove it from p5ODDs so it's not in the GL processing.  
    * MH: writing on ticket to replace the isolated instances of it in the GL and then remove it from P5Odds.  
    * JT: The only place we use valDesc is on attDef, so we should add a `<remarks\>` about that to help clarify for people.  
    * MH: Ask the TEI Community if anyone is using valDesc  
    * SB: Review the ODDs in the ATOP repo to see if it's in use there and decide.  
    * **Action on Council by next Council meeting:** Determine whether `<valDesc>` is in use and decide on whether to deprecate it or not.  
    * JT: Recommend the use of constraintSpec instead of `<valDesc/>`: [https\://github.com/TEIC/TEI/issues/2875](https://github.com/TEIC/TEI/issues/2875) 


# 2026-09-23 Teleconference

8:30 – 10:00 PDT  \|   11:30 – 13:00 EDT  \|  16:30 – 18:00 BST \| 17:30 – 19:00 CEST

Started @ 15:34Z

### Present:

* Syd Bauman (SB)  
* Helena Bermúdez Sabel (HBS)   
* Elisa Beshero-Bondar (EBB, Chair)  
* Martin Holmes (MH)  
* Joey Takeda (JT)  
* Raff Viglianti (RV)   
* Torsten Roeder (TR)  
* Guest: Magdalena Turska (MT)

### Apologies:

* Elli Bleeker (EB)  
* Ulrike Henny-Krahmer (UHK)  
* Patricia O'Connor (TOC)  
* Martina Scholger (MS)



### Grants to discuss with Board?  

  * EBB attended info session for [Humanity in AI Grant](https://humanityai.ai/open-call/):   
    * Specifically for 501(3)(c) non-profit organizations in the US  
    * Might help TEI with P5 and P6?   
    * “Priority consideration: Open-Weight and Open-Source AI”:   
      * Build on EBB’s project on local models \+ MCP w/ XML parsing and related tools ([repo](https://codeberg.org/newtfire/digitxml-mcp), [TEI presentation](https://zenodo.org/records/21939630)): Helpful for P5 and P6 work?  
    * RV: One of the main outcomes (maybe the main outcome) should be scaffolding AI support for P6, particularly because we have been discussing:  
      * Interactive guidelines  
      * A greater need for customization / blueprinting  
    * RV: Ideally this work would be in coordination with other P6 funding (ie to support large international workshops) so that results are coordinated and can feed into each other.  
    * Write/Draft proposal info here. Board would be submitting this so we need to work with them / get their approval:   
      [2026-HumanityAI-ProposalDraft](https://docs.google.com/document/d/1wJ9e_5DSnJcGKuDxOftZ-TJug1QJwsGkI_I8NVsFC_4/edit?tab=t.0)

### AI use/research \+ disclosure in Council work 
    
 * Contribution policies to consider:
  	* Codeberg: [https\://codeberg.org/](https://codeberg.org/)   
    * RV recommends: [https\://pkp.sfu.ca/pkp-policy-ai/](https://pkp.sfu.ca/pkp-policy-ai/) 
    * [https\://github.com/umd-mith/iiif-media-parsers\#ai-assistance](https://github.com/umd-mith/iiif-media-parsers#ai-assistance)   
* If an AI contributed to a change, should the AI GitHub account be attached as author? RV thinks it’s over the top, but it reflects practices of Apache and others.  
* Should we make a policy about community commits to the TEI repositories?  
* But also, how do we want to do work within Council?   
* TR: Editopia conference discussed AI a lot in relation to digital editions. We do need to include / allow it in some way, but set some guidelines for ourselves.   
	* AI attribution as co-author of certain materials? If involved in commits.  
    * HBS: Do we limit ourselves to open-source models? Or limit ourselves to specific models that we approve of, that work fairly with attribution of source materials?   
    * TR: AI needs to be included in grant applications in long-term projects: how used / say for translations in digital edition. In his grants: evaluating models: which are non-commercial, more open, better for the community? Self-hosting models for the TEI.  
    * JT: Maybe developing TEI’s policy and resources on AI use are part of the HumanityAI grant application. But also maybe we can create something now so as not to avoid the issue.  
    * MH: We should avoid incurring expensive dependencies. But AI can and does make helpful contributions with well-documented code and tests, if directed appropriately. When we review a PR, we do need to understand and be able to maintain what’s included in it.   
    * MT: Community contributions should be reviewed as a priority, and perhaps this policy should exclude bots, and reserve the right to deprioritize contributions where a human is apparently not taking responsibility. A human should be making each PR and be able to explain it to us (we shouldn’t have to review things we don’t understand.)  
    * MH: Likes PKP’s rule on this: “Do not submit code, comments, or any other contribution using an unmonitored AI agent.”, but would tighten it up by removing “unmonitored”. All commits, PRs, etc. should be made by a human.  
    * **Action on subgroup (RV, JT, MH, EBB, TR)**: begin draft of an AI policy by 2026-10-07 meeting

### Open Processing Model Discussion
 
* HBS and Magdalena: [Open Processing Model Release](https://www.e-editiones.org/posts/opm-save-the-date/) (15 Sept. 2026): TEI PM   
  * (See our previous discussion from F2F Vancouver)  
  * We have a mechanism to process ODD files, for TEI Guidelines and any ODD customization project, to make a completely static website. Has no dependencies on eXist or other databases. OPM built on Python is the only dependency.  
  * We have two Processing model implementations now. Thus we have strong evidence that certain Publisher extensions are reflecting shortcomings in the original PM specification and should be ported back into the standard. This would be particularly important if the pipeline is to be used to produce the TEI Guidelines. Originally we agreed to split responsibilities with the ATOP workgroup, so that the new PM implementation will be used for Guidelines production.. They would like to make the OPM an official dependency on which Council workflows rely.  
  * Would like to have a meeting dedicated to this.   
  * MH: Documentation-generation process–is it built on top of the processing model? Yes.   
* Magdalena: See the PR that’s making some corrections to the Guidelines examples (that were confusing or suggesting a suboptimal (or non-recommendable) practice)  
    * [PR \#2979](https://github.com/TEIC/TEI/pull/2979): Changing content model of modelGrp:   
* RV: How is XPath handled in OPM? Is it using Saxon-C? Magdalena: Saxon is not used. OPM handles XPath 3.1 and is about to handle certain XQuery expressions. Writing some expressions in XPath vs. XQuery (XQuery can do ‘order by’) : OPM as an extension would support XPath \+ XQuery (e.g try and catch). 
	* RV: interested in what level of complex programming logic can be injected (could it be a hackable “back door”?) 
    * Magdalena: It’s fine if the standard is unclear on this: might be a mistake to constrain it too much. (Don’t want to prevent the stuff that’s proven to work.) Note that what teidata.xpath currently says is just “When writing programs that evaluate XPath expressions, programmers should be mindful of the possibility of malicious code injection attacks. For further information about XPath injection attacks, see the [article at OWASP](https://owasp.org/www-community/attacks/XPATH_Injection).” 
    * Magdalena: OPM does take care of security, but we can take a closer look together. We do also want for this to be portable to other processors on projects, therefore full XQuery support should not be enforced by the specification. XPath support (as the Guidelines say now) is critical. Obviously implementors must always make some provisions that are highly depending on the environment (e.g. access to external documents).   
    * Decision: arrange a meeting with Magdalena, not one of the official Council meetings: **November: Action on Magdalena:** send us a poll in Board-Council channel. 


### Tickets

* [\#2967](https://github.com/TEIC/TEI/issues/2967) `<macroSpec>` and `<dataSpec>` should not allow `<valList>` as a direct child”  
  We think this is uncontroversial, but should get Council approval, and would be better to do this very soon (to match [\#2886](https://github.com/TEIC/TEI/pull/2886)).  
  * Decision (posted on ticket): Council approves this plan, and treating it as a corrigible error without need for deprecation.

* [\#2282](https://github.com/TEIC/TEI/issues/2282) “attributes of \<attRef\>”  
  
  * Most of this is already set: we have already changed `@name` to `@key`, and we approved requiring `@key` and `@class`. 
  * Remaining work: Come up with a mechanism for referring to an attribute defined in a RELAX NG grammar, not using TEI ODD; 
  	* See [RV comment](https://github.com/TEIC/TEI/issues/2282#issuecomment-3292757277) with which MH & SB, and Council concur. 
  * Note that this is NOT for PureODD. Steps required would be:  
  		* Extend deprecation of attRef/@name (currently set to 7½ weeks from now)  
  		* Allow \<rng:ref\> as a child of \<attList\>  
  		* Change Stylesheets so it is handled properly  
  		* Maybe add an example (in 23.8.2?)  
  		* Change any occurrences in P5 (there is one in Exemplars/tei\_its.odd)  
  		
* [PR \#2960](https://github.com/TEIC/TEI/pull/2960) “allow only one child `<desc\>`, `<gloss\>`, or `<remarks\>` of a given language”  
	*  Reviewed by MH and RV. Merged by HBS during meeting. This closes [\#2729](https://github.com/TEIC/TEI/issues/2729))

* [\#2826](https://github.com/TEIC/TEI/issues/2826)  
	* See [final comment](https://github.com/TEIC/TEI/issues/2826#issuecomment-5298964557)) 
  	* Discussion over whether this should be generally applicable or just for P5 ODDs. Possible for project customizers to want to add additional remarks in a language? But arguably they can/should condense them?  
  	* Consensus that we should just do this for P5 ODDs so we won’t need a deprecation period…  
  	* Shouldn’t your own remark have its own `@ident`? Ident is optional on `\<remarks\>` but we will require it after the deprecation period (middle of 2027). Council agreed and noted on ticket. 
  	 
* [\#2877](https://github.com/TEIC/TEI/issues/2877) “one and only one `<schemaSpec\>` per customization ODD”  
  This requires discussion (and work if we want to do it; and would need deprecation).  
  	* SB: Only the first `<schemaSpec\>` (in document order) is processed unless the user specifies a different one via its `@ident`.  
  	* Purposely having multiple \<schemaSpec\>s in a single ODD document is very rare, but does happen.  
 	* Might be done to generate multiple similar schemas, potentially using a lot of `<specGrp\>`s (and `<specGrpRef\>`s) for the parts that are the same.  
 	* But we recommend doing this kind of thing with ODD chaining now.  
  	* Is it a problem worth fixing?   
  	* JT: Looking ahead to P6, ATOP might want to be defensive of having too many options to process. We should continue to handle this parameter to specify a schemaSpec, because we already handle multiple `<TEI\>`s in a `<teiCorpus\>`.   
  	* Unresolved: Discussion to be continued in a future meeting.








  
