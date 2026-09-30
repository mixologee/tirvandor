<style>
/* UPDATED | KDP hardcover: 8.25" x 11" trim size, page extended to 9.25" x 11.75" so the
   printer treats the surrounding 0.625" (Spine Side) / 0.375" (top, bottom, outer edge) as bleed/margin.
   Margin and Padding values keep text + images well inside
   the trim, centered between left and right margins (no odd/even gutter).
   Bottom padding is larger to leave room for page number / footnote.
   Ref: https://kdp.amazon.com/en_US/help/topic/GVBQ3CMEQW3W2VL6 
   
   https://homebrewery.naturalcrit.com/new
   */



.page {
  width: 9.25in;                /*Print size 9.25in (.page+.page padding left and right)*/
  height: 12in;                 /*Print size 12in (.page height + padding top and bottom)*/
  background-size: 100% 100%;
  padding-top: 0.85in;         /*Bleed and Safe Margin + 0.35in */
  padding-bottom: 0.5in;      /*Bleed and Safe Margin + 0.1in */
}

/* Even Pages (Right Hand Side): Bleed is on the right (outside), gutter on the left (spine) */
.page:nth-of-type(odd) {  
   padding-left: 1.25in;        /* 0.625" Inside (Gutter Margin) + 0.27in */
   padding-right: 1in;       /* 0.125" Bleed + 0.25" Outside Margin + 0.5in   */
}

/* Odd Pages (Left Hand Side): Bleed is on the left (outside), gutter on the right (spine) */
.page:nth-of-type(even) {
   padding-right: 1.125in;        /* 0.625" Inside (Gutter Margin) + 0.27in */
   padding-left: 1in;       /* 0.125" Bleed + 0.25" Outside Margin + 0.5in   */   
}

.page .pageNumber,
.page .footnote {
    position: absolute;
    bottom: 0.75in;             
    left: 0.625in !important;   /* Position Left elements within page layout */
    right: 0.625in !important;  /* Position right elements within page layout */
    width: inherit !important;
    display: block;
}


/*Overrides for style.css*/

.page:after {
    bottom: 0.70in !important;    /*Adjusts footer graphic position from bottom*/
}

.columnWrapper {
    max-height:95% !important;
}

/* 2. Position the Footnote text slightly left of center */
.page .footnote {
    text-align: left;
    margin-left: 0.5in; /* Adjust this to push the text further left */
}

/* 3. Position the Page Number slightly right of center */
.page .pageNumber {
    text-align: right;
    padding-right: 0.5in; /* Adjust this to push the number further right */ 
}

/* Constrain absolutely-positioned chapter-opener images to the safety margins.
   The cover image (filename contains "cover") is excluded so it can bleed to
   the page edge. Matches both with-space and no-space style serializations. */
.page img[style*="position:absolute"]:not([src*="cover"]),
.page img[style*="position: absolute"]:not([src*="cover"]) {
    /*top: 0 !important;
    left: 0 !important;
    right: 0 !important;
    object-fit: cover;
    margin-bottom: .5in !important;*/
}

/* Display settings for Chapter Cover Images */

.cvr-img-top img, .cvr-img-bottom img {            /*Chapter images*/
    position: absolute;
    width: 100%;
    object-fit: cover;
    left:0;
}

.cvr-img-top img {top:0;}       /*Chapter images pinned to top*/

.cvr-img-bottom img {bottom:0;}  /*Chapter images pinned to bottom*/

.col-img img {display: block; z-index:1; margin: 0 auto;} /*Characters and Creatures*/

.col-img-item img {display: block;  z-index:0; width: 50%; margin:1%;} /*Item images*/
  

/* Checkboxes drawn in CSS. The ballot-box glyph (U+2610) is not in the
   Homebrewery fonts and renders as mojibake in the PDF, so draw it instead. */
.cb {
    display: inline-block;
    width: 0.62em;
    height: 0.62em;
    border: 1.5px solid #3b2a1a;
    border-radius: 1px;
    margin-right: 0.35em;
    vertical-align: -0.02em;
    background: rgba(255,255,255,0.35);
}
</style>

{{frontCover}}


{{banner 5th Edition Compatible Campaign}}

{{footnote
The Heroic Campaign | When good people face impossible choices
}}

![so_campaign_cover](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/tirvandor-cover-shattered-oaths-campaign.jpg){position:absolute,top:0px,left:0px,width:100%}

{{skipCounting}}
\page

{{insideCover}}

# Shattered Oaths
## Campaign Guide
___

**A 5th Edition Campaign for Levels 1-15**

*What happens when a hero's oath conflicts with a hero's heart?*

![so_banner](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/banners/tirvandor-banner-shattered-oaths.png){position:absolute,top:200px,left:12.5px,width:100%}

{{padding-top:415px}}

#### Copyright & Attribution

**Tirvandor Shattered Oaths Campaign Guide** ::

Copyright © 2026 Janky Games LLC. All rights reserved.

Author: Jason Scheponik. Published by Janky Games LLC. First printing.

All original content including world lore, characters, locations, storylines, and artwork are the exclusive property of the author.

#### Attribution

This work includes material from the System Reference Document 5.1 (SRD 5.1) by Wizards of the Coast LLC and is licensed under the Open Game License version 1.0a (reproduced in full in the Legal Notices at the back of this book).

The SRD 5.1 is available at https://dnd.wizards.com/resources/systems-reference-document.

#### Product Identity

The following are designated as Product Identity: Tirvandor, Shattered Oaths, and Blood & Coin as product and product line names; the Janky Games LLC name and logo; all proper names of characters, locations, organizations, and factions; all storylines, plots, and narrative elements; all original artwork and maps; the Seven Ascended concept; the Seven Bound Ancients concept; the names and descriptions of all original magic items; the Worldrend event and timeline; and all campaign content. The full designation appears in the Legal Notices at the back of this book and governs.

{{skipCounting}}
\page

{{toc,wide
# Contents

- ### [{{ Introduction}}{{ 1}}](#p5)
- #### [{{ Campaign Overview}}{{ 1}}](#p5)
  - [{{ Campaign Themes}}{{ 1}}](#p5)
  - [{{ Tone}}{{ 1}}](#p5)
  - [{{ The Central Conflict}}{{ 1}}](#p5)
  - [{{ Level Progression}}{{ 1}}](#p5)
- ### [{{ The Shattered Oaths Campaign}}{{ 2}}](#p6)
  - #### [{{ Campaign Overview}}{{ 2}}](#p6)
  - #### [{{ Three-Act Structure}}{{ 2}}](#p6)
    - [{{ Act I: Shadows in Silverpine (Levels 1-5)}}{{ 2}}](#p6)
    - [{{ Act II: The Conspiracy Unveiled (Levels 5-10)}}{{ 2}}](#p6)
    - [{{ Act III: The Second Worldrend (Levels 10-15)}}{{ 2}}](#p6)
  - #### [{{ Act I: Shadows in Silverpine (Levels 1-5)}}{{ 3}}](#p7)
    - [{{ Act I Overview}}{{ 3}}](#p7)
    - [{{ Quest 1.1: Gathering the Heroes (Level 1)}}{{ 3}}](#p7)
    - [{{ Quest 1.2: The Shadowmark Conspiracy (Level 2)}}{{ 9}}](#p13)
    - [{{ Quest 1.3: Journey to Raven’s Keep (Level 3)}}{{ 15}}](#p19)
    - [{{ Quest 1.4: Raven’s Keep Assault (Level 3-4)}}{{ 22}}](#p26)
    - [{{ Act I Conclusion}}{{ 34}}](#p38)
  - #### [{{ Act II: The Conspiracy Unveiled (Levels 5-10)}}{{ 35}}](#p39)
    - [{{ Act II Overview}}{{ 35}}](#p39)
    - [{{ Quest 2.1: The Black Archive (Level 5)}}{{ 35}}](#p39)
    - [{{ Quest 2.2: Counsel of Allies (Level 6)}}{{ 43}}](#p47)
    - [{{ Ally Option A: Professor Miranda Questseeker}}{{ 44}}](#p48)
    - [{{ Ally Option B: Master Hunter Kael Dragonsbane}}{{ 46}}](#p50)
    - [{{ Ally Option C: Captain Thalia Lightbringer}}{{ 47}}](#p51)
    - [{{ Ally Option D: Sage Cornelius the Elder}}{{ 50}}](#p54)
    - [{{ Ally Option E: Archdruid Silvaris Oakenheart}}{{ 52}}](#p56)
    - [{{ Quest 2.3: Into the Dragon’s Maw (Level 7)}}{{ 55}}](#p59)
    - [{{ Quest 2.4: The Truth Revealed (Level 8)}}{{ 63}}](#p67)
    - [{{ Option A: Join Corvus Blackwood}}{{ 67}}](#p71)
    - [{{ Option B: Oppose Corvus Blackwood}}{{ 68}}](#p72)
    - [{{ Option C: The Middle Path (Difficult)}}{{ 69}}](#p73)
    - [{{ Act II Conclusion: Final Scene (varies by choice)}}{{ 69}}](#p73)
    - [{{ Act II Epilogue}}{{ 70}}](#p74)
    - [{{ Act II Conclusion: Aftermath of Battle}}{{ 70}}](#p74)
  - #### [{{ Act III: The Second Worldrend (Levels 10-15)}}{{ 71}}](#p75)
    - [{{ Act III Overview}}{{ 71}}](#p75)
    - [{{ Quest 3.1: The Depths Below (Level 10)}}{{ 71}}](#p75)
    - [{{ Quest 3.2: Deepwater Manor (Level 11-12)}}{{ 76}}](#p80)
    - [{{ Quest 3.3: The Assembly (Level 13)}}{{ 84}}](#p88)
    - [{{ Quest 3.4: The Primordial Rift (Level 14)}}{{ 88}}](#p92)
    - [{{ Quest 3.5: The Final Battle (Level 14-15)}}{{ 97}}](#p101)
    - [{{ Campaign Epilogue}}{{ 99}}](#p103)

\column
-
  - #### [{{ Epilogue 1: Heroic Victory (Traditional Ending)}}{{ 99}}](#p103)
    - [{{ The Immediate Aftermath}}{{ 99}}](#p103)
    - [{{ The Journey Home (One Week Later)}}{{ 100}}](#p104)
    - [{{ The Throne Room (Two Weeks Later)}}{{ 100}}](#p104)
    - [{{ The Great Choice: Resolving the Kingdom}}{{ 100}}](#p104)
    - [{{ What Happens to the Components}}{{ 102}}](#p106)
    - [{{ Personal Epilogues: Where Are They Now?}}{{ 102}}](#p106)
    - [{{ The Heroes: Your Personal Epilogues}}{{ 104}}](#p108)
    - [{{ One Year Later: The Anniversary}}{{ 105}}](#p109)
    - [{{ Twenty Years Later: The Legacy}}{{ 105}}](#p109)
  - #### [{{ Epilogue 2: The Revolutionary Ending (Heroes Joined Corvus)}}{{ 107}}](#p111)
   - [{{ The Controlled Worldrend}}{{ 107}}](#p111)
    - [{{ The Brother at Crossroads}}{{ 107}}](#p111)
    - [{{ The First Year: Chaos and Hope}}{{ 108}}](#p112)
    - [{{ Five Years Later: The New World}}{{ 108}}](#p112)
    - [{{ Twenty Years Later: Legacy of Revolution}}{{ 108}}](#p112)
    - [{{ The Final Scene: Corvus’s Epilogue}}{{ 109}}](#p113)
  - #### [{{ Epilogue 3: Redemption Ending (Peaceful Resolution)}}{{ 110}}](#p114)
    - [{{ The Moment of Peace}}{{ 110}}](#p114)
    - [{{ The Reconciliation (One Month Later)}}{{ 110}}](#p114)
    - [{{ The Brother at Crossroads}}{{ 110}}](#p114)
    - [{{ Five Years Later: The Reformer}}{{ 111}}](#p115)
    - [{{ Twenty Years Later: Freedom Earned}}{{ 111}}](#p115)
    - [{{ Thirty Years Later: The Legacy}}{{ 111}}](#p115)
    - [{{ Your Epilogue (Peaceful Ending):}}{{ 111}}](#p115)
  - #### [{{ Epilogue 4: Tragic Ending (If Second Worldrend Succeeded)}}{{ 112}}](#p116)
    - [{{ The World Breaks}}{{ 112}}](#p116)
    - [{{ The Long Night (One Year Later)}}{{ 112}}](#p116)
    - [{{ Ten Years Later: The Shattered World}}{{ 112}}](#p116)
    - [{{ Thirty Years Later: The Adapted World}}{{ 112}}](#p116)
    - [{{ Campaign Complete}}{{ 113}}](#p117)
- ### [{{ Appendix A: Campaign NPCs}}{{ 114}}](#p118)
- ### [{{ Appendix B: Magic Items}}{{ 128}}](#p132)
  - [{{ Legendary Items}}{{ 128}}](#p132)
  - [{{ Very Rare Items}}{{ 129}}](#p133)
  - [{{ Rare Items}}{{ 130}}](#p134)
  - [{{ Uncommon Items}}{{ 132}}](#p136)
  - [{{ Consumables & Special Items}}{{ 133}}](#p137)
  - [{{ Item Acquisition Guide}}{{ 133}}](#p137)
  - [{{ Crafting Rules}}{{ 134}}](#p138)
  - [{{ Balance Notes}}{{ 134}}](#p138)
}}
{{skipCounting}}
\page

{{toc,wide
# Contents

- ### [{{ Appendix C: Monsters}}{{ 135}}](#p139)
  - [{{ Standard Monsters Used}}{{ 135}}](#p139)
  - [{{ Custom/Modified Monsters}}{{ 135}}](#p139)
  - [{{ Unbound Creatures}}{{ 136}}](#p140)
  - [{{ Thaldros Forces}}{{ 138}}](#p142)
  - [{{ Aethoria Forces}}{{ 139}}](#p143)
  - [{{ Final Battle Creatures}}{{ 140}}](#p144)
  - [{{ Quick Reference by CR}}{{ 141}}](#p145)
  - [{{ Encounter Building Notes}}{{ 141}}](#p145)
- ### [{{ Appendix D: DM Quick Reference}}{{ 141}}](#p145)
  - [{{ Relationship to Blood & Coin Campaign}}{{ 141}}](#p145)
  - [{{ At-a-Glance Campaign Guide}}{{ 141}}](#p145)
  - [{{ Campaign Structure}}{{ 141}}](#p145)
  - [{{ Quick Session Breakdown}}{{ 142}}](#p146)
  - [{{ Key NPCs At-a-Glance}}{{ 143}}](#p147)
  - [{{ Important DCs}}{{ 144}}](#p148)
  - [{{ Combat Encounters by CR}}{{ 144}}](#p148)
  - [{{ Faction Relationships}}{{ 145}}](#p149)
  - [{{ Treasure & Rewards Summary}}{{ 145}}](#p149)
  - [{{ Key Decision Points}}{{ 145}}](#p149)
  - [{{ Session Prep Checklist}}{{ 146}}](#p150)
  - [{{ Campaign Themes}}{{ 146}}](#p150)
  - [{{ Improvisation Tips}}{{ 146}}](#p150)
  - [{{ Random Encounter Tables}}{{ 147}}](#p151)
  - [{{ Detailed Silverpine Encounters}}{{ 147}}](#p151)
  - [{{ Combat Tactics by Enemy Type}}{{ 151}}](#p155)
  - [{{ Key Item Quick Reference}}{{ 152}}](#p156)
  - [{{ NPC Stat Block Quick Reference}}{{ 152}}](#p156)
  - [{{ Status Effect Quick Reference}}{{ 154}}](#p158)
  - [{{ Quick Rules Reminders}}{{ 154}}](#p158)
  - [{{ Downtime Activities}}{{ 154}}](#p158)
  - [{{ NPC Motivations & Secrets}}{{ 155}}](#p159)
  - [{{ Moral Dilemma Examples}}{{ 156}}](#p160)
  - [{{ Session Zero Guidance}}{{ 156}}](#p160)
  - [{{ Alternate Endings Overview}}{{ 157}}](#p161)
  - [{{ Adapting for Your Table}}{{ 157}}](#p161)
  - [{{ Memorable Moments to Create}}{{ 158}}](#p162)
  - [{{ Player Handout: Silverpine Rumors}}{{ 159}}](#p163)
  - [{{ Player Handout: House Blackwood Historical Summary}}{{ 160}}](#p164)
  - [{{ Campaign-Specific Dashboard}}{{ 161}}](#p165)
- ### [{{ Appendix E: Player Handouts}}{{ 163}}](#p167)
- ### [{{ Appendix F: Maps}}{{ 177}}](#p181)
- ### [{{ Appendix G: Campaign-Specific NPCs}}{{ 187}}](#p191)
- ### [{{ Legal Notices and Licenses}}{{ 195}}](#p199)
}}

{{skipCounting}}
\page
# Introduction

## Campaign Overview

**Shattered Oaths** is a heroic campaign that explores what happens when good intentions clash with terrible consequences, and when the path of righteousness leads through moral complexity.

### **Campaign Themes**
- **Moral Complexity:** The villain may be justified
- **Heroic Sacrifice:** What are you willing to lose?
- **Justice vs. Mercy:** Can you condemn someone who was wronged?
- **The Cost of War:** Every victory has a price
- **Redemption:** Can anyone be saved?

### **Tone**
Epic, emotionally charged, morally nuanced. Violence is meaningful and consequential. Heroes make hard choices. The "right" answer isn't always clear.

\column

### **The Central Conflict**

Lord Corvus Blackwood (**Lord Shadows**) wages war against the kingdom that destroyed his family. His cause is just: his House was murdered by corrupt nobles. His methods are monstrous: he will tear down the kingdom itself.

The players must navigate between:
- A villain who deserves justice for his suffering
- A kingdom that deserves punishment for its crimes
- Innocent people caught in between
- Their own oaths to protect the realm

### **Level Progression**
- **Act I (Levels 1-5):** Discovering the threat, first encounters
- **Act II (Levels 5-10):** The war escalates, hard choices
- **Act III (Levels 10-15):** Final confrontation, world-changing decisions


![The Prophecy Revealed](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-prophecy-revealed.png){position:absolute,bottom:95px,right:0px,height:600px,width:100%}

{{pageNumber,auto}}
{{footnote Introduction}}
\page

## The Shattered Oaths Campaign
### A Heroic Campaign for Tirvandor (Levels 1-15)

**Campaign Title:** The Shattered Oaths  
**Level Range:** 1-15 (28-38 sessions, the sum of the thirteen per-quest counts in Appendix D)  
**Tone:** Heroic fantasy with moral complexity  
**Primary Antagonist:** Lord Shadows Blackwood (CR 14, rising to CR 17 in the final battle)  
**Faction:** The Unbound  
**Stakes:** Prevent the Second Worldrend and save both continents  
**Starting Location:** Silverpine, Thaldros  
**Ending Location:** The Primordial Rift, northern Thaldros

### Campaign Geographic Note

This campaign takes place primarily in central and eastern Thaldros, focused on the cities of Silverpine and Kaer Thandros. During this same period, a proxy war rages in western Thaldros, the Crown battles against Aethoria-backed separatists in the frontier territories. That conflict is detailed in the companion campaign, *Blood & Coin*. While war tensions appear as background context here, this campaign's heroes focus on the existential threat of the Unbound and the World-Splitter conspiracy.

## Campaign Overview

### The Premise

For generations, House Blackwood was branded as traitors who sought to overthrow the kingdom and shatter the world itself. They were hunted to extinction, their lands seized, their name cursed. But the truth was far darker. They were scapegoats for a conspiracy that reached to the highest levels of power.

Now, the last heir of House Blackwood has returned. Lord Shadows Blackwood, wielding his family's shadow magic and commanding the fanatic faction called **The Unbound**, seeks to vindicate his family's name by finishing what they supposedly started: triggering the **Second Worldrend**, a cataclysm that will reshape the world and destroy the kingdoms that betrayed his bloodline.

The heroes begin as simple adventurers drawn into local troubles, but they soon uncover a conspiracy spanning centuries. They must race against time to stop Lord Shadows from assembling the **World-Splitter**, an ancient artifact capable of tearing continents apart, while navigating the moral gray areas of a conflict where the villain might have legitimate grievances.

### Key Themes

- **Justice vs. Vengeance:** Is Lord Shadows right to seek redress for historic wrongs?
- **Truth vs. History:** What happens when the official story is a lie?
- **Legacy:** How do the sins of the past bind the future?
- **Heroism:** Can heroes stop a villain without becoming villains themselves?

### Player Hook Summary

**Personal Hooks:** ::
- **For Glory:** Stop a world-ending threat and become legends
- **For Justice:** Uncover the truth about House Blackwood
- **For Duty:** Defend the kingdoms from the Unbound
- **For Treasure:** Ancient artifacts and dragon hoards await
- **For Knowledge:** Discover Pre-Worldrend secrets

## Three-Act Structure

### Act I: Shadows in Silverpine (Levels 1-5)
**Theme:** Local troubles hide a greater conspiracy  
**Location:** Silverpine and the surrounding Silverwood  
**Duration:** 8-11 sessions  

Heroes begin as local adventurers investigating strange disappearances and cult activity. They discover the Unbound is recruiting and gathering resources for something much larger.

**Major Milestone:** Defeat the Unbound recruitment cell and discover their first World-Splitter clue

### Act II: The Conspiracy Unveiled (Levels 5-10)
**Theme:** The truth about House Blackwood  
**Location:** Kaer Thandros, Silverpine and the Silverwood, and Raven's Keep  
**Duration:** 8-12 sessions  

Heroes follow the trail of World-Splitter components, uncover the lies about House Blackwood, and confront the moral complexity of stopping a victim seeking justice through catastrophic means.

**Major Milestone:** Prevent Lord Shadows from awakening Dragon Infernalix

### Act III: The Second Worldrend (Levels 10-15)
**Theme:** Race against apocalypse  
**Location:** The Sundering Sea, Deepwater Manor, Kaer Thandros, and the Primordial Rift  
**Duration:** 12-15 sessions  

Final confrontation with Lord Shadows and the Unbound. Heroes must stop the Second Worldrend while deciding whether to help vindicate House Blackwood or simply prevent catastrophe.

**Major Milestone:** Defeat Lord Shadows and choose the fate of the kingdoms


{{pageNumber,auto}}
{{footnote Introduction}}
\page

<div class="cvr-img-top">![Silverpine Village Square](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-silverpine-village.png)</div>

{{padding-top:495px}}
## Act I: Shadows in Silverpine (Levels 1-5)
### Act I Overview

The campaign begins in **Silverpine**, the elven Forest Capital of the Silverwood in central Thaldros, a living city grown among ancient silver birch groves and home to the Silverpine University, renowned across both continents. The city is ruled by House Silverleaf, the Forest Lords, whose Council of Elders answers to the Matriarch, Lady Seraphine Silverleaf. Its canopy walkways belong to the elves, but its ground level welcomes human traders and travelers, and it is there, in Silverpine's close-knit human quarter, that the heroes are drawn together by rumors of disappearances, strange cult activity, and bandit raids that seem too organized to be random. As they investigate, they uncover that a group called **The Unbound** is actively recruiting disaffected people and gathering ancient texts.

By the end of Act I, the heroes will have:
- Formed their party and established their heroic reputations
- Discovered that the Unbound serves a mysterious leader
\column
{{padding-top:500px}}
- Found their first clue about the World-Splitter artifact
- Made powerful allies (and enemies)
- Reached level 5 and earned the attention of regional authorities

### Quest 1.1: Gathering the Heroes (Level 1)

**Hook:** Each PC receives a personal reason to come to Silverpine:

- Investigating missing family member
- Hired as caravan guard
- Seeking work as adventurer
- Following rumors of ancient ruins
- Fleeing trouble elsewhere

**Location:** Silverpine, Forest Capital of the Silverwood (Population: ~32,000) ::

**Silverpine at a glance (DM):** Silverpine is the elven Forest Capital of the Silverwood, about 32,000 strong, roughly 24,000 elves, 5,000 half-elves, 2,000 humans at ground level, and a thousand fey and others coming and going. It is ruled by House Silverleaf, the Forest Lords, sigil a silver leaf on green-and-white quarters, motto "Rooted in Eternity." Its Council of Elders is presided over by the ancient Matriarch, Lady Seraphine Silverleaf, while the day-to-day Silverpine Council falls 

{{pageNumber,auto}}
{{footnote Campaign Overview}}
\page

to Council Mistress Elara Silverleaf, Rector of Silverpine University. The elven canopy is closed to outsiders, but the ground-level human quarter runs its own affairs through elders like Thom Oakheart, with a detachment of the City Watch under Captain Lyra Swiftwind. Act I unfolds among that human quarter and the forest roads around it.

#### Opening Scene: The Broken Wheel Inn
:
##### Read Aloud:
:
{{description,note
The Broken Wheel Inn is warm and bustling despite the evening chill. The smell of roasted meat and fresh bread mingles with pipe smoke and ale. Local folk huddle over their drinks, speaking in hushed tones. A weathered sign above the bar shows a wagon wheel split in two. The innkeeper, a stout woman with flour-dusted hands, wipes down the bar while watching the room with practiced eyes.
}}

**NPC: Tilda Applecross** (halfling commoner, 67, friendly innkeeper). **DM:** Do not confuse her with canon's Marta Goodbarrel, a different halfling of 67 who runs The Goodbarrel Inn in Goldreach. Silverpine's innkeeper was renamed so the two do not collide.

**Greets new arrivals warmly** :: 

{{description,note
*"Welcome, travelers! Sit yourselves down. We've got hot stew, cold ale, and warm beds. You look like you've come a long way."*
}}

- **If asked about town:** ::

{{description,note
*"Silverpine? Oh, it's a good place, usually. Timber trade keeps us comfortable. But... well, things haven't been right lately."* 
}}

(trails off, wipes bar nervously)

- **Insight DC 10:** She's genuinely worried, not making small talk
- **Insight DC 15:** She keeps glancing at an elderly man in the corner, as if expecting him to do something

**NPC Contact: Elder Thom Oakheart** (human, 67, elder of the human quarter) ::
**Stats:** Use Commoner with +5 Insight, +3 Persuasion ::

After the heroes have been in the tavern for 10-15 minutes, Elder Thom approaches:

#### Dialogue Options
:
##### Thom's Opening (Friendly Approach):
::

{{description,note
*"Forgive an old man's forwardness, but Tilda tells me you're adventurers. I'm Thom Oakheart, elder of Silverpine's human quarter. We... we have a problem, and the town guard is stretched too thin. I'm hoping skilled folk like yourselves might help us."*
}}
\column
##### If PCs are Skeptical/Mercenary:
::
{{description,note
*"I can see you're practical people. I appreciate that. Name's Thom Oakheart. I'll be direct. We need help, and we can pay. Fifty gold pieces to investigate some disappearances. Interested?"*
}}

##### If PCs Ask About Disappearances
::
{{description,note
*"Five people, gone in the last two weeks. Vanished like morning mist. No bodies, no blood, nothing. Just... gone. The last was young Bran Wolfsbane, three nights past. Fine hunter, that boy. Knew the forest better than anyone. Now his mother weeps every night, and we have no answers."*

*(He pauses, voice dropping)* *"The guard captain says it's wolves or bandits, but I've lived here sixty-seven years. This feels different. Wrong."*
}}

#### Skill Checks - Gathering Information
::
##### Persuasion DC 12 (Thom trusts you more):
::
{{description,note
- *"Between you and me, there's talk of hooded figures in the forest. Witnesses saw them near the old Thornwood shrine. That place has been abandoned for decades: druids left it when the forest changed. No one goes there anymore."*
}}
- Reveals: Hooded figures + Thornwood shrine location

##### Insight DC 13 (Reading Thom):
- Thom is terrified but trying to appear calm for the town's sake
- He suspects cultists or dark magic but doesn't want to cause panic
- He's lost someone too, a nephew vanished in the first disappearance

##### Persuasion DC 15 or Insight DC 18 (Thom opens up completely):
::
{{description,note
*"My nephew Merrin was the first to vanish. Smart boy, training to be a scribe. He left me a note that night, said he'd been invited to a 'meeting of truth' in the forest. I thought it was some young person's secret society nonsense. Now... now I think something evil is in our woods. Something that whispers promises to the vulnerable and drags them into darkness."*
}}
- Reveals: Victims were "recruited" or lured, not randomly taken
- Marcus left a note mentioning a "meeting"
- Thom suspects cult activity

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**If PCs Ask Around the Tavern (Investigation DC 14):** ::
- Local hunters confirm: Something is watching from the forest
- Old timer mentions: "Strange chanting" heard on moonless nights
- Woodcutter: "Found black feathers and melted candles near my work site"
- Barmaid: "Garrett the mason has been asking odd questions about old ruins"

**If PCs Accept the Quest:** ::
::
{{description,note
*"Thank you. Truly. Take this."* *(Hands over a cold metal disc, a silver raven in flight inlaid on black iron)* *"This was found near where Bran disappeared. Guard captain dismissed it, but it's not from any craft I recognize. Dark thing. Wrong thing. Maybe you can find what it means."*
}}

**Reward Offered:** ::
- 50 gold pieces (can negotiate to 75 with Persuasion DC 14)
- Free lodging and meals at The Broken Wheel
- Town's gratitude and reputation

**Items Received:** ::
- **Black Raven Token** (cold metal disc barely larger than a coin, a silver raven in flight inlaid on black iron)
  - **Arcana DC 12:** Faint necromantic magic, used as cult symbol
  - **Religion DC 14:** Not associated with any known deity
  - **History DC 16:** The raven matches House Blackwood heraldry. That house was wiped out 43 years ago

#### Encounter 1.1A: The Forest Investigation

**Location:** The Silverwood's edge, evening  
**Difficulty:** Medium (100 XP, 200 adjusted)

##### Read Aloud:
::
{{description,note
*The forest edge is quiet: too quiet. The usual bird songs are absent, replaced by an oppressive silence. Ancient oaks loom overhead, their branches creating a canopy that blocks the fading sunlight. The undergrowth is thick with ferns and brambles, and the air smells of decay and old wood.*
}}
:
**Investigation Phase:** ::

**Survival DC 12 (Tracking):** ::
- Find clear tracks: boots (human-sized), multiple people (at least 8-10)
- Tracks are 1-2 days old, heading deeper into forest
- Someone was dragged (scuff marks suggest unconscious victim)

**Survival DC 16 (Expert Tracking):** ::
- Recognize pattern: Group moved purposefully, not randomly
- One set of tracks is heavier (carrying something or someone)
- Tracks lead northwest toward old Thornwood shrine (1 mile)
- Notice: Return tracks exist, but only for 6-7 people (fewer returning than went in)

**Perception DC 14 (Searching the Area):** ::
- Find disturbed earth where someone struggled
- Discover broken branch at human head-height (someone grabbed for it)
- Spot **melted black candles** arranged in a circle nearby


**Investigation DC 13 (Examining Candles):** ::
- Candles are pure black wax, unnatural composition
- Pattern suggests ritual circle (5-pointed star)
- Smell: sulfur and something acrid (alchemical components)

**Arcana DC 15 (Analyzing Ritual Site):** ::
::
{{description,note
*"This is a binding circle. Designed to trap or control something. The pattern is incomplete though, as if interrupted or used in a hurry. Whatever was done here involved dark magic, possibly necromancy or conjuration."*
}}
:
**Religion DC 16 (Knowledge of Cults):** ::
::
{{description,note
*"This pattern matches descriptions of rituals used by death cults or demon worshippers. The five-pointed star often represents the five sacrifices needed for major summoning rituals. If five people have disappeared..."* 
}} 
(trailing off with implication)

**AS INVESTIGATION CONTINUES:** ::

If party spends more than 15 minutes investigating, or if they head toward the shrine:

**Perception DC 15 (Passive or Active):** ::
- Hear rustling in bushes 60 feet away
- Glimpse hooded figures moving through trees
- Party is being watched

**Stealth DC 14 (If Party Tries to Remain Hidden):** ::
- Success: Can observe the scouts first, gain surprise round
- Failure: Scouts spot them and prepare ambush

**AMBUSH TRIGGER:** ::

Whether party is stealthy or not, 4 **Bandit Scouts** emerge from forest and attack.

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**If Party Gained Surprise:** ::
#### Read Aloud: 
::
{{description,note
*"As you crouch behind the massive oak, you spot them. Four figures in dark leather armor, each wearing a hood marked with a black raven symbol. They're spread out in an ambush formation, watching the path ahead. They haven't seen you yet."*
}}

**If Scouts Surprised Party:** ::
#### Read Aloud: 
::
{{description,note
*"A whistle cuts through the silence. Four figures step from behind trees, hooded and armed, surrounding you in a practiced formation. The closest one speaks: 'Lord Shadows sends his regards. You shouldn't have come here.'"*
}}

**ENCOUNTER:** 4 **Bandit Scouts** (Unbound Recruits)
{{monster,frame
## Bandit Scout (Unbound Recruit)
*Medium humanoid (human), neutral evil*
___
**Armor Class** :: 13 (leather armor)
**Hit Points** :: 11 (2d8 + 2)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|11 (+0)|14 (+2)|12 (+1)|10 (+0)|11 (+0)|10 (+0)|
___

**Skills** :: Stealth +4
**Senses** :: Passive Perception 10
**Languages** :: Common
**Challenge** :: 1/8 (25 XP)
___
### ACTIONS
**Scimitar** :: Melee Weapon Attack: +4 to hit, reach 5 ft. *Hit*: 1d6+2 slashing damage.

**Shortbow** :: Ranged Weapon Attack: +4 to hit, range 80/320 ft. *Hit*: 1d6+2 piercing damage.
}}

**COMBAT DIALOGUE:**

**Scout Leader (if present):** *"Take them alive if you can! Lord Shadows wants to know who sent them!"* ::

**When Wounded (below half HP):** *"You... you don't understand! We're trying to save the world!"* ::

**When Ally Falls:** *"Brother! You'll pay for that, you kingdom dogs!"* ::

**TACTICS:** ::
- Scouts attempt to capture, not kill
- Use shortbows from 40-60 feet if possible
- Switch to scimitars when cornered
- If reduced to half HP, they flee toward the shrine
- Leader (highest HP scout) calls tactics

**IF A SCOUT IS CAPTURED/INTERROGATED:** ::

**Intimidation DC 13:** ::
::
{{description,note
*"All right, all right! We're with the Unbound! Lord Shadows recruited us, said the kingdoms are corrupt, said we'd be heroes for helping him! I don't know much, just... just that we're supposed to gather people for some kind of ritual."*
}}

Reveals: ::
- Working for "Lord Shadows" and "The Unbound"
- Gathering people for rituals
- More cultists at the shrine ahead

**Intimidation DC 16 or Persuasion DC 15:** ::
::
{{description,note
*"The shrine. There's more of us there, maybe eight or ten. They're holding the missing people in the cellar. There's a priest, Brother Ferrin, he's in charge. They're preparing for... for the 'awakening,' whatever that means. Please, I'm just a farmhand who lost his land! They promised us justice!"*
}}

Reveals: ::
- 8-10 cultists at shrine
- Leader is "Brother Ferrin" (actually a Cult Fanatic)
- Prisoners held in cellar
- Reference to "the awakening"
- Scout joined because of economic hardship

**Insight DC 14 (While Interrogating):** ::
- Scout genuinely believes he's working for a righteous cause
- He's been manipulated, not inherently evil
- Fears what will happen if he betrays the Unbound
- Mentions rumors of what happens to traitors (torture, death)

**IF PARTY SHOWS MERCY:** ::
::
{{description,note
*"You're... you're letting me go? But why? We tried to kill you!"* 
}}
*(If explained about being misled)* 
{{description,note
*"I... maybe you're right. Maybe I've been a fool. The things Malthus said to do... I didn't want to hurt anyone. I just wanted the nobles to pay for what they did to my family."*
}}

**Medicine DC 12 (If Stabilizing Dying Scout):** ::
- Gain advantage on Persuasion checks with this scout
- Scout may become informant or ally later in campaign

**Loot:** Each carries: ::
- **Black Raven Token** (cold black iron disc, silver raven inlaid - mark of the Unbound)
- 3d6 gold pieces
- Simple weapons
{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

- Letter orders (one scout only):

**XP:** 100 XP total (25 per scout) ::

#### Encounter 1.1B: The Thornwood Shrine

![The Abandoned Thornwood Shrine](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-thornwood-shrine.png){position:absolute,top:0px,right:0px,width:50%}

**Location:** Abandoned shrine 1 mile into forest  
**Difficulty:** Deadly and then some. As one stand-up fight it is 525 XP raw, 1,050 adjusted, against a Deadly threshold of 400 for four 1st-level characters. Run it as a survival scene

**FRAMING - SURVIVAL SCENE:** ::
- **Objective:** get the five villagers out of the cellar alive. Killing Brother Ferrin is optional. The quest pays out either way
- **Clock:** the dagger is already raised. Three rounds after the party makes its first noise, Ferrin cuts the first throat, and a prisoner dies each round after that until he is stopped or the cellar is emptied
- **How the roster reaches them:** the cellar stair (Option B) puts one Cultist between the party and the prisoners, 25 XP. The window (Option C) drops them on Ferrin while the other three are still kneeling, 450 XP for one round before those three stand. The main door (Option A) is the only approach that puts all four in the way at once, 525 XP raw, 1,050 adjusted, over twice Deadly
- **If they stand and fight anyway:** Ferrin opens with *Hold Person* and the Cultists focus whoever fails. At level 1 that is a dead character inside two rounds. Let it run, but the three Cultists break for the trees the moment Ferrin drops, and the villagers are the win condition, not the body count

**APPROACHING THE SHRINE:**

##### Read Aloud:
::
{{description,note
*The forest grows darker as you approach a clearing. Through the trees, you glimpse an ancient stone structure covered in creeping vines and dark thorns. The shrine stands about twenty feet tall, carved from weathered gray stone that seems to drink in the twilight. Grotesque faces are carved into its walls: forest spirits frozen in expressions of agony or ecstasy. A single path leads to an iron-bound door hanging ajar. The air here feels wrong: too still, too cold, like a held breath.*
}}

**SCOUTING THE AREA:**

**Perception DC 12 (From Cover):** ::
- See two cultists patrolling the perimeter
- Cellar entrance on the east side (stone stairs leading down)
- Main door is partially open, candlelight visible inside
- Hear faint chanting in an unknown language

**Perception DC 16 (Detailed Reconnaissance):** ::
- Count at least 4-5 cultists visible
- Prisoner sounds from below (muffled crying)

\column
{{padding-top:350px}}

- Cultists are armed but not heavily armored
- One cultist wears better robes (priest/leader)
- Windows on second level (possible alternate entry)

**Stealth DC 14 (Approaching Undetected):** ::
- Success: Party reaches entrance without being spotted
- Failure: Cultists spot them, get 1 round to prepare

**ALTERNATE ENTRY POINTS:** ::

**Option A - Main Door (Direct):** ::
- Leads to main chamber where ritual is happening
- 3 Cultists + Cult Fanatic present
- Direct confrontation

**Option B - Cellar Entrance (Rescue First):** ::
- Stairs lead to prison area
- 1 Cultist guard below
- Can free prisoners before fighting
- Athletics DC 12 to break prisoner chains silently

**Option C - Second Floor Window (Stealth):** ::
- Athletics DC 13 to climb (30 feet)
- Acrobatics DC 14 or Strength DC 13 to force window quietly
- Provides high ground advantage in combat
- Can drop surprise attack on Fanatic


**Option D - Negotiation (Deception/Persuasion):** ::
- Disguise as cultists (requires black robes)
- Deception DC 16 to pass as members
- Persuasion DC 18 to convince them you're here "from Lord Shadows"
- Failure alerts entire group

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**MAIN CHAMBER DESCRIPTION:**

##### Read Aloud (When Heroes Enter):
::
{{description,note
*The shrine's interior reeks of incense and something fouler: blood and decay. Three robed figures kneel in a circle around a black stone altar, chanting in unison. Their leader, a gaunt man in crimson-trimmed robes, stands over the altar with a ceremonial dagger raised. "Soon, brothers and sisters," he intones, "soon the awakening begins. These five souls shall open the path for Lord Shadows's return to glory!"*
}}

**ENCOUNTER:** ::
- 1 **Cult Fanatic** - Brother Ferrin (SRD - use as-is, represents low-ranking Unbound priest)
- 3 **Cultists** (SRD - Unbound initiates)

**COMBAT DIALOGUE:**

**Fanatic Opening (if combat initiated):** *"Fools! You cannot stop what has begun! Lord Shadows sees all! The Blackwood legacy will be restored!"* ::

**Fanatic at Half HP:** *"You think you fight for justice? You serve the kingdoms that destroyed innocents! We are the truth-seekers!"* ::

**Fanatic Death Words:** *"The First Component... is already... in his hands... you're... too late..."* (dies) ::

**Cultist Trying to Flee:** *"Brother Ferrin, we need to retreat! Send word to Captain Voidcaller!"* ::

**TACTICS:** ::
- Fanatic uses *Hold Person* on toughest-looking PC
- Fanatic stays at range, uses Sacred Flame
- Cultists fight with scimitars, defend Fanatic
- Cultists fight to the death (fanatic devotion)
- If Fanatic alone, tries to flee and warn others

**IF FANATIC IS CAPTURED ALIVE (DC 18 Intimidation or creative methods):** ::
:
**He sneers:**
::
{{description,note
*"You can torture me, but I'll never betray Lord Shadows. He showed me the TRUTH, that House Blackwood was destroyed for protecting the realm, not threatening it! The kings are the traitors, not us!"*
}}
:
**Insight DC 16:** He genuinely believes what he's saying. This isn't madness: he's a true believer in a cause.

**Persuasion DC 20 or Intimidation DC 22 (Very Hard):** 
::
{{description,note
*"Fine! FINE! Lord Shadows commands we gather those with strong spirits. The ritual requires willing participants, or those broken to our cause. When the First Component is secured from Raven's Keep, we move to phase two. The kingdoms will fall, and the Blackwood name will be vindicated! That's all I know! Now kill me and make me a martyr!"* ::
}}

Reveals: 
- Need participants for some greater ritual
- "First Component" at Raven's Keep
- Multi-phase plan to "destroy kingdoms"
- Vindicating House Blackwood is the goal

**LOOT:** ::
- **Spell Scroll of Detect Magic** (on Fanatic)
- **Potion of Healing x2**
- **Torn Journal Page** (see below)
- 45 gold pieces
- **Ceremonial Dagger** (non-magical but valuable, 50 gp)
- **Unholy Symbol** (obsidian raven with red gem eyes, 25 gp)

**SHRINE EXPLORATION:** ::

**Investigation DC 13 (Searching Main Chamber):** ::
- Find hidden compartment: 2 more Potions of Healing, and a **Prophecy Fragment** on brittle vellum (the handout in Appendix E; the World Guide places fragments in this shrine specifically)
- Ancient religious texts (describing druidic rites)
- Cult recruitment pamphlets describing "truth about noble houses"


**Religion DC 15 (Examining Altar):** ::
- Altar is ancient (pre-dates current pantheon)
- Recently desecrated with blood magic
- Multiple sacrifices performed here (animals, no humanoids yet)

**RESCUE:**  ::

**Cellar Below:** ::
All five missing villagers are alive but drugged (unconscious).

**Medicine DC 12 (Examining Prisoners):** ::
- They've been given some kind of sedative alchemical mixture
- Will wake in 1d4 hours naturally
- Lesser Restoration or similar magic wakes them immediately

**If Woken and Questioned:** ::
- Remember only darkness and whispers
- Voices spoke of "the awakening" and "the righteous cause"
- One prisoner (Bran Wolfsbane): 
::
{{description,note
*"They said... they said the nobles destroyed a good family for power. Said we could be part of making it right. I... I almost believed them."*
}}
:
- All prisoners are traumatized but physically unharmed

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Torn Journal Page (Found on Fanatic):** 
{{description,note
*"...Lord Shadows commands we gather those with strong spirits. The ritual requires willing participants or those broken to our cause. When the First Component is secured, we move to phase two. The kingdoms will fall, and the Blackwood name will be: "* 
}}

**Investigation DC 15 (Examining Journal Page):** ::
- Paper is high quality (expensive, noble-grade)
- Handwriting is educated (not a common criminal)
- Ink contains traces of arcane residue (magic user wrote this)

**XP:** 525 XP total ::

**Quest Complete:** Heroes return villagers to Silverpine, receive reward and become local heroes. ::

### Quest 1.2: The Shadowmark Conspiracy (Level 2)

**Hook:** After rescuing the villagers, heroes notice more Black Raven Tokens appearing around town. Someone in Silverpine is working with the cult.

**RETURNING TO SILVERPINE - HEROES' WELCOME:**

##### Read Aloud:
::
{{description,note
*You return to Silverpine as the sun rises, the five rescued villagers stumbling but alive beside you. Word of your success spreads like wildfire. By the time you reach the town square, dozens of townsfolk have gathered. Elder Thom embraces each villager, tears streaming down his weathered face. "You've done it," he says, gripping your hands. "You've brought our people home. Silverpine won't forget this."*
}}

**Reward Received:** ::
- 50 gold pieces (or 75 if negotiated earlier)
- Free room and board at The Broken Wheel (permanent)
- Town reputation: HERO status
- Advantage on Persuasion checks with Silverpine residents

**THE NEW THREAT - Morning After Return:**

As heroes rest at the inn, Captain Lyra Swiftwind arrives urgently.

**NPC: Captain Lyra Swiftwind** (Half-Elf, Captain of the Silverpine City Watch, CR 11)

- Weathered half-elf, around 55, practical and direct
- Commands the Watch, but only 8 officers are posted to the human quarter
- Respects competence over rank

\column

<div class="col-img">![Captain Lyra Swiftwind](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/so-lyra-swiftwind-ranger.jpg){width:325px}</div>

 ::
 
##### Read Aloud:
::
{{description,note
*A sharp knock interrupts your breakfast. A stern-faced half-elf woman in chainmail enters, hand resting on her sword hilt. Her tabard bears Silverpine's silver leaf, the sigil of House Silverleaf. "Sorry to disturb you, but we have a problem. Captain Lyra Swiftwind, city watch. I heard about your work last night, impressive. Now I need that same skill for something delicate."*
}}

**Lyra's Dialogue:**

**Opening:**  ::
{{description,note
*"Three merchants received these last night."* :: *(Slides three parchments onto table, each marked with a black raven symbol)* *"Threats. 'Provide supplies or face consequences.' One names weapons, another names gold, the third... the third wants information about guard patrols. This is organized crime, not random banditry. And after last night, I'd bet my commission these are the same cultists you tangled with."*
}}

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**If PCs Ask Why She Needs Them:** 
{{description,note
*"Because I have eight officers in the human quarter and two hundred spread across a city of thirty thousand. I'm stretched thinner than parchment. Plus, this needs discretion. If word spreads that we have cultist sympathizers in town, we'll have panic. Or worse, witch hunts. I need skilled investigators who can be subtle. That's you."* ::
}}

**If PCs Ask About Payment:** 
{{description,note
*"Town treasury is modest, but for stopping this before it spreads? I can offer 75 gold pieces and official Letters of Recommendation. Those are worth their weight when dealing with nobles or Crown authorities. You'll also have my personal gratitude, and that counts for something in these parts."* ::
}}

**Insight DC 13 (Reading Lyra):** ::
- She's genuinely concerned about the threat
- Feels guilty about being unable to handle it herself
- Lost an officer in a previous incident (still grieves)
- Suspects someone specific but has no proof

**Persuasion DC 15 (Getting More Info):** 

{{description,note
*"All right, I'll be honest. I suspect it might be Garrett Stone, the mason. He's been acting strange, asking questions about old ruins, meeting with strangers. But I can't accuse a respected craftsman without evidence. His family's been here for generations. If I'm wrong, I destroy an innocent man. If I'm right and move too fast, he warns the others. That's why I need investigators, not guards."*
}}


#### Investigation Phase

Heroes must use social skills to investigate Silverpine's merchants and citizens.

**KEY NPCs TO INTERVIEW:** ::

**1. TILDA APPLECROSS** (Innkeeper - Already Friendly) ::

**Location:** The Broken Wheel Inn

**Tilda's Greeting:** ::
{{description,note
 *"Back for more stew? Or is this guard business?"* :: *(wipes hands on apron)* *"If you're asking about strange goings-on, I see everything from behind this bar."*
}}

**Persuasion DC 10 (She Wants to Help):** 
{{description,note
*"Garrett Stone's been coming in late, drinking heavy. Not like him: he's usually moderate. Two nights ago, I saw him talking to strangers in the corner booth. Hooded types, kept their faces hidden. They left separately, but Garrett looked... troubled. Or maybe excited? Hard to say."* 
}}
\column
**Investigation DC 12 (Searching Inn Records):** ::
- Strangers paid with old coins (minted before the Second Purge, 40+ years old)
- They asked about "historical sites" and "old noble families"
- Left no names in guest book

**Insight DC 14 (Reading Tilda):** ::
- She likes Garrett, doesn't want to believe he's involved
- She's worried about his drinking
- She mentions: *"His wife died five years back. Hasn't been the same since."*

**2. TORIN IRONHAND** (Blacksmith - Threatened Victim) ::

**Location:** Town Forge (ringing hammer sounds, heat radiates) ::

##### Read Aloud:
::
{{description,note
*The forge burns hot, casting dancing shadows on soot-stained walls. A mountain dwarf with a magnificent braided beard hammers a horseshoe with practiced precision. He looks up at your approach, sweat glistening on his brow, and grunts. "If you're here about weapons, I'm backed up three weeks. If you're here about that damned letter, aye, I'll talk."*
}}

**Torin's Dialogue (Gruff but Honest):**

**DM Note:** Torin Ironforge here is no relation to Watch Captain Gregor Ironhand or to Marcus "The Iron Hand" Ironhand, both of Crossvale. Common enough surname among smiths. ::

**On the Threat:** *"Said I had to provide twenty weapons, swords, axes, whatever I had ready, or they'd 'visit' my family. My son's only seven, my daughter's ten. I don't take kindly to threats."* :: *(strikes anvil hard)* *"But I also don't have twenty weapons. Takes time to forge quality steel. I told the watch captain, but what can she do?"*

**Persuasion DC 12 or Insight DC 14:** *"The letter came with this."* :: *(Produces a black raven token)* *"Same as what you found in the forest, I reckon. Someone's coordinating this. It's not random."*

**If PCs Offer to Help:** *"You'd do that? For a dwarf you just met?"* :: *(studies them carefully)* *"All right. I respect that. Here's what I know, the letter said to leave the weapons at the old mill by the creek. Midnight, three days from now. They're planning a pickup."*

**Insight DC 15:** ::
- Torin is genuinely frightened for his family
- He's considering complying despite his pride
- He respects the PCs for confronting the shrine cult
{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Torin's Offer:** *"You stop these bastards, I'll forge each of you something nice. No charge. Dwarf's honor."* ::
- Promises: +1 weapon or masterwork armor (worth 500gp) after quest complete

**3. VELANA SILKWEAVE** (Merchant - Nervous Victim)

**Location:** The Silver Thread (fabric shop)

##### Read Aloud:
::
{{description,note
*The shop smells of dyed fabrics and perfumes. Bolts of colorful cloth line the walls. A half-elf woman with worried eyes looks up from her ledger, then quickly away. She's beautiful but haggard, as if she hasn't slept in days.*
}}

**Velana's Demeanor:** Nervous, evasive, hiding something

**Initial Conversation (Without Persuasion):** *"I... I don't know what you're talking about. Threats? No, no, I haven't received any threats. Now if you'll excuse me, I have inventory to manage."* ::

**Insight DC 12:** ::
- She's lying, badly
- She's terrified of something
- She keeps glancing at a back room

**Persuasion DC 14:** *"All right! Yes, I got a letter. But please, you have to understand. I can't refuse them. They said if I don't provide 200 gold pieces, they'll burn my shop. My LIVELIHOOD. Everything I've built!"* :: *(voice breaking)* *"And it's not just money they want. They want information. Guard patrol routes. Town council meeting schedules. I... I can't..."*

**Insight DC 16:** ::
- There's more she's not saying
- She's scared, and she's guilty about something
- She's involved more deeply than just receiving threats

**Intimidation DC 16 or Persuasion DC 18:** *"Fine! You want the truth? I saw them! Two nights ago, I couldn't sleep. I went for a walk and saw hooded figures meeting at the old mill by the creek. At least six of them. I recognized one, I think it was Garrett Stone, the mason. I'm not certain, but the build, the walk... it had to be him. I didn't report it because... because I'm terrified."* ::

**Key Information Gained:** ::
- Hooded figures meet at old mill
- Meetings happen around midnight
- Garrett Stone possibly involved
- At least 6 cultists operating in/around town

**If PCs Promise Protection:** *"You'll protect me? Truly?"* :: *(breaks down crying)* *"Thank you. I'll tell Captain Lyra everything. Just... please stop them before they burn everything I've worked for."*

**4. GARRETT STONE** (Mason - THE SUSPECT)

**Location:** Stone Mason's Yard (daytime) or His Home (evening)

##### Read Aloud:
::
{{description,note
*Garrett Stone's workshop is filled with partially carved stones: headstones, building blocks, decorative pieces. The man himself is middle-aged, weathered hands showing years of labor. He looks up at your approach with wary eyes.*
}}

**Garrett's Demeanor:** Defensive, sad, desperate ::

**Initial Approach (No Skills):** *"Captain send you? I've done nothing wrong. I'm a loyal citizen of Silverpine. My family's been here for four generations."* ::

**Insight DC 14:** ::
- He's lying about "nothing wrong"
- He's not evil: he's desperate and angry
- There's deep pain in his eyes

**Persuasion DC 16 (Gentle Approach):** *"You want to know why? WHY?"* :: *(voice rising)* *"Because the kingdom failed us! Five years ago, my wife Elena died when border raiders attacked our village. The nobles were too busy squabbling to send help. She died because THEY didn't care about common folk! The Unbound? They promised justice. They promised the corrupt would pay. And I... I believed them."*

**Intimidation DC 14 (Aggressive Approach):** *"All right! I'll talk! But you don't understand, I'm not the enemy! The KINGDOMS are the enemy! House Blackwood was destroyed because they tried to help people like us! The nobles rewrote history to cover their own crimes! The Unbound showed me the truth!"* ::

**If PCs Show Sympathy (Persuasion DC 13):** *"You... you don't think I'm evil?"* :: *(breaks down)* *"I never wanted to hurt anyone. They said the ritual at the shrine was just... just symbolic. When I heard you rescued those people, I realized what I'd gotten into. I wanted out, but they said traitors die. The meeting tonight. They're planning something at Raven's Keep. Some kind of operation. That's all I know, I swear!"*

**Information Garrett Reveals (If Convinced):** ::
- Meeting tonight at old mill, midnight
- At least 10 cultists will be there
- Leader is called "Brother Malachi" - an Unbound Recruiter
- Main operation planned at Raven's Keep (location he doesn't know exactly)
- He joined because of grief and anger at the nobility
- He's willing to turn himself in if PCs promise leniency

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Insight DC 17 (Understanding Garrett):** ::
- He's not evil. He's a victim of manipulation and grief
- The Unbound recruited him by exploiting his pain
- He genuinely didn't know about kidnappings
- He regrets his involvement deeply

**PCs Can Choose:** ::
- Turn him in to Captain Lyra (he cooperates)
- Use him as informant (advantage on mill infiltration)
- Show mercy and let him help redeem himself

#### Encounter 1.2A: The Old Mill Meeting

**Location:** Abandoned mill outside town, midnight  
**Difficulty:** Deadly. All ten at once is 975 XP raw, 2,437 adjusted, against a Deadly threshold of 800 for four 2nd-level characters. Run it as a mass battle in waves

**FRAMING - MASS BATTLE, THREE WAVES:** ::
The mill has one stair, one door and a chained back door. Ten enemies cannot reach the party at once, and the text already gives two of the Thugs a patrol route outside. Stage them.
- **Wave 1, the yard.** 2 Thugs on patrol. 200 XP raw, no action-economy multiplier at two creatures. Easy for four 2nd-level characters is 200, Medium 400. **The other eight are still inside and have heard nothing** unless the yard fight runs past two rounds
- **Wave 2, the mill floor.** 5 Cultists and 1 Thug come through the door together. 225 XP raw, x1 at six creatures. Still under Medium. **Brother Malachi holds the far end of the room behind the crates and does not close.** He spends this wave shouting orders and readying his morningstar
- **Wave 3, the crates.** Brother Malachi and the last Thug. 550 XP raw, no multiplier at two creatures, against a Hard threshold of 600 and Deadly of 800. This is the fight. **Garrett Stone never joins any wave.** He freezes where he stands and surrenders to anyone who addresses him
- **Bleeding it down:** Option A's Intimidation DC 13 sends two Thugs out of Wave 1 or 2 entirely; Option C's Persuasion DC 18 takes two Thugs and Garrett off the board before initiative. Both are written into the approach options above
- **If the DM runs all ten in one initiative:** 975 XP raw becomes 2,437 adjusted once the action-economy multiplier for ten attackers is applied, three times Deadly at this level. Keep the ten. Stage them

**APPROACHING THE MILL:**

##### Read Aloud:
::
{{description,note
*The old mill stands silhouetted against the moonlit sky, its water wheel frozen and rotting. The building sags with age, abandoned for years after a fire. Through broken windows, you glimpse the flicker of lantern light. Voices carry on the night wind, at least six or seven people inside.*
}}

**RECONNAISSANCE OPTIONS:** ::

**Perception DC 12 (Observing from Distance):** ::
- Count 10 figures inside (1 leader + 9 followers)
- Two guards outside (thugs) - patrol pattern every 5 minutes
- Windows provide line of sight into main room
- Back door exists but is chained shut

**Perception DC 16 (Detailed Observation):** ::
- Leader wears better equipment (studded leather, symbol of authority)
- Four thugs are just criminals (hesitant, not true believers)
- Five cultists are fanatics (eager, devoted)
- Garrett Stone is present, standing apart from others (looks uncomfortable)
- Large crates inside (weapons and supplies)

**Stealth DC 13 (Approaching Undetected):** ::
- Success: Can reach mill walls without alerting guards
- Failure: Guards spot movement, shout warning

**Stealth DC 15 (Getting Inside Without Detection):** ::
- Can climb to second floor window
- Provides surprise round
- Can hear conversation before engaging

**OVERHEARD CONVERSATION (If Stealthy/Waiting):** ::

**Unbound Recruiter (Brother Malachi):** *"...and tomorrow night, Lord Shadows himself leads the operation at Raven's Keep. We're to provide weapons, gold, and information on guard movements. The First Component must be recovered. The Blackwood legacy depends on it."* ::

**Thug Leader:** *"And our payment? You promised gold for this."* ::

**Brother Malachi (cold):** *"You'll be paid when the job is done. Betray us, and you'll learn what happens to traitors. The shadows have eyes everywhere."* ::

**Garrett Stone (quietly, if present):** *"This isn't what I signed up for. You said peaceful revolution, not..."* ::

**Brother Malachi:** *"Silence! Question Lord Shadows again and you'll join the sacrifices. Now, is everyone clear on their assignments?"* ::

**Knowledge Gained from Eavesdropping:** ::
- Raven's Keep operation tomorrow night
- Lord Shadows personally leading it
- "First Component" is the target
- Threats keep members in line through fear

**APPROACH OPTIONS:** ::

**OPTION A - DIRECT ASSAULT:** ::
Party kicks in door, initiates combat immediately.
- No surprise round

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

- Enemies have 1 round to prepare (draw weapons, take cover)
- Intimidation factor: DC 13 Intimidation causes 2 thugs to flee

**OPTION B - STEALTH AMBUSH:** ::
Party infiltrates via window, attacks from surprise.
- Surprise round for party
- Can target leader first
- Enemies scattered and disorganized

**OPTION C - NEGOTIATION/DECEPTION:** ::
Party attempts to infiltrate or negotiate.

*Deception DC 16 (Pretending to Join):*
*"We heard about your cause. We want in. Garrett sent us."* ::
- Success: Malachi is suspicious but allows approach (insight contest)
- Failure: "I know every initiate in this region. ATTACK!"

*Persuasion DC 18 (Talking Them Down):*
*"You're being manipulated! Lord Shadows is using you!"* ::
- Success: 2 thugs and Garrett are swayed, stand down
- Failure: Malachi rallies them: "Kingdom propaganda! Kill them!"

**OPTION D - CAPTURE GARRETT FIRST:** ::
If Garrett revealed meeting, party can grab him before he enters.
- Garrett cooperates (use Commoner stats)
- Provides layout of mill interior
- Can act as distraction or infiltrator
- Will help party if shown mercy

**OPTION E - SET TRAP:** ::
Party arrives early, sets ambush for cultists.
- Survival DC 13 to identify good ambush positions
- Can use environment (rotting floorboards, grain sacks)
- Engineering DC 14 to collapse water wheel on enemies (3d6 damage, DC 13 Dex save)

**ENCOUNTER BEGINS:** ::

##### Read Aloud (Combat Initiated):
::
{{description,note
*The mill erupts into chaos! Brother Malachi shouts orders as cultists scramble for weapons. "Kill them! Lord Shadows demands loyalty unto death!" The thugs look less certain, backing toward exits. Garrett freezes, eyes wide with terror. This is your moment!*
}}

\column

**ENCOUNTER:** ::
- 1 **Unbound Recruiter** (Brother Malachi - see stat block below)
- 4 **Thugs** (SRD - hired criminals, CR 1/2 each)
- 5 **Cultists** (SRD stats - true believers, CR 1/8 each)
- Garrett Stone (Commoner - surrenders immediately if addressed)

{{monster,frame
## Unbound Recruiter
*Medium humanoid (human), lawful evil*
___
**Armor Class** :: 14 (leather armor, shield)
**Hit Points** :: 32 (5d8 + 10)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|13 (+1)|14 (+2)|12 (+1)|13 (+1)|15 (+2)|
___
**Skills** :: Deception +4, Persuasion +4, Intimidation +4
**Senses** :: Passive Perception 11
**Languages** :: Common, Infernal
**Challenge** :: 2 (450 XP)
___

***Dark Devotion.*** Advantage on saves vs. charmed or frightened.
### ACTIONS
**Multiattack** :: Two attacks.
**Morningstar** :: Melee Weapon Attack: +4 to hit, reach 5 ft. *Hit: 1d8+2 piercing damage.*
**Whisper of Betrayal (Recharge 5-6)** :: One creature within 30 ft. must make DC 12 Wisdom save or be charmed for 1 minute. Charmed creature views Recruiter as trusted ally.
}}

**DYNAMIC BATTLEFIELD:** ::

**Environmental Hazards:** ::
- **Rotting Floorboards:** DC 12 Dex save or fall through (10 feet, 1d6 damage, prone)
- **Grain Sacks:** Provide half cover, can be thrown (improvised weapon, 1d4 damage)
- **Water Wheel Mechanism:** Can be released (DC 14 Strength check, 3d6 damage in 10-foot radius)
- **Lanterns:** Can be thrown as improvised fire sources (1d4 fire + DC 12 Dex save or catch fire)

**ENEMY TACTICS:** ::

**Brother Malachi (Leader):** ::
- Stays at range, uses Whisper of Betrayal on strongest PC
- Commands thugs and cultists tactically
- Uses Morningstar only if cornered
- Attempts to flee if reduced to 10 HP or fewer

**Malachi's Combat Dialogue:** ::
**Turn 1:** *"For Lord Shadows! For the Blackwood legacy! Kill the kingdom's dogs!"* ::
**Turn 3 (If Losing):** *"You fools don't understand! We fight for justice!"* ::

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Turn 5 (Desperate):** *"Captain Voidcaller will avenge me! The Unbound never forget!"* ::
**Fleeing:** *"This isn't over! The awakening cannot be stopped!"* ::

**Thugs:** ::
- Fight halfheartedly (can be intimidated)
- Protect their own lives first
- Two flee if Malachi falls
- Will surrender if offered mercy (DC 12 Intimidation/Persuasion)

**Thug Dialogue:** *"We're just hired muscle! We don't die for crazy cultists!"* ::
*(If ally falls)* *"This ain't worth it! I'm out!"* ::

**Cultists:** ::
- True believers, fight to the death
- Swarm individual targets
- Use Hit and Run tactics
- Shout propaganda while fighting

**Cultist Dialogue:** *"The Blackwoods were heroes! Die, lackeys of tyrants!"* ::
*"Lord Shadows will free us from noble oppression!"* ::
*(Dying)* *"The awakening... cannot be stopped..."* ::

**Garrett Stone:** ::
- Freezes on Turn 1 (use Dodge action, DC 10 Wisdom save to act)
- If PCs speak to him, immediately surrenders
- Will fight on PCs' side if convinced (Persuasion DC 12)
- Knows mill layout, can reveal tactical info

**Garrett's Plea:** *"Please! I didn't know what I was getting into! I'll help you! Just don't kill me!"* ::

**CAPTURING BROTHER MALACHI:** ::

If Malachi is captured alive (reduced to 0 HP non-lethally or restrained):

**Initial Response (Defiant):** *"You can torture me, but I'll never betray Lord Shadows! He showed us the TRUTH! House Blackwood protected the realm, and the kingdoms destroyed them for it!"* ::

**Intimidation DC 13:** *"All right! We're gathering resources for the Raven's Keep operation tomorrow night. Lord Shadows himself will lead it. We're recovering the First Component, some ancient artifact the Blackwoods guarded. That's all I know about it!"* ::

Reveals:
- Raven's Keep operation (tomorrow night)
- Lord Shadows personally leading
- Target: "First Component" artifact
- Don't know what Component does

**Intimidation DC 16 or Persuasion DC 15:** *"The First Component is one part of the World-Splitter: a Pre-Worldrend artifact. Lord Shadows says it can prove House Blackwood's innocence. He plans to expose the truth about the kingdoms' corruption. There are multiple components hidden across the realm. Raven's Keep holds the first. Captain Voidcaller commands the operation. I don't know more. I'm just a recruiter!"* ::

Reveals:
- "World-Splitter" artifact name
- Multiple components exist
- Purpose: Prove Blackwood innocence
- Captain Voidcaller is field commander
- Raven's Keep is old Blackwood fortress

**Insight DC 15 (Reading Malachi):** ::
- He genuinely believes he's fighting for justice
- He doesn't know the full plan (compartmentalized)
- He fears Lord Shadows more than death
- He was recruited through manipulation, not born evil

**LOOT:** ::
- **Map** showing route to Raven's Keep (six days on foot via Silverpine, five mounted)
- **Potion of Healing x3**
- **+1 Morningstar** (carried by Brother Malachi)
- 80 gold pieces
- **Unbound Orders** (sealed letter - see below)
- **Crates contain:** 15 weapons (longswords, maces), 200 gp worth of supplies

**Unbound Orders (Sealed Letter):** ::
::
{{description,note
*"Brother Malachi,*
:
*You have done well. Continue recruitment until the new moon. Then report to Raven's Keep with all able bodies and the gathered supplies. The First Component has been located in the deep vaults. Lord Shadows will lead the retrieval personally.*
:
*Remember: The Blackwood legacy shall be restored. Justice delayed is not justice denied.*
:
*In shadow and truth,*
:
*Captain Malthus Voidcaller The Unbound"* 
}}

**Investigation DC 14 (Examining Letter):** ::
- Paper is noble-quality (expensive)
- Seal is wax impressed with raven symbol
- Handwriting is military-precise
- "New moon" is tomorrow night

**XP:** 975 XP total ::

**Tactics:** Recruiter tries to charm a PC, thugs protect him. If captured, Recruiter reveals:
- They're gathering resources for "Lord Shadows"
- A major operation is planned at **Raven's Keep**, old Blackwood ruins
- He doesn't know details, just follows orders

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Loot:** ::
- **Map** showing route to Raven's Keep
- **Potion of Healing x3**
- **+1 Morningstar** (carried by Recruiter)
- 80 gold pieces
- **Unbound Orders** (sealed letter)

**Unbound Orders Text:** ::
*"Brother Malachi, you have done well. Continue recruitment until the new moon. Then report to Raven's Keep with all able bodies. The first component has been located. Lord Shadows will lead the retrieval personally. The Blackwood legacy shall be restored. - Captain Voidcaller"*

**XP:** 975 XP total ::

#### Aftermath & Garrett's Testimony

If captured alive, Garrett breaks under questioning:
- His wife, Elena, died five years ago (1242 CR)
- Blames the kingdom for not protecting people
- The Unbound promised vengeance against the nobles
- He doesn't know what the "component" is
- Raven's Keep is 3 days' ride northwest

**Quest Complete:** Heroes have exposed the conspiracy and learned of Raven's Keep.  ::

### Quest 1.3: Journey to Raven's Keep (Level 3)

**Hook:** After exposing the conspiracy, Captain Lyra asks heroes to investigate Raven's Keep before the Unbound operation. Time is critical.


#### DEPARTURE FROM SILVERPINE

**Morning After the Mill Battle:** ::

##### Read Aloud:

{{description,note
*Dawn breaks over Silverpine, painting the sky in shades of gold and crimson. The town square bustles with activity as word of last night's victory spreads. Captain Lyra awaits you at the stables, standing beside four sturdy horses laden with supplies. Behind her, a small crowd has gathered, Elder Thom, Tilda, Torin the blacksmith, even Velana from her shop. They've come to see you off.*
}}

**Captain Lyra's Briefing:** *"You've done good work here, better than I could've hoped. But this isn't over, not by a long shot. That letter mentioned Raven's Keep, three days northwest, deep in the Silverwood. Old Blackwood fortress, destroyed over a century and a half ago during the Blackwood Rebellion. The surviving Blackwoods hid for generations until they were found and eliminated forty-three years back. Now the Unbound's using the ruins as their headquarters."* ::

*(She hands over a map)* *"This shows the main road, but it's not safe. Word is the Unbound's been watching the highways. You'll need to be careful. I can spare these horses and provisions for a week. After that..."* *(trails off)* *"Well, let's hope you're back before then, one way or another."* ::

**Persuasion DC 12 (Requesting More Support):** *"I wish I could send soldiers with you, but I can't spare them. The Forest Guard could handle this, it is exactly their ground, but Arannis Silverleaf has his rangers out in the western reaches and the elven quarter is in no hurry to march on a human-quarter matter. Best I can do is send a raven to the Crossvale Watch, and they won't arrive for five days minimum. You're on your own for this one. I'm sorry."* ::

**Insight DC 14 (Reading Lyra):** ::
- She's deeply worried about sending civilians on this mission
- She feels guilty she can't provide military backup
- She suspects this is bigger than a cult operation
- She's preparing for the worst if heroes don't return

**SUPPLIES PROVIDED:** ::
- 4 horses (riding horses, speed 60 ft.)
- 7 days of rations per person
- 50 feet of rope
- Bedrolls and camping gear
- Healer's kit
- Map to Raven's Keep
- 50 gp emergency funds

**TOWNSFOLK FAREWELLS:** ::

**Elder Thom:** *"You saved my people. Brought them home when I'd given up hope. Whatever happens out there, know that Silverpine will remember you. May the gods watch over your path."* :: *(Presses a small wooden amulet into PC's hand - **Charm of Heroism**: advantage on one saving throw)*

**Tilda Applecross:** *"Here, take these."* :: *(Gives wrapped package)* *"My famous traveling bread. Stays fresh for a week. And this."* *(Small flask)* *"My late husband's courage flask. Good whiskey. Share it when times are darkest."* *(Potion of Heroism in disguise)*

**Torin Ironforge (If befriended):** *"Can't let you leave empty-handed."* :: *(Presents a dagger with excellent balance)* *"Masterwork. Should serve you well. Just... come back so I can forge you that proper weapon I promised, aye?"* *(+1 Dagger)*

**Garrett Stone (If shown mercy):** *"I don't deserve forgiveness, but... thank you. You showed me the Unbound's promises were lies. Be careful, Lord Shadows isn't what they claim. He's dangerous, brilliant, and believes he's righteous. That makes him more dangerous than any mere villain."* ::
- **Information:** Garrett provides description of Lord Shadows (never seen face, always masked, voice is commanding yet sad)
- **Warning:** "He lost everything 43 years ago. That kind of pain... it changes a man."

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Perception DC 13 (Leaving Town):** ::
- Notice a hooded figure watching from an alley
- They turn and disappear into shadows when spotted
- **Insight DC 16:** They were taking note of your departure, not threatening

#### THE JOURNEY - 3 DAYS OF TRAVEL

**TRAVEL OVERVIEW:** ::

**Day 1:** Farmlands to Forest Edge (Safe territory)
**Day 2:** Deep Forest (Dangerous terrain, 1 encounter)
**Day 3:** Deep Silverwood approach (Ambush location)

**NAVIGATION:** ::

**Survival DC 12 (Staying on Course):** ::
- Success: Follow fastest route, arrive as scheduled
- Failure: Get turned around, lose 4 hours, encounter risk increased

**Survival DC 16 (Expert Pathfinding):** ::
- Find shortcuts, arrive 4 hours early
- Avoid random encounters (DM choice)
- Discover Old Blackwood Waystation (safe rest spot)

**Perception DC 14 (Each Day):** ::
- Notice signs of other travelers
- Spot potential ambush sites before reaching them
- Find game trails (can hunt for food)

#### DAY 1: THE FARMLANDS

##### Read Aloud:
::
{{description,note
*The first day passes peacefully through rolling farmlands. Golden wheat fields stretch to distant forests, farmers wave from their fields, and children chase after chickens in dusty yards. By evening, you've left civilization behind. The road narrows to a trail, and the forest looms ahead. Dark, dense, and unwelcoming.*
}}

**CAMP SCENE - First Night:** ::

**Survival DC 10 (Making Camp):** ::
- Find good campsite with water and cover
- Comfortable rest (full hit dice recovery)

**Perception DC 12 (Night Watch):** ::
- Hear distant wolf howls (not threatening, just atmospheric)
- See lights in far distance (other travelers or settlements)

**RP OPPORTUNITY:** ::
- Campfire conversation
- PCs can discuss their motivations
- Share concerns about facing Lord Shadows
- Optional: Nightmares about black ravens watching

**Random Encounter (Roll 1d6):** ::
1-4: No encounter (peaceful night)
5-6: **Night Visitor** - Garrett followed them (see below)

**IF GARRETT FOLLOWED (Optional Complication):** ::

##### Perception DC 15 (Night Watch):
::
{{description,note
*A twig snaps in the darkness. Footsteps approach: hesitant, cautious. A familiar voice calls out: "Don't shoot! It's Garrett! I... I need to talk to you."*
}}

**Garrett's Plea:** *"I couldn't stay in Silverpine. Captain Lyra would've arrested me eventually, and the Unbound... they have eyes everywhere. If they think I betrayed them, my family's in danger. I know Raven's Keep. I've been there twice for meetings. Let me help: let me make this right. I'm not asking for forgiveness, just... a chance to do something good before it's too late."* ::

**Insight DC 13:** ::
- He's genuinely remorseful and terrified
- His family IS in danger
- He knows the fortress layout
- Could be valuable ally or liability

**PCs Can Choose:** ::
- Accept him (gain advantage on Raven's Keep infiltration)
- Send him away (Persuasion DC 14 or he follows at distance anyway)
- Restrain/arrest him (returns to Silverpine, possible Unbound revenge)


#### DAY 2: THE DEEP FOREST

##### Read Aloud:
::
{{description,note
*The second day takes you deep into ancient woods. Massive oaks rise like cathedral pillars, their branches forming a canopy that blocks the sun. The air grows cold and damp. Strange sounds echo through the trees: birdcalls that sound almost like voices, rustling that could be wind or something watching. The trail becomes harder to follow, overgrown and treacherous.*
}}

**WILDERNESS HAZARDS:** ::

**Nature DC 13 (Identifying Safe Path):** ::
- Avoid poisonous plants and unstable ground
- Find edible berries and mushrooms
- Spot animal den before accidentally provoking occupants

**Survival DC 15 (Weather Reading):** *"Storm's coming. We have maybe two hours before it hits. Should find shelter."* ::
- If successful, party finds cave or thick grove
- If failed, caught in rainstorm (disadvantage on Perception, difficult terrain)

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

#### Random Encounter Table (Roll 1d6)

|d6|Encounter|
|:-:|:-----:|
| 1 | Dire Wolves |
| 2 | Ogre Toll |
| 3 | Bandits |
| 4 | Traveling Merchant |
| 5 | Old Blackwood Waystation |
| 6 | No Encounter |

:

**1. DIRE WOLVES (2) - Hungry Predators** 

##### Read Aloud:
::
{{description,note
*A low growl freezes you in place. From the shadows emerge two massive wolves, each the size of a pony. Their eyes gleam with predatory intelligence. Saliva drips from yellowed fangs. They're starving, and you're prey.*
}}

**Perception DC 13 (Spotting Them First):** ::
- Party not surprised
- Can prepare actions or attempt to scare them off

**Animal Handling DC 15 (Scaring Them Off):** ::
*(Raise torch and shout)* *"Back! BACK!"* ::
- Success: Wolves retreat (no combat)
- Failure: Wolves attack

**Combat Notes:** ::
- Wolves use pack tactics (advantage when ally adjacent)
- Focus on weakest-looking PC
- Flee if reduced to half HP
- **Stats:** Use SRD Dire Wolf (CR 1 each)

**Loot:** If killed, pelts worth 25 gp each

---

**2. OGRE TOLL - "Grok Hungry"**

##### Read Aloud:
::
{{description,note
*The path ahead is blocked by a massive figure. An ogre, easily ten feet tall and grotesquely fat, sits on a log picking his teeth with a human femur. He spots you and grins, revealing rotting teeth. "Toll bridge!" he declares in broken Common, gesturing at the path behind him. "You pay, or Grok eat!"*
}}

**This is NOT actually a bridge, he's just extorting travelers**

**APPROACH OPTIONS:** ::

**Option A - Payment (Easy):** ::
- Ogre demands 50 gp or equivalent goods
- Will accept food (1 week rations), shiny items, or alcohol
- **Persuasion DC 12:** Negotiate down to 25 gp
- Grok lets them pass peacefully
\column
**Option B - Deception (Trickery):** ::
- **Deception DC 14:** Convince him nobles are coming with gold
- **Deception DC 16:** Tell him treasure is in opposite direction
- Success: Ogre leaves to investigate, party passes

**Option C - Intimidation (Show Strength):** ::
- **Intimidation DC 15:** Demonstrate power (cast spell, show weapon)
- Success: Ogre backs down: *"Okay, okay! Grok let you pass! No fight!"*
- Failure: Ogre attacks, but can be intimidated mid-combat

**Option D - Appeal to Better Nature (Unlikely):** ::
- **Persuasion DC 18:** Explain you're fighting evil cultists
- Success: Grok confused but sympathetic: *"Bad people? Grok hate bad people. Grok help?"*
- Grok offers to travel with party (refuses to enter castle, but will guard camp)

**Combat If Necessary:** ::
- **Stats:** SRD Ogre (CR 2)
- Grok fights stupidly (charges strongest-looking PC)
- Surrenders at 15 HP: *"Grok sorry! Grok just hungry!"*

**Loot:** ::
- 120 gp in stolen coins
- Various bones and rotten meat (eww)
- **Sack of Holding** (actually just a very large sack, but contains camping supplies worth 50 gp)

**3. BANDITS - Highway Robbery**

##### Read Aloud:
::
{{description,note
*"Well, well. What have we here?" Six armed figures step from the trees, surrounding you in a practiced formation. Their leader, a scarred woman with a crossbow, smirks. "Hand over your valuables and you can keep your lives. Simple transaction. What say you?"*
}}

**SKILL CHECK OPTIONS:** ::

**Intimidation DC 13:** *"We just killed a dozen cultists. You really want to try us?"* ::
- Success: Bandits back off
- Failure: "Prove it. Drop your weapons or we shoot."

**Deception DC 15:** *"We're broke adventurers. Just left Silverpine with nothing but debts."* ::
- Success: Bandits believe it, let them go
- Failure: "Then we'll take your gear instead."

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Persuasion DC 16:** *"We're hunting the Unbound. Help us and there's reward in it."* ::
- Success: Bandits reveal they've seen Unbound patrols heading north
- Give info about Raven's Keep guard patterns
- Let party pass

**Option - Bribery:** ::
- Offer 30 gp (no check needed)
- Bandits accept and leave
- Can negotiate to 20 gp with Persuasion DC 12

**Combat If Necessary:** ::
- 6 **Bandits** (SRD, CR 1/8 each)
- Leader has +2 HP and uses tactics
- 2 bandits flee if leader falls
- Remaining surrender if outnumbered

**Loot:** ::
- 60 gp total
- Stolen goods (jewelry worth 40 gp)
- Map showing bandit camp (optional side quest location)

**4. TRAVELING MERCHANT - "Alden Quickbarrow"**

##### Read Aloud:
::
{{description,note
*A cheerful whistle echoes through the trees. Around the bend comes a wagon pulled by a tired mule. The driver, a halfling in a colorful vest, waves enthusiastically. "Travelers! By the gods, I haven't seen another soul in two days! Care to buy some wares? Or just share the road a while?"*
}}

**FRIENDLY NPC:** Alden Quickbarrow (Halfling Merchant)

**DM Note:** Not Alden Swiftfoot of Kaer Thandros, who is a human courier of twenty-six and runs messages rather than goods. Same first name, no relation, and the roads are full of Aldens. ::

**Alden's Personality:** ::
- Chatty, optimistic, loves gossip
- Knows the roads well
- Sells adventuring gear at fair prices
- Warns about dangers ahead

**Alden's Dialogue:** *"Heading northwest, are you? Toward the old ruins? I'd be careful, seen hooded types on the road lately. Unfriendly sorts. Didn't attack me, but they watched mighty close. Almost like they were guarding something."* ::

**Persuasion DC 10 (Getting Info):** *"Oh, you're after them? Brave souls! Well, I heard from a farmer two days back that the old Blackwood castle's been lit up at night. Torches, fires, lots of activity. Something big's happening there."* ::
\column
**MERCHANT INVENTORY:** ::
- Potions of Healing (50 gp each, has 6)
- Antitoxin (50 gp, has 3)
- Basic adventuring gear at standard prices
- **Special:** Oil of Slipperiness (200 gp, only 1)
- Can buy items from PCs at 50% value

**If Befriended (Persuasion DC 14):** ::
- Offers 10% discount
- Gives **Potion of Healing** free: *"On the house. You look like you're fighting the good fight."*
- Promises to report to authorities if party doesn't return

**5. OLD BLACKWOOD WAYSTATION - Rest Stop**

##### Read Aloud:
::
{{description,note
*Through the trees, you spot stone ruins, a small outbuilding, once part of the Blackwood estate's network. The roof is mostly intact, providing shelter. Inside, someone has left supplies: firewood, a water barrel, and scratched into the wall: "Safe Harbor - All Welcome."*
}}

**Investigation DC 12 (Searching Waystation):** ::
- Find hidden cache: **Potion of Greater Healing**, **Spell Scroll of Shield**
- Discover journal entries from past travelers
- One entry from 2 weeks ago: *"Saw the cultists. Avoided them. Heading back to civilization. May the gods help whoever goes to that cursed castle."*

**History DC 14 (Understanding the Site):** *"This was a Blackwood safe house. They maintained these all across their territory, offered free shelter to travelers. It was part of why people loved them. After the house fell, someone's kept this tradition alive."* ::

**REST BENEFITS:** ::
- Safe long rest location
- Natural shelter from weather
- Advantage on next day's Survival checks


**6. NO ENCOUNTER - Peaceful Travel**

##### Read Aloud:
::
{{description,note
*The day passes uneventfully. Birds sing in the canopy, streams babble over smooth stones, and the forest feels almost peaceful. For a few hours, you can forget the darkness ahead and simply enjoy the journey.*
}}

**RP OPPORTUNITY:** ::
- Character development conversations
- Practice skills or spells
- Hunt for food (Survival DC 12 for fresh game)
- Find scenic vista (morale boost)

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

#### DAY 3: APPROACHING RAVEN'S KEEP

##### Read Aloud:
::
{{description,note
*The third morning dawns gray and cold. The forest grows older and darker as you climb into the wooded hills of the deep Silverwood. Ahead, a bare crag rises against an overcast sky. The very air feels heavier here, as if the land itself remembers old tragedies. In the distance, perched on a crag like a crouching vulture, you glimpse the silhouette of Raven's Keep.*
}}

**Perception DC 13 (Observing Raven's Keep):** ::
- See torches and campfires around ruins
- Estimate 20-30 people present (much more than expected)
- Banners flying (silver ravens and a black tree on green, Blackwood colors)
- Heavy activity suggests major operation tonight

**Perception DC 17 (Detailed Reconnaissance):** ::
- Identify patrol patterns (guards walking perimeter every 15 minutes)
- See wagons and supplies (they're planning something big)
- Notice one tower still intact (possible lookout post)
- Spot what looks like excavation site (digging in the ruins)


**History DC 15 (Knowledge of Raven's Keep):** *"Raven's Keep was the primary Blackwood fortress. When House Blackwood rebelled in 1089 CR, the war ran three years, and after the Keep fell in 1092 CR the King ordered it burned and left to rot. The surviving Blackwoods lived in hiding until the Second Purge 43 years ago found and eliminated them. But the vaults beneath were rumored to be impregnable. If the First Component is anywhere, it's down there."* ::

**APPROACHING THE BRIDGE:** ::

As party nears the final mile, they must cross a ravine spanned by an ancient stone bridge.

**Perception DC 14 (Spotting Ambush):** ::
- Notice boot prints in dust (recent, within the hour)
- See scuff marks suggesting people lying in wait
- Spot disturbed bushes on far side of bridge
- **If successful:** Party is not surprised

#### Encounter 1.3A: Ambush at Broken Bridge

**Location:** Stone bridge over 60-foot ravine  
**Difficulty:** Deadly (800 XP, 1,600 adjusted)
\column
##### Read Aloud (If Party Not Alert):
::
{{description,note
*The bridge stretches before you, ancient stone, worn by centuries, but still solid. The ravine below yawns dark and deep. You're halfway across when shadows detach from the far side. Four figures in dark leathers step into view, crossbows raised. Behind them, on a rocky outcrop, a robed figure lifts one hand. "Lord Shadows sends his regards," comes a cold voice. "You shouldn't have interfered."*
}}

##### Read Aloud (If Party Spotted Ambush):
::
{{description,note
*You spot them just in time: four armed figures crouching behind boulders at the bridge's far end, crossbows ready. Above them, on a rocky ledge, a robed mage weaves his hands in arcane patterns. They haven't noticed you've seen them. The element of surprise is yours.*
}}

**ENCOUNTER COMPOSITION:** ::
- 1 **Unbound Shadow Mage** (Leader - on elevated position)
- 4 **Bandit Scouts** (Crossbowmen - at bridge end)

{{monster,frame
## Unbound Shadow Mage
*Medium humanoid (human), neutral evil*
___
**Armor Class** :: 12 (15 with Mage Armor)
**Hit Points** :: 27 (6d8)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|8 (-1)|14 (+2)|11 (+0)|16 (+3)|12 (+1)|11 (+0)|
___
**Saving Throws** :: Int +5, Wis +3
**Skills** :: Arcana +5, Stealth +4
**Senses** :: Passive Perception 11
**Languages** :: Common, Infernal
**Challenge** :: 3 (700 XP)
___

***Spellcasting.*** 5th-level wizard. DC 13, +5 to hit.

***Cantrips.*** Fire Bolt, Mage Hand, Minor Illusion

***1st (4 slots).*** Mage Armor, Magic Missile, Shield

***2nd (3 slots).*** Darkness, Misty Step

***3rd (2 slots).*** Fireball

***Shadow Affinity.*** In dim light or darkness, has advantage on Stealth and can use bonus action to become invisible until start of next turn (1/rest).
### ACTIONS
**Dagger** :: Melee or Ranged Weapon Attack: +4 to hit. *Hit: 1d4+2 piercing damage.*
**Spellcasting** :: Casts spell.
}}

**Tactics:** Mage casts *Darkness* on bridge, becomes invisible, casts *Fireball* from safety. Scouts attack in melee. 

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**BATTLEFIELD TERRAIN:** ::

**Bridge:** ::
- 10 feet wide, 40 feet long
- No railings (DC 12 Dex save if hit while on bridge or pushed, fall 60 feet for 6d6 damage)
- Provides no cover
- Difficult for multiple combatants

**Ravine:** ::
- 60 feet deep
- Rocky bottom (6d6 falling damage)
- DC 15 Athletics to climb (takes 3 rounds)

**Rocky Outcrop (Mage's Position):** ::
- 15 feet above bridge level
- Half cover from arrows
- Requires DC 13 Athletics to climb
- 30 feet from bridge center

**Bushes and Boulders (Scouts' Position):** ::
- Provide half cover
- 20 feet from bridge end

**TACTICAL OPTIONS:** ::

**OPTION A - CHARGE ACROSS:** ::
- Party rushes bridge to engage scouts
- Provokes opportunity attacks from crossbows
- Mage gets free shots with advantage
- Dangerous but straightforward

**OPTION B - COUNTER-AMBUSH:** ::
- If party spotted them first
- Can position casters for opening volley
- Surprise round against enemies
- Target mage first to remove biggest threat

**OPTION C - ENVIRONMENTAL TACTICS:** ::
- **Engineering DC 14:** Identify bridge weakness (collapse it on scouts)
- **Arcana DC 13:** Notice mage is pre-casting spell (can Counterspell)
- **Nature DC 12:** Spot loose rocks above mage (ranged attack to trigger rockslide)

**OPTION D - NEGOTIATION (Unlikely):** ::
- **Persuasion DC 18:** Try to convince them to stand down
- Scouts might be swayed (they're hired muscle)
- Mage is fanatic, won't negotiate
- Success: 2 scouts flee, making fight easier

**OPTION E - ALTERNATIVE ROUTE:** ::
- **Perception DC 16:** Spot narrow ledge along ravine wall
- **Acrobatics DC 15:** Use ledge to flank ambushers
- Takes 2 rounds but avoids bridge kill zone
- Provides tactical advantage
\column
**ENEMY TACTICS:** ::

**Unbound Shadow Mage (Leader - "Ravik Sulvane"):** ::

**Opening Move:** *"Darkness consumes all light!"* :: *(Casts Darkness on bridge)*

- **Turn 1:** Cast *Mage Armor* (already active) + *Darkness* on bridge center
- **Turn 2:** Use Shadow Affinity to become invisible + move to new position
- **Turn 3:** *Fireball* into bridge center (assumes PCs clustered)
- **Turn 4+:** *Magic Missile* or *Fire Bolt* from hidden position
- **If Flanked:** *Misty Step* away + *Shield* reaction

**Combat Dialogue:** ::
**Opening:** *"Lord Shadows sends his regards! Your interference ends here!"* ::
**After Darkness:** *"Let shadow be your shroud and your grave!"* ::
**Casting Fireball:** *"Burn for your crimes against the Unbound!"* ::
**Below Half HP:** *"You... you're stronger than expected. But you're too late! The awakening is tonight!"* ::
**Attempting to Flee:** *"Captain Voidcaller will know of this! The Unbound sees all!"* ::

**Bandit Scouts (Crossbowmen - Hired Thugs):** ::

**Opening Move:** Volley fire at whoever crosses bridge first

- **Tactics:** Stay in cover, use crossbows
- **Focus fire** on wizards/obvious casters
- **Reload** as bonus action
- **Retreat** if mage falls (morale check DC 10)
- **Surrender** if 2+ scouts dead (DC 12 Intimidation)

**Scout Dialogue:** ::
**Opening:** *"Multiple targets! Focus fire on the wizard!"* ::
**Ally Falls:** *"Damn! We're getting cut down!"* ::
**Mage Dies:** *"The mage is down! Do we run or fight?!"* ::
**Surrendering:** *"We're just hired swords! Don't kill us!"* ::

**DYNAMIC EVENTS:** ::

**Round 2 - Bridge Begins to Crack:** ::
- Fireball damage weakened ancient stonework
- **Perception DC 12:** Hear ominous cracking sounds
- **Investigation DC 13:** Identify which sections are unstable
- Bridge can support weight for 5 more rounds before partial collapse

**Round 4 - Reinforcements Possible:** ::
- If combat lasts 4+ rounds, **Perception DC 14** to hear horns from Raven's Keep
- 1d3+1 additional scouts arrive in 3 rounds
- Party should consider fleeing or finishing fight quickly

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Environmental Hazard - Rockslide:** ::
- If PCs attack outcrop above mage
- **DC 13 Attack** against AC 15 (rocks)
- Success: 3d6 bludgeoning damage to mage, knocks prone
- Mage can avoid with DC 15 Dex save


**INTERROGATION (If Mage Captured):** ::

Ravik is fanatical but can be broken.

**Intimidation DC 14:** *"Fine! Lord Shadows is at Raven's Keep RIGHT NOW! He's opening the vault tonight during the new moon. The First Component will be his, and there's nothing you can do to stop it!"* ::

**Reveals:** ::
- Lord Shadows is personally at Raven's Keep
- Vault opening requires specific lunar alignment (tonight)
- First Component is definitely there
- Heavy guard presence (30+ cultists)

**Intimidation DC 17 or Persuasion DC 16:** *"The vault requires Blackwood blood to open: that's why only a Blackwood can enter, and he's the last of the line anyone knows survived. Once he has the First Component, he'll move to the next phase: awakening Dragon Infernalix beneath Kaer Thandros. The World-Splitter needs all five components to trigger the Second Worldrend, but even one component grants immense power!"* ::

**Reveals:** ::
- Vault needs Blackwood bloodline to open
- Lord Shadows is last Blackwood heir (confirms his identity)
- Five total components exist (Shadow Shard, Flame Heart, Void Fragment, Stone Crown, Storm Eye)
- Next target: Dragon Infernalix in Kaer Thandros
- World-Splitter's purpose: trigger Second Worldrend

**Insight DC 15 (Reading Ravik):** ::
- He genuinely believes Lord Shadows will "restore justice"
- He knows more than he's saying about Component powers
- He's afraid of what happens when Unbound realizes he failed
- Mentions: *"Traitors to the Unbound don't just die. They're fed to the shadows."*

**If Shown Mercy:** *"You're... letting me go? Why? We tried to kill you!"* :: *(Confused and shaken)* *"I... maybe you're not the monsters they said. Maybe... maybe I've been the monster."*
- Can become informant later in campaign
- Provides **Map of Raven's Keep** (detailed interior layout)
- Warns: *"Lord Shadows wears a mask, always. No one's seen his face. They say it's scarred beyond recognition. Burned in the fires that destroyed his family."*


**LOOT:** ::
- **Wand of Magic Missiles** (7 charges, 1d6+1 recharge at dawn)
- **Spell Scroll of Darkness**
- **Potions of Healing x3**
- 85 gold pieces
- **Ravik's Spellbook** (Contains: Mage Armor, Shield, Detect Magic, Darkness, Misty Step, Fireball)
- **Unbound Communication Crystal** (faintly glows, can be used to eavesdrop on Unbound communications with DC 15 Arcana check)

**XP:** 800 XP total ::


**BRIDGE RESOLUTION:** ::

After combat, party must still cross.

**Option A - Risk It:** ::
- Bridge is damaged but passable
- DC 10 Acrobatics to cross safely
- On failure: DC 13 Dex save or fall (6d6 damage)

**Option B - Climb Down and Up:** ::
- Athletics DC 13 to climb safely
- Takes 10 minutes
- Avoids bridge collapse risk

**Option C - Magic:** ::
- *Feather Fall* makes descent safe
- *Fly* or *Spider Climb* bypasses bridge
- *Mending* repairs bridge enough to be safe

**Option D - Alternative Route:** ::
- Backtrack 2 hours to find another crossing
- Lose time but remain safe
- May miss optimal approach window to Raven's Keep

---

**AFTERMATH - Sighting Raven's Keep:** ::

##### Read Aloud:
::
{{description,note
*With the ambush behind you, you press forward. As the trail climbs higher, the ruins of Raven's Keep loom before you. What was once a proud fortress is now a broken skeleton, walls collapsed, towers toppled, stones blackened by ancient fires. Yet torches burn throughout the ruins, and figures move with purpose. Tents cluster in the courtyard. Smoke rises from makeshift forges. This is no mere camp: it's a military operation.*
}}
:
{{description,note
*And somewhere in those depths, Lord Shadows Blackwood awaits, seeking to reclaim what was stolen from his family 43 years ago.*
}}

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Perception DC 15 (Final Scouting):** ::
- Estimate 35-40 Unbound members present
- Identify three entry points: Main gates, collapsed wall (east), drainage tunnel (south)
- Notice increased activity around central vault area
- Hear rhythmic chanting: ritual in progress

**Party Decision Point:** ::
- **Immediate Assault:** Go in now while it's still daylight
- **Nightfall Infiltration:** Wait for dark, sneak in (more dangerous but stealthier)
- **Reconnaissance:** Scout thoroughly before deciding approach
- **Seek Help:** Backtrack to get reinforcements (lose time, mission may fail)

**Quest 1.3 Complete:** Party has reached Raven's Keep. Quest 1.4 begins. ::

**Total Quest 1.3 XP:** 800 base + random encounters ::

**Special:** If Mage is captured/interrogated: ::
- Confirms Unbound operation at Raven's Keep tomorrow night
- Lord Shadows himself will be there
- They're retrieving something from deep vaults
- Doesn't know what, only that it's crucial to "the Awakening"

**Loot:** ::
- **Wand of Magic Missiles** (7 charges, 1d6+1 charges regain at dawn)
- **Spell Scroll of Darkness**
- **Potions of Healing x2**
- 60 gold pieces

**XP:** 800 XP total ::

**Bridge Solution:** Heroes must find way across (Athletics DC 13 to climb down and up, or creative solutions). ::

### Quest 1.4: Raven's Keep Assault (Level 3-4)

**Location:** Raven's Keep ruins (old Blackwood family castle)  
**Difficulty:** Hard (CR 2 per PC)  
**This is Act I's climactic dungeon**

#### Approaching Raven's Keep

##### Read Aloud:
::
{{description,note
*Raven's Keep rises before you like a monument to tragedy. Once-proud towers stand as blackened stumps, their stone still scorched from fires a century and a half old. Walls lie tumbled, yet the bones of the fortress remain, enough to shelter the Unbound's operations. Torches flicker in glassless windows. Campfires dot the courtyard. Voices echo from within, chanting in languages that predate the kingdoms.*
}}
 
 ::
 
{{description,note
*This was a home once. A place where a family believed they served the greater good. Now it's a tomb, and the dead have returned to reclaim it.*
}}
**RECONNAISSANCE PHASE:** ::

Before entering, smart parties will scout.

**Perception DC 13 (General Survey):** ::
- 35-40 Unbound members present
- Most activity centered in courtyard and grand hall
- Vault entrance heavily guarded (8-10 guards)
- Three possible entry points identified

**Perception DC 16 (Detailed Recon):** ::
- Patrol schedules (guards change every 2 hours)
- Identify leaders: Cultist commanders wearing better armor
- Spot less-guarded collapsed wall on eastern side
- Notice drainage tunnel entrance (south side, hidden)

**Stealth DC 14 (Getting Close):** ::
- Can approach to within 100 feet without detection
- Hear conversations, get sense of garrison layout
- Find good observation point

**EAVESDROPPING (If Close):** ::

**Perception DC 15 (Listening to Guards):** *"Lord Shadows is in the vault now. Says he'll have the Component within the hour. Then we move on Kaer Thandros. Finally, the Blackwood name will be, "* ::
*(Other guard interrupts)* *"Quiet! You know the Captain doesn't like loose talk. Save the celebrations for after we've won."* ::

**Knowledge Gained:** ::
- Lord Shadows is already in the vault
- Time-sensitive: heroes have maybe 1-2 hours
- Next target is Kaer Thandros (capital city)
- Morale is high among Unbound

#### ENTRY OPTIONS:

**OPTION A - Main Gates (High Risk, Direct):** ::
- **Guards:** 4 Unbound Guards (Thugs) + 2 Cult Fanatics
- **Detection:** Automatic unless disguised
- **Advantage:** Straightest path to vault
- **Disadvantage:** Alarm raised immediately

**Deception DC 18 (Disguise as Unbound):** ::
- Need black robes and raven tokens
- Must know passwords (can learn from interrogated scouts)
- Success: Get through first checkpoint, but further checks needed

**OPTION B - Collapsed Wall (Medium Risk, Tactical):** ::
- **Location:** Eastern wall, partially destroyed
- **Guards:** 2 Unbound Soldiers (Bandits) smoking, distracted
- **Detection:** Stealth DC 13 to slip past

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

- **Advantage:** Enters near barracks (can grab supplies)
- **Disadvantage:** Unstable rubble, noise risk

**Acrobatics DC 14 (Crossing Rubble Quietly):** ::
- Success: Enter undetected
- Failure: Make noise, guards investigate (surprise round if quick)

**OPTION C - Drainage Tunnel (Low Risk, Stealthy):** ::
- **Location:** South side, overgrown entrance
- **Guards:** None initially
- **Detection:** Must find entrance (Perception DC 15 or Investigation DC 13)
- **Advantage:** Bypasses surface guards entirely
- **Disadvantage:** Tight crawl (Medium creatures squeeze), leads to lower levels

**Survival DC 12 (Following Drainage Path):** ::
- Success: Navigate tunnel, emerge in vault level
- Failure: Get lost, wander into spider nest (2 Giant Spiders)

**Dungeon Features:** ::
- **Lighting:** Dim (torches/candles in occupied areas, darkness elsewhere)
- **Ceilings:** 15 ft. high in halls, 25 ft. in grand chamber, 10 ft. in tunnels
- **Walls:** Ancient stone, crumbling in places, covered in soot and moss
- **Atmosphere:** Cold, oppressive, whispers echo (ghosts of Blackwood dead)
- **Lingering Magic:** DC 14 Arcana detects strong necromantic and abjuration auras

**RAVEN'S KEEP MAP NOTE:** ::
*DM should sketch simple map: Courtyard (center), Gates (west), Barracks (north), Grand Hall (center-east), Library (south), Descending Stairs (southeast), Vault (below)*

#### R1: The Broken Gates

##### Read Aloud:
::
{{description,note
*The castle gates hang twisted on broken hinges, frozen in the moment of their destruction. Iron warped by intense heat, stone blackened by fire: this is where the kingdom's wrath fell hardest. Beyond, a courtyard choked with thorny vines stretches toward the heart of the ruins. Two watchtowers flank the entrance, their tops collapsed but their bases intact. From within come low voices and the clatter of dice.*
}}

**GUARD POSITIONS:** ::
- 2 Guards in each tower (4 total)
- Currently gambling, distracted
- Relieved in 30 minutes (can use this for timing)
\column
**OBSERVATION (Before Engaging):** ::

**Perception DC 12:** ::
- Hear guards gambling and complaining
- "Why are we stuck on gate duty while Lord Shadows gets all the glory?"
- "Shut up and roll. I'm not losing another copper to you."

**Perception DC 15:** ::
- Notice rope ladder leading up to tower platform
- Guards have horns for sounding alarm
- Keys hanging on belt of one guard (opens inner doors)
- Crossbows leaning against wall (not held ready)

**APPROACH OPTIONS:** ::

**OPTION A - Distraction:** ::
- **Deception DC 14:** Create diversion (fake Unbound member needs help)
- 2 guards investigate, leaving 2 at post
- Can ambush distracted guards

**Example Distraction:** *"Help! Brothers! The vault guardian has awakened! We need everyone!"* ::
- Success: 2 guards rush out, rest alert but confused
- Failure: Guards suspicious, raise alarm

**OPTION B - Stealth Infiltration:** ::
- **Stealth DC 13:** Slip past while guards are gambling
- Can reach courtyard without combat
- Any noise or failed check: Guards spot you

**OPTION C - Negotiation/Deception:** ::
- **Deception DC 16:** Pretend to be new Unbound recruits
- Must have black robes and know password ("Shadow's Vindication")
- Guards skeptical: "We weren't told about new arrivals..."
- **Persuasion DC 14:** Convince them you're expected

**OPTION D - Direct Assault:** ::
- Charge in fighting
- Guards have 1 round to prepare (grab weapons, blow horn)
- **Intimidation DC 13:** Prevent horn blowing with threatening display

**OPTION E - Nighttime Approach:** ::
- If party waits for night
- Guards are tired (disadvantage on Perception)
- Only 2 guards awake, 2 sleeping
- **Stealth DC 11:** Sneak past sleeping guards

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**ENCOUNTER:** 4 **Unbound Guards** (use Thug stats, CR 1/2 each)

**Guard Personalities:** ::
- **Goric:** Veteran, cynical, questions Lord Shadows's plan
- **Brand:** True believer, aggressive, shouts propaganda
- **Helena:** Pragmatic, will flee if outnumbered
- **Rolf:** Young recruit, nervous, easiest to intimidate

**COMBAT DIALOGUE:** ::

**Goric (Veteran):** *"Alarm! Intruders at the gate! For Lord Shadows and the Blackwood legacy!"* ::
*(If losing)* *"This wasn't supposed to go this way... we're supposed to be the heroes..."* ::

**Brand (Fanatic):** *"You fight for corrupt kingdoms! We fight for TRUTH!"* ::
*(Wounded)* *"The Component will be ours! You can't stop the awakening!"* ::

**Helena (Pragmatic):** *"How did they find us? Someone must have talked!"* ::
*(Below half HP)* *"This isn't worth dying for. I'm out!"* :: *(Attempts to flee)*

**Rolf (Nervous):** *"I... I don't want to die for this. Can't we just surrender?"* ::
*(If intimidated DC 12)* *"We surrender! Don't kill us!"* ::

**ALARM MECHANICS:** ::

If horn is blown:
- **Round 2:** Reinforcements from R3 arrive (6 Unbound Soldiers)
- **Round 4:** Cult Fanatic from R4 investigates
- **Round 6:** Captain Voidcaller aware, prepares ambush

**Preventing Alarm:** ::
- Kill/incapacitate horn-bearer in Round 1
- **Silence** spell covers area
- Intimidate guards into surrender before they blow horn

**INTERROGATION (If Guards Captured):** ::

**Intimidation DC 12:** *"Lord Shadows is in the vault below! He's retrieving the First Component right now! There are maybe forty of us total in the castle. The vault entrance is through the grand hall, down the spiral stairs. You'll need Blackwood blood to get through the final door!"* ::

**Reveals:** ::
- Lord Shadows is in vault (time-sensitive)
- ~40 total Unbound present
- Vault access route (Grand Hall → Stairs → Blood door)
- Blood requirement for final vault door

**Persuasion DC 14 (Understanding Their Motivations):** *"We're not evil! The kingdoms destroyed House Blackwood for trying to help people! Lord Shadows showed us the truth, the nobles rewrote history to cover their crimes. We're fighting for justice! Can't you see that?"* ::

- Guards genuinely believe they're the good guys
- Reveals propaganda about Blackwood innocence
- Can shake party's certainty if RP'd well

**If Offered Mercy:** ::
- Rolf immediately surrenders, gives up
- Helena considers if convinced violence isn't only way
- Goric cynically accepts but warns: *"You're fighting the wrong enemy. The real villains wear crowns."*
- Brand refuses mercy, attacks or flees to warn others

---

**LOOT:** ::
- Keys to inner doors (opens R3, R4 main entrances)
- 40 gp total (10 gp each guard)
- **Unbound Tabards** (can be used as disguise)
- **Crossbow Bolts** (40 bolts total)
- **Horn of Warning** (can be used by party)
- **Duty Roster** (shows guard shift schedule, gives advantage on timing infiltration)

**XP:** 400 XP ::

#### R2: The Courtyard of Ravens

##### Read Aloud:
::
{{description,note
*The courtyard tells a story of better days. Stone ravens perch on crumbling pedestals, dozens of them, each carved with exquisite detail. In the center stands a dry fountain bearing the Blackwood crest: silver ravens and a black tree on a field of green, now stained with soot and time. Thorny vines climb the statues like grasping fingers. The air here feels heavy, watchful, as if the ravens' stone eyes truly see.*
}}

**ATMOSPHERE:** ::

**Perception DC 14:** ::
- Notice the ravens all face the fountain
- Some ravens have been recently cleaned (Unbound respect for symbol)
- One raven statue has fresh flowers at its base

**History DC 15:** *"The Blackwoods honored ravens as symbols of wisdom and truth. They believed ravens carried messages between the living and the dead. This courtyard was where they'd hold court, dispensing justice in the open, for all to see. They wanted transparency in their rule."* ::

**Religion DC 16:** *"This courtyard is consecrated ground, blessed by priests of Aethor the Liberator. The blessing may still linger. Dark magic would be weakened here."* ::
- **Mechanical Benefit:** Undead have disadvantage on attacks in this courtyard
- Healing spells cast here restore +1d4 additional HP

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**THE FOUNTAIN:** ::

**Investigation DC 13:** ::
- Fountain tile in center looks newer than others
- Someone recently repaired or maintained it
- Faint magical aura (Detect Magic reveals abjuration)

**THE TRAP:** ::

Stepping on center fountain tile triggers *Glyph of Warding*:
- **DC 14 Investigation** to spot glowing runes
- **DC 16 Arcana** to identify as lightning glyph
- **DC 15 Dexterity save** or take 3d8 lightning damage
- **Thieves' Tools DC 16** to disarm safely
- **Dispel Magic** (DC 13) removes it

**If Trap Triggers:** ::
- Loud thunderclap echoes through ruins
- Any guards in adjacent areas investigate (2 rounds)
- Party member standing on tile takes damage

**THE HIDDEN CACHE:** ::

##### Investigation DC 15 (Examining Fountain):
::
{{description,note
*Beneath the grime, you spot a loose stone in the fountain's base. It shifts when pressed, revealing a small hollow within.*
}}

**Hidden Contents:** ::
- **Potion of Greater Healing**
- 50 gp in old coins (pre-dated kingdom's founding)
- **Small Silver Raven Pendant** (worth 25 gp, but has sentimental value)
- **Note (aged paper):**

*"To whoever finds this: I am Corvus Blackwood, age twelve, son of Edrick and Elaine Blackwood. If you're reading this, my family is dead or worse. They say we're traitors. They're lying. We protected something ancient, something dangerous. Father said the truth would come out someday. I hope he was right. I hope someone remembers we were good people. - Corvus"* ::
**Knowledge Gained:** ::
- Lord Shadows's real name: Corvus Blackwood
- He was 12 when his family fell (43 years ago = now ~55 years old)
- Blackwoods were protecting something ("First Component")
- Confirms they saw themselves as heroes, not villains

**Insight DC 14 (Reading Note):** ::
- Written by a terrified child
- Genuine belief in family's innocence
- This gives motivation for Lord Shadows's actions
- Can create sympathy for the villain

\column

**OPTIONAL ENCOUNTER - The Raven Spirit:** ::

If party shows respect to the ravens (places flowers, cleans statues, speaks respectfully):

##### Read Aloud:
::
{{description,note
*One of the stone ravens shivers, then turns its head. Stone grinds on stone as it spreads its wings and caws: a sound that echoes with otherworldly resonance. A ghostly light emanates from its eyes. It speaks in a voice like wind through dead branches: "Kindness to the fallen... rare in these dark times. Heed my warning, mortals."*
}}

**The Raven Spirit's Warning:** *"The last son returns, seeking vindication. His cause is just, his methods are not. The vaults below hold power that should not wake. Blood will open the way, but blood will also seal it. Choose wisely which oaths you honor, which you shatter."* ::

**If Asked Questions (One question only):** ::

**"What is the First Component?"**
*"A fragment of the World-Splitter, the weapon that sundered the continents over a thousand years past. Alone, it grants dominion over shadow. United with its siblings, it could tear the world asunder again."* ::
**"Is Lord Shadows evil?"**
*"He is a son who believes his parents murdered. He seeks truth through vengeance. That is not evil, but it may birth evil all the same."* ::
**"How do we stop him?"**
*"Blood opens the vault. Blood can close it. The heir must choose: justice or catastrophe. You may sway that choice, if he will hear you."* ::
**Gift (if party was particularly respectful):** ::
- **Raven's Blessing:** Each PC gains advantage on one saving throw (lasts until used)
- **Raven Feather Token:** Can be burned to cast *Sending* to contact the Raven Spirit for advice

**STEALTH CONSIDERATIONS:** ::

This courtyard is exposed. Visible from multiple areas.

**Stealth DC 13 (Crossing Quietly):** ::
- Success: Pass through unnoticed
- Failure: Guard patrol spots movement (2 Unbound Soldiers investigate)

**Optimal Route:** ::
- Hug eastern wall (covered by collapsed tower rubble)
- Move during guard shift change (if party tracked schedule)
- Use *Pass Without Trace* or similar magic

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**TACTICAL NOTES FOR DM:** ::

This is a good place for:
- **Character Development:** Party discusses their feelings about Blackwood tragedy
- **Moral Complexity:** Note suggests villains might have point
- **Strategic Planning:** Central location, party can observe multiple areas
- **Rest Stop:** Consecrated ground feels safe (though it's not truly secure)


#### R3: Guard Barracks
:
**Description:** Old guard quarters converted to Unbound barracks. Bedrolls, supplies, weapons. 
:
**Encounter:** 6 **Unbound Soldiers** (use Bandit stats but AC 14 from chain shirts)
- Half are sleeping, wake on loud noise
- Fight defensively, retreat if losing
- One carries orders to "secure vault access"

**Loot:** ::
- Chain shirts (medium armor AC 14)
- Weapons (longswords, crossbows)
- **Healing Potions x4**
- 80 gp
- **Map of vault access route**

**XP:** 150 XP

#### R4: The Grand Hall

##### Read Aloud:
::
{{description,note
*You stand at the threshold of what was once greatness. The grand hall stretches before you, vast and echoing. Shattered stained glass crunches underfoot. Tattered banners hang from the ceiling like funeral shrouds, each bearing the black raven. At the far end, a throne sits broken, its back splintered as if struck by a giant's fist. Above it hangs a portrait, massive and haunting: a noble family frozen in better times. Yet someone has slashed every face... save one. A young boy, perhaps twelve, stares out with eyes that seem to follow you.*
}}

{{description,note
*Eight robed figures kneel in a circle before the throne, chanting in a language that predates Common. Their leader stands at the circle's center, arms raised, voice rising in fervent prayer. The air shimmers with dark magic. Shadows writhe at the edges of candlelight, as if something is clawing its way into reality.*
}}
**RITUAL IN PROGRESS:** ::

The cultists are performing a summoning to bind shadow guardians to the vault entrance beneath the throne. If uninterrupted, the ritual completes in **5 rounds**.

**Arcana DC 14 (Understanding the Ritual):** *"They're thinning the barrier between this world and the Shadowfell. They're summoning shadow creatures to serve as vault guardians. If they finish, this will get much worse."* ::

**Religion DC 15 (Identifying the Chant):** *"This is a profane version of ancient Blackwood burial rites. They're calling to the family's dead, demanding they serve the living. It's a perversion of what the Blackwoods believed."* ::

**APPROACH OPTIONS:** ::

**OPTION A - Interrupt Immediately:** ::
- Burst in, start combat
- Cult Fanatic attacks, Cultists continue ritual
- After 3 more rounds, ritual completes anyway

**OPTION B - Disrupt Ritual Precisely:** ::
- **Arcana DC 15:** Identify the focus point (Fanatic himself)
- Target Fanatic first to break ritual
- If Fanatic drops below half HP or is incapacitated: ritual fails
- Cultists disoriented for 1 round (stunned)

**OPTION C - Sabotage Circle:** ::
- **Stealth DC 16:** Sneak close enough to damage ritual circle
- **Sleight of Hand DC 14:** Disturb candles/components without notice
- Success: Ritual backfires (see below)

**OPTION D - Social Approach (Risky):** ::
- **Deception DC 18:** Pretend to be high-ranking Unbound
- **Persuasion DC 20:** Claim Lord Shadows sent new orders
- Very difficult, but can get close before revealing true nature

**ENCOUNTER:** ::
- 1 **Cult Fanatic** (Brother Darius - True Believer)
- 8 **Cultists** (Mixed, some fanatical, some recruited through manipulation)

**CULT FANATIC - Brother Darius:** ::

**Opening Dialogue (If Interrupted):** *"INTRUDERS! How dare you defile this sacred work! You think you can stop the truth from emerging? Lord Shadows has shown us the way! For the Blackwood legacy! FOR JUSTICE!"* ::

**If Ritual Disrupted:** *"NO! Years of preparation! You... you've doomed us all! Don't you understand? We're trying to SAVE the world from corrupt kings!"* ::

**Below Half HP:** *"The vault is already open... Lord Shadows has the Component... you're too late! The awakening... cannot be stopped..."* :: *(coughs blood)*

**Dying Words:** *"We were... supposed to be heroes... why... why couldn't you see...?"* ::

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**CULTIST BEHAVIOR:** ::

The 8 cultists are not all fanatical. Some can be swayed:

**Perception DC 14 (Identifying Cultists):** ::
- 3 are true believers (fight to death)
- 3 are manipulated recruits (will flee if given chance)
- 2 are mercenaries (surrender if outnumbered)

**Intimidation DC 13 (Mid-Combat):** *"Your leader is down! Surrender or die!"* ::
- 2 mercenaries drop weapons: *"We yield! We're just hired help!"*
- 3 recruits hesitate, may flee next round

**Persuasion DC 15 (Appeal to Better Nature):** *"You're being used! Lord Shadows doesn't care about justice. He wants revenge!"* ::
- 3 manipulated recruits have crisis of faith
- **Insight contest** vs. Fanatic's Persuasion (+4)
- If PCs win: 3 cultists stand down

**Fanatic's Counter-Persuasion:** *"Don't listen! They serve the kingdoms that murdered innocents! We fight for TRUTH!"* 

**RITUAL COMPLETION (If Uninterrupted):** ::

After 5 rounds, the ritual completes:

##### Read Aloud:
::
{{description,note
*The chanting reaches a crescendo. Shadows coalesce into form: spectral figures with glowing eyes and grasping claws. The temperature plummets. Frost forms on stone. The Shadowfell has answered their call.*
}}

**Summons:** 2 **Shadows** (SRD, CR 1/2 each)
- Drain Strength on hit
- Phase through walls
- Vulnerable to radiant damage
- Priority targets: anyone in metal armor

**New Tactics:** ::
- Fanatic directs Shadows to attack while cultists support
- Shadows use incorporeal movement tactically
- If party has radiant damage, Shadows flee after taking 10+ damage each


**RITUAL SABOTAGE (If Successfully Disrupted):** ::

##### Read Aloud:
::
{{description,note
*You disturb the circle at a critical moment. The magical energies, suddenly uncontrolled, explode outward in a wave of shadow and frost. Cultists scream as their own magic turns against them. The temperature drops twenty degrees in an instant.*
}}

\column

**Effect:** ::
- All cultists (including Fanatic) take 2d6 cold damage
- Must make DC 13 Con save or be stunned for 1 round
- Party takes 1d6 cold damage (half on DC 13 Con save)
- **Tactical Advantage:** Party gets surprise round against stunned enemies

**LOOT:** ::
- **Ritual Text** (describes vault opening requirements: "blood of Blackwood")
- **Scroll of Lesser Restoration** (cures poison and paralysis; Strength drained by a Shadow returns on a long rest instead)
- **Unholy Symbol of the Unbound** (obsidian raven, worth 100 gp)
- **Fanatic's Journal** (reveals doubts, guilt, rationalizations)
- 120 gp total
- **Potion of Greater Healing x2**
- **Candles of Shadow** (12 black candles, burn for 1 hour each, create dim light that undead find difficult to see through: party advantage on Stealth vs undead)


**THE PORTRAIT - Secret Discovery:** ::

##### Investigation DC 14 (Examining Portrait):
::
{{description,note
*Despite the slashed faces, the painting itself is a masterwork. The artist captured something beyond mere appearance, love, hope, pride. This was a family that believed in something greater than themselves. The young boy's face, left intact, shows intelligence and kindness. No malice. No evil.*
}}

**Mending Cantrip or Careful Cleaning (10 minutes):** ::
::
{{description,note
*As you repair the painting, the slashed faces gradually become visible again. A handsome lord, strong and just. A beautiful lady, wise and gentle. A smaller boy at her knee. And the elder son, little Corvus, holding a wooden sword, playing at being a knight. On the back, in a mother's hand: "Corvus, my son, if you read this, know we were innocent. The truth lies beneath. We loved you. We were proud of you. Do not let hate consume you. - Mother"*
}}

**Party Discovery:** ::
- Lord Shadows's name: Corvus Blackwood
- He was the elder son, and the only Blackwood anyone knows survived
- Family was genuinely good (by all evidence)
- Mother's last message: warning against hate
- This makes the villain SYMPATHETIC

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

##### Insight DC 15 (Understanding Impact):
::
{{description,note
*This boy lost everything. His parents, his home, his name, all destroyed by a lie. For forty-three years, he's lived with that pain, that injustice. Is it any wonder he seeks vengeance? Is he truly a villain, or is he a victim fighting back the only way he knows?*
}}

**MORAL COMPLEXITY NOTE:** ::
This discovery should make the party question their mission. They're still stopping a dangerous plan, but the villain's motivations are understandable, even sympathetic.

**XP:** 650 XP (850 if Shadows are summoned) ::

**Secret:** Throne is actually a concealed doorway. ::
**Investigation DC 16** reveals hidden lever. Opens to reveal **Descending Stairs (R6)**.

#### R5: The Ancient Library

##### Read Aloud:
::
{{description,note
*Miraculously, this chamber survived the destruction mostly intact. Floor-to-ceiling shelves line every wall, though most stand empty: books burned or looted generations ago. Yet at the room's center, illuminated by a dozen candles, sits a reading table piled with ancient tomes. A figure hunches over them, quill scratching parchment, so absorbed in study that he hasn't noticed your approach. He's elderly, robed in Unbound colors, but his bearing suggests scholar more than warrior.*
}}

**NPC: CASSIEL THE ELDER** (Unbound Sage)

**Age:** 67  
**Personality:** Brilliant, obsessive, true believer in historical truth  
**Motivation:** Uncovering "real history" suppressed by kingdoms  
**Not Evil:** Misguided academic who thinks he's fighting for justice  

**INITIAL APPROACH:** ::

Cassiel is **non-hostile** unless attacked. He believes the party is new Unbound recruits.

##### Read Aloud (When He Notices Party):
::
{{description,note
*The old man looks up from his work, squinting over small spectacles. "Ah! Finally, reinforcements from the capital! Lord Shadows said you'd arrive tonight. Forgive me, I lose track of time in my research. So much history to recover, so many lies to correct. Come, come! Let me show you what we've discovered. The truth about House Blackwood is even more incredible than we imagined!"*
}}

**He assumes you're allies. Party has opportunity for roleplay/information gathering.**

<div class="col-img">![Cassiel the Elder](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-arcanus-the-elder.jpg){width:325px}</div>

**SOCIAL ENCOUNTER OPTIONS:** ::

**OPTION A - Play Along (Deception):** ::
- **Deception DC 13:** Pretend to be Unbound recruits
- Can gather intelligence without combat
- Must maintain cover (subsequent checks if questioned)
- Risk: He'll realize truth eventually

**OPTION B - Immediate Combat:** ::
- Attack without talking
- He's surprised (one round to prepare)
- Miss opportunity for information
- Simplest but least rewarding

**OPTION C - Honest Conversation:** ::
- Reveal you're not Unbound
- **Persuasion DC 16:** Convince him to talk anyway
- Appeal to scholarly curiosity
- He's suspicious but intellectually curious

**OPTION D - Capture and Interrogate:** ::
- Attempt to subdue non-lethally
- **Sleight of Hand DC 14 or Grapple:** Restrain him
- Easier than killing, preserves information source
- Can threaten or persuade after capture

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**DIALOGUE (If Allowed to Talk):** ::

**Cassiel's Lecture (If Playing Along):** ::

*"Sit, sit! You must understand what we're fighting for. For over a century and a half, the kingdoms have perpetuated a monstrous lie. Reinforced forty-three years ago when they hunted down the last survivors. They say House Blackwood attempted to trigger the Second Worldrend, to shatter the continents and plunge the world into chaos. But I've found the truth in these texts!"* 
:
*(He taps ancient tome)* *"House Blackwood wasn't trying to destroy the world: they were PROTECTING it! The World-Splitter, that ancient artifact, was split into five components after the First Worldrend. Five noble houses and institutions were entrusted to guard these pieces, ensuring they'd never be reunited. The Blackwoods held the First Component here, in these vaults."* 
:
*"But King Aldric III's son (the current king's older brother) discovered the Component. He tried to sell it to dragon cults for personal power. When his treachery was revealed, King Aldric III blamed the Blackwoods instead. He destroyed an entire noble house to cover his own family's corruption!"* 

**History DC 13 (Confirming Details):** ::
- Five guardian houses and institutions did exist, each holding one Component
- Many disappeared during/after the First Worldrend
- House Blackwood was one of the oldest, most respected families
- Their fall was sudden and complete. Unusual for noble politics

**History DC 17 (Detailed Knowledge):** ::
- Official records DO have inconsistencies about Blackwood fall
- King Aldric III's son died mysteriously around that time
- Other noble houses that guarded "Components" also fell to mysterious circumstances
- There might be truth to this conspiracy theory

**Insight DC 14 (Reading Cassiel):** ::
- He genuinely believes what he's saying
- He's seen evidence that convinced him
- He's not lying, but he might be misinterpreting
- His academic pride is invested in this theory


**ASKING QUESTIONS (If Deception Successful):** ::

**"What is Lord Shadows's plan?"**
*"Vindication! He'll use the First Component to prove the Blackwoods were framed. The Component has unique magical signatures that can only be wielded by its original guardian family. If Lord Shadows can command it, that proves Blackwood legitimacy! Then he'll demand the kingdoms acknowledge their crime and restore his house's honor."* ::
**"What does the First Component do?"**
*"In isolation? It grants dominion over shadows, control of darkness, ability to see through shadows, summon shadow creatures. Dangerous, yes, but not world-ending. Only when reunited with all five Components does the World-Splitter become capable of, well, splitting worlds. And Lord Shadows has no intention of doing that! He's not a madman, he's a righteous man seeking justice!"* ::
**Arcana DC 15 (Analyzing This):** ::
- He's correct about the basic mechanics
- BUT: Shadow-dominion powers are extremely dangerous
- "No intention" doesn't mean "no capability"
- Someone seeking vengeance with that power? Recipe for disaster

**"Where are the other Components?"**
*"Ah, that's the challenge. There are five Components total. The Second, the Flame Heart, was entrusted to a secret branch of House Goldshore called the Keepers. They were murdered forty-three years ago; the vault location died with them. The main Goldshore line still thrives in Goldreach, but they never knew about the Component. The Third (the Void Fragment) sank with House Deepwater during the Worldrend. The Fourth, the Stone Crown, remains with the Crown of Thaldros, though its location is closely guarded. The Fifth, the Storm Eye, is held by the Aethorian Harmony across the sea. So you see? Even if Lord Shadows wanted to trigger the Second Worldrend, which he doesn't, assembling all five would be nearly impossible."* ::
**Insight DC 16:** ::
- He's trying to convince HIMSELF as much as you
- There's doubt in his voice when he says "nearly impossible"
- He knows more than he's saying about finding Components
- He has already worked out how three of the five could be reached

**REVEALING TRUE ALLEGIANCE (If Deception Breaks):** ::

**Cassiel Realizes You're Not Unbound:** ::

*"Wait... you're not... those questions weren't curiosity, they were interrogation. You're from the kingdoms! You're here to stop Lord Shadows!"* ::
>
*(His expression shifts from scholarly excitement to betrayal)* *"No! I won't let you perpetuate the lie! History demands truth! The Blackwoods deserve vindication!"* ::

**Persuasion DC 16 (Trying to Reason):** *"You're right about the injustice. But vengeance won't fix it. Help us find a peaceful solution."* ::
{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Success Response:** *"Peaceful? PEACEFUL?! A man lost his entire family! For forty-three years, he's been branded a traitor's son! And you want peace? How? Who will restore his name? Who will punish the king who murdered innocents?"* ::

**Deep Persuasion DC 18:** *"Help us talk to Lord Shadows. Let us try to find justice without violence."* ::

**Success Response:** *"I... you... you'd do that? You'd listen to his side?"* :: *(Long pause)* *"Perhaps... perhaps violence isn't the only way. But Lord Shadows... he's been hurt so deeply. I don't know if he can hear reason anymore. Still... I'll tell you how to reach the vault safely. But please, PLEASE, give him a chance to speak before you strike him down."*

**COMBAT (If Negotiations Fail):** ::

Cassiel fights defensively, using magic to escape rather than kill.

**Opening Move:** *"I'm sorry! I can't let you stop this! For history! For truth!"* ::
- **Turn 1:** *Mage Armor* (if not already cast) + *Greater Invisibility*
- **Turn 2:** Flee toward door while invisible
- **Turn 3:** If blocked, *Fly* and escape through window
- **Turn 4+:** *Fireball* if cornered, *Counterspell* defensive

**Combat Dialogue:** ::
**Casting Fireball:** *"Forgive me! I fight for truth!"* ::
**Below Half HP:** *"Stop! I'm a scholar, not a soldier!"* ::
**Attempting Escape:** *"You don't understand what you're doing!"* ::


**IF CAPTURED/DEFEATED:** ::

**Intimidation DC 14:** *"The vault requires blood of Blackwood lineage to open. Lord Shadows is the only one who can enter safely. If anyone else tries, the guardians will activate, wraiths bound to protect the Component. They'll kill anyone without Blackwood blood. It's suicide!"* ::

**Reveals:** ::
- Vault needs Blackwood blood
- Non-Blackwood entry triggers wraith guardians
- Lord Shadows already entered an hour ago
- Should have Component by now

**Persuasion DC 15 (Appealing to Conscience):** *"What if Lord Shadows can't stop? What if the power corrupts him?"* ::

**Response:** *"Then... then I've helped create a monster. Gods forgive me. I only wanted the truth known. I never wanted anyone to die. Here, take this."* :: *(Gives Ring of Mind Shielding)* *"It will keep your thoughts out of his reach. Please... stop him if he's truly gone mad. But if he'll listen to reason... give him that chance."*

{{monster,frame
## Cassiel the Elder
*Medium humanoid (human), lawful neutral*
___
**Armor Class** :: 12 (15 with Mage Armor)
**Hit Points** :: 55 (10d8 + 10)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|8 (-1)|14 (+2)|12 (+1)|18 (+4)|14 (+2)|12 (+1)|
___
**Saving Throws** :: Int +6, Wis +4
**Skills** :: Arcana +6, History +6, Insight +4, Investigation +6
**Senses** :: Passive Perception 12
**Languages** :: Common, Draconic, Elvish, Undercommon
**Challenge** :: 4 (1,100 XP)
___

***Spellcasting.*** 7th-level wizard. DC 14, +6 to hit.

***Cantrips.*** Fire Bolt, Mage Hand, Minor Illusion, Prestidigitation

***1st (4 slots).*** Disguise Self, Mage Armor, Magic Missile, Shield

***2nd (3 slots).*** Blur, Misty Step, Suggestion

***3rd (3 slots).*** Counterspell, Fireball, Fly

***4th (1 slot).*** Greater Invisibility

***Sixty Years of Not Being Caught.*** Advantage on initiative rolls. On his first turn of combat he can Dash or Disengage as a bonus action.

***Nothing Here Worth Dying For.*** Once Cassiel is below half hit points, escape is his only objective. He does not attack a creature that is not between him and a way out.
### ACTIONS
**Dagger** :: Melee or Ranged Weapon Attack: +4 to hit, reach 5 ft. or range 20/60 ft. *Hit: 1d4+2 piercing damage.*
**Spellcasting** :: Casts a spell.
### REACTIONS
**Counterspell** :: Expends a 3rd-level slot to interrupt a spell he can see being cast within 60 ft.
**Slip the Grasp (Recharge 5-6)** :: When Cassiel takes damage, he vanishes in a puff of chalk dust and reappears in an unoccupied space he can see within 30 ft.
}}

**IF TALKED DOWN (No Combat):** ::

**Cassiel's Assistance:** ::

*"I'll help you. Not because I don't believe in his cause, but because violence will only create more tragedy. He's in the vault now. I'll tell you the safe path down. And... here. Take this."* ::
**Gives:** ::
- **Detailed vault map** (advantage on Navigation checks)
- **Password for shadow guardians:** "Corvinus Requiem"
- **Ring of Mind Shielding** (your thoughts and mind cannot be read or magically detected)
- **Scroll of Greater Restoration** x2

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page


*"The vault guardians will respond to that password: it was Lord Aldric's code phrase. If you speak it, the wraiths won't attack immediately. You'll have a chance to talk to Corvus. Please... help him find justice without becoming what destroyed his family."* ::


**LOOT:** ::
- **Spellbook** (contains all prepared spells + Comprehend Languages, Detect Thoughts, Haste)
- **Ring of Mind Shielding** (if not given freely)
- **3 Spell Scrolls** (Detect Magic, Identify, Dispel Magic)
- **Blackwood Family History** tome (worth 200 gp, contains valuable lore)
- **Research Notes** (prove conspiracy theory has merit)
- 90 gp
\column
**KNOWLEDGE GAINED:** ::
- Full context of Blackwood tragedy
- World-Splitter mechanics (five components)
- Lord Shadows's (Corvus's) true motivations
- Vault access requirements
- Locations of the other Components (Second's vault lost beneath Kaer Thandros, Third underwater, Fourth with the Crown, Fifth in Aethoria)

**XP:** 1,100 XP (or 550 XP if talked down peacefully) ::


**DM NOTE:** This is a key RP moment. If handled well, it adds moral complexity to the campaign. Cassiel isn't evil: he's a scholar who discovered a genuine historical injustice and wants to correct it. His methods are questionable, but his cause has merit. This should make the party think.

<div class="cvr-img-bottom">![The Unbound Vault](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-unbound-vault.png){width:100%}</div>

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

#### R6: The Descending Stair

**Description:** Spiral staircase descending 100 feet into bedrock. Ancient, worn steps. Very dark.

**Trap:** Step 50 is trapped (DC 16 Investigation to spot). Pressure plate releases poisoned darts (+6 to hit, 1d4+2 piercing plus 2d6 poison damage, DC 14 Con save or poisoned for 1 hour).

**Atmosphere:** Air grows colder, whispers grow louder. Sense of ancient magic.

**DM Note: where is Arcanus?** The lich of Raven's Keep guards this vault and would end a level 3 party in a round. He is not here tonight. Corvus took him east ahead of the assault, and the Unbound left behind believed the wards and the wraiths would be enough. If your table asks, that is the answer. Do not let him wander back into the encounter. ::

#### R7: The Vault Antechamber

**Description:** Large chamber with three sealed doors (North, East, West). Center has a stone pedestal with blood groove.

**Puzzle:** Doors require "blood of Blackwood" to open. Any blood works but triggers different results:
- **Blackwood blood** (Corvus is the only living source anyone knows of, so this means blood taken from him): All doors open safely
- **Any other blood**: North door opens, but releases 4 **Wraiths** (SRD) from East/West doors

**Encounter (if puzzle failed):** 4 **Wraiths** (CR 5 each)
- These are spirits of Blackwood family members
- Can be turned, talked to, or outrun
- If talked to (DC 16 Persuasion), reveal truth about their deaths and withdraw to their doors

**FRAMING - CHASE:** ::
Four CR 5 Wraiths are 7,200 XP against a Deadly threshold of 2,000 for four 4th-level characters, three and a half times over. This is not a fight the party can win at this tier, so it is not run as one.
- **Objective:** cross the antechamber. The North door is already open. Getting through it, or back up the stair to R6, ends the scene. Nothing in this room has to die
- **Clock:** four rounds. Round 1 the Wraiths pour out of the East and West doors; round 2 they reach the pedestal; round 3 they close on the slowest character; round 4 they are between the party and both exits and the chase becomes a fight
- **The run:** the antechamber is 60 feet across. Each round a character spends running makes one DC 14 check, Athletics to vault the pedestal, Acrobatics to slip a grasping arm, or Stealth to move unseen in the dark. Two successes clears the room. A failure costs one Life Drain attack from the nearest Wraith (+6 to hit, 4d8+3 necrotic, and the hit point maximum drops until a long rest and a *Greater Restoration*)
- **What the rest are doing:** Wraiths that lose contact drift back toward the East and West doors rather than pursuing. **They are bound to the vault and do not follow past R6.** Keep the stair open behind the party and say so out loud, so the players know running is a real option
- **If they stand and fight instead:** run it honestly and let the dice fall. Life Drain has no counter the party is carrying at level 4, and two failed rounds is a dead character with a hit point maximum the cleric cannot restore. Warn once, in the fiction, through the whispers in R6

**Loot (in antechamber):** ::
- **Dagger +1** (ceremonial Blackwood blade - can be used for puzzle)
- **Potion of Greater Healing x2**

**XP (if wraiths fought):** 7,200 XP. **XP for clearing the room without fighting: the same 7,200.** Escape is the intended win here and it should pay like one

#### R8: The Vault of First Sorrow

**Description:** Octagonal chamber with ancient runic circles. Center displays case (broken) where artifact piece was kept. Fresh footprints lead to it.

**Encounter - BOSS FIGHT:** ::
- 1 **Captain Malthus Voidcaller** (CR 13 in Appendix A, scaled to CR 6 below for a level 3-4 party)
- 2 **Unbound Champions** (see below)

{{monster,frame
## Unbound Champion
*Medium humanoid (human), lawful evil*
___
**Armor Class** :: 16 (chain shirt, shield)
**Hit Points** :: 45 (6d10 + 12)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|16 (+3)|12 (+1)|14 (+2)|10 (+0)|12 (+1)|11 (+0)|
___
**Skills** :: Athletics +5, Intimidation +2
**Senses** :: Passive Perception 11
**Languages** :: Common
**Challenge** :: 3 (700 XP)
___

***Second Wind (1/Rest).*** Regain 1d10+6 HP.
### ACTIONS
**Multiattack** :: Two longsword attacks.
**Longsword** :: Melee Weapon Attack: +5 to hit. *Hit: 1d8+3 slashing (1d10+3 versatile).*
**Heavy Crossbow** :: Ranged Weapon Attack: +3 to hit, range 100/400 ft. *Hit: 1d10+1 piercing.*
### REACTIONS
**Protection** :: If ally within 5 ft. is attacked, impose disadvantage on attack roll.
}}

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

{{monster,frame
## Captain Malthus Voidcaller (Scaled)
*Medium humanoid (human), lawful evil*
___
**Armor Class** :: 18 (plate armor, shield)
**Hit Points** :: 90 (12d10 + 24)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|18 (+4)|12 (+1)|15 (+2)|12 (+1)|14 (+2)|13 (+1)|
___
**Saving Throws** :: Str +7, Con +5
**Skills** :: Athletics +7, Intimidation +4, Perception +5
**Damage Resistances** :: Necrotic
**Senses** :: Passive Perception 15
**Languages** :: Common, Infernal
**Challenge** :: 6 (2,300 XP)
___

***Action Surge (1/Rest).*** Extra action.

***Second Wind (1/Rest).*** Regain 1d10+12 HP.
### ACTIONS
**Multiattack** :: Two longsword attacks.
**Voidblade (Longsword +1)** :: Melee Weapon Attack: +8 to hit. *Hit: 1d8+5 slashing plus 1d8 necrotic damage.*
**Command (Recharge 5-6)** :: All allies within 30 ft. gain advantage on next attack.
### REACTIONS
**Parry** :: Add +2 AC against one melee attack.
### LEGENDARY ACTIONS (2/turn):
**- Move** :: Move up to speed without provoking.
**- Attack** :: Make one weapon attack.
}}


**Tactics:** ::
- Champions form defensive line while Malthus fights aggressively
- Malthus uses *Command* to coordinate attacks
- If reduced to 30 HP, Malthus retreats with *Dimension Door* scroll
- Champions fight to death to cover his escape

**Revelation:** Malthus carries the **First Component** - a fist-sized fragment of crystallized void that drinks the light around it and is cold to hold.

**If Malthus Escapes:** He shouts: *"You're too late! Lord Shadows has two components already! The Worldrend comes!"* (This is a lie - he only has this one)

**If Malthus Captured:** He reveals:
- This is the first of five World-Splitter components (the Shadow Shard)
- Lord Shadows plans to gather them all
- Second component (Flame Heart) is in the Goldshore Keeper vaults beneath Kaer Thandros, near where Dragon Infernalix sleeps
- Third component (Void Fragment) sank with House Deepwater during the Worldrend
- Fourth component (Stone Crown) remains with the Crown of Thaldros
- Fifth component (Storm Eye) is held by the Aethorian Harmony
- Once all five are reunited and activated, they trigger the Second Worldrend
- House Blackwood was innocent - framed because they tried to protect these components


<div class="col-img">![malthus_voidcaller](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-malthus-voidcaller.jpg){width:325px}</div>


**Loot:** ::
- **First Component** (the Shadow Shard - plot item, cannot be destroyed by normal means)
- **+1 Plate Armor** (Malthus's armor)
- **+1 Longsword** (an Unbound officer's blade left on the field; the Voidblade itself goes with Malthus when he withdraws, and comes back at full strength in Act III)
- **Scroll of Dimension Door**
- **Potion of Greater Healing x3**
- **Unbound Battle Plans** (details about recruitment and operations)
- **Letter from Lord Shadows** (see below)
- 300 gp worth of gems

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

**Letter from Lord Shadows:** ::
*"Captain Voidcaller, you have served me well. Retrieve the First Component from Raven's Keep and bring it to our stronghold. With this piece, we prove the Blackwoods were guardians, not traitors. But proof means nothing without power. We shall remake this corrupt world. The kingdoms will fall. The Worldrend will come. And my family will be vindicated. - C.B."*

**XP:** 3,700 XP total ::

### Act I Conclusion

#### Aftermath & Rewards

**If Heroes Succeed:** ::
- Component secured
- Raven's Keep taken. This is the Unbound's headquarters, not a cell, and losing it costs Corvus the seat of his family and his base of operations at once
- Malthus captured or driven off (he survives to reappear later)
- Truth about Blackwood partially revealed

**Rewards:** ::
- 200 gp from Captain Lyra
- **Title:** "Defenders of Silverpine"
- **Magic Items:** Keep all loot from dungeon
- **Level Up:** Should be Level 4-5 by now

**Regional Impact:** ::
- Silverpine becomes safe again
- Unbound operations disrupted temporarily
- News spreads of heroes' deeds
- Attracts attention of powerful NPCs
\column
#### Transition to Act II

Several factions reach out to heroes:

**1. Professor Miranda Questseeker** (Silverpine Magical Academy) - Seeks to study the Component and offers help researching World-Splitter lore ::

**2. Captain Lyra Swiftwind** - Promotes heroes to "Special Investigators" with authority to pursue Unbound across Thaldros ::

**3. Mysterious Message** - Anonymous note delivered by raven: *"You meddle in affairs you don't understand. Meet me in Kaer Thandros if you seek the truth. Come alone to the Black Archive at midnight five days hence. - A Friend of the Blackwoods"* ::

**Hook to Act II:** The Second Component is in the Goldshore Keeper vaults beneath Kaer Thandros, dangerously close to where an ancient red dragon sleeps. The Unbound will attempt to retrieve it soon. Heroes must decide:
- Race the Unbound to the dragon
- Find allies who can help stop Lord Shadows
- Learn the full truth about House Blackwood

**ACT I COMPLETE - LEVEL UP TO 5** ::

{{pageNumber,auto}}
{{footnote Act I: Shadows in Silverpine}}
\page

<div class="cvr-img-top">![The Blackwood Conspiracy](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-blackwood-conspiracy.png){height:450px}</div>

{{padding-top:390px}}

## Act II: The Conspiracy Unveiled (Levels 5-10)

### Act II Overview

The stakes escalate. Armed with the First Component and knowledge of the Second's location, heroes must prevent the Unbound from assembling the World-Splitter. But the more they learn about House Blackwood, the more complex the morality becomes.

**Key Locations:** ::
- Kaer Thandros (capital city)
- Silverpine (the Magical Academy, and the Silverwood beyond it)
- Dragon Infernalix's lair (beneath capital)
- Multiple noble houses and ancient sites

**Major Goals:** ::
- Prevent awakening Dragon Infernalix
- Uncover the full truth about House Blackwood
- Find the Third Component's location
- Confront Lord Shadows (but not final battle yet)

**Moral Complexity Increases:** ::
- Heroes learn Blackwoods were innocent
- Current nobility fear the truth
- Some Unbound members have legitimate grievances
- Stopping Lord Shadows might mean protecting corrupt system

\column
{{padding-top:390px}}

### Quest 2.1: The Black Archive (Level 5)

**Hook:** After surviving Raven's Keep, heroes receive a mysterious message: *"If you seek truth about House Blackwood, come to Kaer Thandros. Midnight, five days hence. Come alone. Bring the Component. Trust no one. - A Friend in the Shadows"*


#### TRANSITION FROM RAVEN'S KEEP

**AFTERMATH OF QUEST 1.4:** ::

Depending on how Quest 1.4 ended, the party may have:
- Defeated Captain Voidcaller and secured the First Component
- Let Lord Shadows escape with the Component
- Made a deal with Corvus Blackwood
- Discovered the full conspiracy from Cassiel

##### Read Aloud (Victory Ending):
::
{{description,note
*You escape Raven's Keep as dawn breaks, the First Component clutched tightly in your pack. Behind you, the ruins burn, Unbound camps abandoned in the chaos of your assault. Lord Shadows himself escaped in the confusion, disappearing into shadow with his most loyal followers. Captain Swiftwind will be pleased with your success, but you know this is just the beginning. The Unbound won't stop. Neither can you.*
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

##### Read Aloud (Alternate - Lord Shadows Escaped with Component):
::
{{description,note
*You flee Raven's Keep with your lives, but Lord Shadows Blackwood escaped into the vault with the First Component. You heard his triumphant laughter echoing from the depths as the fortress collapsed behind you. Whatever he plans next, you're now racing against time to stop it.*
}}

#### THE MYSTERIOUS MESSAGE

**24 Hours After Raven's Keep:**

Party is resting at an inn (Silverpine, Crossvale, or wherever they fled to).

##### Read Aloud:
::
{{description,note
*A sharp knock startles you from uneasy sleep. When you open the door, there's no one there, just a sealed letter on the floor, marked with a wax seal bearing a symbol you don't recognize: an open book beneath a crescent moon. The paper is expensive, the handwriting elegant. Someone wealthy and educated wrote this.*
}}

**The Letter:** 
{{description,note
*"To the Heroes of Silverpine,*

*You have stumbled into a conspiracy far older and darker than you realize. The Unbound's cause has merit, though their methods are monstrous. House Blackwood was innocent. The kingdoms built their power on lies and blood. You carry (or pursue) an artifact that could unmask long centuries of deception.*

*If you seek truth, and I believe you do, for you showed mercy when others would have shown only steel: come to Kaer Thandros. The capital holds secrets buried deeper than dragon vaults. I can show you what the kingdoms fear most: the Black Archive, where forbidden histories sleep.*

*Midnight, five days from now. Enter the Royal Gardens through the Western Gate. Wear dark clothes. Bring the Component, if you have it. Come alone, or come with companions you trust with your life. Trust no guards. Trust no nobles. Trust no one who serves the Crown.*

*The truth will not set you free. But ignorance will doom you.*
:
*A Friend in the Shadows"*
}}
**Investigation DC 14 (Examining Letter):** ::
- Paper is noble-quality parchment (very expensive)
- Ink contains traces of silver (used by wizards for important documents)
- Wax seal is recent (less than 6 hours old)
- Symbol is a defunct academic order's insignia (very old knowledge)

**Arcana DC 16 (Analyzing Seal):** *"This symbol belonged to the Order of the Unveiled Truth, an order of scholars dedicated to preserving hidden knowledge. They were supposedly disbanded generations ago, but this suggests they may still exist in secret."* ::
\column
**History DC 17 (Recognizing Significance):** *"The Order of the Unveiled Truth was legendary for preserving forbidden histories. They maintained the Black Archives: secret libraries containing knowledge deemed 'too dangerous' for the public. If this writer has access to a Black Archive, they could show you things the kingdoms have tried to erase."* ::

**Insight DC 13 (Reading Intent):** ::
- Writer is educated, cautious, and expects betrayal
- Genuinely wants to help but also wants something (information? the Component?)
- The "A Friend in the Shadows" signature is intentionally ambiguous
- Could be ally, could be trap, probably both

**PARTY DECISION POINT:** ::

Do they trust this mysterious invitation?

**Arguments FOR Going:** ::
- They need more information about the Component
- Understanding the conspiracy is crucial
- Writer knows about their mercy (insider information)
- Black Archive could contain valuable secrets

**Arguments AGAINST:** ::
- Obvious trap potential
- "Trust no one" is classic manipulation
- Kaer Thandros is enemy territory (capital of the kingdom)
- Five days is barely enough time, and only if they ride at once

**Possible Reactions:** ::
- **Cautious:** Go, but prepare for ambush
- **Paranoid:** Ignore it, investigate Component another way
- **Trusting:** Accept at face value, go openly
- **Clever:** Send advance scout, prepare backup plan

#### JOURNEY TO KAER THANDROS

**4 Days Travel from Silverpine:**

**Day 1: Trade Roads**
- Busy highway with merchants and travelers
- Pass several noble caravans heading to capital
- Notice: Increased military presence (war preparations?)

**Day 2: Checkpoint**
- Guard checkpoint on capital approach
- **Deception DC 14 or Persuasion DC 13:** Pass as merchants/adventurers
- Guards are looking for "Unbound sympathizers" (heightened tensions)
- If asked about Raven's Keep: Rumors have spread, heroes are wanted for questioning

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**Day 3: Approaching Capital**
- First sight of Kaer Thandros (magnificent and imposing)
- Party must decide: Enter openly or find back entrance?

#### ARRIVAL IN KAER THANDROS

##### Read Aloud:
::
{{description,note
*Kaer Thandros rises before you like a crown of stone and ambition. Carved into and built upon the living rock of the Ironspine, the capital climbs in walled tiers, a city of 45,000 souls, the beating heart of the kingdom. White marble towers catch the afternoon sun. The Royal Palace dominates the highest hill, a fortress-castle that has weathered long centuries of history. But beneath its beauty lies tension. Armed guards patrol every corner. Wanted posters flutter on walls. The air tastes of smoke and suspicion.*
}}

**FIRST IMPRESSIONS:** ::

**Perception DC 13:** ::
- Military presence is HEAVY (at least double normal garrison. Partly Unbound fears, partly the standing patrols rotating through the Contested Lands)
- People speak in hushed tones, glancing over shoulders
- Wanted posters show sketches that could be the party
- Several buildings show fire damage (recent arson?)

**Insight DC 15:** ::
- City is on edge, expecting attack
- Nobility fears uprising from commoners
- Recent purge of "Unbound sympathizers" (witch hunt)
- Citizens are scared, not reassured by guards

**History DC 14:** *"Kaer Thandros has stood for many centuries, raised in 612 CR on the bones of a far older dwarven fortress. The current dynasty, House Thandris, has ruled for over six centuries, but their legitimacy has always been questioned. Some say they seized power through treachery. The destruction of House Blackwood was one of King Aldric III's most controversial acts."* ::

**NAVIGATING THE CITY:** ::

Party has until midnight to explore, prepare, and gather information.

**Random City Encounters (Roll 1d6 or choose):** ::

| d6 | Encounter |
|:--:|:---------:|
| 1 | Pickpocket Attempt |
| 2 | Noble's Carriage |
| 3 | Street Preacher |
| 4 | Unbound SPy |
| 5 | Friendly Merchant |
| 6 | City Guard Patrol |

**1. PICKPOCKET ATTEMPT** ::

##### Read Aloud:
::
{{description,note
*You feel a light touch at your belt. A young woman, maybe sixteen, tries to cut your coin purse. She's quick, but you're quicker.*
}}

**Sleight of Hand +6 vs. Passive Perception**
- Success (hers): Loses 2d10 gold before noticing
- Failure (hers): Party catches her

**If Caught:** *"Please! Don't turn me in! They hanged three 'thieves' last week, said they were Unbound spies! I'm just hungry! My family... we lost everything when they burned the Artisan Quarter!"* ::

**Intimidation DC 10:** She confesses (just a desperate thief)
**Persuasion DC 12:** She opens up about city tensions
- Nobility is paranoid about Unbound infiltrators
- Recent fires destroyed working-class districts
- Guards arrest anyone who criticizes the King
- People whisper that "the old sins are coming home"

**If Shown Mercy:** ::
- She's grateful, warns about guard patrols
- Mentions: *"If you're looking for something hidden, talk to Old Gregor at the Dusty Tome bookshop. He knows... things."*

**2. NOBLE'S CARRIAGE - CLASS CONFLICT** ::

##### Read Aloud:
::
{{description,note
*A gilded carriage barrels down the narrow street, forcing pedestrians to scatter. You dive aside as ornate wheels splash muddy water across your clothes. From within, a sneering face peers out: a young nobleman in silk and jewels, laughing at your misfortune.*
}}

**Possible Reactions:** ::

**Confront the Noble:** ::
- **Intimidation DC 16:** Noble backs down, apologizes
- **Failure:** Guards arrive, side with noble, party must flee or talk their way out

**Let It Go:** ::
- Nearby commoner thanks them: *"Smart. That's Lord Petyr Goldstone, nephew to the Duke. He's untouchable. But every day, more people remember that nobles bleed like anyone else."*

**Insight DC 14 (Watching Interaction):** ::
- Nobility act with impunity
- Common folk hate them but are too scared to act
- This inequality is exactly what Unbound recruit on

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

- Lord Shadows's message might resonate with these people

**3. STREET PREACHER - DANGEROUS SERMON** ::

##### Read Aloud:
::
{{description,note
*A wild-eyed man stands on a crate in the market square, shouting to a small crowd. Guards watch from nearby, hands on weapons.*
}}

*"They tell us the Blackwoods were traitors! But who writes history? The victors! The murderers! I say House Blackwood was destroyed because they knew the truth! They knew the, "* ::

{{description,note
*Guards move in. The crowd scatters.*
}}
**Preacher:** *"The reckoning comes! False kings will fall! The shadows remember!"*

**If Party Intervenes:** ::
- **Persuasion DC 15:** Convince guards he's just a drunk
- **Deception DC 16:** Pretend to arrest him yourselves, save him
- **Combat:** 4 City Guards (Thugs stats) - fighting brings MORE guards

**If Preacher is Saved:** *"Thank you, strangers. The truth cannot be silenced forever. If you seek answers, look beneath the Palace. The Black Archive remembers what the living forget."* ::
- He knows about the Black Archive!
- Provides alternative entrance (through old sewers)
- Warns: *"Trust no one in power. They all have blood on their hands."*

**4. UNBOUND SPY - BEING FOLLOWED** ::

##### Perception DC 16 (Passive or Active):
::
{{description,note
*You notice the same hooded figure has been following you for three streets. They're good, staying back, blending in, but you're better. When you glance their way, they duck into an alley.*
}}

**Possible Actions:** ::

**Confront Directly:** ::
- Spy flees (Acrobatics +7, Speed 40 ft)
- **Athletics DC 15** to catch them
- If caught: Unbound scout, watching party, reports to Captain Voidcaller (if still alive)

**Follow the Follower:** ::
- **Stealth DC 14:** Turn tables, track them
- Leads to Unbound safe house
- Can eavesdrop (Perception DC 13): "Lord Shadows wants them alive. They know too much to kill yet."
\column
**Ignore:** ::
- Spy continues following
- Will report party's location
- May lead to ambush later

**5. FRIENDLY MERCHANT - INFORMATION BROKER** ::

##### Read Aloud:
::
{{description,note
*"You look like travelers who appreciate quality goods AND quality information." A portly merchant with a knowing smile beckons from his colorful stall. "Alven Quickwit, purveyor of fine goods and finer gossip. What brings armed strangers to the capital during such... interesting times?"*
}}

**Persuasion DC 12 (Making Friends):** *"Ah, adventurers! Wonderful! Listen, the city's on edge. The King held a secret emergency council three days ago. Something's got the nobility terrified. Whispers about 'ancient threats' and 'the sins of our fathers.' If you're looking for adventure, or trouble, hard to tell the difference, there's plenty to find here."* ::

**If Paid 10 gp:** ::
- Royal Palace is locked down (doubled guard)
- Royal Gardens Western Gate is "mysteriously left unlocked at midnight" (he knows!)
- Black Archive is real (urban legend says it's beneath Palace)
- Warns: Several "adventurer types" disappeared recently

**6. CITY GUARD PATROL - IDENTITY CHECK** ::

##### Read Aloud:
::
{{description,note
*"Halt! State your business!" Six armed guards block your path, hands on swords. Their sergeant, a scarred veteran, looks you up and down with professional suspicion. "We don't recognize you. Papers, now. And explain why you're carrying weapons in the capital."*
}}

**Persuasion DC 13 (Legitimate Story):** *"We're registered adventurers, here for guild business."* ::
- Guards accept if story is consistent
- Ask where you're staying (need answer)
- Warn: Curfew after dark, no weapons in noble quarter

**Deception DC 15 (False Identity):** *"We're merchants from Silverpine, here for the trade fair."* ::
- Success: Guards let you pass with warning
- Failure: Guards are suspicious, may follow you

**Intimidation DC 16 (Show Strength):** *"We're heroes. We don't answer to you."* ::
- Success: Guards back off grudgingly
- Failure: They call for backup, escalates to arrest attempt

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**Bribery (20 gp):** ::
- Sergeant pockets gold: *"Welcome to Kaer Thandros. Keep your nose clean."*
- No further questions

**If Fight Breaks Out:** ::
- 6 Guards (Thugs stats) fight defensively
- Reinforcements arrive in 3 rounds (12 more guards)
- Alarm raised throughout district
- Party becomes wanted criminals

**FRAMING - CHASE:** ::
All eighteen guards is 1,800 XP raw at the x2.5 multiplier for fifteen or more creatures, so 4,500 adjusted, against a Deadly threshold of 4,400 for four 5th-level characters. The whole patrol is over Deadly by design. It is a chase, and the party is meant to lose contact rather than win.
- **Objective:** break line of sight and get off the street before the district alarm closes it. The party is in the capital under false papers and cannot afford a body count either way
- **Clock:** three rounds. Round 1 and 2 the party faces the six on the corner, 600 XP raw at six creatures, below Easy for this party. On round 3 the twelve arrive and the street is sealed at both ends
- **The run:** rooftops (Athletics DC 14), the crowd at the fish market (Stealth DC 15 with disadvantage if anyone is in armor), or the sewer grate two blocks east (Investigation DC 13 to find, Strength DC 15 to lift). Two successes gets the party clear. Failure means the next round starts with four more guards in the way
- **What the rest are doing:** the twelve are not on the corner. They are running in from the barracks gate, which is why the party has three rounds and not one. Once they arrive they cordon rather than charge, four to each street mouth, and start moving inward one round at a time
- **If they stand and fight instead:** they win the corner and lose the city. Six Thugs is not a fight that threatens them; the eighteen behind them are not, and the Watch does not stop coming. Killing guards makes the party wanted criminals with the Crown before Quest 2.2 opens, the Black Archive meeting is blown, and Arcturus's letter no longer opens any door in Kaer Thandros. Non-lethal takedowns and a clean exit cost nothing

---

#### EVENING PREPARATION (Before Midnight)

**Party has several hours. Possible activities:** ::

**Shopping:** ::
- Major city has the full standard equipment list
- Potions of Healing (50 gp), Greater Healing (150 gp)
- Scrolls available (up to 3rd level)
- Can commission +1 weapons (300-500 gp, ready tomorrow)

**Research:** ::
- Visit Dusty Tome bookshop (Old Gregor knows about Black Archive)
- Check public records (History DC 14: Find inconsistencies in Blackwood story)
- Talk to locals about the Palace layout

**Rest:** ::
- Find inn, prepare spells
- Party can take short rest
- Discuss strategy for midnight meeting

**Reconnaissance:** ::
- Scout Royal Gardens Western Gate
- **Stealth DC 13:** Observe guard patterns
- **Perception DC 15:** Notice gate is indeed "mysteriously" unguarded at certain times


#### MIDNIGHT - THE BLACK ARCHIVE

**Location:** Kaer Thandros, the Black Archive sealed beneath the Great Library (Arcturus cannot go more than 500 feet from it)

**DM Note (canon):** The world guide puts the Black Archive beneath the Silverpine Magical Academy, sealed behind three faculty keys. This campaign puts it under the Royal Palace. Either site works. If you prefer the canon address, hold the midnight meeting in Silverpine and skip the journey; nothing else in Act II depends on where the Archive sits.

##### Read Aloud:
::
{{description,note
*Midnight comes. The Royal Gardens are eerily quiet, lit only by pale moonlight. The Western Gate stands exactly as promised. Unlocked, unguarded, as if waiting for you. Beyond lies shadow and silence. Every instinct screams "trap," yet here you are, stepping into darkness because truth demands courage.*
}}

**Perception DC 14 (Entering Gardens):** ::
- Notice scuff marks suggesting others use this entrance regularly
- Faint magical aura (Detect Magic: Abjuration, someone suppressed the wards)
- Single set of fresh footprints (made within the hour)


**THE HOODED GUIDE:** ::

##### Read Aloud:
::
{{description,note
*A figure materializes from shadow, not threatening, just... there. Robed in dark gray, face hidden beneath a deep hood, they gesture silently for you to follow. Their movements are graceful, almost floating. They lead you through garden paths, past marble fountains and sleeping guards, toward a groundskeeper's shed that seems far too ordinary.*
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**Insight DC 15 (Observing Guide):** ::
- They're not moving like a living person (too smooth, no breathing sounds)
- Faint translucency if caught in moonlight
- This might be magical construct or spirit

##### If Party Speaks to Guide:
::
{{description,note
*The figure pauses, turns. A woman's voice, ancient and weary, whispers: "Save your questions for one who can answer. I am but the key. He is the archive."*
}} 

- Won't answer further questions
- Leads on regardless of party's choice

**THE DESCENT:** ::

##### Read Aloud:
::
{{description,note
*The groundskeeper's shed contains nothing but rusted tools and moldy sacks. But when your guide touches a particular stone in the floor, it sinks with a grinding sound. A section of floor swings inward, revealing stairs descending into absolute darkness. The air that rises smells of dust, parchment, and centuries.*
}}

**Stealth DC 13 (Descending Quietly):** ::
- Success: Reach bottom without alerting anyone
- Failure: Scrape against wall, echo carries

**Perception DC 14 (Counting Steps):** *"Fifty-three steps down. We're beneath the Palace foundations now, in bedrock that predates the current dynasty. These passages are older than the kingdom itself."* ::

**THE BLACK ARCHIVE:** ::

##### Read Aloud:
::
{{description,note
*The passage opens into a vast chamber that defies possibility. You stand in a library that couldn't exist: ceiling soaring into darkness beyond sight, shelves stretching in impossible directions, thousands upon thousands of books that shift and whisper when you're not looking directly at them. The air shimmers with preservation spells, layer upon layer of enchantment holding back time itself.*
}}
 ::
{{description,note
*In the chamber's center floats a figure, a man, transparent as morning mist, dressed in robes that haven't been worn in living memory. His eyes glow with spectral light, and his presence fills the room with weight, gravitas, and sorrow. When he speaks, his voice echoes from everywhere and nowhere.*
}}
\column
**NPC REVEAL: HIGH MAGE ARCTURUS**

**Appearance:** ::
- Ghostly figure, translucent but detailed
- Tall, gaunt, with sharp intelligent features
- Robes three centuries out of fashion (scholar's insignia)
- Eyes that have seen empires rise and fall
- Age: 347 (died at 89, a ghost for 258 years)

**Personality:** ::
- Weary guardian of forbidden truth
- Intellectually brilliant, emotionally tired
- Judges heroes not by words but by past actions
- Neutral good: wants to prevent catastrophe
- Deeply sad about humanity's cyclical mistakes



**ARCTURUS'S OPENING:** ::

{{description,note
*"So. You came. Interesting. Most would have dismissed my invitation as madness or trap. But you, heroes of Silverpine, you've shown a frustrating tendency toward truth-seeking. That will either save the world or doom it."* ::

*(He drifts closer, studying you with ancient eyes)*

*"I am Arcturus, High Mage of Thaldros, keeper of the Order of the Unveiled Truth. I died..."* *(He pauses, translucent brow furrowing)* 
}}
{{description,note
*"...a thousand years ago? No, that's not right. Two hundred and fifty? The centuries blur together when you're dead. Time becomes... unreliable. I served three kings as High Mage of Thaldros, and then I died in my bed with a book on my chest. I bound what was left of me to this archive so that the knowledge the Worldrend nearly erased would not be lost a second time. Since then, I have watched kingdoms rise, corrupt, and collapse on this very spot. I have seen history rewritten by victors, truth buried beneath lies, and the same mistakes repeated. I am very, very tired."* 
}}

**DM Note:** Arcturus frequently confuses timelines after 258 years as a ghost. He sometimes says "three thousand years" or "centuries" interchangeably. This is intentional character flavor, his grasp on linear time has eroded.

**If Party Asks Why They're Here:** ::

*"Because you did something unprecedented. You showed mercy to your enemies. You could have slaughtered the cultists at Thornwood Shrine, executed Garrett Stone, left Brother Malachi to die. But you didn't. You sought to understand. That... that is rare. That gives me hope you might actually listen to an inconvenient truth."* ::

**Insight DC 14:** ::
- He's been watching the party since Quest 1.1
- He orchestrated the invitation and guide
- He's desperate: this is his last chance to prevent Second Worldrend
- He genuinely doesn't know if heroes will help or hinder

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**THE REVELATION - FULL TRUTH:** ::
{{description,note
**Arcturus gestures, and the archive responds. Books fly from shelves, pages turning themselves. Images appear in the air. Historical scenes playing out like memory:** ::
}}
 ::
{{description,note
*"Let me tell you a story. Long before the Worldrend, in the Age of Myth, the Primordials, beings of elemental chaos who predated the gods themselves, forged a weapon: the World-Splitter. They shaped continents with it. Raised mountains. Birthed oceans. And then they turned it on the gods. The war that followed nearly ended everything. Both sides withdrew, exhausted, and the weapon was hidden away, too dangerous to use and too strong to destroy.*
}}
 ::
{{description,note
*Twelve hundred years ago, a circle of seven mages found it. They meant to save the world, not break it. What they unleashed instead was the Worldrend: three days that tore one continent into two and killed millions. The weapon survived those three days, but it broke. Five Components, each carrying a fraction of its power. The survivors who understood what had happened swore the pieces would never be reunited, and entrusted them to noble houses and institutions to keep apart. Each swore the same oaths: NEVER reunite the components. NEVER use them. NEVER speak of them."* 

**Images shift: Seven families kneeling in the ash of the Worldrend, swearing oaths:** ::
}}
 ::
{{description,note
*"For twelve centuries, these families kept faith. The Blackwoods held the First Component here, beneath their fortress at Raven's Keep. The Goldshores held the Second beneath Kaer Thandros. The Deepwaters held the Third in oceanic vaults. Four other families held knowledge, insurance, backup measures.*

*But humanity has short memory. The oaths weakened across generations. Families intermarried, scattered, forgot why they guarded dusty vaults. House Blackwood was branded traitors over a century and a half ago, falsely accused of attempting to use the World-Splitter. But there were survivors who hid in secret. Until forty-three years ago, when the Second Purge eliminated them."* 

**Images darken: A young prince discovering a glowing artifact:** ::
}}
 ::
{{description,note
*"King Aldric III had a problem. His eldest son (Prince Aldric, older brother to the current king) was ambitious, brilliant, and utterly amoral. Prince Aldric discovered the Goldshore Keeper vaults beneath this very palace. Found the Second Component. Understood its power.*

*He tried to sell it to dragon cults. Promised to wake Dragon Infernalix in exchange for gold, power, alliance. The Goldshore Keepers (the secret branch who guarded the Component) discovered his treachery, confronted him. Prince Aldric murdered them all: every last member of the Keeper bloodline, down to the children. Made it look like plague. Stole the Component. The main House Goldshore survived, never knowing their cousins' true purpose."* 
}}

**Insight DC 13:** ::
- This matches what Cassiel claimed at Raven's Keep
- The conspiracy theory appears to be TRUE
- Current nobility are covering up royal murder

**History DC 15:** ::
- The Goldshore Keeper branch DID disappear mysteriously 43 years ago
- Official story was "plague"
- Now revealed as massacre

{{description,note
*"King Aldric III faced a choice: Execute his own son for genocide and dragon-cult conspiracy, or... find a scapegoat. He chose cowardice over justice. The hidden Blackwood survivors, oldest of the guardian families, were targeted. They were hunted down, framed anew, burned alive where they hid. Every member executed. All except one."*

**Image: A terrified 12-year-old boy fleeing through flames:** 
}}
:
{{description,note
*"Corvus Blackwood, age twelve, escaped. Watched his parents die. Heard them scream their innocence as they burned. Spent forty-three years in exile, planning, gathering followers, seeking proof. And then he learned about the Components. Understood that only a Blackwood could open the vault at Raven's Keep. Realized he could prove his family's innocence by demonstrating they were guardians, not thieves.*

*But forty-three years of pain twisted his righteous cause into dangerous obsession. He doesn't just want vindication: he wants revenge. He'll expose the truth by assembling the World-Splitter, proving only guardian bloodlines can command it. And then? Then he'll give the corrupt kingdoms a choice: confess their crimes, or he triggers the Second Worldrend and destroys everyone."* 
}}

**PARTY QUESTIONS (Arcturus will answer):** ::

**"Where is Prince Aldric now?"** ::
:
*"Dead. King Aldric III quietly executed him in secret, twenty-three years ago. Made it look like hunting accident. The secret died with him, or so the King thought. But I saw. I remember. And now Lord Shadows knows too."* 

**"What do the Components do individually?"** ::
:
*"The First grants dominion over shadows. Control of darkness, summoning shadow creatures, seeing through any shadow anywhere. Dangerous, yes, but not world-ending. The Second, hidden in the Keeper vaults near where Dragon Infernalix sleeps beneath our feet, grants dominion over fire and awakening. Can command dragons, ignite volcanoes, wake ancient things that sleep. The Third, lost beneath the ocean, grants dominion over the void between things: the deep, distance, and the places where reality thins. Separated, they're weapons of war. United, they can shatter continents."*

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**Arcana DC 16:** ::
- Each Component is artifact-level powerful
- Combining them requires specific ritual (he doesn't know details)
- Once united, Components can't be easily separated again

**"Does King Aldric IV know the truth?"** ::
:
*"No. His father kept the secret. Aldric IV believes the official story: that Blackwoods were traitors. He's a decent man ruling from ignorance. When the truth emerges, it will destroy his legitimacy. The nobility knows this. They'll kill anyone who threatens to expose it. Including you."*

**"Can we stop Lord Shadows without violence?"** ::
:
*"Perhaps. Corvus Blackwood is driven by pain, not evil. If you could offer him justice, real acknowledgment of his family's innocence, punishment for those who destroyed them, restoration of the Blackwood name. He might stand down. But who can offer that? The King doesn't know the truth. The nobility won't confess. The only witnesses are dead... except me."* 

**Insight DC 17:** ::
- Arcturus is suggesting HE could testify
- But he's bound to this archive (can't leave)
- There might be a way to free him
- That's not the current mission though

**"What should we do?"** ::
:
*"That's your choice. I can only show you truth. I cannot make your decisions. But know this: The Unbound plan to wake Dragon Infernalix within seven days. They've recruited fire cultists who can survive dragonfire. They'll take the Second Component by force. Once Lord Shadows has two Components, finding the third becomes his obsession. The odds of Second Worldrend increase exponentially."*


**GIFTS FROM ARCTURUS:** ::
:
*"I cannot fight beside you. But I can arm you with knowledge and tools. Take these."*
**He gestures, and items appear on a pedestal:** ::

1. **Amulet of Proof Against Detection and Location** (SRD 5.1)
   *"The Unbound can scry. This will hide you from their watchers. Wear it always."*

2. **Scroll of Legend Lore**
   *"Use this to understand what you find. The Components have histories. Learn them."*

3. **Map of Undercity**
   *"Dragon Infernalix sleeps in ancient Pre-Worldrend ruins beneath this palace. These passages were built before the Worldrend. I have read every survey ever made of them. This map shows the way."*

4. **Letter of Introduction** (to Professor Miranda Questseeker)
   *"Miranda teaches at the Silverpine Magical Academy. She's brilliant, curious, and discretely opposed to current power structures. She'll help you understand the Components' mechanics. Tell her Arcturus sent you. She'll know what that means."*

5. **Blackwood Signet Ring** (if party has First Component)
   *"This belonged to Lord Aldric Blackwood. It came off his hand at the block, and it has not been in that family since. It bears his blood, literally. The Component vaults respond to Blackwood bloodline. This ring can fool the wards. Use it to enter places forbidden to others."*

**ARCTURUS'S WARNING:** ::
:
{{description,note 
*"One final thing. The dragon beneath us is ANCIENT. He predates the current kingdoms by two millennia. Waking Infernalix would be catastrophic, even if you stopped the Unbound, the dragon himself could level this city in minutes. Your goal is NOT to fight the dragon. Your goal is to reach the Component without waking him. Stealth, not strength. Cleverness, not courage."*
}}
:
{{description,note
**He drifts closer, voice dropping:**

*"And when you face Corvus Blackwood again, for you will, remember: he's a victim seeking justice. His methods are wrong, his pain is real. You can kill him and perpetuate the cycle of violence and deception. Or you can find a third path. I've watched humanity for two and a half centuries. We always choose violence. I'd like to be surprised. Just once."* 
}}

**FINAL CHOICE - What Do You Believe?**

*"So. You know the truth now. House Blackwood was innocent. The kingdoms are built on lies and murder. Lord Shadows has legitimate grievances. The Components are as much ancient responsibility as ancient weapon. What will you do with this knowledge?"* ::
**Party must decide:** ::

**Option 1 - Stop Lord Shadows by Any Means:** ::
- Prevent Second Worldrend
- Protect the corrupt system
- Kill Corvus if necessary
- Truth remains buried

**Option 2 - Help Lord Shadows Expose Truth:** ::
- Support his vindication attempt
- Risk Second Worldrend
- Destabilize current kingdoms
- Justice for Blackwood family

**Option 3 - Find Middle Path (Difficult):** ::
- Stop Component assembly
- Help expose truth non-violently
- Seek justice without catastrophe
- Requires creativity and diplomacy

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**Arcturus's Response to Each:** ::

**If Option 1:** *"Pragmatic. Cynical. Probably wise. The world survives on necessary evils. I hope you can live with that choice."* ::

**If Option 2:** *"Idealistic. Dangerous. Possibly suicidal. I admire your principles. I hope they don't doom us all."* ::

**If Option 3:** *"Ambitious. Difficult. Perhaps impossible. But the only path that doesn't end in either catastrophe or continued injustice. I'll help however I can."* ::

**QUEST COMPLETE:** ::

**Knowledge Gained:** ::
- Full World-Splitter history (Pre-Worldrend origins)
- House Blackwood's innocence CONFIRMED
- Prince Aldric's betrayal and murder of Goldshores
- King Aldric III's cover-up
- Current King Aldric IV is ignorant of truth
- Dragon Infernalix sleeps beneath Royal Palace
- Unbound plan to wake dragon within 7 days
- Second Component location: In Keeper vaults, near dragon's lair
- Third Component location: Unknown (underwater, Deepwater family)
- Fourth Component: Hidden in plain sight, the Stone Crown is embedded in the King's ceremonial helm, worn at royal functions.
- Fifth Component: The Storm Eye remains with the Aethorian Harmony across the sea, held by their Guardians.

**Items Gained:** ::
- Amulet of Proof Against Detection and Location
- Scroll of Legend Lore
- Map of Undercity/Dragon Lair
- Letter of Introduction to Professor Miranda
- Blackwood Signet Ring (if applicable)

**Moral Complexity Increased:** ::
- Villain's cause is just
- Heroes might be protecting corrupt system
- No easy "good vs evil" answer
- Truth vs. stability dilemma

**Time Pressure Activated:** ::
- 7 days until Unbound assault on dragon
- Must decide: Prepare, seek allies, or act immediately

**XP:** 2,500 XP (major story reveal) ::

**DEPARTURE FROM BLACK ARCHIVE:** ::
:
{{description,note
*"Go now. Dawn approaches, and palace guards change shift. Use the passage I showed you. And heroes?"* ::
*(Arcturus's form flickers, as if maintaining physical presence costs him)*
}}
 ::
{{description,note
*"The truth is a weapon. Use it carefully. Justice and vengeance look very similar until you see the aftermath. Choose wisely which one you serve."* 
}}

**Arcturus's Final Warning:** ::
::
{{description,note
*"One more thing troubles me. My ability to sense the Components has faded with time, but... the Stone Crown's presence in the palace feels... wrong. Muted. As if it's no longer there, or has been shielded. I cannot say for certain. But if Lord Shadows has already taken it... he's further along than we feared."*
}}

**DM Note (what Arcturus is feeling):** At a table running only Shattered Oaths this is straight foreshadowing of the palace theft, and the Crown is still in the helm. In *Blood & Coin*, Elara Corvus carries a shard broken off the Stone Crown, so a GM who has run both books can point this line at the missing piece instead of at a theft: what Arcturus reads as muted is a Component that is no longer whole. That is a cross-book option, not a fact of this campaign. The two books are separate continuities by default. ::

##### Read Aloud:
:
{{description,note
*The spectral mage fades into the books, becoming one with the archive itself. Your guide reappears, gestures toward a different staircase. As you climb toward daylight, you carry knowledge you cannot give back. The world seemed simpler three hours ago. Now you know: Sometimes heroes protect villains, and sometimes villains seek heroism. The line between the two is written in blood and lies.*
}}

### Quest 2.2: Counsel of Allies (Level 6)

**Hook:** Arcturus's warning is clear: The Unbound will assault Dragon Infernalix's lair within 7 days. Fighting an ancient dragon is suicide. Fighting the Unbound AND an ancient dragon is guaranteed death. Heroes need allies, information, and preparation.

**Time Pressure:** 7 days total (1 day already used in Quest 2.1)  
**Remaining:** 6 days to prepare  
**Strategy:** Local allies cost 1 day. Distant allies cost their listed travel time in both directions, so only a teleportation circle brings Silverpine or the Silverwood inside the clock.

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

#### PLANNING PHASE - WHO TO RECRUIT?

Party must choose wisely. They can't recruit everyone.

##### Read Aloud:
::
{{description,note
*Dawn breaks over Kaer Thandros. You sit in your inn room, Arcturus's gifts spread before you: a map of ancient tunnels, a letter of introduction, an amulet that hums with protective magic. Outside, the city wakes to business as usual, unaware that beneath their feet, an ancient dragon sleeps, and a fanatic cult plans to wake it. You have six days. Choose your allies carefully.*
}}

**Available Allies (5 Options):** ::
1. **Professor Miranda Questseeker** (Silverpine Magical Academy - 1 day by teleport, 4 days by road)
2. **Master Hunter Kael Dragonsbane** (Silverpine, cabin north of town - 1 day by teleport, 4 days by road)
3. **Captain Thalia Lightbringer** (Kaer Thandros - Local, immediate)
4. **Sage Cornelius the Elder** (Kaer Thandros - Local, immediate)
5. **Archdruid Silvaris Oakenheart** (Silverwood - 2 days travel)

**Recommended Strategy:** ::
- Recruit 2-3 allies maximum (time constraints)
- Balance combat power, magic support, and knowledge
- Local allies (Thalia, Cornelius) are fastest
- Distant allies (Miranda, Kael, Silvaris) offer unique advantages
- Miranda and Kael are both in Silverpine. One teleportation trip recruits both for the same two days, which is the only way the clock affords two distant allies

### Ally Option A: Professor Miranda Questseeker

**Location:** Silverpine Magical Academy, Silverpine  
**Travel:** 1 day by teleportation circle, 4 days by road  
**Specialty:** Ancient artifacts, Primordial magic theory, Component mechanics  
**Personality:** Enthusiastic, brilliant, slightly chaotic academic  

**FINDING TELEPORTATION:** ::

Party needs access to teleportation circle. Options:

**The Great Library of Kaer Thandros:** ::
- The Library keeps the capital's teleportation circle. Ask for **Keeper Ondrel Vaskin**, who holds the circle
- Cost: 500 gp for two-way portal
- **Persuasion DC 14:** Reduce to 300 gp (academic emergency)
- Letter from Arcturus impresses Vaskin: *"By the Veil... Arcturus lives? Or... doesn't live? He kept a carrel on the third gallery. This is unprecedented!"*
\column
**Alternative - Travel by Road:** ::
- Cost: 50 gp per person (mounts and provisions)
- Time: 4 days each direction (8 days total - TOO LONG)
- Not recommended unless party has unlimited time

**ARRIVAL AT SILVERPINE:** ::

##### Read Aloud:
::
{{description,note
*The teleportation circle deposits you in Silverpine, and after the capital the change is jarring. No wanted posters. No doubled watch. Silver birch and worked stone, streets that smell of ink and river water. The Magical Academy dominates the eastern quarter, a sprawl of towers, lecture halls and warded vaults raised in the centuries after the Worldrend, where the brightest minds in Thaldros study mysteries mortal and arcane.*
}}

**Perception DC 13:** ::
- City is calm (Silverpine has heard about the capital but not felt it)
- Students everywhere (young, energetic, idealistic)
- Notice experimental magic accidents (harmless but colorful)

**MEETING PROFESSOR MIRANDA:** ::

**Investigation DC 10 (Finding Her):** ::
- Ask any student: *"Professor Questseeker? Oh, she's probably in the Forbidden Stacks. Again. For the third time this week. They keep telling her those are restricted, but..."*

##### Read Aloud:
::
{{description,note
*You find her exactly where predicted: The Forbidden Stacks, a section of the library sealed by three separate magical locks. She's somehow bypassed all of them and is currently balanced on a stepladder, pulling books from a shelf while muttering calculations to herself. She's younger than you expected (maybe thirty-five) with wild auburn hair tied back with what appears to be a quill, spectacles perched crookedly on her nose, and ink stains on every finger.*
}}


**Miranda's First Words (Without Looking):** ::

{{description,note
*"If you're campus security, I have permission. If you're not campus security, tell them I have permission. Either way, I'm busy discovering whether Pre-Worldrend artificers understood quantum magical matrices, which is VASTLY more important than arbitrary rules about 'forbidden' knowledge..."* 
}}

**When She Finally Looks:** ::

{{description,note
*"Oh. You're not security. You're... armed. Heavily armed. In an academic library. That's either wonderfully bold or spectacularly stupid. I'm Professor Miranda Questseeker, Department of Ancient Mysteries and Probably-Shouldn't-Touch-This. You're clearly here about something dangerous. Tell me it's something dangerous. I haven't had proper excitement since that lich incident last year!"* 
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**PERSONALITY NOTES:** ::

**Miranda is:** ::
- Brilliant but disorganized
- Enthusiastic about dangerous topics
- Irreverent toward authority
- Genuinely kind beneath the chaos
- Talks fast when excited (which is always)

**DIALOGUE OPTIONS:** ::

**Present Arcturus's Letter:** ::
::
{{description,note
*"ARCTURUS? The King's own ghost? He has not left that library in two and a half centuries. Scholars queue for an audience. Aldric IV consults him on matters of history."* She stops. *"He sent for YOU? He does not send for anyone."* 

*(Reads letter, eyes widening with each line)*
}}
{{description,note
*"World-Splitter Components... Dragon Infernalix... Second Worldrend... Oh, this is AMAZING. I mean, terrible, obviously, but academically FASCINATING! You need me to help prevent apocalypse? OF COURSE I'll help! When do we leave? Can I bring books? Please say I can bring books."* 
}}

**If Not Showing Letter (Persuasion DC 14):** 
{{description,note
*"Ancient artifacts? Primordial weapons? DRAGON heist? You had me at 'ancient.' I'll help. But in exchange, I need detailed documentation. Sketches, rubbings, magical resonance readings, the WORKS. Academic paper on this will make my career!"* 
}}

**WHAT MIRANDA OFFERS:** ::

**Immediate Analysis:** ::
If party has First Component, she examines it:
:
{{description,note
*"Oh my gods, this is REAL. Look at these rune patterns, Pre-Worldrend syntax, but the underlying matrix suggests Primordial craftsmanship. No wonder it's indestructible. The gods didn't MAKE it, they STOLE it from beings that predate divine existence. This thing is OLDER than theology!"* 
}}

**Arcana DC 16 (Understanding Her):** ::
- She's correct about Component origins
- Primordials crafted weapons beyond divine comprehension
- Components can't be destroyed by mortal or divine magic
- Only Primordials themselves could unmake them (and they withdrew from the world an age ago)

**Dragon-Warding Preparations:** ::
::
{{description,note
*"All right, dragon heist. Let's be scientific about this. Dragons have three primary defenses: frightful presence, breath weapon, and physical might. I can craft amulets to help with the first two. Give me eight hours and 1,500 gold worth of components, and find me the dragonscale, because I cannot conjure that."* 
}}
**If Party Pays (1,000 gp):** ::
- Creates 4 **Dragon-Warding Amulets**
- Each grants: advantage on saves against a dragon's Frightful Presence, and heightened awareness of dragons nearby. Single use: one amulet absorbs one breath weapon completely and is destroyed doing it
- Duration: 24 hours after activation

**Magical Support:** ::
::
{{description,note
*"I'm a wizard, specialized in abjuration and divination. Not great in direct combat, but I can shield us, detect magical traps, and identify what we find. Plus, I've read EXTENSIVELY about dragons. Academic knowledge counts, right?"* 
}}

**Stat Reference:** Use Mage stats (SRD) with +7 Arcana, +6 History, +5 Investigation or War Mage of Thandros (Tirvandor Field Guide) as 5th level spellcaster.

**Bonus Gift:** ::
::
{{description,note
*"Oh! And take these."* *(Produces three vials)* *"Potions of Fire Resistance. Made them last semester for a practical exam. Passed with honors, obviously. They'll last one hour each."* 
}}

**MIRANDA'S COST:** ::
::
{{description,note
*"I'll help for free. This is too important. But professionally? I need documentation. Sketches of the Components, rubbings of runes, magical resonance data. This could revolutionize our understanding of Pre-Worldrend artifice. Academic immortality! Also, if we survive, I'm writing a book about this. You'll all be famous. Or infamous. Depending on the ending."* 
}}

**Party Must Promise:** ::
- Document findings (Miranda takes notes throughout adventure)
- Allow her to publish (after immediate crisis)
- Don't censor uncomfortable truths

**DEPARTURE:** ::

*"Let me grab my travel bag. And these books. And this artifact detector. And maybe this emergency teleportation stone. Oh, and snacks! Academic fieldwork is always better with snacks!"* ::
---

**MIRANDA RECRUITED:** ::
- **Time Spent:** 2 days by teleportation circle (1 out, 1 back), or 8 days by road. Kael is in the same city; recruiting both on one trip costs no extra days
- **Cost:** 1,000 gp (amulet components)
- **Benefits:** Dragon-Warding Amulets (4x), Potions of Fire Resistance (3x), Wizard support (CR 9), Artifact expertise
- **Drawback:** Talks constantly, may get distracted by cool magic

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

### Ally Option B: Master Hunter Kael Dragonsbane

**Location:** Silverpine, a cabin north of town (4 days travel from Kaer Thandros)  
**Travel:** 4 days each direction by road, or 1 day each way by teleportation circle  
**Specialty:** Dragon hunting, tracking, tactical combat  
**Personality:** Gruff, professional, haunted by past

**TRAVEL TO SILVERPINE:** ::

Party can ride (4 days) or teleport (if the Library's circle connects).

##### Read Aloud (Arrival):
::
{{description,note
*Silverpine feels different now. Last time you were here, you were unknown adventurers investigating disappearances. Now you're heroes who exposed a cult conspiracy. People recognize you. Elder Thom waves from his porch. Tilda calls from The Broken Wheel Inn. Captain Swiftwind nods respectfully. This is what it means to have made a difference, people remember.*
}}

**FINDING KAEL:** ::

**Investigation DC 10:** ::
- Ask locals: *"Kael Dragonsbane? Aye, he's here. Moved to town six months ago. Keeps to himself mostly. Lives in that cabin north of town, past the old mill. Brings in game to sell, drinks alone at the Wheel. Polite enough, but... distant. Haunted, maybe."*

**Journey to Cabin:** ::

##### Read Aloud:
::
{{description,note
*The cabin is small, well-maintained, isolated. Trophies hang on the exterior wall: massive scales, claws, a horn the size of your arm. Evidence of past kills. But no pride in the display. These are warnings, not boasts. A weathered man sits on the porch, methodically sharpening a longsword with a dragon-fang hilt. A bow of pale dragonbone leans against the wall beside him. He looks up as you approach, and his one eye assesses you with professional calculation.*
}}

**MEETING KAEL:** ::

**Appearance:** ::
- Human male, sixty-four
- Dark leather eye patch with brass fittings over a missing left eye, lost to dragon acid
- Weathered and scarred, burn on left arm, muscular, practical clothing
- Dragonpiercer at his hip, the dragonbone bow across his back, both always within reach
- The one eye he has left is steel-gray and misses nothing
\column
**Kael's Greeting (Neutral):** ::
::
{{description,note
*"You're the heroes who stopped the Unbound cult. Heard about that. Good work. If you're here for a social call, I'm not much for conversation. If you're here because something needs killing, I'm listening."* 
}}

**DIALOGUE OPTIONS:** ::

**Explain the Mission Directly (Persuasion DC 13):** *"We need to steal an artifact from Dragon Infernalix's lair beneath Kaer Thandros. Preferably without waking the dragon."* ::

**Kael's Response:** ::
::
{{description,note
*(Long silence. Then a bitter laugh.)* *"Infernalix. Of course. Ancient red, older than kingdoms. Sleeping beneath the capital since before you were born. People forget how dangerous forgotten things can be. Fourteen dragons have tried to kill me. I killed eight of them, and never once alone. An ANCIENT red? That's suicide."* 

*(Pause)*

*"I'll do it. For a share of the hoard and answers to one question: Why?"* 
}}

**EXPLAINING WHY:** ::

Party must convince Kael this is worth risking death.

**Persuasion DC 14 (Threat to World):** *"If we don't stop the Unbound, they'll unite the World-Splitter Components and trigger the Second Worldrend. Millions will die."* ::

**Kael's Response:** ::
::
{{description,note
*"So we're preventing apocalypse. That's... adequate motivation. All right. But I want my share of the hoard. Not greed, practicality. Dragon hunting is expensive. Gear breaks, potions cost, resurrection magic doesn't come cheap. I've died twice fighting dragons. Got better, obviously, but it hurt."* ::
}}

**Intimidation DC 16 (Demanding Help):** *"You're Kael Dragonsbane. Prove you earned that name."* ::

**Kael's Response:** ::
::
{{description,note
*(Stands, towering over you, hand on his sword hilt)* *"I earned this name in blood and fire. I watched a dragon burn my family before I turned twelve. Spent fifty years hunting them. Killed eight. Lost friends to every one. Don't EVER question what I've earned."* 

*(Sits back down)*

*"But you're right. If there's a dragon threatening people, I'll help. That's what I do."* ::
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**KAEL'S STORY (If Asked):** ::

**Persuasion DC 15 (Personal Question):** ::
::
{{description,note
*"My village. Thornwatch, up north. Blue dragon called Azurewrath decided our sheep were his sheep. Villagers complained. Dragon came back, burned everything. Killed my parents, my sister, forty-three others. I survived because I was out hunting. I came back over the hills just in time to watch the flames take everything and everyone I loved, close enough to see it, too far to do anything but scream."* 
}}

*(Long pause)*

{{description,note
*"I swore I'd kill every dragon I could find. Spent years training, learning, tracking. Killed my first at twenty-three. Lost two fingers and nearly bled out, but I got her. Seven more since. Lost a friend on the second. Good man, died so I could land the killing blow. I stopped counting the ones that got away."* 
}}
{{description,note
*(His eyes meet your eyes)*
}}
{{description,note
*"Dragons are apex predators. Ancient, powerful, cunning. They've forgotten humans are dangerous too. I'm here to remind them. Infernalix has slept long enough. If he wakes, someone needs to know how to kill him. That someone is me."* 
}}

**Insight DC 14:** ::
- He's driven by vengeance but calls it justice
- He's tired of hunting but can't stop
- Part of him WANTS to die fighting dragons (death wish)
- But he won't waste his death. It must MEAN something

**WHAT KAEL OFFERS:** ::

**Tactical Knowledge:** ::
::
{{description,note
*"Reds are the most dangerous chromatic dragons. Fire breath that melts stone, physical might that crushes armor, frightful presence that breaks minds. Weaknesses: Pride (they monologue), greed (distracted by treasure), and arrogance (underestimate humans)."* 
}}

**Combat Support:** ::
::
{{description,note
*"I fight with Dragonpiercer and the bow, and with tactical planning. I won't charge a dragon head-on. That's suicide. But I can cover your escape, draw its attention if needed, and I know where to hit to hurt them most: Wings, eyes, throat. If the dragon wakes, I'll buy you time to run."* 
}}

**Stat Reference:** Use Master Hunter Kael Dragonsbane (Tirvandor GM Guide, CR 13) or, for a lighter chassis, Veteran (SRD, CR 3) with +8 Athletics, +6 Survival, +6 Perception. Add Dragon Slayer feature: +2d6 damage to dragons.

**Special Equipment:** ::
::
{{description,note
*"I'll bring my dragon-hunting gear. Dragonpiercer, the dragonbone bow, fire-resistance potion, healing potions, and these."* 

*(Produces six black arrows)*

*"Dragon-slaying arrows. Blessed by a cleric, forged from dragonbone, enchanted with bane magic. 2d6 extra damage per hit to dragons specifically. Use them wisely."* 
}}

**KAEL'S COST:** ::
::
{{description,note
*"Equal share of the hoard. Not negotiable. I don't need wealth. I need resources to keep hunting. Every gold piece goes toward gear, potions, informants. This is my life's work. Either pay me fairly or find another dragon hunter."* 
}}
**Persuasion DC 16 (Negotiate Lower):** ::
{{description,note
*"All right. Half share. But if I die saving your lives, that share goes to the orphanage in Thornwatch. They take in kids whose families were killed by monsters. Make sure they get it."* 
}}

**DEPARTURE:** ::

{{description,note
*(Kael packs efficiently: no wasted space, everything has purpose)*

*"One rule: If the dragon wakes, RUN. Don't be heroes. Don't think you can fight an ancient red and win. If I say run, you run. I'll cover you. That's the deal. Understand?"* 
}}

**KAEL RECRUITED:** ::
- **Time Spent:** 8 days by road (4 each way), or 2 days if both legs use a teleportation circle. Miranda is at the Academy in the same city; recruiting both on one trip costs no extra days
- **Cost:** Equal share of dragon hoard (or half with negotiation)
- **Benefits:** Dragon Slaying Arrows (6x), Expert tactical advice, Master Hunter combat support (CR 13 NPC), Fire resistance potion, Willing sacrifice (will die to save party if needed)
- **Drawback:** Haunted, pessimistic, has death wish


### Ally Option C: Captain Thalia Lightbringer

**Location:** Kaer Thandros, Temple District (immediate/local)  
**Travel:** None (already in capital)  
**Specialty:** Leadership, holy magic, military tactics, undead combat  
**Personality:** Duty-bound, honorable, pragmatic paladin  

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**THE TEMPLE DISTRICT:** ::

##### Read Aloud:
::
{{description,note
*The Temple District rises in terraced marble, a holy quarter where the faithful come to worship, the sick come to heal, and the just come to find purpose. The Grand Cathedral of Aethor dominates the skyline, its crystal spire catching sunlight like a beacon. Around it, smaller temples honor other gods: Gorath the Forgemaster, Sylvara the Wild, even dark shrines to Mordain, god of the dead. Here, at least, all faiths find acknowledgment.*
}}

**Investigation DC 10 (Finding Thalia):** ::
- Ask temple guards: *"Captain Lightbringer? Training yard, east wing. Always is at dawn. Woman never rests."*

**MEETING THALIA:** ::

##### Read Aloud:
::
{{description,note
*The training yard echoes with the clash of steel on steel. A dozen paladins drill in formation, their movements precise, their devotion absolute. At their center stands a woman in gleaming plate armor, silver and white, calling out corrections with the voice of someone who expects perfection because she demands it of herself first.*

*"Again! Shield high, Markus, dragon breath comes from ABOVE! Sera, your footwork is sloppy! Tired is not an excuse! The enemy doesn't care if you're tired!"* 

*She's forty-two, scars on her face and hands telling stories of battles won. A holy sword hangs at her hip, catching light even in shade: Dawnbreaker. Her left forearm is a blessed prosthetic, dwarven-forged and chaplain-enchanted, and she uses it as easily as flesh. When she notices you approaching, she calls a halt to the drill and approaches with the economical movements of a career warrior.*
}}

**Thalia's Greeting (Direct, Professional):** ::
::
{{description,note
*"You're the heroes from Silverpine. I've heard reports. Stopped a cult, exposed an Unbound operation, survived Raven's Keep. Impressive. I'm Captain Thalia Lightbringer, Champion of the Iron Council, sworn to Aethor. If you're here for blessings, the clerics are inside. If you're here for soldiers, you've found the right person. Speak plainly, what do you need?"* 
}}

**PERSONALITY NOTES:** ::

**Thalia is:** ::
- Direct, no-nonsense military professional
- Deeply honorable (lawful good, but not stupid)
- Pragmatic, follows rules but understands context
- Respects competence over rank
- Tired of political corruption but loyal to her oath

**DIALOGUE OPTIONS:** ::

**Explain the Mission (Honest, Direct - Persuasion DC 12):** *"We need to infiltrate Dragon Infernalix's lair beneath the Royal Palace and retrieve an ancient artifact before the Unbound cult does. We need military support."* ::

**Thalia's Response:** ::
::
{{description,note
*"Dragon beneath the palace. Of course there is. I've served twenty years in this city and I'm STILL finding surprises. Let me be clear: I can't authorize an assault on royal property without approval from the Crown. BUT. If a dangerous cult is planning an attack on Crown holdings, then as an officer of the Iron Council, I'm duty-bound to prevent it."*

*(Leans in, voice lower)*

*"Tell me you're stopping the cult. Tell me you're not looting royal treasure. Tell me this is about preventing catastrophe, not personal gain. If you can say that honestly, I'll provide support."* 
}}
**Insight DC 13:** ::
- She's LOOKING for an excuse to help
- She knows the palace harbors secrets
- She doesn't trust the nobility but respects law
- She wants to believe heroes exist

**If Party is Honest:** ::
:
*"Good. I respect honesty. I'll provide four knights from my company, veterans, all of them. They'll follow your lead in combat. BUT. Any treasure you find belongs to the Crown. That's non-negotiable. We're servants of justice, not thieves. Agree to those terms?"* 


**Negotiate Terms (Persuasion DC 14):** ::
::
{{description,note
*(The party pushes back on the treasure clause)*

*"The artifact we're retrieving isn't treasure. It's a weapon that could destroy the world. We need to secure it, not give it to the Crown."* 
}}

**Thalia's Response:** ::
{{description,note
*(Long pause. Studies you carefully)*

*"The Component. You're talking about the World-Splitter Components, aren't you? I thought those were myths. You're saying they're REAL? And one is beneath the palace?"* 

*(Sits heavily on training bench)*

*"Gods above. All right. New terms. The Component, you keep, I trust you more than I trust current nobility. But any gold, gems, mundane treasure. That stays with the Crown. My knights need to be able to say we weren't looting. Acceptable?"*
}}

**Intimidation DC 16 (Demanding Support):** 
:
*"The fate of the world is at stake. Help us or get out of our way."* 

**Thalia's Response:** ::
::
{{description,note
*(Hand goes to sword hilt. Other paladins notice, hands moving to weapons)*
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

{{description,note
*"I've fought demons, undead, and cultists. I'm not intimidated by adventurers with an attitude. If you want my help, ask RESPECTFULLY. If you want a fight, you'll get one. Choose wisely."* 
}}

**If Party backs down (Persuasion DC 13):** ::
:
*"Better. Anger I understand, desperation makes people rude. But threaten me again and we're done. Now. Explain the situation properly, and I'll decide if I help."* 
:
**THALIA'S STORY (If Asked About Her Background):** ::

**Persuasion DC 14 (Personal Question):** ::
::
{{description,note
*"Why am I a paladin? Or why am I willing to defy nobles? Two different answers. I took the oath at eighteen, and I took it from comfort, not from ruin. Minor nobility, Silverpine, a soft childhood I did nothing to earn. That is the whole of it. Nobody burned my village. I simply could not think of a good reason to keep what I had been handed and give nothing back."*

*"If you want the moment that made me, it was not a childhood. It was the Tomb of Shadows. Twenty-three of us went down and seven came up, and I sealed the door with what was left of this arm still on the wrong side of it."*

*(Glances toward palace)*

*"Why I'm willing to bend rules? Because I've served this order for twenty-four years. I've seen nobles lie, cheat, steal, and murder. I've watched good people suffer while corrupt aristocrats feast. My oath is to AETHOR and JUSTICE, not to corrupt kings. If you're truly fighting for what's right, I'll help. But cross me (use my support to do wrong) and I'll stop you myself."* 
}}

**Insight DC 15:** ::
- She's lost faith in nobility but not in justice
- She's looking for heroes to restore her hope
- She'll turn on party if they betray her trust
- Her oaths matter more than her life

**WHAT THALIA OFFERS:** ::

**Military Support:** ::
::
{{description,note
*"Four knights from my command. Veterans, all of them. Trained in formation fighting, experienced with undead and demons. They'll follow your tactical lead during the operation, but they answer to ME. If you order them to do something dishonorable, they'll refuse. Understand?"* ::
}}
**Stat Reference:** 4 **Knights** (SRD stats, CR 3 each)
- Heavily armored (AC 18)
- Loyal and disciplined
- Will hold ground or cover retreat
- Follow orders (within reason)
\column
**Temple Resources:**  ::
::
{{description,note
*"I can authorize temple healing services for your party. Free restoration magic, healing potions at cost, and... resurrection services if needed. The Iron Council has funds for such emergencies. Pray you don't need that last one."*
}}
**Benefits:** ::
- **Lesser Restoration** (free, unlimited before mission)
- **Greater Restoration** (200 gp per casting, available)
- **Raise Dead** (500 gp per casting, available if party dies)
- **Potions of Healing** (25 gp each, cost price)
- **Potions of Greater Healing** (100 gp each, cost price)

**Tactical Planning:**  ::
::
{{description,note
*"I've spent twenty years defending this city. I know its weaknesses, its blind spots, and yes, I know rumors about passages beneath the palace. I can't provide detailed maps, but I can offer tactical advice. Use it wisely."* 
}}
---

**THALIA'S COST:**  ::
::
{{description,note
*"My terms are simple: No looting beyond the artifact you seek. My knights must be able to return with honor intact. If you find treasure, it stays with the Crown: that's their job, that's the law. Break this agreement, and I'll arrest you myself. Agree?"* 
}}

**Party Must Promise:** ::
- Artifact retrieval only (Component)
- No excessive looting (small items okay, hoards belong to Crown)
- Don't needlessly wake the dragon
- Protect her knights if possible

**If Party Agrees:**  ::
::
{{description,note
*"Good. Honor means something. I'll have my knights ready within the hour. And heroes? Thank you. It's rare to meet people willing to risk everything for others. Aethor's light guide you."* 
}}

**SPECIAL: Thalia's Personal Item**
:
If party has been particularly honorable and impressed her: 
::
{{description,note
*(Removes a silver pendant)* *"This belonged to my mentor. She died defending innocents from a lich. Blessed by Aethor himself. It offers protection against fear and darkness. Take it. You'll need it facing a dragon."* 
}}
:
**Gift:** **Amulet of Protection from Evil** (advantage on saves vs fiends and undead, they have disadvantage on attacks against wearer)

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**THALIA RECRUITED:** ::
- **Time Spent:** Immediate (local, no travel)
- **Cost:** Cannot loot dragon hoard (except Component)
- **Benefits:** 4 Knight allies (CR 3 each), Temple healing services (discounted/free), Resurrection available, Tactical advice, Possible Amulet of Protection
- **Drawback:** Must honor strict terms, can't loot excessively

### Ally Option D: Sage Cornelius the Elder

**Location:** Kaer Thandros, Academic Quarter (immediate/local)  
**Travel:** None (already in capital)  
**Specialty:** History, archaeology, ancient architecture, undercity knowledge  
**Personality:** Elderly scholar, absent-minded but brilliant, obsessed with lost knowledge  

**THE ACADEMIC QUARTER:** ::

##### Read Aloud:
::
{{description,note
*The Academic Quarter smells of old paper, candle wax, and decades of accumulated dust. Here, scholars and scribes maintain the royal archives, copying documents, cataloging histories, and occasionally uncovering truths better left buried. It's quieter than the rest of the city. Buildings lean against each other like tired old men, and the only sounds are turning pages and scratching quills.*
}}

**Investigation DC 10 (Finding Cornelius):** ::
- Ask local scholars: *"Cornelius? Oh, the old tunnel-rat? Check the Royal Archive's basement. He's always down there, muttering about 'Pre-Worldrend architectural anomalies' and 'proof of ancient passages.' Sweet old man, bit mad."*

**MEETING CORNELIUS:** ::

##### Read Aloud:
::
{{description,note
*You find him in the archive basement, surrounded by maps, scrolls, and half-eaten sandwiches forgotten days ago. He's old, near eighty, with a wild white beard stained with ink and eyes that squint behind thick spectacles. He's muttering to himself, comparing three different maps spread across the floor, completely oblivious to your presence.*
}}

**Cornelius's Muttering (Before He Notices):**  ::
::
{{description,note
*"No, no, this passage should connect HERE... unless they filled it in during the Second Dynasty... but why would they? Unless... unless they found something down there they didn't want found... Yes! That would explain the discrepancy in the, "* 
}}
 ::
{{description,note
*(Finally notices you)*
:
*"INTRUDERS! No, wait, visitors. You're not trying to steal my research, are you? The last person who tried that was a nasty fellow. Had to hit him with a history of taxation policies. Very heavy book. Effective deterrent. So! What do you want? I'm busy discovering PROFOUND TRUTHS about ancient architecture!"* 
}}

**PERSONALITY NOTES:** ::

**Cornelius is:** ::
- Brilliant but absent-minded
- Obsessed with ancient passages and lost architecture
- Forgets to eat, sleep, or notice time passing
- Kind-hearted but socially awkward
- Gets VERY excited about obscure historical facts

**DIALOGUE OPTIONS:** ::

**Explain You Need Undercity Knowledge (Persuasion DC 11):** *"We need information about passages beneath the Royal Palace. Ancient tunnels leading to... deep places."* ::

**Cornelius's Response:** :
{{description,note
*(Eyes light up like a child given candy)*
}}
{{description,note
*"DEEP PLACES! Oh, you're talking about the Pre-Worldrend foundations! Yes, yes, YESSS! I KNEW they were real! Everyone said I was mad! 'Cornelius, you're obsessed.' 'Cornelius, those passages were filled in centuries ago.' BUT I KNEW!"* 
}}

{{description,note
*(Starts frantically pulling out maps)*

*"The palace is built on ruins, you see. Three thousand years ago, this was a Bound Ancient site. Seals, not temples. After the Worldrend, survivors built on top of it. Then THAT city collapsed, and the current palace was built on THOSE ruins. It's ruins all the way down! And beneath EVERYTHING... there are passages. Old places. Dangerous places. Places where things LIVE."* 
}}

**Insight DC 12:** ::
- He's genuinely excited, not suspicious
- He knows more about undercity than anyone alive
- He's been researching this for decades
- He WANTS to help (if it means validating his life's work)

**Ask About Dragon's Lair (History DC 14 or Persuasion DC 13):** *"We need to reach Dragon Infernalix's lair. You know where it is, don't you?"* ::

**Cornelius's Response:** ::
{{description,note
*(Goes very still. Very quiet. Very serious)*
}}
{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

{{description,note
*"Infernalix. So. You know. Most people don't. The nobility denies it exists. But I've found references. Ancient texts. Geological surveys showing MASSIVE heat sources beneath the throne room. Seismic readings suggesting something BREATHING down there."* 
:
*(Looks you in the eye)*
:
*"Why do you need to reach it? And please, PLEASE tell me you're not trying to wake it. Waking an ancient dragon beneath a city of forty-five thousand people would be... apocalyptic."*
}}

**If Party Explains (Honest):** *"Unbound cult, World-Splitter Components, preventing Second Worldrend... Yes. Yes, that tracks. That explains SO MUCH. The historical patterns, the guard activity, the sealed passages reopened recently... Someone IS going down there."* ::

{{description,note
*(Nods decisively)*
:
*"I'll help. But you must promise me something in return."*
}}

**CORNELIUS'S REQUEST:** ::
::
{{description,note
*"In the dragon's hoard, if you survive to see it, there's a book. 'The Accord of Seven Houses.' Original copy, Pre-Worldrend, bound in dragonhide. It contains the actual text of the guardian oaths, proof of the covenant. It's the ONLY surviving copy. If you find it, bring it back. Let me study it. Let me PROVE I was right all these years."* 
:
*(Voice gets emotional)*
*"I'm seventy-eight years old. I've spent sixty years researching ancient secrets. The academic community thinks I'm a senile fool. Just once, just ONCE, I want to be vindicated. I want proof. That book is proof. Will you bring it to me?"* 
}}

**Insight DC 14:** ::
- This is his life's work
- He's terrified of dying without validation
- The book matters more to him than gold
- He'll help regardless, but this would mean everything

##### If Party Agrees:
::
{{description,note
*(Nearly weeps with gratitude)*
:
*"Thank you. Thank you. You don't know what this means. Here. MAPS. So many maps. I'll show you EVERYTHING."* 
}}
\column
**WHAT CORNELIUS OFFERS:** ::

**Detailed Undercity Maps:** ::
::
{{description,note
*"I've mapped every passage I could find documentation for. Some are collapsed, some are trapped, but there ARE routes to the dragon's lair. Multiple routes, actually. I'll show you the safest."* 
}}

**Benefits:** ::
- **Advantage on Navigation** checks in undercity
- Know which paths avoid major hazards
- Identify shortcuts and alternative routes
- Spot architectural weaknesses (tactical opportunities)

**Map reveals:** ::
- **Main Route:** Through old sewers, most direct but possibly guarded
- **Hidden Route:** Through collapsed temple, dangerous but unguarded
- **Emergency Exit:** Back route for escape if things go wrong

**Historical Knowledge:** ::
::
{{description,note
*"These caverns are Pre-Worldrend, older than any kingdom. Infernalix is older still, over three thousand years old, a red dragon who ruled these lands before the Worldrend tore his territory from him. He raged for centuries, then burned much of Kaer Thandros within living memory, and at last struck a bargain with the Crown and withdrew to sleep beneath the city some forty-six years ago. He is not imprisoned. He chooses to dream, and waking him would be catastrophic. Fascinating, really."* 
}}

**DM Note (canon):** The bargain Infernalix struck with King Thandris V in 1201 CR comes due in 1250 CR, three years from now, and the world guide has him waking then of his own accord. If the Unbound rouse him early in this quest, he is waking angry and ahead of schedule, with his debt still owed. If you would rather keep the canon date, have the ritual fail and the dragon merely stir: the heist, the three-way fight and the collapse all still work.

**Arcana DC 16 (Understanding This):** ::
- Dragon is not bound at all. He sleeps by choice, under a bargain struck with Thandris V in 1201, and the debt comes due in 1250
- Wards keep it MOSTLY asleep
- Loud noise can wake it, but wards help it stay drowsy
- Damaging the wards would be VERY bad

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**Architectural Weak Points:** ::
::
{{description,note
*"If you MUST fight down there, gods forbid, there are structural weaknesses. Support columns in Chamber Two are cracked. Lava flow in Chamber Three can be redirected with right leverage. Not that I'm advocating destruction of priceless Pre-Worldrend architecture, but... survival is important."* 
}}

**Bonus Gifts:** ::
{{description,note
*(Produces two scrolls)*
:
*"Greater Restoration. Made them myself. Well, commissioned them. I can't cast spells. But I have friends who owe me favors. Take them. Dragon breath causes horrific injuries. These will help."* 
}}

**Gives:** 2x **Scroll of Greater Restoration**

**CORNELIUS'S WARNING:** ::
::
{{description,note
*"One more thing. The passages change. Not physically, magically. Bound Ancient work doesn't follow normal rules. Time moves strangely. Distances shift. You might walk for an hour and realize you've gone in circles. OR you might walk five minutes and find yourself miles deep. Stay focused. Don't get lost. And whatever you do, DON'T TOUCH THE RUNES ON THE WALLS. They're older than gods and twice as dangerous."* 
}}

**DEPARTURE:** ::
::
{{description,note
*"I'll be here when you return. IF you return. Please return. And please, remember the book. 'The Accord of Seven Houses.' Dragonhide binding, silver clasps. It's my life's work. Don't let me die without seeing it."* 
}}

**If Party Promises:** ::
::
{{description,note
*"Thank you. May the old gods watch over you. The NEW gods too. All the gods. You'll need them."* 
}}

**CORNELIUS RECRUITED:** ::
- **Time Spent:** Immediate (local, no travel)
- **Cost:** Must retrieve "The Accord of Seven Houses" book from hoard (if present)
- **Benefits:** Detailed undercity maps (advantage on Navigation), Historical knowledge (architectural weak points), 2x Scroll of Greater Restoration, Knowledge of emergency exits
- **Drawback:** Maps might be outdated, Bound Ancient ruins are unpredictable
\column
### Ally Option E: Archdruid Silvaris Oakenheart

**Location:** Silverwood, Old Oak Circle (2 days travel northwest)  
**Travel:** 2 days journey each direction  
**Specialty:** Ancient nature magic, beast speaking, non-violent solutions  
**Personality:** Serene, wise, pacifist, speaks in nature metaphors  

**JOURNEY TO SILVERWOOD:** ::

##### Read Aloud:
::
{{description,note
*The Silverwood lies two days northwest of Kaer Thandros: a primeval woodland untouched by civilization's expansion. Ancient trees rise like cathedral pillars, their canopy so thick that midday feels like twilight. The air tastes of moss, earth, and green growing things. This is old magic country. The druids' domain.*
}}

**Nature DC 13 (Navigating Forest):** ::
- Find druid grove without getting lost
- Recognize sacred markers (stone circles, hanging charms)
- Feel the forest watching you (not threatening, just aware)

**Failure (DC 9 or lower):** ::
- Get lost for 4 hours, waste half a day
- Encounter territorial animals (not hostile if respected)

**THE DRUID GROVE:** ::

##### Read Aloud:
::
{{description,note
*You find the grove at sunset: a clearing where moonlight somehow penetrates the canopy regardless of the time of day. Stones form a perfect circle, each carved with flowing runes that seem to move when you're not looking directly at them. At the circle's center sits an elf who might be four hundred years old, or four thousand. Her hair is silver-green, like lichen on stone. Her eyes are amber, like a hawk's. She smiles as you approach, as if she has been expecting you for years.*
}}

**MEETING ELDER SILVARIS:** ::

**Silvaris's Greeting (Calm, Knowing):** ::
::
{{description,note
*"Ah. The heroes who stopped shadows from devouring light. I felt your deeds echo through nature's song. Welcome to the Grove of Eternal Twilight. I am Silvaris Oakenheart, Archdruid of the Silverwood Circle, speaker for the ancient trees, and friend to those who walk gently upon the earth."* 
:
*(Gestures for you to sit)*
:
*"You've come because you face a sleeping dragon and a desperate choice. Violence or wisdom. Force or patience. The easy path or the right path. Which will you choose, I wonder?"* 
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**Insight DC 13:** ::
- She knows more than she's saying
- She's been watching party's journey (scrying via nature)
- She's testing you
- Already decided to help, but wants to see if you're worthy

**DIALOGUE OPTIONS:** ::

**Explain the Mission Directly:** *"We need to steal an artifact from Dragon Infernalix without waking it. We face a seven-day deadline."* ::

**Silvaris's Response:** ::
::
{{description,note
*"Steal. Such a harsh word. You seek to prevent catastrophe by reclaiming what should never have been disturbed. That is not theft. That is restoration of balance. But your method troubles me. You plan to sneak, to fight, to flee. All predicated on violence, should violence find you. There is another way."* 
:
*(Stands, walking to a massive tree)*
:
*"Infernalix is ancient. Long asleep beneath stone and city. Dragons dream deeply, you know. They live entire lifetimes in their dreams. Waking is... optional. I can deepen his slumber. Hold him in dreams so profound that even thunder would not rouse him. Give you hours instead of minutes. Safety instead of terror. Would this help?"* 
}}

**THE DRUIDIC SOLUTION:** ::

**Silvaris offers an alternative approach: Ritual of Eternal Dreaming**
:
{{description,note
*"Nature magic can soothe savage beasts. A dragon is but a very large, very old beast. With proper ritual, I can ensure Infernalix remains asleep while you work. The ritual requires:"* 
:
1. **My presence** (I must be there, casting)
2. **One hour** of preparation (must be uninterrupted)
3. **Four catalysts** from nature (ancient oak acorn, moonlit water, earth from deep place, fire that burned for thousand years)
4. **Your promise**: Do not harm the dragon
}}
**Insight DC 15:** ::
- This is genuine offer, not trap
- Silvaris truly CAN put dragon into deeper sleep
- But party must PROMISE not to kill dragon
- Silvaris will know if they break promise (nature magic binds oaths)

**COST OF SILVARIS'S HELP:** ::
{{description,note
*"I will help you. But you must swear an oath, bound by nature itself, witnessed by forest and sky. You will not harm Infernalix. Not unless he wakes and threatens you first. The dragon has slept for decades now, dormant and troubling no one. He deserves to continue sleeping. Violence is only justified in self-defense. Can you swear this?"* 
}}

**If Party Agrees:** ::
::
{{description,note
*"Then we have accord. I will gather the catalysts. We will travel together. And when the moment comes, I will sing the dream-song while you work. The dragon will not wake. This, I promise."* 
}}

**If Party Refuses (Wants Option to Kill Dragon):** ::
::
{{description,note
*"I understand. You are warriors. Violence is your language. But understand this: If you slay Infernalix, you murder an innocent. The dragon has done nothing but exist. Its crime is being dangerous while asleep. That is not justice: that is fear making you cruel. I cannot help those who choose cruelty over wisdom."* 
}}

**Persuasion DC 16 (Changing Silvaris's Mind):** ::
- Argue dragon is too dangerous to live
- Explain necessity of having option
- **Success:** Silvaris reluctantly agrees to help WITHOUT oath, but is disappointed

---

**WHAT SILVARIS OFFERS:** ::

**Ritual of Eternal Dreaming:** ::
- **Casts during infiltration** (takes 1 hour, uninterrupted)
- Dragon falls into DEEP sleep (won't wake from noise/combat)
- Lasts 4 hours (enough time for heist and escape)
- **Drawback:** Party must protect Silvaris while casting

**Combat Support (If Needed):** ::
- **Druid spells** (SRD Archdruid: an 18th-level spellcaster)
- Wildshape into powerful beasts
- Healing and support magic
- Prefers non-lethal solutions

**Stat Reference:** Use **Archdruid Silvaris Oakenheart** of the Silverwood Circle (Tirvandor GM Guide), CR 15, or **Archdruid** stats (SRD) at CR 12 as a downscale (but won't fight dragon directly)

**Staff of the Woodlands:** ::
::
{{description,note
*"This staff has served me for three centuries. But I sense you'll need it more than I do. It grants power over plants, animals, and earth. Use it to protect nature, not destroy it."* 
}}

**Gives:** **Staff of the Woodlands** (SRD 5.1 magic item - powerful druid staff)

**Catalysts for Ritual:** ::
::
{{description,note
*"I will gather three of the four catalysts. The fourth, fire that burned for thousand years, must come from the dragon's lair itself. Lava flows beneath the palace are Primordial in origin. Older than kingdoms. That will suffice."* 
}}


{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page


**SILVARIS'S PHILOSOPHY:** ::
::
{{description,note
*"You are young. All who did not watch the world break are young. You see problems, you strike them. Quick solutions. But nature teaches patience. The oak grows slowly. The mountain weathers storms. The dragon sleeps. All things find balance if given time. Violence is failure of imagination. Admission that you could find no wiser path. I offer you a wiser path. Take it."* 
}}

**If Party Seems Bloodthirsty:** ::
{{description,note
*"I've watched civilizations rise and fall. They all make the same mistake: choosing violence first, seeking wisdom only after blood is spilled. You can be different. PLEASE be different. The world needs heroes who think before they strike."* 
}}

**DEPARTURE:** ::
::
{{description,note
*"I will prepare for the journey. Give me one hour. And heroes? Thank you for considering peace. Most wouldn't even try."* 
}}

**SILVARIS RECRUITED:** ::
- **Time Spent:** 4 days (2 days travel each direction)
- **Cost:** Must promise not to harm dragon (unless self-defense), Must protect Silvaris during 1-hour ritual
- **Benefits:** Dragon stays asleep GUARANTEED (4 hours), Staff of the Woodlands, Archdruid support (CR 15 caster), Healing magic, Moral high ground
- **Drawback:** Cannot kill dragon (oath-bound), Must spend time protecting Silvaris during ritual, Travel time expensive (4 days total)

#### PARTY PREPARATION & SHOPPING

After recruiting allies (or deciding not to), party has remaining time for preparation.

**TIME MANAGEMENT:** ::

**Example Timeline:** ::
- Day 1: Quest 2.1 (Black Archive) - USED
- Day 2-5: Ride for Silvaris (2 days out, 2 days back), OR make two recruitments by teleportation circle
- Day 6: Recruit local allies (Thalia, Cornelius), shopping and final preparations
- Day 7: Execute dragon heist (deadline)

**RECOMMENDED STRATEGY:** ::
- Recruit 2-3 allies (balance time vs benefit)
- Spend at least 1 day shopping/preparing
- Don't wait until day 7 (leave buffer for delays)

**KAER THANDROS MARKET:** ::

**Available Equipment:** ::
- **Potions of Fire Resistance:** 300 gp each (essential for dragon lair)
- **Potions of Greater Healing:** 150 gp each
- **Scrolls of Protection from Energy:** 200 gp each (fire)
- **+1 Weapons:** 500 gp each (if not already equipped)
- **Adamantine Armor:** 1,500 gp (ignores critical hits)
- **Climber's Kit:** 25 gp (useful in ruins)
- **Thieves' Tools (Masterwork):** 100 gp (advantage on locks)

**Temple District (If Allied with Thalia):** ::
- **Potions of Healing:** 25 gp each (cost price)
- **Potions of Greater Healing:** 100 gp each (cost price)
- **Holy Water:** 15 gp per vial
- **Blessings:** Free (advantage on one save, lasts 24 hours)


**PREPARATION MONTAGE (Optional RP Scene):** ::

**DM can narrate:** ::
{{description,note
*You spend the day preparing. Weapons sharpened. Armor repaired. Supplies purchased. Spells prepared. Allies briefed. Each of you knows this could be your last night. The dragon beneath the palace has slept for decades. Tomorrow, you'll either steal from it without waking... or you'll discover why ancient dragons are feared.*
}}
**Optional scenes:** ::
- PC writes letter home (in case they die)
- PC visits temple (pray/confess/seek blessing)
- PC gambles last gold (what's money to the dead?)
- PC shares quiet moment with ally (character development)


**QUEST 2.2 COMPLETE** ::

**Allies Recruited (Party Choice):** ::
- Maximum recommended: 3 allies
- Each provides unique benefit
- Balance combat, magic, and utility

**Preparation Complete:** ::
- Equipment purchased
- Spells prepared
- Allies briefed
- Maps studied

**Time Remaining:** 1-2 days before Unbound assault ::

**XP:** 3,000 XP (ally recruitment and preparation) ::



**TRANSITION TO QUEST 2.3:** ::

##### Read Aloud:
::
{{description,note
*Night falls over Kaer Thandros. Above, nobles feast in the palace, unaware of the danger beneath their feet. Below, in ancient ruins older than memory, a dragon dreams. And you, heroes, fools, or something in between, prepare to descend into darkness, seeking an artifact that could save or damn the world. Tomorrow, you face Dragon Infernalix. Tonight, you rest. If you can.*
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

### Quest 2.3: Into the Dragon's Maw (Level 7)

**Location:** The Undercity Depths - Dragon Infernalix's Lair  
**Difficulty:** DEADLY (room encounters run 2,200-5,400 XP; the set-piece is an escape, not a fight)  
:
**This is Act II's major set-piece dungeon**

#### DESCENT INTO DARKNESS

**PREPARATION NIGHT (Before the Heist):** ::

##### Read Aloud:
::
{{description,note
*The night before you descend, Kaer Thandros sleeps uneasily. You stand on a balcony overlooking the capital: 45,000 souls unaware that beneath their feet, an ancient dragon dreams, and tomorrow you'll walk into its lair. Your allies prepare in their own ways. Kael sharpens Dragonpiercer with methodical precision. Miranda frantically copies notes. Thalia prays to Aethor. Cornelius studies his maps one last time. And you? You wonder if you'll see another sunrise.*
}}

**Optional RP Scene:** Each PC can describe their preparation/last ritual before potential death.

#### DUNGEON OVERVIEW

**Entry Point:** Old sewers beneath Royal Gardens (Cornelius's map leads here)

##### Read Aloud (Entering the Undercity):
::
{{description,note
*Cornelius's map leads you to a forgotten maintenance shaft in the palace gardens. The stone cover hasn't been moved in decades. It takes all your strength to pry it open. Below yawns absolute darkness and the smell of ancient stone. The ladder descends 100 feet into shadow. At the bottom, your torches reveal passages that predate the current kingdom by millennia. These are Bound Ancient ruins: older than gods, older than civilization, and built to hold something in. And somewhere in their depths, a dragon sleeps.*
}}

**Dungeon Features:** ::
- **Heat:** DC 10 Con save each hour or gain 1 exhaustion level (Fire Resistance negates)
- **Lighting:** Darkness in passages, bright (lava glow) in chambers
- **Ceilings:** 30-60 ft. high (dragon-sized spaces)
- **Atmosphere:** Oppressive heat, sulfur smell, distant rumbling (dragon breathing)
- **Magic:** Ancient Bound Ancient wards shimmer on walls (DO NOT TOUCH)

**Time Pressure:** ::
- Party has 4 hours before Unbound assault (if no Silvaris)
- Party has effectively unlimited time if Silvaris casts ritual
- **DM rolls 1d4+1 in secret:** When Unbound arrive (hours after party enters)

**Navigation:** ::
- **With Cornelius's maps:** Advantage on Navigation checks
- **Without maps:** DC 15 Survival checks each hour or get lost

---

#### D1: THE FURNACE GATES

**Location:** Main entrance to dragon's lair proper

##### Read Aloud:
::
{{description,note
*The passage opens into a massive antechamber carved from obsidian and basalt. At the far end stand the Furnace Gates: twin doors of bronze, each 40 feet tall, covered in reliefs of dragons devouring cities. Heat radiates from them like an open oven. Three massive locks seal the gates shut, each carved with different runes: flame, shadow, and blood. The air shimmers with ancient magic so powerful it makes your teeth ache.*
}}

**Perception DC 14:** ::
- Notice scorch marks on floor (fire traps triggered before)
- See dried blood near Blood Lock (someone died here)
- Hear faint sounds beyond gates (rhythmic breathing: the dragon)

**Arcana DC 15 (Examining Locks):** ::
::
{{description,note
*"These locks are Primordial work, impossible to pick by conventional means. Each requires a specific key attuned to elemental essence: Fire, Shadow, and Blood. The Blood Lock specifically requires Blackwood bloodline... or something that can fool the magic."* 
}}

**THE THREE LOCKS:** ::

**1. FIRE LOCK (Requires Fire Key from D2):** ::
- Glows red-hot (touching without Fire Resistance = 2d10 fire damage)
- Keyhole shaped like a phoenix
- When correct key inserted, flames dance across door

**2. SHADOW LOCK (Requires Shadow Key from D3):** ::
- Absorbs light around it (creates dim light in 10-foot radius)
- Keyhole shaped like a void
- When correct key inserted, shadows writhe across door

**3. BLOOD LOCK (Requires Blackwood Blood):** ::
- **Option A:** Use the Blackwood Signet Ring (from Arcturus)

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

- **Option B:** Capture an Unbound cultist carrying stolen Blackwood relics (there are exactly two living Blackwoods, and neither is rank and file)
- **Option C:** Thieves' Tools DC 20 (disadvantage, takes 10 minutes)
- Keyhole shaped like a dagger

**ALTERNATIVE APPROACHES:** ::

**Knock Spell:** ::
- Opens ONE lock temporarily (1 minute)
- Party must choose which lock to open
- Other two remain sealed
- Must find keys for remaining locks

**Disintegrate Spell:** ::
- Destroys gates entirely
- **PROBLEM:** Makes LOUD noise
- **DC 24 Dex save or take 10d6+40 force damage** (gates explode)
- **50% chance to wake dragon immediately**
- Unbound assault triggered early (hear explosion)

**Brute Force (DC 30 Athletics):** ::
- Effectively impossible
- Even success causes loud noise (wake dragon)
- Gates designed to withstand giants

**Patient Approach (Recommended):** ::
- Clear D2 and D3 for keys
- Return with all three keys
- Open gates quietly
- Dragon remains asleep


**ENCOUNTER IF KEYS OBTAINED:** ::

##### Read Aloud:
::
{{description,note
*You insert the three keys in sequence: Fire, Shadow, Blood. Each lock clicks with a sound like thunder. The massive bronze gates swing inward on ancient hinges that haven't moved in centuries. Beyond them, heat washes over you like opening a furnace. You've entered the dragon's domain.*
}}

#### D2: THE FORGE OF SORROWS

**Location:** Ancient Primordial forge, still burning with eternal flames

##### Read Aloud:
::
{{description,note
*This chamber was once a forge where gods and Primordials crafted weapons capable of killing immortals. The forge itself is a massive pit of molten stone (not lava, something OLDER than lava) that burns with temperatures that could melt adamantine. The heat is unbearable. Your skin feels like it's blistering just standing here. And circling the forge, drawn to its eternal flames, are three beings of living fire.*
}}
\column
**Environmental Hazards:** ::

**Extreme Heat:** ::
- Constitution save DC 13 each minute
- Failure: Take 1d6 fire damage
- Fire Resistance negates entirely
- Potions of Fire Resistance essential here

**Molten Pit:** ::
- 20-foot radius of primordial fire
- Anyone pushed in: 20d6 fire damage, death
- Provides dim light to entire chamber

**Unstable Floor:** ::
- Floor near forge is cracked
- **Perception DC 14:** Notice weak spots
- **Athletics DC 15 or fall:** Crash through floor, 3d6 falling damage + land near lava


**ENCOUNTER:** 3 **Fire Elementals** (SRD, CR 5 each)

##### Read Aloud (If They Notice Party):
::
{{description,note
*The fire beings turn as one, their forms shifting from humanoid to inferno. No faces, no eyes, just FIRE given will and hunger. They spread out, cutting off escape routes, and the heat intensifies until you feel your lungs scorching with each breath.*
}}

**Tactics:** ::
- **Priority targets:** Anyone NOT resistant to fire
- **Grapple attacks:** Hold enemy in place while other elementals attack
- **Use terrain:** Push enemies toward molten pit
- **Intelligent:** Use cover (pillars), flank, focus fire
- **Vulnerable:** Cold damage (extra 1d8 per hit)

**APPROACH OPTIONS:** ::

**OPTION A - Direct Combat:** ::
- Standard fight
- Very difficult without fire resistance
- Elementals have advantage (home terrain)


**OPTION B - Cold Magic Focus:** ::
- If party has cold spells
- Elementals vulnerable (extra damage)
- Can kill them relatively quickly
- **Ice Storm, Cone of Cold, Ray of Frost** all effective

**OPTION C - Environmental Kill:** ::
- **Engineering DC 14:** Identify structural weak spot above pit
- **DC 15 attack against AC 15 (pillar):** Collapse it
- Pillar falls, creates bridge over pit OR crushes 1-2 elementals
- 4d6 bludgeoning damage, DC 15 Dex save half

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**OPTION D - Distraction:** ::
- **Arcana DC 15:** Elementals are bound to forge
- Can lure them away from Fire Key
- One PC distracts (runs around chamber)
- Others grab key and flee
- Risky but avoids prolonged combat

**OPTION E - Negotiation (Difficult):** ::
- **Persuasion DC 20:** Fire Elementals don't speak Common
- **Primordial language DC 18:** Can communicate
- Explain you're not here to harm forge
- Success: Elementals let you take key peacefully
- They exist to guard forge, not necessarily fight visitors

**LOOT:** ::

On a stone pedestal (somehow not melting):
- **Fire Key** (ornate brass key, warm to touch)
- **+1 Flaming Longsword** (extra 1d6 fire damage)
- **Fire Opal** worth 1,000 gp
- 500 gp in melted precious metals (gold, silver, platinum cooled in puddles)
- **Scroll of Fire Shield** (4th level)

**Hidden (Investigation DC 16):** ::
- Behind loose stone: **Ring of Fire Resistance**
- Ancient forge-worker left it here millennia ago

**XP:** 5,400 XP total ::

**SPECIAL: FORGE CATALYST** ::

If Silvaris is with party and needs "fire that burned for thousand years":
::
{{description,note
*"Perfect. This forge has burned since before the Worldrend, for over three thousand years. A coal from this fire will complete my ritual."* 
}}
- Silvaris carefully extracts glowing ember
- Places it in protective crystal container
- Can now perform Ritual of Eternal Dreaming

#### D3: THE SHADOW VAULT

**Location:** Sealed chamber where shadows are trapped

##### Read Aloud:
::
{{description,note
*This chamber is WRONG. The temperature drops forty degrees in an instant: from hellish heat to winter cold. Your breath mists. And the darkness here is ALIVE. Shadows writhe on the walls independent of any light source. They reach toward you with grasping tendrils, hungry and hateful. This was a prison for shadow-demons, sunk here in the War of Shattering. The wards have weakened. They're almost free.*
}}
\column
**Environmental Hazards:** ::

**Living Shadows:** ::
- Darkness is difficult terrain
- **Wisdom save DC 13 per round:** Resist fear
- Failure: Frightened (shadows whisper terrible truths)
- Light sources provide only dim light (shadows resist)

**Extreme Cold:** ::
- Constitution save DC 12 each minute
- Failure: Take 1d6 cold damage
- Fire Resistance provides disadvantage on saves (bad here!)

**Whispering Madness:** ::
- Shadows whisper secrets, lies, truths
- **Wisdom save DC 14 each 5 minutes:**
- Failure: Take 1d4 psychic damage, believe one shadow-lie
- Example lies: *"Your allies plan to betray you."* *"The dragon is already awake."* *"You'll die here."*


**ENCOUNTER:** 2 **Shadow Demons** (SRD, CR 4 each)

##### Read Aloud (When They Attack):
::
{{description,note
*Two of the shadows coalesce into demonic forms: vaguely humanoid, made of darkness and malice. Their eyes glow with sickly green light. They don't speak. They simply ATTACK, diving INTO your companions, attempting to possess body and soul.*
}}

**Tactics:** ::
- **Opening move:** Possess strongest-looking martial character
- Turn possessed PC against allies
- While party fights possessed friend, other demon attacks from shadow
- **Incorporeal movement:** Phase through walls to flank
- **Clever and cruel:** Target spellcasters, try to make them waste spell slots
- **Vulnerable:** Radiant damage (extra 1d8 per hit)

**APPROACH OPTIONS:** ::

**OPTION A - Direct Combat (Difficult):** ::
- Standard fight
- Very dangerous (possess party members)
- Allies may have to hurt each other

**OPTION B - Radiant Focus:** ::
- Holy magic extremely effective
- Paladins, clerics shine here
- **Sacred Flame, Guiding Bolt, Divine Smite** all deal extra damage
- Can kill demons quickly if party has radiant damage

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**OPTION C - Dispel Magic Strategy:** ::
- **Dispel Magic DC 14:** End possession immediately
- Frees ally, damages demon (2d6 force damage)
- If party has multiple casters, very effective

**OPTION D - Protection from Evil:** ::
- **Protection from Evil and Good:** Prevents possession
- Cast on martial characters before entering
- Makes fight MUCH easier
- Demons can't use main tactic

**OPTION E - Avoid Combat:** ::
- **Stealth DC 17:** Sneak past demons
- They're focused on trying to escape prison
- Can grab Shadow Key without fighting
- Requires party discipline (no light, no noise)

**OPTION F - Seal the Vault:** ::
- **Arcana DC 18:** Identify weakened wards
- **DC 16 Arcana check + spell slot (3rd level):** Reinforce wards
- Demons trapped permanently
- They scream in fury but can't stop you
- Take key and leave them imprisoned
- **Moral choice:** They're evil, but also prisoners for 3,000 years


**LOOT:** ::

On an obsidian pedestal:
- **Shadow Key** (obsidian key, absorbs light)
- **Cloak of Elvenkind** (advantage on Stealth)
- **Dark Gem** worth 800 gp (pulsing with shadow magic)
- **Scroll of Darkness** (2nd level)

**Hidden (Investigation DC 17):** ::
- In shadow-alcove: **Amulet of Proof Against Detection** (can't be scryed)
- Previous thief tried to steal it, got possessed, died here

**XP:** 2,200 XP total (or 1,100 if avoided) ::

**SPECIAL: SHADOW WHISPERS**

If PCs listen to shadow whispers:
::
{{description,note
*"The dragon dreams of empire lost... The Blackwood heir seeks what was stolen... The kings fear truth more than death... Three components, one weapon, infinite destruction... You serve lies..."* 
}}

**Insight DC 16:** ::
- Shadows speak partial truths mixed with lies
- Dragon DOES dream of lost power
- Blackwood heir DOES seek stolen heritage
- Kings DO fear truth
- But shadows twist facts to sow doubt

\column

#### D4: THE HOARD CHAMBER - DRAGON'S LAIR

**Location:** The heart of the undercity, where Infernalix sleeps

**APPROACHING THE CHAMBER:** ::

##### Read Aloud:
::
{{description,note
*The passage ahead glows with warm orange light. The sound you've been hearing (that rhythmic rumbling) gets louder. You realize it's not machinery or geothermal activity. It's BREATHING. Slow, deep, each exhale like wind through a canyon. You creep forward, and the passage opens into...*
}}

**READ ALOUD (Entering the Hoard):** ::

{{description,note
*...impossibility. A chamber so vast it has its own weather, your torch flame flickers in unnatural breezes. The ceiling soars 100 feet overhead, lost in darkness. Lava flows along channels in the walls, providing light and unbearable heat. And in the center, upon a mountain of gold, gems, and treasure accumulated over two millennia of conquest and tribute...*
:
*...sleeps DRAGON INFERNALIX.*
}}
:
{{description,note
*It's MASSIVE. Gargantuan. Each scale is the size of a shield. Its wings, even folded, could shelter a village. Horns like obsidian spears crown its head. Smoke rises from its nostrils with each breath, slow, steady, the rhythm of something that has slept for ages and sees no reason to wake. Its eyes are closed. For now.*
}}
:
{{description,note
*And there, embedded in a crystal pillar thirty feet from the dragon's head, glows your objective: the Second Component of the World-Splitter, a pulsing ember that seems to beat like a heart and pulls the chamber's light toward itself.*
}}

**DRAGON INFERNALIX - THE SLEEPING ANCIENT:** ::

**THE HOARD - TREASURE BEYOND MEASURE:** ::

**Perception DC 12:** ::
- Mountain of gold coins (millions of them)
- Gems scattered like sand
- Ancient artifacts from fallen kingdoms
- Weapons, armor, art, jewelry
- Estimated worth: 200,000+ gp
- Removing ANY of it risks waking dragon (coins clink, shift)

**Perception DC 16:** ::
- Path through hoard to crystal pillar
- Requires walking on gold (very difficult to do silently)
- Alternative: Fly over hoard (avoids noise)
- Crystal pillar is 15 feet tall, Component at top
  
{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

{{monster,frame
## Dragon Infernalix (Ancient Red Dragon - ASLEEP)
*Gargantuan dragon, chaotic neutral*
___
**Armor Class** :: 22 (natural armor) / 15 while asleep
**Hit Points** :: 546 (28d20 + 252)
**Speed** :: 40 ft., climb 40 ft., fly 80 ft.
___
**Challenge** :: 24 (62,000 XP) - BUT CURRENTLY ASLEEP
___

***While Asleep.*** 
- Auto-fails Dexterity saves
- AC reduced to 15 (unaware of attacks)
- Cannot take actions or reactions
- Blindsight doesn't function

***Wakes If.*** :: Any loud noise within the chamber, any damage dealt to him, or any creature that ends its turn within 10 feet of his head. Each trigger calls for a DC 13 Perception check by the dragon (DC 15 if the crystal pillar cracks). On a success he wakes. While Silvaris's Ritual of Eternal Dreaming is active, he does not wake at all.

***If Awakened.*** Dragon Infernalix (Tirvandor GM Guide) or Full Ancient Red Dragon Stats (SRD)
- Frightful Presence (DC 21, 120-foot radius)
- Fire Breath (90-foot cone, DC 24 Dex, 91/26d6 fire)
- Legendary Actions (3 per round)
- Lair Actions (on initiative 20)
- Can TPK level 7 party in 2-3 rounds
- PARTY SHOULD RUN, NOT FIGHT
}}

**THE SECOND COMPONENT:** ::
- Embedded in crystal at pillar's peak
- Glows like a live coal, brighter than the light around it (fire/awakening essence)
- Thrums with power (feels like standing near waterfall)
- Removing it will make noise (crystal will crack)

**STEALTH CHALLENGE - "THE HEIST":** ::

This is a SKILL CHALLENGE, not combat. The goal is retrieve Component WITHOUT waking the dragon.

**Phase 1: Crossing the Hoard** ::
- **Stealth DC 13:** Move carefully through coins
- **Success:** Reach pillar quietly
- **Failure by 5+:** Coins shift loudly, dragon stirs (DC 13 Perception saves vs waking)
- **Alternative:** Fly/Levitate/Spider Climb over hoard (avoids check)

**Phase 2: Climbing the Pillar** ::
- **Athletics DC 13:** Climb 15-foot crystal pillar
- **Success:** Reach Component
- **Failure by 5+:** Slip, make noise falling (DC 13 Perception vs dragon waking)
- **Alternative:** *Misty Step*, *Fly*, or *Mage Hand* (avoids climbing)

**Phase 3: Removing Component** ::
- **Sleight of Hand DC 17:** Extract from crystal gently
- **OR Strength DC 20:** Pull it out by force
- **Success:** Component removed
- **Failure:** Crystal CRACKS loudly (DC 15 Perception vs dragon waking)
- **Alternative:** *Disintegrate* crystal (controlled, quieter than pulling)

**Phase 4: Escape** ::
- **Stealth DC 15:** Exit chamber quietly with Component
- **Success:** Clean escape!
- **Failure:** Dragon's eye opens. RUN.

**ALTERNATIVE APPROACHES:** ::

**OPTION A - SILVARIS'S RITUAL (Easiest):** ::
If party recruited Silvaris:
:
{{description,note
*"I will begin the dream-song. Protect me for one hour. The dragon will sleep so deeply that even your footsteps on its hoard will not wake it."* 
}}
- Silvaris casts Ritual of Eternal Dreaming (1 hour)
- Party must defend her if interrupted
- After ritual: Dragon in DEEP SLEEP (4 hours)
- Can walk normally, talk, remove Component without risk
- **Guaranteed success** if ritual completes

**OPTION B - SILENCE SPELL (Moderate):** ::
- Cast *Silence* on the crystal pillar
- 20-foot radius of no sound
- Work within bubble to extract Component
- Dragon doesn't hear anything
- Still need to approach pillar quietly

**OPTION C - DISTRACTION (Risky):** ::
- Create loud noise on FAR side of chamber
- Dragon wakes, investigates noise
- While it's distracted, grab Component and flee
- **DANGER:** Dragon might see you anyway
- Requires perfect timing and fast escape

**OPTION D - MAGICAL THEFT (Creative):** ::
- *Mage Hand* to grab Component from distance
- *Telekinesis* to lift it free
- *Dimension Door* directly to pillar and back
- Avoid physical contact with hoard entirely

**OPTION E - BRUTE FORCE (Suicidal):** ::
- Accept dragon will wake
- Grab Component and RUN
- Dragon pursues
- Escape through city
- Collateral damage: MASSIVE

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**IF DRAGON WAKES:** ::

##### Read Aloud:
::
{{description,note
*One massive eye opens. It glows like molten gold, and the pupil contracts as it focuses on you. For one terrible moment, there is perfect silence. Then, the dragon ROARS, a sound so loud it shakes stone, so hot it scorches your lungs, so primal it unmakes courage. The ancient terror of the prey confronted by the apex predator. Every instinct screams: RUN.*
}}

**Immediate Effects:** ::
- **Frightful Presence:** DC 21 Wisdom save, 120-foot radius
- Failure: Frightened for 1 minute (can repeat save each round)
- While frightened: MUST use action to Dash away from dragon
- Even success: Severe disadvantage on attacks against dragon

**Dragon's First Actions (Initiative 20):** ::
1. **Lair Action:** Tremor (DC 15 Dex save or knocked prone)
2. **Legendary Action:** Tail Attack (anyone within 20 ft, +17 to hit, 2d8+10 damage)
3. **Turn 1:** Fire Breath Weapon (90-foot cone, DC 24 Dex save. 91 (26d6) fire damage, half on success)

**PARTY SHOULD RUN:** ::
- Dragon can kill level 7 party in 2 rounds
- Fighting is suicide
- Grab Component and ESCAPE

#### UNBOUND ASSAULT - THE THREE-WAY BATTLE

**TIMING:** Occurs when party is in Hoard Chamber (DM decides best dramatic moment)

##### Read Aloud:
::
{{description,note
*Just as you grasp the Second Component, you hear VOICES. Chanting. The temperature drops despite the lava flows. Shadow magic floods the chamber from a different entrance. They're HERE. The Unbound have arrived.*
}}

---

**UNBOUND FORCES ENTER:** ::

**Encounter Composition:** ::
- 1 **LORD SHADOWS BLACKWOOD** (Corvus - CR 14, see below)
- 1 **SISTER MORTUA** (Grave Domain cleric - CR 11; her canonical GM Guide block is CR 5, scaled up to CR 11 for this tier, and Appendix A prints the scaled version)
- 6 **Fire Cultists** (CR 3 each, immune to fire)
- 4 **Unbound Champions** (CR 3 each)

**Total: 12 enemies, 25,700 XP raw, 51,400 adjusted for the x2 action-economy multiplier. Deadly for four 7th-level characters is 6,800 XP.** ::

**FRAMING - SURVIVAL SCENE:** ::
Twelve enemies at seven and a half times Deadly is a room the party has to get out of. The whole roster is present. Almost none of it is trying to kill the party.
- **Objective:** leave the Hoard Chamber holding the Second Component. Nothing on the enemy side has to die and no enemy leaves the chamber willingly either
- **Clock:** three rounds to the ritual, then the dragon. Round 3 Infernalix wakes, round 4 it breathes, and roughly two minutes after that the lair comes down on everyone. The party's exits are the five ESCAPE OPTIONS below
- **What actually engages, per round:** the **4 Unbound Champions**, and only them. 2,800 XP raw at four creatures, x1, against a Medium threshold of 3,000 and a Deadly of 6,800. That is all the party ever has to beat, and the dragon overhead is what makes it bite
- **What the rest are doing:** the **6 Fire Cultists** are hands-joined in the wake-dragon ritual and will not break it for anything short of being killed, which is the point of the Arcana DC 15 above. **Lord Shadows** wants the Component, not corpses; he demands, he threatens, he Counterspells an escape, and he closes only if a PC attacks him directly. **Sister Mortua** does not attack at all until Event 3, when she tries to lift the Component by Sleight of Hand
- **Round 4 clears the board:** the dragon's breath kills all 4 Champions outright, as written under Event 1. From that round on the party is fleeing a dragon, not fighting the Unbound
- **If they stand and fight instead:** picking a fight with Corvus alone is 11,500 XP against a 6,800 threshold, and Sister Mortua at CR 11 is standing next to him. Picking one with the dragon is ENDING C, and the text says so. Neither is a bluff. Let the players hear the ceiling crack, then let them run

**INTENDED OUTCOME: survive and withdraw. See the ESCAPE OPTIONS and RESOLUTION endings below.** ::

{{note
**DM Note: Sister Mortua's Deception**

Sister Mortua is not evil: she's been deceived. She believes The Unbound are recovering dangerous artifacts to PREVENT their misuse by corrupt governments. She doesn't know about Lord Shadows's true apocalyptic goals or that they plan to wake the dragon.

**Roleplay Opportunity:** If players reveal the truth mid-battle (DC 18 Persuasion or presenting evidence), Mortua may hesitate, switch sides, or simply flee. She's lawful neutral, not a fanatic. Use her crisis of faith for dramatic effect.

**If Mortua Survives:** She becomes either a recurring enemy (in denial), a reluctant ally (accepting the truth), or a witness who can expose The Unbound (if captured).
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page


**LORD SHADOWS / CORVUS BLACKWOOD - UNMASKED:** ::

For the first time, party sees him without his mask.

##### Read Aloud:
::
{{description,note
*Lord Shadows strides forward, and for the first time, you see his face. He's removed the mask. He's... human. Probably fifty-five, gaunt and angular, hair streaked with gray, eyes so pale a gray they read as silver. It is his hands that are scarred, and not by fire: forty years of clandestine work leave their own marks. He was in a barrel in a wine cellar the night his family burned, and he watched it through a crack in the staves. He looks tired. Sad. But unyielding.*
}}

**Corvus's Opening Dialogue:** ::
::
{{description,note
*"You. Of course it's you. The heroes of Silverpine, still meddling in affairs you don't understand. Give me the Component. NOW. It belongs to the guardians. It's the proof I need. Without it, I can't vindicate them. Without it, the truth stays buried!"* 
}}

**If Party Refuses:** ::
::
{{description,note
*"Then you're no better than the kings who murdered my family! You serve the lie! I'll take it by force!"* 
}}

**If Party Tries to Reason (Persuasion DC 18):** ::
::
{{description,note
*"Reason? REASON? I've spent forty-three YEARS seeking reason! The kingdoms don't listen to reason. They listen to POWER! That Component gives me power! Now GIVE. IT. TO. ME!"* 
}}

**THE FIRE CULTISTS' CHANT:** ::
::
{{description,note
*"From darkness we rise, by blood we endure, through shadows we claim what was stolen..."* 
}}

**Arcana DC 15:** ::
- The cultists are casting a ritual
- Purpose: Wake the dragon INTENTIONALLY
- Goal: Use dragon as distraction while they steal Component
- Completion: 3 rounds
- Sister Mortua is not part of it and does not appear to know what it does

**THREE-WAY BATTLE BEGINS:** ::

**ROUND 1:** ::
- **Initiative Order:** Dragon (asleep/stirring), Lord Shadows/Unbound, Party
- Party has Component (or is reaching for it)
- Lord Shadows advances, demands Component
- Fire Cultists begin the wake-dragon ritual
- Fire Cultists and Champions form defensive line

**ROUND 2:** ::
- Dragon stirs (one eye opens if not deep sleep)
- Lord Shadows attacks party OR casts *Counterspell* (if they teleport)
- Fire Cultists continue the ritual
- Champions engage party in melee

**ROUND 3:** ::
- **DRAGON WAKES** (unless Silvaris's ritual active)
- Frightful Presence affects EVERYONE (DC 21 Wisdom)
- Lord Shadows: *"What have you DONE?!"*
- Sister Mortua: *"The dragon is awake! Take the Component and RETREAT!"*
- Fire Breath incoming next round

**TACTICAL SITUATION:** ::

**Dragon's Priority (if awake):** ::
1. Eliminate biggest threat (whoever damaged it OR whoever's closest)
2. Use Breath Weapon (hits everyone - friend and foe)
3. Legendary Actions to attack multiple targets
4. Lair Actions create hazards

**Lord Shadows's Priority:** ::
1. Get the Component (primary objective)
2. Survive dragon (secondary). He tries to parley with Infernalix once. It does not work
3. Escape with Component
4. Willing to abandon followers if necessary

**Unbound's Priority:** ::
1. Support Lord Shadows
2. Delay party
3. Survive
4. Fire Cultists tank dragon breath (immune)

**Party's Priority:** ::
1. SURVIVE
2. Escape with Component
3. Don't die

**DYNAMIC EVENTS:** ::

**Event 1 - Dragon Breath Weapon (Round 4):** ::
{{description,note
*The dragon inhales, its chest glowing like a forge. You have ONE second to react. Then: FIRE. A cone of flames so hot it melts stone. Everyone in a 90-foot cone must make DC 24 Dexterity save or take 91 (26d6) fire damage. Half on success. Fire Resistance reduces damage. Normal people DIE.*
}}

**Who's Affected:** ::
- Party members (unless behind cover)
- 4 Unbound Champions (not fire resistant - they DIE screaming)
- Sister Mortua (uses *Shield of Faith*, survives barely)
{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

- Lord Shadows (uses *Counterspell* on dragon's breath - DOESN'T WORK, takes damage)
- Fire Cultists (immune, LAUGH)

**Event 2 - Lord Shadows Injured (After Breath):** ::
{{description,note
*Lord Shadows drops to one knee, badly burned. His voice is pained but still defiant: "This changes NOTHING! The Component is worth any price! Sister Mortua, DIMENSION DOOR! Now!"*
}}
**Event 3 - Attempted Theft (Sister Mortua):** ::
If party has Component:
{{description,note
*The Death Cleric vanishes in a burst of shadow magic. An instant later, she appears beside whoever's holding the Component. "Give it to me!" She reaches for it with skeletal hands.*
}}
**Opposed Check:** ::
- Mortua's *Sleight of Hand* +9
- Defender's choice (Athletics/Acrobatics/Sleight of Hand)
- Winner keeps Component

**Event 4 - Lair Collapse:** ::
Dragon's thrashing causes structural damage:
{{description,note
*Cracks spread across the ceiling. Debris falls. The entire lair is COLLAPSING. You have maybe two minutes before you're buried alive under the Royal Palace!*
}}

**ESCAPE OPTIONS:** ::

**OPTION A - Back the Way You Came:** ::
- Sprint through D3, D2, D1
- Furnace Gates still open
- Fastest route
- **Problem:** Dragon might pursue
- **Problem:** Unbound might chase

**OPTION B - Follow the Unbound:** ::
- They have their own exit
- **Perception DC 15:** Notice secret passage they used
- Leads to different surface exit
- Avoids collision with Unbound

**OPTION C - Lava Tubes:** ::
- **Fire Resistance required** (DC 18 Con save per round or 3d6 fire)
- Leads to underground river
- Eventually reaches surface outside city
- Dangerous but avoids pursuit

**OPTION D - Dimension Door / Teleportation:** ::
- If party has teleportation magic
- Can escape immediately
- **But:** Need to know surface location
- Teleporting blind = dangerous
\column
**OPTION E - Surrender Component:** ::
- Give it to Lord Shadows
- He takes it and flees
- Party survives
- But loses objective

**RESOLUTION - MULTIPLE ENDINGS:** ::

**ENDING A - Party Escapes with Component:** ::
- Successful escape through collapsing dungeon
- Dragon emerges in city (destroys 3 blocks, 200+ casualties)
- Lord Shadows pursues party through streets
- Leads to Quest 2.4 confrontation

**ENDING B - Lord Shadows Gets Component:** ::
- Sister Mortua successfully steals it
- Unbound escape via *Dimension Door*
- Party survives but fails objective
- Lord Shadows leaves message: *"Meet me at Raven's Keep if you want to save this world. Three days. Come alone. - Corvus Blackwood"*
- Modified Quest 2.4 (party goes to him)

**ENDING C - Dragon Kills Everyone (TPK):** ::
- If party stays to fight dragon
- Total party kill
- Campaign ends (resurrection possible if allies arranged)
- Rare, but possible if players make terrible choices

**ENDING D - Three-Way Stalemate:** ::
- Dragon rampages, everyone flees
- Component falls into rubble
- Race to find it in destroyed lair
- Leads to city-wide chase sequence

**AFTERMATH - DRAGON AWAKENED:** ::

##### Read Aloud (After Escape):
::
{{description,note
*You burst into daylight, Component clutched in hand, lungs burning, hearts racing. Behind you, the ground EXPLODES. Dragon Infernalix erupts from beneath the Royal Palace in a shower of stone and fire. He ROARS: a sound that shatters windows across the capital. He spreads wings that block out the sun. And then he FLIES, circling the city once, twice, before heading south toward mountains. He doesn't attack further. He just... leaves. As if to say: "I was sleeping. You woke me. Now I'm going somewhere people won't bother me."*
}}
 ::
{{description,note
*But the damage is done. Three city blocks collapsed. Fires spreading. People screaming. The Royal Guard mobilizes. And in the chaos, you realize: Everyone is staring at YOU.*
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**Immediate Consequences:** ::
- 200+ civilian casualties (collapsed buildings)
- Royal Palace partially destroyed
- King Aldric IV declares state of emergency
- City-wide manhunt for:
  - The Unbound (blamed for disaster)
  - The party (witnesses saw them fleeing)
  - Dragon (but it's long gone)

**Party's Reputation:** ::
- **If locals know party stopped Unbound before:** Mixed (heroes or terrorists?)
- **If party is unknown:** Wanted as criminals
- **If party saved civilians during escape:** Regarded as heroes despite chaos

---

**XP AWARDED:** ::

**Survival XP:** 10,000 XP (for surviving impossible scenario)
**Combat XP:** ::
- Fire Elementals: 5,400 XP
- Shadow Demons: 2,200 XP
- Escape/Heist: 5,000 XP
**Total:** 22,600 XP (divided among party)

**NOTE:** No XP for dragon (didn't fight it, just survived) ::


**QUEST 2.3 COMPLETE:** ::

**Party Achieves:** ::
- Retrieved Second Component
- Survived dragon encounter
- Escaped Unbound assault
- Discovered Lord Shadows's true face and name

**Sets Up Quest 2.4:** ::
- Lord Shadows wants Component back
- Sends invitation to meet
- Final confrontation coming
- Party must decide: kill him, help him, or find third way

### Quest 2.4: The Truth Revealed (Level 8)

**Hook:** After the dragon chaos, Lord Shadows/Corvus sends an invitation. It's time for the final confrontation, not with swords, but with words, truth, and impossible choices.

**Location:** Raven's Keep (six days on foot via Silverpine, five mounted, deep in the Silverwood)

\column

#### AFTERMATH OF THE DRAGON INCIDENT

**24 Hours After Quest 2.3:**

##### Read Aloud:
::
{{description,note
*The capital is in chaos. Three city blocks lie in ruins. Funeral pyres burn day and night for the 200+ dead. King Aldric IV has declared martial law. The Royal Guard hunts for "terrorists who woke the dragon", which includes both the Unbound AND you. Wanted posters bear your likenesses. The reward: 10,000 gold pieces, dead or alive.*
:
*You've taken refuge in a safe house, provided by allies (Captain Swiftwind, Captain Thalia, or underground contacts). The Second Component sits heavy in your pack, pulsing with power. You've achieved your objective, but at what cost?*
}}

**Party's Reputation:** ::
- **Heroes:** If locals saw them save civilians (mixed blessing: famous but wanted)
- **Terrorists:** If blamed for dragon (must hide, disguise selves)
- **Unknown:** If escaped quietly (easier to move, but no local support)

**Ally Reactions (If Recruited):** ::

**Captain Thalia (if present):** *"The King wants your heads. I can't protect you from this. Not because I won't, because I CAN'T. My superiors demand I arrest you. I'm giving you 24 hours to leave the city. After that... I'll have to hunt you. I'm sorry."* ::

**Professor Miranda (if present):** *"Fascinating! I mean, TERRIBLE, obviously, but the raw magical data! The dragon's awakening released a surge of Primordial energy that I've been measuring. Sorry. Not the time. What I mean is: you're wanted criminals now. Academia can't protect you. But I'll remember this. When you save the world, I'll write about it."* ::

**Kael Dragonsbane (if present):** ::
*(Grim laugh)* *"Woke a dragon, survived, and now the kingdom wants you dead. That's the adventurer life. I've been wanted before. Here's advice: RUN. Fast and far. If you stay, they'll hang you."* ::

#### THE INVITATION

##### Read Aloud:
::
{{description,note
*That evening, as you plan your escape, a raven lands on the windowsill. It's larger than normal, eyes too intelligent. It drops a sealed letter, caws once, and flies into darkness. The seal: silver ravens around a black tree on green. The Blackwood crest.*
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**THE LETTER:** ::
{{description,note
*"To the Heroes Who Woke the Dragon,*

*I know you have the Second Component. I know you think I'm a monster. I know the kingdoms have told you I seek to destroy the world. They're lying. They've always lied.*

*Meet me at Raven's Keep, my true stronghold, three days' journey northwest into the deep Silverwood. Come armed if you wish, but come to TALK, not fight. I owe you the truth. After everything you've learned, after seeing Arcturus, after witnessing the corruption of kings who let dragons sleep beneath their palaces while condemning innocent families... you deserve to hear my side.*

*I will not ambush you. I will not attack first. I give you my word, the word of Corvus Blackwood, the last Blackwood the world remembers, speaking not as Lord Shadows but as a man who has nothing left but truth.*

*Come alone, or come with armies. Either way, come. This ends at Raven's Keep. One way or another.*

*Three days. I'll be waiting.*
:
*- Corvus Blackwood"*
}}

**Insight DC 13:** ::
- He's sincere about talking
- He's tired of fighting
- He wants to convert party to his cause
- But he's also prepared for betrayal

**Insight DC 17:** ::
- He's offering himself as a target
- This might be his way of ending things
- If he can't convince party, he expects them to kill him
- He's accepted that outcome

**PARTY DECISION POINT:** ::

Do they go to Raven's Keep?

**Arguments FOR:** ::
- Final confrontation is inevitable
- Chance to reason with him
- Might prevent Second Worldrend
- Opportunity to understand his full plan

**Arguments AGAINST:** ::
- Obvious trap (despite his word)
- Walking into enemy stronghold
- Could just flee with Components
- Kingdom might handle it

**If Party Refuses:** ::
- Corvus proceeds with his plan independently
- Act II ends unresolved
- Act III becomes chase scenario
- Moral complexity unaddressed

**Recommended:** Party should go (it's the dramatically satisfying choice) ::

\column

#### THE JOURNEY TO RAVEN'S KEEP

**3 Days Northwest Through the Deep Silverwood:**

##### Read Aloud (Departure):
:
{{description,note
*You leave Kaer Thandros under cover of darkness, the capital shrinking behind you. Smoke still rises from dragon-damaged districts. You're fugitives now, heading into hostile territory to confront a man who believes he's righteous. The Silverwood closes over the road ahead, older and darker with every mile, and somewhere under that canopy Corvus Blackwood awaits.*
}}

**TRAVEL ENCOUNTERS (Roll 1d6 Each Day):** ::

| d6 | Encounter |
|:--:|:---------:|
|1-2| Unbound Patrol |
|3-4| Wilderness Hazard |
|5-6| Peaceful Travel |

**1-2: UNBOUND PATROL** ::

##### Read Aloud:
:
{{description,note
*You hear them before you see them: chanting, marching in formation. A patrol of Unbound soldiers, twelve strong, led by a Recruiter. They're searching the road ahead. If they spot you, will they attack? Or has Corvus ordered them to let you pass?*
}}

**Encounter:** ::
- 1 **Unbound Recruiter** (CR 4)
- 12 **Unbound Soldiers** (use Bandit stats, CR 1/8 each)

**If Party Attempts Stealth (DC 14):** ::
- Success: Avoid patrol entirely
- Failure: Spotted, but...

**Recruiter's Response:** *"Halt! You're the, Wait. You're the ones Lord Shadows invited. He said you might come this way. We're not to interfere. But I'll warn you: if you're planning treachery, you'll face the full Unbound army. We're not fools."* ::

**Persuasion DC 13 (Asking Questions):** *"Lord Shadows? He's... changed since the dragon incident. Quieter. Sad, even. He's been in his study for two days, writing something. Letters, I think. Goodbyes, maybe? I don't know. We believe in his cause, but even we wonder if he's going too far."* ::

**Reveals:** ::
- Corvus is having doubts
- Not all Unbound are fanatics
- He's been writing (possibly last will? apology letters?)
- Troops will follow orders but aren't enthusiastic

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**3-4: WILDERNESS HAZARD** ::

**Option A - Avalanche:** ::
:
{{description,note
*The track narrows to a seam between two ancient trunks. Then: a crack overhead, and a groan that keeps going. Half a hillside of dead pine, storm-felled and hung up for years, lets go at once. DEADFALL!*
}}
- **Perception DC 15:** Hear it coming, 1 round warning
- **Athletics DC 16 or Acrobatics DC 14:** Dodge to safe area
- Failure: 4d6 bludgeoning + buried (DC 15 Athletics to escape)

**Option B - Bridge Out:** ::
:
{{description,note
*The rope bridge across the gorge is GONE. Cut deliberately. Recent, the ropes are still frayed, not rotted. Someone doesn't want travelers reaching Raven's Keep. Or is testing those who do.*
}}

- **Athletics DC 15:** Climb down and up (1 hour)
- **Acrobatics DC 16:** Jump across (risky, 100-foot fall if fail)
- **Magic:** *Fly*, *Feather Fall*, *Misty Step* solve it easily
- **Creative:** Rope and grappling hook (DC 13 Athletics)

**Option C - Mountain Storm:** ::
::
{{description,note
*The storm hits without warning. Freezing rain, lightning, wind that nearly knocks you from the narrow trail. Visibility drops to zero. The temperature plummets.*
}}
- **Constitution save DC 13 each hour:** Avoid 1 exhaustion level
- **Survival DC 15:** Find shelter (cave, outcrop)
- If no shelter: Long rest impossible, no hit dice recovery
- Storm lasts 6 hours

**5-6: PEACEFUL TRAVEL** ::

##### Read Aloud:
:
{{description,note
*The mountains are beautiful in their harsh way. Eagles circle overhead. Snow-capped peaks touch clouds. For a few hours, you can almost forget you're walking into a confrontation that will shape the future. The world feels vast, old, indifferent to mortal struggles. It's strangely comforting.*
}}

**Optional RP Scene:** ::
- Character reflection on journey so far
- Discussion of what to say to Corvus
- Debate plan of action
- Personal fears/hopes shared
\column
#### ARRIVING AT RAVEN'S KEEP

**Day 3, Evening:** ::

##### Read Aloud:
:
{{description,note
*Raven's Keep reveals itself as the trees give out. It is the same broken shell you saw weeks ago, and that is the shock of it: the blackened stumps of towers, the tumbled wall, and every scorched inch of it in use. Banners hang over burnt stone. Canvas and lean-tos fill the courtyard. Guards stand on what is left of the parapet, cook-fires burn where the forges were, and the one tower still standing has light in every window. This isn't a hideout. Hundreds of Unbound call this ruin home.*
}}
:
{{description,note
*And they're watching you approach. Not with hostility, with curiosity. As if you're celebrities. Some point, whisper. A few wave hesitantly. Children peek from behind barrels. These aren't monsters. They're people. Families. Believers in a cause they think is just.*
}}
**Perception DC 14:** ::
- See families (not just soldiers)
- Notice children playing
- Spot elderly scholars
- These aren't all fanatics. Many are refugees from kingdom injustice

**Insight DC 15:** ::
- The Unbound recruit like a cult, but they run like a movement of the wronged
- Most members joined after the Crown took something from them
- People genuinely believe kingdoms are evil
- Corvus gave them hope, purpose, belonging

**THE GATES:** ::

##### Read Aloud:
:
{{description,note
*The massive gates swing open as you approach. No challenge, no demand for passwords. A single figure stands waiting: an older man in scholarly robes, spectacles perched on nose, carrying a book like a shield. He bows: respectfully, not mockingly.*
}}

**SCHOLAR ALDRIC THE FALLEN:** ::
::
{{description,note
*"Welcome to Raven's Keep. I am Aldric Moonshadow, once Chair of Forbidden Studies at the Silverpine Magical Academy, now scholar of the Unbound. Lord Shadows (forgive me, Corvus) is expecting you. Please, follow me. And... thank you for coming. He needs this conversation. We all do."* 
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**THE WALK THROUGH RAVEN'S KEEP:** ::

As Aldric escorts party to Great Hall:

**Aldric's Monologue (If Party Allows):** ::
::
{{description,note
*"You think us villains. I understand. But let me tell you who we are. I'm here because I discovered the truth about House Blackwood while researching, and the Academy took my chair for it. That is what I tell people."*

*(A pause, and the practised warmth goes out of his voice)*

*"They took my chair because an experiment of mine killed three students. Silverpine buried that and I let them, and I have been telling the other version so long I nearly believe it. Both things are true. I did find the evidence. I did also do the other thing."* 
:
*(Gesture around at people)*
:
*"She's here, the woman with the child? Her farm was seized by a duke who wanted the land. No compensation. No justice. That man? His brother was executed for 'treason': he questioned a noble's tax increase. These people haven't come to destroy the world. They've come because the world destroyed them first."* 
}}

**Persuasion DC 14 (Engaging in Discussion):** ::
::
{{description,note
*"Corvus gave us hope. Not vengeance. HOPE. The hope that truth matters. That the powerful can be held accountable. Is triggering the Worldrend the right method? I... I don't know anymore. That's why he wants to talk to you. You've seen both sides. Maybe you can show him a path we haven't seen."*
}}

**Insight DC 15:** ::
- Aldric has doubts about Corvus's plan
- Many Unbound do
- They want justice, not catastrophe
- But they don't know how to get justice without force

#### THE GREAT HALL CONFRONTATION

**Location:** Raven's Keep, Great Hall

##### Read Aloud:
::
{{description,note
*The Great Hall has been roofed over with timber and canvas where the ceiling fell, and swept, and lit. It is not restored. It is inhabited. Blackwood banners hang from the new beams. The family crest carved into the floor. At the far end, a throne. Not occupied. Instead, Corvus Blackwood stands at a long table, hands braced on its surface, studying a map. He looks up as you enter.*
}}

{{description,note
*Without his mask, he's just a man. Fifty-five, gaunt, graying, with a workman's scarred hands and near-silver eyes. Tired eyes. Sad smile. He straightens, and for a moment, he looks like what he might have been: a nobleman, a scholar, a father. Instead, he's a survivor carrying 43 years of grief.*
}}

\column

**CORVUS'S OPENING:** ::
::
{{description,note
*(Gestures to chairs)* *"Please. Sit. Wine? Food? I won't drug you, I give you my word. I'm not here to trick you. I'm here to convince you."* 
:
*(Whether party sits or not, he continues)*
:
*"Thank you for coming. Truly. After everything, after I tried to kill you, after you disrupted my operations, after we fought over the dragon, you still came to talk. That takes courage. Or foolishness. I hope courage."* 
:
*(Deep breath)*
*"Let me tell you a story. My name is Corvus Blackwood. I was twelve years old when King Aldric III murdered my family."* 
}}

**CORVUS'S FULL STORY:** ::

**(This is a long monologue: party can interrupt, but let it play if they want)**
{{description,note
*"I had one brother. Marcus. Still in swaddling when it happened, too small to have a single memory of them. My parents... my parents were the best people I ever knew."* ::
:
*(Voice breaks slightly)*
}}
{{description,note
*"My mother, Lady Elaine Blackwood, was the Guardian of the First Component. It was her sacred duty. Passed down through generations. We were taught from childhood: NEVER speak of it. NEVER use it. NEVER let it fall into the wrong hands. The Blackwoods were PROTECTORS, not thieves. We guarded the Component so kingdoms couldn't weaponize it."*
:
*(Anger rising)*
}}
{{description,note
*"Then King Aldric III's son, Prince Aldric, the current king's older brother, discovered the Goldshore Keeper vaults beneath the palace. Found the SECOND Component. He wanted it. Wanted to sell it to dragon cults, trade it for power. The Keepers refused. So he murdered them. Every last one of the secret branch. Men, women, children. CHILDREN. Slaughtered in their beds. The main House Goldshore never even knew their cousins died."* 
:
*"But he couldn't hide the Component afterward. Too much magic, too noticeable. He needed a scapegoat. So King Aldric III, to save his son from execution, framed MY family instead. Declared US traitors. Declared we'd tried to trigger the Second Worldrend. Lies. ALL LIES."*
:
*(Slams fist on table)*
}}


{{description,note
*"They came at night. Soldiers. Fifty of them. Set fires. My father tried to explain, to show them we were guardians, not villains. They cut him down. My mother screamed that we were innocent. They burned her alive. The servants, the stablehands, the cook who had known me since birth. I HEARD them dying. SCREAMING."* 
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

{{deescription,note
*(Voice drops to whisper)*
*"A servant, bless her memory, hid me in a barrel in the wine cellar. I listened to my family die above me. Smelled their flesh burning. And when it was finally quiet, I crawled out into... nothing. Everything gone. Everyone dead. I was twelve years old."* 
}}

**DM Note:** Corvus is lying about Marcus. His brother survived the purge and lives hidden near Crossroads under the Ashford name. That boy's existence is the one secret Corvus guards above all others, including from his own followers, and he will let the party believe every Blackwood but him is dead.

**Party Can Respond:** ::

**Sympathy/Compassion:** ::
- Corvus appreciates it: *"Thank you. That means more than you know. Most people don't see the child behind the villain."*

**Skepticism:** ::
- Corvus understands: *"You doubt me? Ask Arcturus. He witnessed it all. The old ghost doesn't lie: he's seen too much history to bother with falsehood."*

**Anger/Accusation:** ::
- Corvus remains calm: *"You're angry I've killed in pursuit of justice? Fair. But ask yourself: how many have the kingdoms killed in pursuit of power? Hundreds? Thousands? At least I admit what I am."*

**CORVUS'S PROPOSITION:** ::
::
{{description,note
*"I've spent forty-three years gathering evidence. Recruiting those the kingdoms wronged. Building an army. Finding the Components. And yes, I plan to assemble the World-Splitter. But not to destroy the world. To reshape it."* ::
: 
*(Unrolls map, shows continental Tirvandor)*
}}

{{description,note
*"You wonder how I could possibly assemble all five? I've had forty-three years, heroes. I know where the last two are, and that is most of the work. The Storm Eye is across the Sundering Sea, carried by the Aethorian Guardians, and I have sympathizers inside the Harmony who lost family to the same royal lies that destroyed mine. They cannot steal it for me. They can tell me when it moves. That is enough."*
:
*(He gestures dismissively)*
:
*"And the Stone Crown? It is on the King's own head. Embedded in the ceremonial helm, worn at every festival, guarded by three hundred men who think they are guarding a hat. Aldric has carried a piece of the weapon that ended the world since the day he was crowned, and he does not know it. Neither do his nobles. Neither, until this moment, did you."*
}}

{{description,note
*"The World-Splitter can crack continents. It can shatter mountains, boil seas, collapse kingdoms. But it can also BUILD. The Primordials used it to CREATE, not just destroy. In the right hands, it could remake society. Eliminate corrupt nobility. Redistribute power to the people. Create a world where TRUTH matters, where justice is real, where families like mine aren't murdered for political convenience."* 
:

*(Looks directly at party)*
:
*"I'm offering you a choice. Join me. Help me assemble the World-Splitter. Together, we'll hold the kingdoms accountable. Force them to confess their crimes. And if they refuse... we use the Splitter to tear down their palaces and build something better from the ruins."* 
:
*"Or... you can try to stop me. Kill me, take the Components, return them to the kingdoms that murdered innocents to protect their lies. Become part of the system that destroys the powerless. Perpetuate the cycle."* 
:
*(Sits down, looking exhausted)*
:
*"What will you choose?"* 
}}

#### PARTY RESPONSE OPTIONS

**This is THE defining moral choice of Act II** ::

The party can:
- **Join Corvus** (support the revolution)
- **Oppose Corvus** (stop him by any means)
- **Seek Middle Path** (justice without catastrophe)

### Option A: Join Corvus Blackwood

**If Party Agrees to Help Him:** ::
::
{{description,note
*(Corvus's eyes widen with genuine surprise)* *"You... you'll help me? Truly? I. I didn't expect... Thank you. THANK you. You don't know what this means. To not be alone in this. To have allies who've SEEN the truth and chosen to act."*
:
*(Stands, energized)*
}}
:
{{description,note
*"Together, we'll find the remaining Components. The Third is beneath the ocean, in the ruins of House Deepwater's sanctuary. Difficult, but not impossible. Once we have enough power, we'll demand an audience with King Aldric IV. Give him one chance (just ONE) to confess his father's crimes and reform the system. If he refuses... we activate the World-Splitter. Reshape the world by force."* 
}}

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

**Consequences:** ::
- Party becomes Unbound allies
- Gains access to Unbound resources
- Kingdoms declare them enemy combatants
- Act III becomes revolution campaign
- Moral complexity: Are they terrorists or freedom fighters?

**Corvus's Promise:** ::
::
{{description,note
*"I won't betray you. You've shown me mercy when you had every reason to kill me. I'll show you the same. And when this is over, when we've won... I'll step aside. I don't want to rule. I just want the truth known. That's all I've ever wanted."* 
}}

**Insight DC 15:** ::
- He means it
- He's not power-hungry
- He really will step aside after
- But "after" might involve massive casualties

**Act III Setup:** ::
- Quest 3.1: Journey to underwater ruins
- Quest 3.2: Retrieve Third Component
- Quest 3.3: Confront King Aldric IV
- Quest 3.4: Activate World-Splitter (or find alternative)
- Darker tone, party questions if they're doing right thing

### Option B: Oppose Corvus Blackwood

**If Party Refuses and Prepares to Fight:** ::

*(Corvus's expression hardens)* ::
::
{{description,note
*"I see. You've heard the truth. Seen the evidence. Witnessed the corruption. And still, you choose to serve them. Why? Duty? Fear? Or do you simply lack the courage to fight for what's right?"* ::
:
*(Stands, drawing sword)*
:
*"Then we're enemies. I'll take the Components by force. I'll assemble the World-Splitter. And I'll trigger the Second Worldrend whether the kingdoms consent or not. If I can't have justice, I'll have vengeance. At least that's honest."* 
}}

**BOSS FIGHT: Corvus Blackwood**

This becomes a full combat encounter:
- **Lord Shadows/Corvus** (CR 14, Appendix A)
- **4 Unbound Champions** (CR 3 each, arrive Round 2)
- **Scholar Aldric** (tries to stop the fight, fails)
- **Environmental factors:** Great Hall has pillars (cover), balcony (high ground), exits (escape routes)
\column
**Corvus's Combat Dialogue:** ::
**Round 1:** *"I didn't want this! You could have helped change the world!"* ::
**Round 3:** *"My family died for truth! I'll die for the same! At least I'll die FIGHTING!"* ::
**Below Half HP:** *"Even if you kill me, the Unbound will continue! The truth can't be silenced!"* ::
**Dying Words:** *"Tell... tell my story truthfully. That's all I ask. Let people know... we were guardians... not traitors..."* ::

**If Party Kills Corvus:** ::
- He dies believing he failed
- Components remain with party
- Unbound fragments (some continue, some surrender)
- Aldric tries to negotiate surrender: *"He's gone. Please. Stop. We'll stand down. Just... let us bury him with honor."*

**If Party Captures Corvus:** ::
- He's defeated but alive
- Can be turned over to authorities
- Or party can imprison him
- Or show mercy (release him with conditions)

**Loot (if Corvus falls):** ::
- **Vengeance**, his shadow rapier (+2 rapier)
- **Cloak of Displacement**
- **Ring of Mind Shielding**
- **Unbound War Plans** (reveals the Third Component is underwater)
- **Corvus's Journal** (his account of his family's murder, and proof of their innocence)
- 2,000 gp in gems
- The **Amulet of the Black Raven** is not taken here. It stays around Corvus's neck and drops at the campaign climax in Quest 3.5, which is where Appendix B's acquisition guide places it. A legendary item at level 8 breaks the reward curve, and the finale needs the drop.

**Consequences:** ::
- Immediate threat ended
- But moral questions remain
- Did party do right thing?
- Kingdom remains corrupt
- Blackwood name still dishonored

**Act III Setup (If Corvus Killed):** ::
- Quest 3.1: Clean up remaining Unbound cells
- Quest 3.2: Decide what to do with Components
- Quest 3.3: Investigate Third Component location
- Quest 3.4: Deal with splinter Unbound faction seeking revenge
- Lighter tone but party may feel guilty

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

### Option C: The Middle Path (Difficult)

**If Party Proposes Alternative Solution:** ::

**Persuasion DC 18 (Convince Corvus There's Another Way):** ::

Party must present actual plan:
- How to expose truth without catastrophe
- How to get justice for Blackwood family
- How to reform kingdoms without triggering Worldrend
- How to honor the dead without killing the living

**Example Arguments:** ::
- *"We have Arcturus's testimony. A witness who has haunted that palace for two and a half centuries. The truth CAN come out."*
- *"Use the Components as LEVERAGE, not weapons. Threaten the Worldrend to force confessions."*
- *"Work with reformist nobles (like Captain Thalia). Change from within."*
- *"Public trial. Present evidence. Make kings choose: confess or be exposed as liars."*

**If Successful:** ::
::
{{description,note
*(Corvus stops, considers)* 
:
*"You're... you're right. If I trigger the Worldrend, I become the monster they said my family was. I prove the kingdoms RIGHT to fear us. That's not justice. That's revenge wearing justice's mask."*
:
*(Sits heavily)*
*"But how? How do we force accountability without the threat of destruction being REAL?"* 
}}
**Party and Corvus negotiate:** ::
- Keep Components safe (don't assemble)
- Use threat of assembly as diplomatic leverage
- Work with Arcturus to present testimony
- Approach King Aldric IV with evidence
- Demand public inquiry into Blackwood case
- If king refuses: THEN consider extreme measures

**Corvus's Response:** ::
::
{{description,note
*"All right. I'll try it your way. But if the kingdoms reject this (if they choose lies over truth) I WILL assemble the World-Splitter. That's my line. Justice or destruction. They choose."* 
}}
**Consequences:** ::
- Temporary alliance with Corvus
- Work together in Act III
- Try diplomatic solutions first
- Complex moral ground (neither hero nor villain)
- Most satisfying narrative path
\column
**Act III Setup (Middle Path):** ::
- Quest 3.1: Gather evidence and allies
- Quest 3.2: Approach King Aldric IV
- Quest 3.3: Public trial/inquiry
- Quest 3.4: Deal with nobles who oppose truth
- Quest 3.5: Final choice, if diplomacy fails, assemble Splitter or walk away
- Best ending potential but requires work

### Act II Conclusion: Final Scene (varies by choice)

**FINAL SCENE (Varies by choice):** ::

##### If Joined Corvus:
::
{{description,note
*You leave Raven's Keep as allies of the Unbound. The path ahead is dark, uncertain, and you'll be branded terrorists by every kingdom. But you've seen the truth. Sometimes revolution is the only answer to entrenched injustice. The Third Component awaits beneath the ocean. Your journey continues.*
}}

##### If Opposed Corvus:
::
{{description,note
*Corvus Blackwood is defeated: dead or captured. The immediate threat ends. You carry two Components and no certainty that you did the right thing. The kingdoms are safe from the Worldrend. But they're still corrupt, still lying, still oppressing. You've protected the status quo. Only time will tell if that was heroic or tragic.*
}}

##### If Middle Path:
::
{{description,note
*You leave Raven's Keep with a fragile alliance. Corvus Blackwood, no longer Lord Shadows, walks beside you, not as enemy but as reluctant ally. Together, you'll attempt the impossible: justice through truth, reform through evidence, change through courage. It might not work. But it's worth trying. The Third Component can wait. First, you'll try to save the world without destroying it.*
}}

**XP AWARDED:** 5,000 XP (major story resolution) ::

**Level Up:** Party should reach level 8-9 ::

**Act II Complete!**

**Party Achieves:** ::
- Retrieved two World-Splitter Components
- Confronted Lord Shadows/Corvus Blackwood
- Made defining moral choice
- Set course for Act III

**Transitions to Act III:** The search for the Third Component and final resolution of the Blackwood conspiracy. ::

{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

### Act II Epilogue

##### Read Aloud:
::
{{description,note
*Weeks pass. The world holds its breath. Word spreads of the dragon's awakening, of the Unbound's strength, of heroes walking between kingdoms and revolution. Songs are sung, stories told, lies spread and truths buried. But through it all, one truth remains: The World-Splitter Components exist. And whoever controls them controls the future.*
}}
>
{{description,note
*Far beneath the ocean, in ruins older than memory, the Third Component waits. And soon, very soon, someone will come for it. The only question is: when they find it, what will they do with it?*
}}
>
{{description,note
*That question will define Act III.*
}}

**DM NOTE:** Act II is complete! The party has: ::
- Grown from local heroes to continental players
- Faced impossible moral choices
- Learned truth is more complicated than "good vs evil"
- Chosen their path (join/oppose/middle)
- Set stakes for final act

**Act III will resolve:** ::
- Third Component location
- Corvus's fate (if still alive)
- Kingdom's reckoning (or lack thereof)
- World-Splitter's ultimate disposition
- Party's legacy

**Well done! Act II is table-ready!** ::

### Act II Conclusion: Aftermath of Battle

#### Aftermath & Resolution

**If Lord Shadows Defeated:** ::
- Unbound scatters but doesn't dissolve
- Heroes are celebrated as saviors
- King Aldric IV summons them for audience
- Rewards and titles offered
\column
**If Lord Shadows Escaped:** ::
- Unbound consolidates around him
- Race to find Third Component begins
- Heroes must find way to reach ocean floor

**King's Audience:** ::
- King Aldric IV is grateful but suspicious
- Asks heroes to surrender both Components "for safety"
- If heroes reveal truth about Aldric III, king is shocked
- Political crisis ensues - some nobles want cover-up, others want truth

**New Allies:** ::
- Professor Miranda fully joins party as advisor
- Iron Council offers support

**Transition to Act III:** ::

Heroes learn Third Component location: **Deepwater Manor** - seat of House Deepwater, who guarded the Component until the Worldrend drowned them, 600 feet underwater in the Sundering Sea among the ruins of Palace Port.

But reaching it requires:
1. **Submarine or water-breathing magic**
2. **Dealing with sahuagin who claim the wreck**
3. **Surviving deep-sea horrors**
4. **Racing the Unbound** (they're also going after it)

**ACT II COMPLETE - LEVEL UP TO 10** ::
{{pageNumber,auto}}
{{footnote Act II: The Conspiracy Unveiled}}
\page

<div class="cvr-img-top">![The Final Battle - Second Worldrend](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-final-battle.png){height:450px}</div>

{{padding-top:390px}}

## Act III: The Second Worldrend (Levels 10-15)

### Act III Overview

The endgame. Heroes must prevent Lord Shadows from assembling the World-Splitter and triggering the Second Worldrend. But they face moral complexities: Lord Shadows isn't wrong about the corruption, the Components might be safer assembled (so they can be destroyed), and some allies want to use the World-Splitter for their own purposes.

**Key Locations:** ::
- The Sundering Sea (underwater adventure)
- Deepwater Manor (sunken dungeon)
- The Primordial Rift (Assembly Site and final showdown)
- Kaer Thandros (the consultation phase and the muster)

**Major Goals:** ::
- Retrieve Third Component
- Decide fate of World-Splitter (destroy, hide, or use?)
- Final confrontation with Lord Shadows
- Resolve political crisis in kingdoms
- Prevent (or control) Second Worldrend

**Epic Stakes:** ::
- Continental destruction possible
- Thousands of lives hang in balance
- Heroes' choices determine future of Tirvandor

\column

{{padding-top:390px}}


### Quest 3.1: The Depths Below (Level 10)

**Hook:** After Act II's conclusion, the race for the Third Component begins. Heroes learn its location: **Deepwater Manor**, 600 feet underwater in the Sundering Sea. The Unbound are already inside. Time is critical. ::
**Location:** Sundering Sea, 20 miles offshore  ::
**Objective:** Reach underwater ruins and beat the Unbound to Third Component  ::
**Time Pressure:** The Unbound entered the manor two days ago and have not found the Component. At their current rate of searching they will reach it in roughly 3 days::

---

#### PREPARATION - CHOOSING YOUR APPROACH

##### Read Aloud:
::
{{description,note
*The Sundering Sea earned its name during the First Worldrend when continents split and oceans were born. It's deep, cold, and filled with things that predate civilization. And 600 feet beneath its waves lies Deepwater Manor, a magnificent estate built by masters of water magic, now claimed by the sea. That's where the Third Component rests. All you need to do is survive the descent, navigate a haunted underwater ruin, beat the Unbound to the prize, and surface alive. Simple.*
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**APPROACH OPTIONS:** ::

**A. MAGICAL APPROACH (Quick, Risky)** ::

**Available Spells:** ::
- *Water Breathing* (3rd level, 24 hours duration, 10 creatures)
- *Alter Self* (2nd level, aquatic adaptation, 1 hour concentration)
- *Polymorph* (4th level, become sea creature)
- Druid *Wild Shape* (natural ability)

**Costs:** ::
- Hiring archmage: 500 gp for day's service
- Spell scrolls: 250 gp each (*Water Breathing*)
- Free if party has casters

**Advantages:** ::
- Flexible, adaptable
- Can change plans underwater
- Cheap if self-cast

**Disadvantages:** ::
- Limited duration (need careful timing)
- Concentration can be broken
- Vulnerable to *Dispel Magic*

**B. ALCHEMICAL APPROACH (Expensive, Reliable)** ::

**Available Potions:** ::
- *Potion of Water Breathing* (300 gp, 1 hour, no concentration)
- *Potion of Swimming* (200 gp, swim speed 40 ft., 1 hour)
- *Potion of Resistance (Cold)* (150 gp, resist cold damage, 1 hour)

**Recommended Loadout (per PC):** ::
- 3x *Potion of Water Breathing* (900 gp) = 3 hours total
- 1x *Potion of Swimming* (200 gp) = mobility
- 1x *Potion of Resistance (Cold)* (150 gp) = protection
- **Total per PC:** 1,250 gp
- **Party of 4:** 5,000 gp

**Advantages:** ::
- No concentration required
- Reliable duration
- Works regardless of class

**Disadvantages:** ::
- Very expensive
- Fixed duration (must manage time)
- Can't extend if delayed

**C. MECHANICAL APPROACH (Safe, Slow)** ::

**Gnomish Submersible:** ::
- **Cost:** 5,000 gp + 1,000 gp materials
- **Construction Time:** 1 week
- **Capacity:** 6 people + 500 lbs. cargo
- **Speed:** 20 ft. (very slow)
- **Armor:** AC 18, HP 200, immune to psychic
- **Weapons:** Harpoon launcher (2d10 piercing, 120/480 range)

**Advantages:** ::
- Complete safety from water pressure
- Can carry loot back
- Mobile base of operations
- Intimidates sea creatures

**Disadvantages:** ::
- Very expensive
- Week delay (Unbound beat you there)
- Slow, visible target
- Can't enter tight spaces

:
**DM Note:** If party chooses this, Unbound already have Component when they arrive: leads to chase/heist scenario instead 

**D. DIPLOMATIC APPROACH (Free, Dangerous)**

**Negotiate with Sahuagin Baron Sshrek'thal:** ::

**Location:** Underwater caves, 5 miles offshore

##### Read Aloud:
::
{{description,note
*The sahuagin are not mindless monsters. They're an ancient civilization of shark-folk, predators yes, but intelligent, honorable by their own codes. Baron Sshrek'thal controls these waters. Nothing enters his domain without his permission. You could fight through his warriors... or you could ask nicely.*
}}

**Meeting the Baron:** ::
- **Persuasion DC 16:** Request audience
- Must bring tribute (500 gp treasure OR rare fish)
- Baron speaks Common (with hissing accent)

**Baron's Dialogue:** ::
::
{{description,note
*"Ssso. Land-walkersss sseek the drowned mansssion. Why sshould I allow thisss? The Goldsssshore betrayed usss oncccce. Made treaty, broke treaty, killed my precccesssorsss. You want my blesssing? Earn it."* 
}}

**Baron's Quest: Hunt the Aboleth**
- Deep-sea aboleth has been enslaving sahuagin
- Baron wants it dead
- **Encounter:** 1 Aboleth (CR 10) in deep trench
- If party succeeds: Baron grants safe passage
- If party fails: Must pay 2,000 gp instead

**Advantages:** ::
- Free passage through sahuagin territory
- Possible allies during dive
- Baron might provide water-breathing boon (ritual grants 24 hours)

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**Disadvantages:** ::
- Must fight CR 10 monster at level 10
- Takes extra day (Unbound get head start)
- Baron is unpredictable (might betray)

**RECOMMENDED STRATEGY:** ::

**Option 1 (Balanced):** ::
- Cast *Water Breathing* on party (self or hired)
- Buy 1-2 *Potions of Water Breathing* as backup
- Use *Potions of Swimming* for mobility
- **Total Cost:** 500-1,000 gp
- **Time:** Immediate

**Option 2 (Diplomatic):** ::
- Kill aboleth for Baron
- Get free water-breathing ritual
- Sahuagin won't interfere
- **Total Cost:** 500 gp tribute
- **Time:** +1 day

**Option 3 (Safe but Slow):** ::
- Build submersible
- Arrive late, must steal Component from Unbound
- **Total Cost:** 6,000 gp
- **Time:** +7 days (becomes heist mission)

#### THE DESCENT - UNDERWATER JOURNEY

##### Read Aloud:
::
{{description,note
*The ship rocks gently as you prepare. Twenty miles from shore, the Sundering Sea is deep blue, almost black. You can't see the bottom. The captain, a grizzled dwarf who somehow became a sailor, eyes you with mix of respect and pity. "Six hundred feet down is another world," he says. "Things down there... they don't think like surface folk. Remember: in the deep, you're not the predator anymore. Thaldros's luck go with you." Then you step off the edge and sink into darkness.*
}}


**UNDERWATER PHYSICS:** ::

**Pressure (every 200 feet):** ::
- **200 ft:** DC 13 Con save or 1d4 bludgeoning damage per hour
- **400 ft:** DC 15 Con save or 1d6 bludgeoning damage per hour
- **600 ft:** DC 17 Con save or 1d8 bludgeoning damage per hour
- *Water Breathing* negates this
- *Potions of Water Breathing* negate this

**Light & Visibility:** ::
- **0-200 ft:** Daylight penetrates, 120 ft. visibility
- **200-400 ft:** Twilight zone, 60 ft. visibility, need light sources
- **400-600 ft:** Darkness, 30 ft. visibility, torches provide 20 ft. underwater

\column

**Movement:** ::
- Normal swim speed: 15 ft. (half movement)
- Athletic swimmers (DC 10 Athletics): 20 ft.
- *Potion of Swimming*: 40 ft. swim speed
- Sea creature form: Varies (shark 50 ft., dolphin 60 ft.)

**Combat Underwater:** ::
- Melee attacks: Disadvantage (unless weapon has finesse or using trident/spear)
- Ranged attacks: Heavy disadvantage or impossible (crossbows don't work)
- Fire spells: Don't work (DM discretion on magical fire)
- Lightning spells: Everything within 10 ft. takes half damage
- Thunder spells: Work normally, very loud

**THE DESCENT - STAGED ENCOUNTERS:** ::

**DEPTH 0-200 FT: SUNLIT ZONE** ::

##### Read Aloud:
::
{{description,note
*Sunlight filters through the water in shimmering columns. Schools of colorful fish part around you. Kelp forests sway in gentle currents. It's almost beautiful... until you remember what you're descending toward.*
}}

**Encounter (Optional): Giant Octopus**

**Perception DC 14:** ::
- Notice large shape among rocks
- Giant octopus, not hostile unless provoked
- **If party careful:** Can swim past
- **If party aggressive:** Octopus attacks (CR 1)

**Peaceful Resolution (Animal Handling DC 13):** ::
::
{{description,note
*The octopus watches you with intelligent eyes. You could fight it... or you could offer it food (rations work). It accepts, changes color to match your mood, then retreats. You've made a friend. Octopi remember kindness.*
}}

**Benefit if befriended:** ::
- Octopus follows at distance
- Warns of danger (points tentacle)
- Might help in combat later (DM choice)

**DEPTH 200-400 FT: TWILIGHT ZONE**

##### Read Aloud:
::
{{description,note
*The light fades. Blues darken to purples, purples to black. You switch to torches and magical light. Their glow creates a small bubble of visibility in vast darkness. Things move at the edge of your vision, shapes, shadows, eyes that reflect your light then vanish. The water pressure increases. You feel it on your lungs, your bones. This is where most surface dwellers drown.*
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**Encounter (Mandatory): Hunter Shark**

##### Perception DC 15:
::
{{description,note
*You see it before it attacks, a sleek form circling below. Hunter shark, 15 feet of muscle and teeth. It's sizing you up, deciding if you're prey. One of you is bleeding, or wearing something shiny. The shark sees an easy meal.*
}}

**Options:** ::

**Option A - Combat:** ::
- **Hunter Shark** (CR 2)
- Attacks whoever looks weakest/bloodiest
- Hit-and-run tactics (dash past, bite, swim away)
- Flees if reduced to 15 HP or less

**Option B - Repel (Intimidation DC 14):** ::
::
{{description,note
*You spread out, make yourselves look bigger, create loud noises underwater. The shark reconsiders. You're not easy prey: too much trouble. It swims away to find something simpler.*
}}

**Option C - Distract (Throw Food):** ::
- Toss rations or fresh meat
- Shark takes bait, ignores party
- Simple, effective, costs 5 gp rations

**Option D - Nature Magic:** ::
- *Speak with Animals* lets you negotiate
- Shark wants food, not fight
- Promise it scraps from your kills
- **Animal Handling DC 12:** Shark becomes temporary ally

**DEPTH 400-600 FT: ABYSSAL APPROACH**

##### Read Aloud:
::
{{description,note
*Complete darkness. Your lights are the only illumination in a world of black. The pressure is immense, you feel it trying to crush you. Every breath is work. Temperature drops; the cold seeps into bones despite magical protection. And ahead, faintly glowing with bioluminescence... you see it. Deepwater Manor. A magnificent ruin, encrusted with coral and glowing fungi, impossibly preserved by ancient magic. Lights flicker in its windows, someone is there. The Unbound have arrived.*
}}

**RANDOM ENCOUNTER (Roll 1d8):** ::

| d8 | Encounter |
|:--:|:---------:|
|1| Swarm of Quippers |
|2| Water Elemental |
|3| Ghost of Drowned Sailor |
|4| Sahuagin Patrol |
|5| Aboleth Larva |
|6| Beautiful Coral Reef |
|7| Trapped Merman |
|8| Unbound Scouts |

**1. Swarm of Quippers (Blood in Water)** ::

##### Read Aloud:
::
{{description,note
*One of you has a cut, or accidentally nicked yourself on coral. Blood dissipates into water. And then they come: HUNDREDS of tiny piranha-like fish, drawn to blood-scent like sharks.*
}}

- **Swarm of Quippers** (CR 1)
- Attacks bleeding creature
- Deals ongoing damage (2d6 per round)
- Drives away with *Thunderwave* or similar AOE
- **Prevention:** Don't bleed underwater

**2. Water Elemental (Territorial Guardian)** ::

##### Read Aloud:
::
{{description,note
*The water itself attacks. It coalesces into a roughly humanoid form, fifteen feet tall, made entirely of swirling currents. Ancient guardian of the deep. You've entered its territory.*
}}

- **Water Elemental** (CR 5)
- Defends its domain
- Not evil, just territorial
- **Persuasion DC 16:** Explain your mission, it lets you pass
- **If fought:** Uses Whelm ability (DC 15 Str save or engulfed)

**3. Ghost of Drowned Sailor** ::

##### Read Aloud:
::
{{description,note
*A figure floats toward you: translucent, waterlogged, dead eyes staring. The ghost of someone who drowned here. It reaches out, not threatening, but pleading. It wants something.*
}}

- **Ghost** (CR 4)
- Drowned Deepwater servant
- Wants justice for house's destruction
- Can provide information about manor layout
- **Persuasion DC 14:** Promise to honor Deepwater memory
- **If promised:** Ghost becomes ally, warns of traps

**4. Sahuagin Patrol (Territorial Natives)** ::

##### Read Aloud:
::
{{description,note
*Shark-men. Four of them, armed with tridents and coral armor. They spread out in hunting formation. Their priestess raises a clawed hand, signal to halt. "You trespashhh," she hisses. "Explain or die."*
}}

- 4 **Sahuagin** (CR 1/2 each)
- 1 **Sahuagin Priestess** (CR 2)
- Territorial, suspicious
- **Persuasion DC 14:** Explain mission, pay 100 gp toll

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

- **If befriended Baron:** They salute, let you pass
- **If attacked:** Fight to death, call reinforcements

**Priestess Dialogue:** *"Dark onesss entered the mansssion two daysss ago. Many dark oness. They ssspeak of ssshadows and ending. We no go there. Cursssed place. You enter, you die. We warned you."* ::

**5. Aboleth Larva (Horror from Deep)** ::

##### Read Aloud:
::
{{description,note
*Something moves in the darkness beyond your light, something VAST. You catch glimpses: rubbery skin, tentacles, too many eyes. An aboleth, ancient and terrible. But it's not attacking. It's just... watching. Judging. Then it glides past, ignoring you like ants beneath a boot.*
}}

- **Aboleth** (CR 10) - doesn't attack
- Party is beneath its notice (for now)
- Deeply unsettling encounter
- **Wisdom save DC 14** or frightened 1 minute
- Reminder: party isn't apex predator here

**6. Beautiful Coral Reef (Safe Harbor)** ::

##### Read Aloud:
::
{{description,note
*Amidst the darkness, you find beauty. A coral reef somehow thriving at this depth, glowing with gentle bioluminescence. Fish dart between branches. It's peaceful, safe. A moment of grace in the deep.*
}}

- No encounter (peaceful rest)
- Can harvest medicinal kelp (**Medicine DC 12:** 2d4+4 HP healing)
- Safe short rest location
- Peaceful music, describe beauty

**7. Trapped Merman (Moral Choice)** ::

##### Read Aloud:
::
{{description,note
*You hear sobbing, impossible underwater, but there it is. A merman, young, caught in an old fishing net wrapped around rocks. He's been here for hours, maybe days. Panicking, exhausting himself. Without help, he'll drown. With help... well, you don't know him. Do you have time for mercy?*
}}

- Merman can't escape alone
- **Athletics DC 13:** Cut him free (takes 10 minutes)
- **If saved:** Gives *Pearl of Power* as thanks (his family heirloom)
- **If ignored:** He drowns, haunts party as ghost later
- **Moral test:** Do heroes stop to help?

\column

**8. Unbound Scouts (Enemy Outriders)** ::

##### Read Aloud:
::
{{description,note
*Two figures in dark armor, adapted for water, patrol the approach to Deepwater Manor. Unbound scouts. They spot you. One reaches for a horn. If he blows it, reinforcements will come. You have seconds to decide.*
}}

- 2 **Unbound Underwater Scouts** (use Bandit Captain stats, CR 2 each)
- Will alert main force if not stopped
- **Stealth DC 16:** Ambush them
- **Intimidation DC 14:** Make them flee
- **Combat:** Must kill/incapacitate in 2 rounds or alarm raised

**If Alarm Raised:** ::
- Deepwater Manor goes on high alert
- Lose surprise
- Unbound prepare ambush
- Quest 3.2 becomes much harder

**ARRIVAL AT DEEPWATER MANOR:** ::

##### Read Aloud:
::
{{description,note
*You've reached it. Deepwater Manor rises from the sea floor like a palace from myth. Four stories of marble and coral, windows glowing with bioluminescent fungi, towers still standing despite centuries underwater. The Deepwater crest (a golden ship on blue field) hangs above the main gates, barely visible through algae. And there, tied to broken pillars: Unbound submarines. Three of them. They're here. Inside. Searching for the same prize you seek.*
:
*The gates stand open. Welcoming. Or warning. Hard to tell which.*
}}


**FINAL APPROACH OPTIONS:** ::

**Option A - Main Entrance:** ::
- Most direct
- Likely guarded
- Front door approach

**Option B - Servants' Entrance:** ::
- **Perception DC 15:** Find side entrance
- Less guarded
- Leads through kitchens

**Option C - Shattered Window:** ::
- Second floor, broken window
- **Athletics DC 13:** Climb up
- Bypasses ground floor

**Option D - Submersible Assault:** ::
- If party has submersible
- Ram through wall (loud, aggressive)
- Starts encounter immediately

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**QUEST 3.1 COMPLETE:** ::

**Party Achieves:** ::
- Reached Deepwater Manor alive
- Navigated underwater environment
- (Possibly) made allies/enemies
- Ready to enter dungeon

**XP:** 2,500 XP (survival and encounters) ::

**Sets Up Quest 3.2:** ::
- Dungeon infiltration
- Race against Unbound
- Retrieve Third Component
- Avoid drowning in haunted ruin

### Quest 3.2: Deepwater Manor (Level 11-12)

**Location:** Sunken estate in the drowned city of Palace Port, 600 feet underwater  
**Difficulty:** DEADLY (CR 6-7 per PC)  
:
**This is Act III's haunted underwater dungeon**

#### DUNGEON OVERVIEW

**History:** Raised in an age before the Worldrend by House Deepwater, masters of water magic charged with guarding the Void Fragment, the Third Component. The estate was built to endure beneath the waves, hidden from the world. In that age it was no lonely ruin but the seat of House Deepwater at the heart of Palace Port, the family's harbor-city on the old coast. When the Worldrend split the continents, the sea swallowed Palace Port whole, manor and city and everyone in it. House Deepwater drowned at their posts, and their ghosts still keep the ancient vow, guarding the Third Component through the long centuries since.

Forty-three years ago the drowned tomb took in new dead. When Prince Aldric massacred the Goldshore Keepers and seized the Flame Heart, a handful of Keepers and Blackwood loyalists escaped the slaughter. Hunted, certain the Crown meant to erase every guardian bloodline, they fled to the one refuge they knew still held a Component and its old protective magic: this sunken sanctuary. They never surfaced again. Their ghosts linger among the ancient Deepwater dead, and unlike the old guardians, they remember exactly who wronged them, and they can prove it. The manor thus holds two griefs at once: House Deepwater, lost to the Worldrend, and the Goldshore refugees, lost to a living king.

**Current Status:** ::
- Unbound arrived 2 days ago
- Have cleared ground floor
- Currently searching upper levels
- Haven't found Component (it's hidden)

**Dungeon Features:** ::
- **Water-Filled:** All areas flooded
- **Lighting:** Bioluminescent fungi, dim light everywhere
- **Visibility:** 30 ft. standard, 60 ft. in open areas
- **Magic:** Anti-teleportation wards (can't *Dimension Door* in/out)
- **Temperature:** 40°F (cold water, DC 10 Con save/hour or exhaustion without protection)

**Map:** 12 areas across 3 floors + vault sublevel ::

#### ENTRANCE: THE SHATTERED GATES

##### Read Aloud:
::
{{description,note
*The gates of Deepwater Manor hang open like a mouth awaiting prey. Coral has claimed the bronze doors, but you can still see the house crest, a golden ship sailing blue seas, now tarnished and covered in algae. Beyond the gates, you glimpse a grand foyer lit by eerie bioluminescence. Something moves in the darkness. Something large.*
}}

**Perception DC 14:** ::
- Two humanoid figures among coral
- Moving in patrol pattern
- Former guards, corrupted by centuries underwater

#### GM1: THE GRAND FOYER

##### Read Aloud:
::
{{description,note
*You enter a once-magnificent foyer. A grand staircase spirals upward, now home to schools of fish. Marble columns support a ceiling lost in darkness. The floor is mosaic, depictions of Deepwater history, half-buried in silt. And coiled among the columns, two creatures that might have once been men. Merrow. Corrupted guards, bound to this place even in death.*
}}

**Encounter:** 2 **Merrow** (CR 2 each)

**Merrow Guard Corruption:** ::
- Were House Deepwater's honor guard
- Drowned when manor flooded
- Cursed by necromantic magic to guard forever
- Attack intruders on sight
- Speak Common but only repeat: *"The house is closed. No visitors. Turn back."*

**Tactics:** ::
- Use columns for cover
- One engages melee, other throws harpoons (30/120 range)
- Fight until destroyed
- Don't pursue fleeing enemies (bound to foyer)

**Loot:** ::
- 2 masterwork tridents (300 gp each)
- Deepwater guard insignia (can be used to bluff identity)
- 30 gp in waterlogged coins

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**Alternative - Bluff (Deception DC 16):** *"We're here on Deepwater business. Official business."* ::
- Show guard insignia (if have one from elsewhere)
- Merrow are stupid; might believe it
- **Success:** They salute, let you pass
- **Failure:** Attack as normal

**XP:** 900 XP ::

#### GM2: THE DROWNED COURTYARD

##### Read Aloud:
::
{{description,note
*The foyer opens to an inner courtyard, once open to sky, now open to ocean. Broken statues of Deepwater ancestors stand sentinel: arms missing, faces eroded. At the courtyard's center, impossibly, a fountain still flows. Water within water, magical spring still active after twelve centuries. Schools of colorful fish dart between the statues like living jewels.*
}}

**Trap: Fountain Glyph**

##### Investigation DC 17:
::
{{description,note
*Runes carved around fountain's base. Ancient, dangerous. This is a *Glyph of Warding*, set to trigger if anyone drinks from fountain or takes something from it.*
}}

**Arcana DC 15:** ::
- Glyph type: Thunder damage
- Trigger: Disturbance of fountain
- Can be *Dispelled* (DC 17)
- Or bypassed (don't trigger it)

**If Triggered:** ::
- **Thunder explosion:** 5d8 thunder damage, 20 ft. radius
- **Dexterity save DC 19:** Half damage on success
- Everyone deafened 1 minute
- LOUD. Alerts Unbound to party presence

**Hidden Treasure (Investigation DC 16):** ::
- **Beneath fountain** (if glyph bypassed)
- **Necklace of Adaptation** (SRD 5.1, breathe in any environment)
- Worth 1,200 gp
- Also 8 pearls (100 gp each)

**Peaceful Moment:** ::
If party takes time to rest here without triggering trap, describe beauty: ::
{{description,note
*"The fish seem unafraid. One brushes against your hand, curious, gentle. For a moment, you forget the danger. This place was someone's home. A family lived here, loved here. Before they died screaming."*
}}
\column
#### GM3: THE BALLROOM OF WHISPERS

##### Read Aloud:
::
{{description,note
*You enter what must have been the ballroom, a vast chamber with massive windows, cracked but not shattered. Moonlight filters down through hundreds of feet of water, casting rippling patterns across marble floors. If you listen carefully, you hear... music. Faint, ghostly, a waltz played on instruments that drowned an age ago. And then you see them: shadows. Dozens of shadows, dancing to music only they remember.*
}}

**Encounter:** 8 **Shadows** (CR 1/2 each) + 2 **Wraiths** (CR 5 each)

**The Deepwater Ghosts:** ::
- Spirits of family and servants who died here
- Trapped by unfinished business
- Don't immediately attack. Dance first
- Become hostile when living disturb their ball

**Triggering Combat:** ::
- Any aggressive action
- Attempting to leave ballroom
- Speaking loudly
- **Stealth DC 15:** Can sneak through without disturbing

**If Combat Begins:** ::

##### Read Aloud:
:
{{description,note
*The music stops. As one, every shadow turns toward you. No faces, no features, just DARKNESS in roughly human shape. And the two wraiths, former lord and lady of the house, drift forward. Lady Deepwater's voice echoes: "You dare disturb our eternal dance? Then JOIN US. Forever."*
}}

**Tactics:** ::
- **Shadows:** Swarm weakest-looking target, Strength drain
- **Wraiths:** Use *Incorporeal Movement* to phase through walls
- Lady Deepwater focuses on spellcasters
- Lord Deepwater focuses on warriors
- Both use *Life Drain* ability aggressively

**Special Mechanics:** ::
- Underwater combat penalties apply
- Shadows are invisible in darkness (Perception DC 14 to spot)
- Wraiths can possess (DC 14 Charisma save)

**Alternative - Respectful Approach (Persuasion DC 16):** ::

Before disturbing them:
{{description,note 
*"Lord and Lady Deepwater. We come seeking to honor your sacrifice. We know the truth. You died protecting the Component. We seek to finish what you started."* 
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**If Successful:** ::
- Music stops gently
- Lady Deepwater speaks: *"Truth-seekers? How rare. How... refreshing. We died to protect what you seek. Can you swear you'll use it well?"*
- Must swear oath (binding)
- Ghosts grant passage
- Give information about Component location
- **Bonus:** Wraiths will aid in one combat later (DM choice)

**Loot (If defeated):** ::
- **Ring of Protection** (worn by Lord Deepwater's wraith)
- **Brooch of Shielding** (worn by Lady Deepwater)
- 120 gp in jewelry (waterlogged but salvageable)
- **Family Portrait** in locket (plot item, a Goldshore Keeper's relic proving the Keepers were murdered, not lost to plague)

**XP:** 4,400 XP (or 2,200 if peacefully resolved) ::

#### GM4: THE SERVANT QUARTERS

##### Read Aloud:
::
{{description,note
*A long hallway lined with small doors, servants' chambers. Most are empty, furniture rotted or claimed by sea life. But one door hangs open, and inside... you see recent activity. Bedrolls (waterproof), supplies, alchemical heating stones. Someone camped here recently. The Unbound.*
}}

**Investigation DC 13:** ::
- Unbound were here 1 day ago
- Left supplies (might return)
- 6 bedrolls = 6 soldiers
- Notes in Infernal (plans to search upper floors)

**Trap - Alarm Spell:** ::
- **Perception DC 16:** Notice magical trigger at door
- *Alarm* spell cast by Unbound
- If triggered: Alerts Unbound on floors above
- Can be *Dispelled* (DC 14)

**If Alarm Triggered:** 10 minutes later, 6 **Unbound Soldiers** arrive (Scout stats, CR 1/2 each) ::
- "*Captain Voidcaller said there might be followers! Kill them!*"
- Not elite troops, but dangerous in numbers

**Loot (Unbound Supplies):** ::
- 6 *Potions of Water Breathing* (1 hour each)
- 4 *Potions of Greater Healing*
- 500 gp in coin
- Unbound journal (mentions Captain Voidcaller is leading search)
\column
#### GM5: THE LIBRARY OF DEPTHS

##### Read Aloud:
::
{{description,note
*This chamber was a library. Shelves tower from floor to ceiling, and impossibly, some books remain intact. Preserved by waterproof enchantments. Tomes float gently in the current, titles visible in luminescent ink. The knowledge of House Deepwater, still legible after an age beneath the sea. And at the reading table, a ghost sits, endlessly turning pages of a book that dissolved long ago.*
}}


**Encounter:** 1 **Ghost** (CR 4) - Goldshore Keeper (drowned refugee)

**The Scholar Ghost:** ::
- Named Nereus, a Goldshore Keeper who fled here 43 years ago
- Not immediately hostile
- Obsessed with recording truth
- Will talk if approached respectfully

**Nereus's Dialogue:**  ::
::
{{description,note
*"Ah. Living visitors. It has been long years since any drew breath in this drowned place. I am Nereus, once a Keeper of the Goldshore vaults, before Prince Aldric's men came for us. I fled here with the truth, and here I have kept it. Have you come for the truth? Or for the treasure? Most come for treasure. They die for it. But you... you have the look of truth-seekers. Perhaps I'll help you. Perhaps."* 
}}

**Persuasion DC 14 (Asking for Help):** ::
::
{{description,note
*"The Component? Yes, I know where it is. But first, answer my question: WHO murdered the Goldshore Keepers and framed House Blackwood? If you know the truth, I'll guide you. If you lie, I'll drain your souls."* 
}}

**Correct Answer:** ::
- "Prince Aldric, son of King Aldric III"
- Must also mention: "He framed House Blackwood"
- **If correct:** Nereus weeps translucent tears, then helps

**Nereus's Help (If Earned):** ::
- Tells Component location (GM10)
- Warns about traps (GM9)
- Gives magical book: **Manual of Quickness of Action** (SRD 5.1, +2 Dex after reading)
- Will warn if Unbound approach

**If Wrong Answer or Attacked:** ::
- Nereus becomes hostile
- Uses *Possession* immediately (DC 13 Charisma save)
- Fights to "death"
- No help given

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**Loot:** ::
- Waterproof books (50 gp each, 10 available)
- **The Keeper's Testament** (Nereus's record of Prince Aldric's crime; proof of House Blackwood's innocence)
- **Manual of Quickness of Action** (if Nereus helps)

**XP:** 1,100 XP (or 0 if befriended) ::

#### GM6: THE KITCHENS (SHORTCUT ROUTE)

##### Read Aloud:
::
{{description,note
*Deepwater Manor's kitchens are vast, designed to serve grand feasts. Now, eels nest in the ovens and crabs pick through ghostly pantries. A service staircase leads upward to second floor. Faster route than main stairs, but narrow, easily defended.*
}}

**Navigation Choice:** ::
- **Main stairs:** Visible, wide, likely watched
- **Service stairs:** Hidden, narrow, might be trapped

**If Take Service Stairs:** ::
- **Perception DC 15:** Notice tripwire
- Unbound set trap (falling nets, DC 14 Dex save or restrained)
- Can bypass with careful movement (DC 13 Stealth)

**Benefit:** Bypass GM7 encounter if using service stairs ::

#### GM7: THE GRAND STAIRCASE (Main Route)

##### Read Aloud:
::
{{description,note
*The main staircase spirals upward through the manor's heart. Once magnificent, now claimed by coral and barnacles. Each step treacherous. Slippery, some cracked. And waiting above, silhouetted against bioluminescent light, you see them: Unbound soldiers, weapons drawn.*
}}

**Encounter:** 6 **Unbound Soldiers** (Scout stats, CR 1/2 each; the Unbound sent divers and veterans on this expedition, not the CR 1/8 rank and file of Act I) + 1 **Unbound Champion** (CR 3)

**Dialogue (Champion):** ::
::
{{description,note
*"That's far enough! You're trespassing in Unbound territory! The Component belongs to Lord Shadows! Surrender now, or: "* :
:
*(Party can interrupt, negotiate, or attack)*
}}
**Negotiation Options:** ::

**Intimidation DC 15:** *"We've killed everyone you've sent. Stand aside or join them."* ::
- **Success:** Soldiers flee, Champion reluctantly steps aside
- **Failure:** Combat begins

**Deception DC 16:** *"We're reinforcements from Raven's Keep! Let us pass!"* ::
- **Success:** Confused soldiers let party pass, then realize deception 5 minutes later
- **Failure:** *"Liars! Attack!"*

**Persuasion DC 18:** *"Your cause is just, but this artifact is too dangerous. Help us destroy it properly."* ::
- **Success:** Champion hesitates, orders soldiers to stand down, wishes you luck
- **Failure:** *"Pretty words from servants of corrupt kings! Die!"*

**Combat Tactics:** ::
- Champion fights at top of stairs (high ground advantage)
- Soldiers throw javelins (30/120 range)
- Use stairs as choke point
- Call for reinforcements if losing (6 more soldiers arrive in 3 rounds)

**Loot:** ::
- +1 Battleaxe (Champion's weapon)
- 6 javelins
- 200 gp
- Orders from Captain Voidcaller (confirms he's searching third floor)

**XP:** 1,300 XP, or 1,900 if the reinforcements arrive ::
:
#### GM8: THE VAULT APPROACH - VOIDCALLER'S AMBUSH

**Location:** Third floor, hallway to vault

##### Read Aloud:
::
{{description,note
*You reach the third floor. The hallway ahead leads to a massive vault door. Deepwater crest emblazoned in gold. But between you and it... carnage. Bodies float in the water. Sahuagin warriors, dead for hours. Unbound soldiers, torn apart. And standing amidst the slaughter, waiting, is a figure you recognize: Captain Malthus Voidcaller. Behind him, Sister Mortua and six elite Unbound warriors. They were expecting you.*
}}


**MAJOR BOSS ENCOUNTER:** ::

**Enemies:** ::
- 1 **Captain Malthus Voidcaller** (CR 13)
- 1 **Sister Mortua** (CR 11)
- 6 **Unbound Grave Knights** (CR 5 each, veteran statistics with necrotic weapon damage)

**Encounter Budget:** 28,000 XP, roughly 42,000 adjusted for eight combatants, against a Deadly threshold of 14,400 for four 11th-level PCs. This is close to three times Deadly as one initiative

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**FRAMING - MASS BATTLE, THREE WAVES:** ::
The hallway is 30 feet wide and Malthus has arranged his people to hold it. Eight bodies do not arrive at once, and Malthus does not leave the vault door. Stage it and the roster stays intact while the load stays honest.

- **Wave 1, the phalanx.** 3 **Unbound Grave Knights** lock shields across the hallway, coral to coral. 5,400 XP raw at three creatures, x1, against Hard 9,600 and Deadly 14,400 at level 11. **The other three Knights hold the stair mouth behind the party** so nobody
retreats, and **Mortua is at the back raising *Spirit Guardians* over the front rank.** Treat her aura as terrain this wave; she does not close
- **Wave 2, the stair rank turns.** The three Knights from the stair swim up over their dead, and **Sister Mortua closes to *Blight* range and joins properly.** 5,400 plus 7,200 is 12,600 XP raw at four creatures, x1, just under Deadly. **Malthus is still at the vault door,** casting *Hold Person* into the melee and refusing to be drawn off it
- **Wave 3, the door.** **Captain Malthus Voidcaller,** with any Knights still standing. Malthus alone is 10,000 XP raw; with two survivors, 13,600, under Deadly at this level and squarely at it if the party arrives hurt. This is the fight the scene is built around and the one his surrender speech belongs to
- **Total across the three waves: 28,000 XP, the full roster, nobody cut.** What changed is that the party fights it in three pieces instead of eight at once
- **Underwater is the pressure, not the numbers.** Melee at disadvantage, 3D flanking and *Lightning Bolt* hitting friendlies are what make each wave bite. Do not add bodies to compensate
- **If the DM opens with all eight:** 42,000 adjusted against 14,400. Malthus's *Hold Person*, Mortua's *Spirit Guardians* and six Multiattacks land in the same round and the party drowns in the first two. Wave it

**Malthus's Opening:** ::
::
{{description,note
*"So. The persistent heroes arrive at last. I knew you'd come. You're predictable. Honorable. WEAK. Lord Shadows offers you one final chance: Join us, or die here in the depths where no one will find your corpses."* 
}}

**Party Can Respond:** ::

**If Refuse:** 
{{description,note
*"Then drown."* :: *(Attacks)*
}}
\column
**If Ask Why:** ::
::
{{description,note
*"Why? Because forty-three years ago the Crown spent my family's village to buy a line on a map, and when I said so out loud they were 'lost in a bandit raid.' I was a decorated officer. I protested, and I was silenced. I sought justice, and I was discharged. I went public, and they died. I wandered twenty-six years after that before Lord Shadows gave us purpose. What have YOUR kings given you? Lies and scraps."* 
}}

**Insight DC 16:** ::
- Malthus believes in the cause
- Not evil, desperate
- Sees party as obstacle to justice
- Will die for Corvus if needed


**COMBAT - 3D UNDERWATER BATTLE:** ::

**Battlefield:** ::
- 30 ft. wide hallway
- 20 ft. high ceiling
- Coral outcroppings (half-cover)
- Vertical space (can attack from above/below)

**Enemy Tactics:** ::

**Round 1:** ::
- **Grave Knights:** Form phalanx, advance forward
- **Malthus:** Casts *Hold Person* on primary threat (DC 17 Wisdom save)
- **Sister Mortua:** Casts *Spirit Guardians* (difficult terrain, 3d8 damage to enemies)

**Round 2-3:** ::
- Grave Knights engage melee (Multiattack, necrotic damage)
- Malthus uses *Voidblade* attacks (+2 longsword, extra necrotic)
- Mortua uses *Blight* on wounded targets (8d8 necrotic, DC 17 Con save half)

**Round 4+:** ::
- Grave Knights use *Necrotic Wave* (20 ft. radius, 4d8 necrotic)
- Malthus retreats if below 50 HP, orders tactical withdrawal
- Mortua uses *Dimension Door* to escape if critically wounded

**Special:** Underwater combat means:
- Melee attacks have disadvantage (unless character adapted)
- Movement is 3D (can flank from above)
- *Lightning Bolt* affects everyone within 10 ft. (collateral damage)

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**If Party Winning:** ::

Malthus, bloodied: ::
::
{{description,note
*"Enough! I yield! You've won. Just... just tell me: will you give the Component to the kings? Or will you actually TRY to fix this broken world?"* 
}}

**Party's Answer Matters:** ::
- **Give to kings:** Malthus dies believing party serves corruption
- **Destroy it:** Malthus respects this, dies peacefully
- **Use for justice:** Malthus smiles, *"Then perhaps... I die for nothing... or everything..."*

**If Party Losing:** ::

Malthus, victorious:
::
{{description,note
*"I'm sorry it came to this. You were worthy opponents. But Lord Shadows's justice cannot be stopped. Not by you. Not by anyone."* 
}}
- Takes Components from party
- Orders Sister Mortua to use *Dimension Door* to escape
- Leaves party alive: *"Drown slowly, heroes. Think about who you really served."*
- Party must escape collapsing manor without Component
- Act III continues, but with Unbound having all 5 Components (harder path)

**Loot (If Victory):** ::
- **Voidblade** (+2 Longsword, extra 1d8 necrotic damage, attunement)
- **Amulet of the Black Hand** (Sister Mortua's holy symbol, +2 spell save DC for necromancy spells, attunement)
- **Potion of Greater Healing** x6
- **Scroll of Resurrection** (7th level)
- 800 gp in gems
- **Malthus's Journal** (reveals Corvus will assemble the World-Splitter at the Primordial Rift, and that the Unbound army is already gathering there)

**XP:** 15,000 XP (divided among party) ::

#### GM9: THE FALSE VAULT

##### Read Aloud:
::
{{description,note
*Beyond the carnage, you reach the vault. Deepwater crest gleams in bioluminescent light. The door stands open, Unbound already breached it. Inside, you see a circular chamber, pristine marble, single pedestal at center. And on that pedestal, glowing softly: a crystal. It looks... too easy.*
}}

##### Perception DC 16:
::
{{description,note
*Something's wrong. The dust pattern, the crystal's position: this feels staged. Like a trap.*
}}

##### Arcana DC 17:
::
{{description,note
*That crystal radiates explosive magic. *Explosive Runes*. Someone WANTS you to take it.*
}}


##### Investigation DC 15:
::
{{description,note
*Looking closer at walls: scorch marks. Someone triggered this before, survived barely. Unbound corpse in corner, half-melted by explosion.*
}}

---

**The Trap:** ::

If anyone touches crystal:
- **Explosion:** 10d10 force damage, 20 ft. radius
- **Dexterity save DC 18:** Half damage
- LOUD (alerts anything nearby)
- Destroys false vault

**Disarming:** ::
- *Dispel Magic* DC 18
- Thieves' Tools DC 20
- *Counterspell* when touching (reaction)
- Or just DON'T TOUCH IT

**Finding True Vault (Investigation DC 18):** ::

{{description,note
*The back wall has inconsistent stonework. Water pressure patterns wrong. There's a secret door here.*
}}
**Opening Secret Door:** ::
- Push specific stone (if found)
- Or *Knock* spell
- Or break through (loud, alerts danger)

{{description,note
*Behind false vault, true vault awaits. Much smaller, more secretive. This is where Deepwaters hid their greatest treasure.*
}}


#### GM10: THE TRUE VAULT - FINAL COMPONENT

##### Read Aloud:
::
{{description,note
*The true vault is small, intimate. Three pedestals form a triangle, each carved with protective runes. At their center, on a fourth pedestal: the Third Component. It glows blue-green, pulsing like a heartbeat, radiating cold that even underwater you can feel. And hovering above it, translucent and terrible, is a figure: Lady Nerida Deepwater, matriarch of the house, wearing spectral armor and wielding a sword of pure water. She looks at you with eyes both sad and dangerous.*
}}
{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

{{monster,frame,wide
## Deepwater Ancestral Spirit (Lady Nerida)
*Large undead, lawful neutral*
___
**Armor Class** :: 17 (spectral armor)
**Hit Points** :: 136 (16d10 + 48)
**Speed** :: 0 ft., fly 60 ft. (hover)
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|16 (+3)|20 (+5)|16 (+3)|17 (+3)|18 (+4)|20 (+5)|
___

***Saves.*** Dex +9, Wis +8, Cha +9
**Skills** :: Insight +8, Perception +8, History +7
**Damage Resistances** :: Acid, fire, lightning, thunder; B/P/S from nonmagical
**Damage Immunities** :: Cold, necrotic, poison
**Condition Immunities** :: Charmed, exhaustion, frightened, grappled, paralyzed, petrified, poisoned, prone, restrained
**Senses** :: Darkvision 120 ft., Passive Perception 18
**Languages** :: Common, Aquan, Elvish
**Challenge** :: 10 (5,900 XP)
___

***TRAITS.*** 

***Incorporeal Movement.*** Move through objects/creatures (5 force damage if ends turn inside).

***Guardian's Duty.*** Advantage on attacks vs. creatures touching Component.

***Rejuvenation.*** If destroyed, reforms in 1d4 days unless properly laid to rest.
### ACTIONS
**Multiattack** :: Three spectral sword attacks.
**Spectral Sword** :: Melee Weapon +9, reach 10 ft. *Hit: 2d8+5 force + 2d8 cold damage.*
**Freezing Breath (Recharge 5-6)** :: 30 ft. cone, DC 17 Con save.
**Fail** :: 8d8 cold damage, restrained by ice (DC 17 Str check to break).
**Success** :: Half damage, not restrained.
**Ancestral Wrath (1/Day)** :: For 1 minute:
- All attacks +2d10 radiant damage
- Advantage on all attack rolls
- Resistance to all damage
### REACTIONS
**Guardian's Shield** :: When ally within 30 ft. attacked, impose disadvantage.
### LEGENDARY ACTIONS (3/Turn):
**- Attack** :: One sword attack.
**- Freezing Touch (Costs 2)** :: Reach 10 ft., DC 17 Con save, 4d8 cold + speed halved.
**- Summon Waters (Costs 3)** :: *Control Water* effect centered on self.
}}

**ENCOUNTER:** 1 **Deepwater Ancestral Spirit** (CR 10)

**Lady Nerida's Opening:** ::

She doesn't attack immediately. Instead:
::
{{description,note
*"STOP. State your name, your house, and your purpose. I am Lady Nerida Deepwater, guardian of the Third Component, protector of the sacred covenant. My family died defending this. I will not yield it to thieves or fools. Speak truly, or face my wrath."* 
}}

**RESOLUTION OPTIONS:** ::

**OPTION A: COMBAT** (Deadly Encounter)

If party attacks or refuses to answer:
*"Then you choose death. So be it."* ::
**Tactics:** ::
- Lady Nerida uses *Freezing Breath* immediately (tries to restrain multiple PCs)
- Focuses on whoever approaches Component
- Uses *Ancestral Wrath* at half HP
- Fights to "death" without mercy
- Uses legendary actions every round
- *Summon Waters* to create difficult terrain

**This is HARD FIGHT for level 11-12 party.** ::

**OPTION B: PERSUASION** (DC 18 Charisma) ::

Explain purpose honestly:
*"Lady Deepwater, we seek to honor your sacrifice. Your family died protecting this Component from those who'd misuse it. We're trying to prevent the World-Splitter's assembly, or if it must be assembled, ensure it's used justly. We're not thieves. We're finishing what you started."* ::
**If Successful:** *"You speak with conviction. I... I've waited so long for someone worthy. My own house drowned when the Worldrend swallowed these halls, an age ago, and we have kept this fragment through every silent century since. But mine is not the only grief here. Forty-three years past, the Goldshore Keepers came fleeing Prince Aldric's knives, and died in my halls carrying the truth of it. I gave them shelter. I watched them fade. Their cause is mine now. Tell me: what will you do with the Component, and with what they died to prove?"* ::

**Party Must Answer:** ::
- **Destroy it:** *"Wise, but can you? These are Primordial artifacts."*
- **Hide it:** *"Cowardice. It'll be found again."*
- **Use it for justice:** *"Dangerous. Who decides what's just?"*

**Lady Nerida's Decision:** ::
::
{{description,note
*"I will allow you to take it. But I bind you with an oath: you will NOT let it fall into the hands of corrupt kings. If you break this oath, I will hunt you across planes of existence. Swear it."* 
}}

**If Party Swears:** ::
- She allows Component removal
- Gives blessing (Advantage on one save in next 24 hours)

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

- Fades away peacefully: *"Thank you. Tell the world... House Blackwood and the Keepers were innocent."*

**OPTION C: HISTORICAL KNOWLEDGE** (DC 20 History) ::

Demonstrate knowledge of Deepwater history:
*"Lady Nerida, your house guarded the Void Fragment since before the Worldrend, and you gave the Goldshore Keepers refuge when Prince Aldric hunted them. They died in your halls, framed alongside House Blackwood, for a truth the kingdoms wanted buried. We carry that truth now. We mean to expose it."* ::

**If Successful:** ::
::
{{description,note
*"You... you know? Someone KNOWS? After all this time?"*
:
*(Begins weeping spectral tears)* 
:
*"I thought we'd be forgotten. Erased. That our deaths meant nothing. You've given me hope. Take the Component. Use it to reveal the truth. That's all I ever wanted."*
}}
- Gives Component willingly
- Also gives **Deepwater Signet Ring** (token of the ancient guardians' blessing)
- Teaches party *Deepwater Water Shield* technique (reaction: gain +5 AC vs one attack, 3/day)


**OPTION D: SHOW EVIDENCE** ::

If party has:
- Arcturus's testimony (written or remembered)
- Lord Shadows/Corvus's journal
- Any Deepwater or Blackwood artifact

{{description,note
*"This... this is from Arcturus? The High Mage survived? He witnessed it? And this journal... from young Corvus? He lived? The Blackwood boy survived?"* 
:
*(Examines evidence)*
:
*"Then our vigil wasn't meaningless. The truth survives. Take the Component. And when you face Corvus Blackwood, tell him: Lady Nerida Deepwater kept faith to the end. Our houses all paid for guarding these fragments, mine to the Worldrend and the Keepers I sheltered to the Crown that hunted them. Tell him he is not alone in his grief."* 
}}

**TAKING THE COMPONENT:** ::

##### Read Aloud:
::
{{description,note
*You approach the pedestal. The Third Component thrums with power, cold, ancient, terrible. You can FEEL its potential. This fragment, combined with the other two, could crack continents, reshape the world, unmake kingdoms. And now it's yours. You lift it carefully, and immediately, the manor SHUDDERS.*
}}

#### ESCAPE SEQUENCE - MANOR COLLAPSE!

##### Read Aloud:
::
{{description,note
*The instant you remove the Component, something breaks. The magic sustaining Deepwater Manor, keeping it preserved, keeping it whole, FAILS. Cracks spider across walls. Ceiling chunks fall. Water pressure, held back since the Worldrend, rushes in. The entire structure is COLLAPSING. You have minutes, maybe seconds, to reach the surface. RUN!*
}}

| d6 | Escape Mechanic |
|:--:|:---------------:|
|1-2| Falling Debris |
|3-4| Blocked Path |
|5-6| Clear Path |

**ESCAPE MECHANICS:** ::

**12 Rounds to Surface** (600 feet at 50 ft./round swim speed)

Each round, roll 1d6:

| d6 | 

**1-2: FALLING DEBRIS**
{{description,note
*Chunks of marble and coral rain down from collapsing ceiling!*
}}
- **Dexterity save DC 15**
- Fail: 3d10 bludgeoning damage
- Success: Half damage, avoid major debris

**3-4: BLOCKED PATH**
{{description,note
*A support column collapses, blocking your escape route!*
}}
- **Strength check DC 15** (group check, half must succeed)
- Success: Clear debris, continue
- Failure: Must find alternate route, lose 1 round

**5-6: CLEAR PATH**
{{description,note
*Lucky break. Corridor ahead is still intact. SWIM!*
}}
- No check needed, make progress


**SPECIAL EVENTS (DM's Choice):** ::

**Event 1: Trapped Unbound Soldier** ::
{{description,note
*You pass an Unbound soldier trapped under rubble, reaching out desperately. He's your enemy... but he's drowning. Do you stop to help?*
}}
- Saving him: Takes 1 round, lose progress
- He survives: *"Why did you save me?"* Confusion, potential future ally
- Ignore him: He drowns, party continues

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**Event 2: Deepwater Ghosts Aid** ::
If party honored the Deepwaters:
{{description,note
*Ghostly hands guide you through darkness, showing safe path. Lady Nerida's voice: "This way, champions of truth. Hurry!"*
}}
- Advantage on next escape check

**Event 3: Component Attracts Danger** ::
::
{{description,note
*The Component's power draws a deep-sea horror. Massive shadow on periphery of vision. It's not attacking yet, but it's FOLLOWING.*
}}
- Foreshadows future danger
- Component radiates power, can be tracked

**SUCCESS - REACHING SURFACE:** ::

##### Read Aloud:
::
{{description,note
*You kick upward with desperate strength. 200 feet. 100 feet. 50 feet. The water lightens from black to dark blue. You can see sunlight above, watery and distant but THERE. Final push! You break the surface, gasping, lungs burning, hearts racing. Behind you, Deepwater Manor collapses entirely, an age of history gone in minutes. But you have the Third Component. Mission complete.*
}}

**XP:** 8,000 XP (survival bonus) ::

**QUEST 3.2 COMPLETE:** ::

**Party Achieves:** ::
- Retrieved Third Component
- Survived deadly dungeon
- Defeated (or befriended) Deepwater spirits
- Stopped Unbound from getting Component (or they got away)
- Learned more truth about conspiracy

**Party Now Has:** ::
- All 3 World-Splitter Components (if successful in Acts I-II)
- OR 2 Components (if Unbound escaped with one)
- Proof of the Keepers' murder (and House Blackwood's innocence)
- Knowledge of Corvus's plans (from journal)

**Sets Up Quest 3.3:** ::
- Corvus knows party has Components
- Is massing the Unbound at the Primordial Rift for the assembly
- Race against time
- Must decide: stop him, join him, or find alternative

**If Failed Escape:** Trapped in collapsed section, requires 2d4 hours to dig out (if allies on surface can help) ::

\column

**Loot from Vault:** ::
- **Third Component** (plot critical)
- **Deepwater Ancestral Blade** (+2 longsword, *Frost Brand* properties)
- **Crown of the Depths** (legendary, grants water breathing, swim speed 60 ft., advantage on Charisma checks underwater)
- **Treasure Hoard:** 10,000 gp, 2d4 gems (1,000 gp each), 2d4 magic items (roll on the treasure tables in the SRD 5.1)

**XP:** 5,900 XP (Spirit) + 8,000 XP (escape) ::

### Quest 3.3: The Assembly (Level 13)

**Hook:** With three Components secured, heroes face a choice with no clean answer in it. The World-Splitter pieces pulse with power. Everyone wants them, kings, gods, rebels, scholars. What will the heroes do? 
:
**Location:** Various (Consultation Phase) → Kaer Thandros (Decision Point)

---

#### THE COMPONENTS IN YOUR POSSESSION

##### Read Aloud:
::
{{description,note
*You've done it. Against impossible odds, you've secured three of the five World-Splitter Components. They sit before you now, each in protective casings, each pulsing with ancient power that makes your teeth ache. The Shadow Shard, the Flame Heart, and the Void Fragment. The other two are still out of Lord Shadows's hands: the Stone Crown sits in the royal treasury on a helm the King wears without knowing what it is, and the Storm Eye is across the sea with the Aethorian Guardians. United, all five could crack continents. Even these three are world-ending weapons. What do you do with artifacts that gods fear?*
}}

---

#### CONSULTATION PHASE - SEEKING COUNSEL

**The Problem:** Components can't be easily destroyed, hidden, or controlled. Every option has consequences. Heroes must consult allies to understand their choices.

---

**ALLY A: PROFESSOR MIRANDA QUESTSEEKER**

**Location:** Silverpine Magical Academy

##### Read Aloud:
::
{{description,note
*Miranda's laboratory is chaos: every surface covered in notes, diagrams, arcane formulas. She's been studying the Components obsessively since you retrieved them. Coffee-stained research papers flutter in magical wind. She looks up as you enter, eyes wild with discovery and terror.*
}}
{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**Miranda's Analysis:** ::
::
{{description,note
*"I've spent 72 hours studying these things. No sleep. Couldn't sleep. Do you know what these ARE? They're not just weapons: they're fragments of reality's source code. Primordial essence, crystallized. The building blocks of existence.* 
:
*(Gestures at equations)*
:
*I've tried everything. Fire? They absorb it. Acid? Neutralized. I hit one with a *Disintegrate* spell. It LAUGHED at me. Metaphorically. Separated, these cannot be destroyed at all. Not by mortal magic, not by divine intervention, not by anything the archives record anyone attempting.* 
:
*(Pause)*
:
*But assembled? Together? They form a complete artifact. And complete artifacts CAN be destroyed: from within. You'd have to activate the World-Splitter, then overload it before it triggers the Worldrend. A one-second window. Miss it, and you crack the continent. No pressure.*
:
*(Looks at you seriously)*
:
*My recommendation? Don't assemble them. Ever. Hide them separately. Bury them where no one can find them. Because if someone DOES assemble them, even with good intentions, the temptation to USE them will be overwhelming. That much power corrupts everything.*" 
}}

**Insight DC 14:** ::
- She's terrified of the Components
- She understands their power better than anyone
- She's right about destruction method
- But she also fears hiding doesn't work (history repeats)

**ALLY B: HIGH MAGE ARCTURUS (Ghost)** ::

**Location:** The Black Archive (return visit)

##### Read Aloud:
::
{{description,note
*Arcturus's ghost materializes among his endless books. He looks even more tired than before. Two and a half centuries of unbroken vigil sit heavily on him. He studies the Components with old eyes that have watched dynasties rise and fall, and when he speaks his voice carries every year of it.*
}}

**Arcturus's Wisdom:** ::
{{description,note
*"The oldest records remember when these were ONE. Before the Worldrend the World-Splitter was whole, a tool of creation AND destruction. The Primordials forged it and used it to shape continents, birth oceans, raise mountains. It was... beautiful. Terrible, but beautiful.*
:
*(Drifts closer)*
}}
:
{{description,note
*Then they tried to unmake the gods. The gods fought back, and both sides withdrew, and the thing was hidden away as too dangerous to use and too strong to break. It stayed hidden until the Circle of Seven took it up to stop a catastrophe they had foreseen. Three days later the continent lay in two pieces and the Splitter lay in five, each fragment taking aspects of its power. Separation made them safer, but not safe. Never safe.*
:
*(Looks at you)*
:
*You ask what to do? I'll tell you something I've learned watching three centuries pass: hiding things doesn't work. Destroying things doesn't last. Power finds a way back. Always. The ONLY solution is transformation. Assembled, the World-Splitter could reshape reality. In the RIGHT hands, hands guided by wisdom, compassion, and restraint, it could fix what's broken. Remake corrupt kingdoms into just ones. Heal ancient wounds. Create a better world.*
:
*(Voice drops)*
:
*But whose hands are right? Yours? Mine? Corvus Blackwood's? The kings'? Even the gods disagree. That's why the Components were entrusted to guardians, not rulers. The question isn't WHAT to do with them. It's WHO decides? And can ANY mortal handle that much power without being corrupted by it?*
:
*(Fades slightly)*
:
*Choose wisely, heroes. The future of Tirvandor rests on your decision. And unlike me, you don't get three centuries to see if you were right.*" 
}}

**Insight DC 16:** ::
- Arcturus leans toward assembly (controlled use)
- He believes power can be used wisely
- But he's also afraid of being wrong
- He wants heroes to prove him right

**ALLY C: HIGH PRIESTESS YSOLDE MARROWEN (Temple of Aethor)** ::

**Location:** Grand Cathedral, Kaer Thandros

##### Read Aloud:
::
{{description,note
*The High Priestess receives you in the cathedral's inner sanctum, a chamber of gold and crystal where the air itself seems to press against your skin. She's ancient, ageless, wreathed in light that might be holy or might be magical. Her eyes see into souls. When she speaks, you're unsure if it's her voice or Aethor's.*
}}

**Priestess's Decree:** ::
{{description,note
*"The gods have spoken. They remember the War of Shattering, how Primordial artifacts nearly unmade reality itself. The World-Splitter Components are ANATHEMA to divine order. They predate gods, challenge gods, threaten gods.* ::
:
*(Light intensifies)*
:
*Bring them to us. We will seal them in the Divine Vault, beneath the Temple of Aethor, where 1,000 layers of holy wards will contain them for eternity. No mortal, no demon, no dragon can breach divine sanctity. They will be safe. The world will be safe.*
}}
{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

{{description,note
*(Looks at you)*
:
*I know what you're thinking: 'What if gods misuse them?' Fair question. But understand: gods don't want to USE them. Gods want them GONE. These artifacts threaten the cosmic order itself. In divine hands, they'll be forgotten, sealed, never wielded. That's the only guarantee of safety.*
:
*(Voice softens)*
:
*Please. The fate of countless souls rests on your choice. Trust in the gods who've guided you this far. Trust in divine wisdom over mortal ambition. Surrender the Components, and live in a world without apocalypse hanging overhead.*" 
}}

**Insight DC 15:** ::
- She's sincere in faith
- Gods genuinely fear these artifacts
- Divine vault IS secure
- But, she also admits gods want Components sealed, not destroyed (can't be destroyed)
- What if future gods are corrupt?

---

**ALLY D: KING ALDRIC IV (Royal Summons)** ::

**Location:** Throne Room, Royal Palace

##### Read Aloud:
::
{{description,note
*The King sits not on his throne, but at a side table, looking smaller than you remember. Guards stand distant, out of earshot. This is private audience. When he speaks, it's not with royal decree but human exhaustion. He's aged since you last saw him, learning the truth does that.*
}}

**King's Request:** ::
::
{{description,note
*"I know what you have. The whole kingdom knows rumors, anyway. Three Components, world-ending power, in the hands of adventurers. The nobles are terrified. The people are anxious. And I... I don't know what to do.* ::
:
*(Rubs face)*
:
*Officially, I should demand their surrender. Royal decree, law, etc. The Components are artifacts of continental importance and belong under Crown authority. That's what my advisors say. That's what my father would've said.*
:
*(Pause)*
:
*But you've shown me who my father was. What the Crown DID. How kingdoms lie, murder innocents, bury truth. So I'll ask, not command: What should be done with them?*
:
*(Looks at you directly)*
}}
:
{{description,note
*I could lock them in the royal vaults. But those vaults failed before, Goldshore Keepers murdered, Blackwoods framed. I could hide them again. But hiding failed once, it'll fail again. I could assemble them under royal control. But that terrifies me, that much power in any king's hands is tyranny waiting to happen.*
:
*(Leans back)*
:
*So I'm asking YOU. You've proven trustworthy. You've seen both sides. You've earned this decision. What do you want to do? I'll support your choice, whatever it is. Just... tell me you have a plan.*" 
}}

**Insight DC 14:** ::
- He's genuinely uncertain
- He trusts party more than himself
- He's trying to be better than his father
- He'll defer to heroes' judgment


**ALLY E: LORD SHADOWS / CORVUS BLACKWOOD (Magical Sending)** ::

**While heroes deliberate, they receive a *Sending* spell:**

{{description,note
*"You have what I need. Three Components. Power to prove truth, reshape kingdoms, achieve justice. Meet me at Primordial Rift, three days from now. Let's finish this: together or as enemies. Choose wisely."*
:
-*Corvus*
}}

**Insight DC 12:** ::
- He knows they have Components (spy network)
- He's going to Primordial Rift regardless
- He's offering final alliance
- Or final battle


#### THE DECISION COUNCIL

##### Read Aloud:
::
{{description,note
*You've consulted every expert, every ally, every authority. Now you sit in private chamber, Components before you, and must decide. This choice will define your legacy. There's no perfect answer, only consequences. What do you do?*
}}


**DECISION OPTIONS:** ::

**A. DESTROY THE WORLD-SPLITTER (The One-Second Window)** ::

**How:** ::
- Assemble all five Components and activate the artifact, then overload it from within
- The window for the overload is about one second. Miss it and the Second Worldrend begins
- Requires 3 temples (Aethor, Gorath, Sylvara) to ward the site, which does not unmake the artifact but buys the party its one chance

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

- Cost: 10,000 gp in offerings, 1 week ritual preparation
:
**DM Note:** Separated Components cannot be destroyed by any means canon records, divine or arcane. The overload of the assembled, activated artifact is the only route. ::

**Consequences:** ::
- On success, the World-Splitter is destroyed permanently
- Safest outcome (can't be misused), but the riskiest route to it
- On failure, the Second Worldrend begins
- **But:** Corvus loses chance at justice, continues rebellion
- **And:** Historical precedent lost (could've been studied)

**Transition:** Quest 3.4 becomes stopping Corvus WITHOUT Components (he's furious at lost opportunity) ::

**B. HIDE SEPARATELY (Repeat History)** ::

**How:** ::
- Return Components to original guardian families
- Resurrect guardian covenant
- Hide locations (different continents)
- Swear blood oaths to protect

**Consequences:** ::
- Kicks problem down road
- History repeats (will be found again eventually)
- But: Buys centuries of safety
- **And:** Maintains balance of power (no one gets all)

**Transition:** Quest 3.4 becomes stopping Corvus (he's disappointed, tries to steal Components) ::

**C. GIVE TO DIVINE VAULT (Trust the Gods)** ::

**How:** ::
- Surrender to Temple of Aethor
- 1,000 holy wards seal them
- Guarded by celestials and paladins
- Theoretically eternal protection

**Consequences:** ::
- Gods control Components (not mortals)
- Very secure. Divine magic nearly unbreakable
- **But:** What if future gods are corrupt?
- **And:** Removes mortal agency from decision

**Transition:** Quest 3.4 becomes final confrontation with Corvus (he raids temple, fails, faces heroes empty-handed) ::

**D. GIVE TO KING (Trust Authority)** ::

**How:** ::
- Surrender to Crown
- Locked in royal vaults
- Under king's authority
- Maintains governmental control

**Consequences:** ::
- Supports existing order
- King Aldric IV trustworthy (for now)
- **But:** Future kings might not be
- **And:** Royal vaults failed before

**Transition:** Quest 3.4 becomes stopping Corvus (he raids palace, party must stop him) ::

**E. KEEP COMPONENTS (Trust Yourselves)** ::

**How:** ::
- Party retains possession
- Scatter across party members
- Become new guardians
- Take on responsibility personally

**Consequences:** ::
- Maximum control
- Can prevent misuse directly
- **But:** Makes party targets
- **And:** Temptation to USE them grows

**Transition:** Quest 3.4 becomes Corvus trying to steal from party (chase/heist scenario) ::

**F. ASSEMBLE AND CONTROL (Study/Harness Power)** ::

**How:** ::
- Assemble World-Splitter carefully
- Study completed artifact
- Learn to control it
- Use power for good (theoretically)

**Consequences:** ::
- Access to world-shaping power
- Could fix systemic problems instantly
- Could reshape corrupt kingdoms
- **But:** Absolute power corrupts absolutely
- **And:** Activating it even briefly risks catastrophe
- **And:** Everyone will want to steal it

**Transition:** Quest 3.4 becomes using/controlling World-Splitter (hardest path) ::

**G. GIVE TO CORVUS (Support His Cause)** ::

**How:** ::
- Meet Corvus at Primordial Rift
- Surrender Components willingly
- Trust his judgment
- Support revolutionary change

**Consequences:** ::
- Sides with Corvus completely
- Enables his plan to reshape world
- High risk of Second Worldrend
- **But:** Might achieve actual justice
- **And:** Exposes historical truth

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**Transition:** Quest 3.4 becomes HELPING Corvus assemble (party becomes revolutionaries) ::

**H. CONFRONT CORVUS AND DECIDE TOGETHER (Middle Path)** ::

**How:** ::
- Take Components to Primordial Rift
- Meet Corvus face-to-face
- Discuss options honestly
- Make joint decision

**Consequences:** ::
- Most balanced approach
- Respects both sides
- Allows negotiation
- **Outcome uncertain** (depends on dialogue)

**Transition:** Quest 3.4 becomes final confrontation/negotiation (this is recommended path) ::

#### RECOMMENDED: OPTION H - CONFRONT CORVUS

**Why this is best:** ::
- Allows final dramatic confrontation
- Preserves moral complexity
- Gives party agency in resolution
- Leads to most satisfying endings
- Can still branch to other choices

**What Happens:** ::
- Party decides to take Components to Primordial Rift
- Final meeting with Corvus
- Last chance for:
  - Alliance (use together)
  - Negotiation (find compromise)
  - Combat (stop him)
  - Revelation (expose truth peacefully)

#### QUEST 3.3 CONCLUSION

##### Read Aloud:
::
{{description,note
*You've made your choice. The Components are secured, your course is set. Word reaches you that Corvus Blackwood has summoned his full forces to the Primordial Rift, a scar the First Worldrend left over a thousand years ago. There, he'll make his final stand. And there, you'll meet him. One last time. For truth, for justice, for the future of Tirvandor. Ready your weapons, prepare your spells, steel your hearts. The end approaches.*
}}

**XP:** 5,000 XP (major strategic decision) ::

**Level Up:** Party should reach level 13-14 ::

**TRANSITION TO QUEST 3.4:** ::

Regardless of decision, party learns:
- Corvus has gathered full Unbound army
- Plans to act in 3 days
- Location: Primordial Rift (2 days' travel north)
- The ceremonial helm is gone from the royal treasury and the Aethorian Guardians have sent word that the Storm Eye was taken off its road
- Final confrontation inevitable
- Bring allies, supplies, and courage

**DM Note (the last two Components):** Corvus does not hold the Stone Crown or the Storm Eye when Act II ends, and he says so in Quest 2.4. He takes both in the three days between this quest and the Rift, which is why he set the meeting three days out. The Stone Crown goes first: Unbound sympathizers inside the palace staff lift the ceremonial helm the night after the Decision Council, and King Aldric IV learns from that theft what he had been wearing. The Storm Eye follows: his contacts inside the Harmony could never steal it, but they told him when the Guardians moved it, and his people took it on the road. Neither theft is a scene the party can attend. If your table wants one, run the palace theft as an optional interlude and let them fail to stop it, because the finale needs both Components on his pedestals. Arcturus's hedged warning about the Stone Crown in Quest 2.1 is the foreshadowing for this. ::

**Next Quest:** The Primordial Rift: climactic location, final battle, ultimate choice. ::

### Quest 3.4: The Primordial Rift (Level 14)

**Hook:** Lord Shadows has revealed his final plan: assemble the World-Splitter at the **Primordial Rift**, a wound the First Worldrend tore open over a thousand years ago and one that never closed. There, the artifact will have maximum power. Intelligence reports indicate he's gathered his full army and will complete the ritual in three days. The heroes must march north immediately.
:
**Location:** The Primordial Rift (Northern Thaldros Mountains, 2 days from Kaer Thandros) 
:
**DM Note:** the World Guide puts the Worldrend's ritual at Observatory Citadel, which was vaporized in the blast, and puts the deepest surviving scar on the floor of the Sundering Sea above drowned Palace Port. Run the Primordial Rift as one of the fissures the cataclysm tore across northern Thaldros, not as the epicenter. Tables that want the canon site can stage the finale over the Nexus of Seven Sorrows instead, which costs the overland march but keeps every other beat. ::

**Objective:** ::
- Reach the Primordial Rift before Lord Shadows completes the ritual
- Confront him at the Assembly Site
- Stop the Second Worldrend or choose to support it

**Duration:** 3 sessions ::

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

#### QUEST START: PREPARATION IN KAER THANDROS

##### Read Aloud:
::
{{description,note
*The command tent is crowded with maps, messengers, and nervous officials. King Aldric IV stands at the head table, looking older than his years. "The Primordial Rift," he says, voice heavy. "Twelve hundred years ago the world came apart, and that is one of the places it came apart at. The wound never closed. And now Corvus Blackwood wants to finish what his ancestors supposedly started."*
}}

{{description,note
*He looks at you. "You've stopped him twice. Retrieved the Components. Exposed the truth. But this is the end. One way or another, it ends at the Rift. We can give you soldiers, mages, supplies: whatever you need. But ultimately, it will come down to you and him, standing at the place where worlds break."*
}}
**PREPARATION PHASE:** ::

Heroes have **4 hours** to prepare before departure. They can:

**1. Recruit Allied Forces (if not done previously):** ::
- **Iron Council:** 200 veteran soldiers (if diplomatic relations good). These are the Lightbringers' military arm, not Crown troops: a chapter-house detachment fighting under Lord Commander Gareth Lightbane's warrant, which is why they can march without the King's order.
- **Silverpine Magical Academy:** 20 battle mages (if Professor Miranda recruited)
- **King's Guard:** 100 elite guards (automatically provided)
- **Mercenaries:** Hire up to 50 (1,000 gp total)
- **Church Forces:** 30 paladins and clerics (if churches trust heroes)

**2. Purchase Supplies:** ::
- **Healing Potions:** Superior (4d4+4) at 500 gp each
- **Potions of Heroism:** Advantage on Wisdom saves + 10 temp HP (200 gp)
- **Scrolls:** Up to 5th level spells available (standard prices)
- **Magical Ammunition:** +1 arrows/bolts (50 gp per 20)
- **Siege Equipment:** Ballistae, catapults (if planning assault)

**3. Final Strategic Planning:** ::
- **Intelligence Gathering (Investigation DC 15):** Learn Unbound have ~150 combatants, numerous defenses
- **Spy Reports:** Rift is heavily defended, reality itself unstable
- **Arcane Research (Arcana DC 18):** Learn about Primordial Rifts and how to close them

**4. Personal Preparations:** ::
- Say goodbyes to loved ones
- Write final letters (in case of death)
- Visit temples for blessings
- Enchant weapons/armor

**DM NOTE:** Allow players time to roleplay preparations. This builds tension and investment. ::

#### DAY 1: THE NORTHERN MARCH

##### Read Aloud:
::
{{description,note
*You march north from Kaer Thandros at dawn. Behind you, an army, hundreds of soldiers, mages in robes, supply wagons creaking. The city's bells toll farewell, a sound that feels more like a funeral dirge. Citizens line the streets, watching silently. Here and there a hand moves in prayer. A woman near the gate is weeping and does not bother to hide it. They know what's at stake. If you fail, there might not BE a city to return to.*
}}

{{description,note
*The North Road stretches ahead, climbing into foothills. The air grows colder with each mile. By midday, you can see mountains in the distance, the Frostpeak Range, where the Rift lies hidden. And above those mountains, the sky looks... wrong. Swirls of color that shouldn't exist. Reality bleeding at the edges.*
}}
**TRAVEL PACE:** ::
- **Fast Pace:** 30 miles/day (-5 passive Perception, no save, arrives faster)
- **Normal Pace:** 24 miles/day (no penalty, arrives on time)
- **Slow Pace:** 18 miles/day (advantage on Perception, arrives late: Corvus's people are already moving on the baggage train, and the party fights the first wave without their allies)

A true forced march is extra hours on top of a pace, at a DC 10 + hours
Constitution save each additional hour. Nothing here requires one.

**Recommended:** Normal pace ::

**MIDDAY ENCOUNTER: THE DESERTER** ::

##### Perception DC 14:
::
{{description,note
*You spot a figure stumbling down a side trail, an Unbound soldier, robes torn, bleeding from a shoulder wound. He sees your army and falls to his knees, hands raised in surrender.*
}}

**NPC:** **Torn Believer** (human commoner, 8 HP remaining) ::

**Dialogue:** ::
::
{{description,note
*"Please! I'm done! I can't... I thought we were fighting for justice, for truth! But then I saw what he's planning, really planning, and it's not reform, it's GENOCIDE! He's going to kill millions!"* 
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

{{description,note
*(Coughs blood)* *"I tried to leave. They shot me. But I had to warn someone. The Rift... it's worse than you think. Reality's already failing there. Time doesn't work right. We lost five men yesterday, they just... aged to dust in seconds. And the Primordial things coming through the cracks..."* 
:
*"Please. Stop him. Even if you have to kill him. He's gone mad. The boy who survived became the monster he hated."* 
}}

**Information Gained:** ::
- Rift already unstable before ritual begins
- Unbound losing morale (some want to flee)
- Primordial creatures emerging from reality tears
- Lord Shadows increasingly unstable, obsessed

**Mercy or Interrogation:** ::
- **Mercy:** Soldier provides detailed map of Unbound camps (advantage on Stealth approaches)
- **Interrogation:** Can extract passwords, patrol schedules (DC 12 Intimidation)
- **Healing:** If heroes heal him, he's profoundly grateful and offers to guide them

**DM NOTE:** This encounter shows not all Unbound are fanatics. Creates moral complexity. ::

**EVENING: CAMP AT FROSTWATCH PASS**

##### Read Aloud:
::
{{description,note
*You make camp at Frostwatch Pass, a defensible position with clear views. Your army spreads out: cookfires flickering, soldiers checking weapons, mages preparing spells. The mountains loom closer now, and that wrongness in the sky is more pronounced. Colors that hurt to look at. The air feels electric, charged with potential.*
}}

{{description,note
*As night falls, you can see flashes of light on the horizon: the Rift, still a day away. Each flash makes reality shudder. Your campfire flickers oddly, sometimes burning backwards, flames flowing into the wood instead of consuming it. Time here is beginning to break.*
}}

**CAMP ACTIVITIES:** ::

**1. Final Strategy Meeting:** ::
- Discuss approach: direct assault, stealth, diplomacy, or combination
- Assign roles to allied forces
- Plan contingencies

**2. Morale Check (for Allied Forces):** ::
- **Persuasion DC 15:** Inspire troops (+1 to all allied attack rolls tomorrow)
- **Performance DC 14:** Lift spirits with song/speech (allies can't be frightened)
- **Intimidation DC 16:** Assert dominance (allies won't flee, but resent you)
\column
**3. Personal Moments:** ::
- Talk with key NPCs (Arcturus, Miranda, Kael, allies)
- Reflect on journey
- Prepare mentally for final battle

**4. Watch Duty:** ::
Roll random encounter (20% chance):

**NIGHT ENCOUNTER: PRIMORDIAL ECHO** ::

##### Perception DC 16 during watch:
::
{{description,note
*You see something that shouldn't exist: a figure walking through camp, translucent, flickering. It's wearing armor from 3,000 years ago. Pre-Worldrend style. The figure is YOU, or rather, an echo of you from another time. It walks past, unseeing, and where its feet touch ground, grass ages and dies instantly.*
}}

##### Arcana DC 18:
::
{{description,note
*This is a temporal echo: a person displaced from their own timeline. The Rift's influence is reaching this far. If you touch it, you might swap places with your past/future self.*
}}

**If Ignored:** Echo fades harmlessly  
**If Touched:** DC 17 Charisma save or temporarily displaced (lose 1 turn in first combat tomorrow)  
**If Studied:** Grants insight into Rift mechanics (+2 to closing it later)

:
#### DAY 2: APPROACH TO THE RIFT

##### Read Aloud:
::
{{description,note
*The second day's march is harder. The road deteriorates, becoming more path than highway. The wrongness intensifies. Your shadows point the wrong direction. Gravity occasionally pulls sideways. Birds fly backwards. Soldiers murmur prayers, grip holy symbols. Even the hardened veterans look shaken.*
:
*By noon, you reach the last overlook before the Rift valley. And what you see steals your breath.*
}}
:
{{description,note
*A massive canyon, easily a mile across, carved into the mountains. The First Worldrend split the earth open across half a continent, and of all those wounds this one never healed. The sky above the canyon swirls with impossible colors, reality bleeding through from other planes. You can SEE time moving wrong: waterfalls flowing upward, stones falling slowly, birds frozen mid-flight then suddenly jerking forward.*
:
*And at the canyon's heart, carved into ancient stone: the Assembly Site. A perfect circle of standing stones, each inscribed with Primordial runes that glow with sickly light. You can see figures moving, hundreds of them. The Unbound army, preparing for their leader's final ritual.*
:
*This is it. The place where everything ends. Or everything begins.*
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**APPROACHING THE RIFT:** ::

Heroes are now 1 mile from the Assembly Site. They can see:

**THE UNBOUND ENCAMPMENT:** ::
- **Main Camp:** 100+ tents, organized military-style
- **Ritual Circle:** Central area with five pedestals (one per World-Splitter Component). Three of them stand empty
- **Command Tent:** Large black tent (Lord Shadows's headquarters)
- **Defensive Perimeter:** Earthworks, magical wards, patrols

**ENVIRONMENTAL EFFECTS (IMMEDIATE):** ::

**1. Psychic Pressure:** ::
- DC 13 Wisdom save each hour or gain 1 level of exhaustion
- Symptoms: headaches, nosebleeds, feeling of unreality
- *Lesser Restoration* removes 1 exhaustion from this source

**2. Gravity Fluctuations:** ::
- Every 10 minutes, gravity shifts (roll 1d8 for direction)
- DC 12 Dexterity save or "fall" 10 ft. in new direction
- *Levitate* or *Fly* spells become unreliable (requires concentration checks)

**3. Time Distortions:** ::
- Clocks run backwards, forwards, or stop randomly
- Long rests might take 2 hours or 10 hours (unpredictable)
- Initiative order can randomly reverse mid-combat

**4. Reality Tears:** ::
- Random rifts open, releasing Primordial creatures (see encounter table)
- 10% chance per hour of reality tear event
- Creatures phase in: elementals, demons, aberrations, or echoes

#### RECONNAISSANCE: SURVEYING THE ENEMY

Before committing to an approach, heroes should scout. Options:

**1. Long-Range Observation (Passive):** ::
- **Perception DC 14:** Count approximately 150 Unbound combatants
- **Perception DC 17:** Spot Lord Shadows in command tent, conferring with Lich
- **Perception DC 20:** Notice weak point in eastern perimeter (stealth route)

**2. Magic Scrying:** ::
- *Scrying* spell: DC 18 Wisdom save (Lord Shadows resists) vs lower DCs for minions
- *Clairvoyance*: Can place sensor near camps
- *Arcane Eye*: Safe reconnaissance, can't be detected

**3. Send Scout:** ::
- Rogue/Ranger: DC 16 Stealth to get close
- Success: Detailed camp layout, guard rotations, Lord Shadows's location
- Failure by 5+: Scout captured (becomes hostage situation)

**INTELLIGENCE GATHERED:** ::

If successful, heroes learn:

**Enemy Composition:** ::
- **100 Unbound Soldiers** (use Guard stats, CR 1/8 each)
- **20 Unbound Cultists** (use Cultist stats, CR 1/8)
- **10 Unbound Mages** (use Mage stats, CR 6)
- **The Lich of Raven's Keep** (CR 17, Lord Shadows's right hand)
- **Captain Malthus Voidcaller** (CR 13, if still alive)
- **Sister Mortua** (CR 11, if still alive)
- **4 Unbound Champions** (CR 5 each, elite guards: the CR 3 Champion block from Quest 1.4 scaled up for this tier)
- **Summoned Creatures:** 2d4 elementals, 1d6 demons

**FRAMING - MASS BATTLE, WHAT THE PARTY ACTUALLY FIGHTS:** ::
The camp is 68,400 XP of enemy. Four 14th-level characters have a Deadly threshold of 22,800 and a Hard of 15,200, so the camp is three times what four people can fight and it is not meant to be fought by four people. Roughly 400 allied combatants marched north for exactly this reason. The army fights the army. The party fights the wave in front of it.
- **The party's share, per wave, on Approach A.** Phase 1 is the **5 Unbound Mages** on the earthworks, 11,500 XP raw at five creatures, x1, between Medium and Hard. Phase 2 splits: first the **4 Unbound Champions and 3 Unbound Mages**, 14,100 raw at seven creatures, x1.5, so 21,150 adjusted, just under Deadly; then **Captain Malthus alone**, 10,000 raw, with the gravity shifts and reality tears standing in for the rest of the load
- **What the other 122 are doing.** The **100 Unbound Soldiers**, **20 Cultists** and the **2 Mages** not on a party wave are held by the allied line and never reach the heroes. That is what the Iron Council, the Academy battle mages and the King's Guard are on the roster for. **After 5 rounds the allied army has broken the minion line** and the field belongs to the named enemies
- **What is held back entirely.** **The Lich of Raven's Keep**, **Sister Mortua** and **Lord Shadows** do not commit to this battle. They are inside the Assembly Site holding the circle, and the party meets them in Quest 3.5. If a DM pulls them forward here, Quest 3.5 has no Phase 1

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

- **On the other three approaches** the party's largest single wave is Malthus and his 4 Champions, 17,200 raw at five creatures, x1, which sits between Hard 15,200 and Deadly 22,800. The stealth and parley routes are cheaper still, and that is the trade they are offering
- **If the DM runs the camp as one encounter:** 68,400 XP raw before any multiplier, three times Deadly, with a CR 17 lich in it. There is no version of that the party survives, and there is no version of it that needs to happen

**Ritual Timeline:** ::
- Lord Shadows means to have the last three Components in hand by sunset (4 hours)
- Assembly takes 30 minutes once the set is complete, and cannot start before that
- If he gets all five and is not stopped, Second Worldrend begins

**Weaknesses:** ::
- Many soldiers doubtful, low morale (can be turned)
- Eastern perimeter less defended (stealth opportunity)
- Lord Shadows will accept parley request
- Reality distortions affect Unbound too (they're struggling)

#### APPROACH OPTIONS - DETAILED

Heroes must choose how to reach the Assembly Site. Each approach has different encounters, challenges, and consequences.

**APPROACH A: DIRECT ASSAULT (Bloody but Straightforward)** ::

**Overview:** March allied army directly at Unbound camp. Epic battle, high casualties, but guaranteed to reach Lord Shadows.

##### Read Aloud:
::
{{description,note
*You give the order. Horns sound. Your army advances in formation: shields locked, spears ready, mages chanting. The Unbound see you coming and scramble to defensive positions. This will be brutal, bloody, and direct. No subterfuge. No tricks. Just raw courage against fanaticism.*
}}

**PHASE 1: BREAKING THE PERIMETER** ::

**Encounter:** **Unbound Forward Defense** ::
- **30 Unbound Soldiers** (Guards, CR 1/8)
- **5 Unbound Mages** (CR 6)
- **Earthwork Fortifications:** Half cover, difficult terrain

**Tactics:** ::
- Soldiers hold formation, use readied actions
- Mages cast *Fireball*, *Lightning Bolt* at advancing forces
- Retreat after 50% casualties

\column

**Allied Army Actions:** ::
- **Iron Council (if present):** Absorbs 50% of damage meant for heroes
- **Silverpine Magical Academy (if present):** Counterspells enemy mages
- **King's Guard:** Protects heroes' flanks

**Heroes' Role:** Lead the charge, break enemy morale ::

**Success:** Perimeter broken, path clear to main camp  ::
**Failure:** Pinned down, must find alternate route ::

**PHASE 2: THE KILLING FIELD** ::

##### Read Aloud:
:
{{description,note
*You've broken through the outer defenses. Now comes the meat grinder: the open field between you and the Assembly Site. The Unbound have funneled you here deliberately. It's a killing zone. Archers on elevated positions. Mages with prepared spells. And in the center, waiting: Captain Malthus and his Champions.*
}}

**Encounter:** **Main Force Engagement** ::
- **Captain Malthus Voidcaller** (CR 13) - if alive
- **4 Unbound Champions** (CR 5 each, scaled as above)
- **20 Unbound Soldiers** (CR 1/8, ranged support)
- **3 Unbound Mages** (CR 6, casting from rear)

**Environmental Hazard:** ::
- Gravity shifts every 3 rounds (DC 15 Dex save or fall 20 ft.)
- Reality tears open 1d3 locations (summon random elementals)

**Tactics:** ::
- Malthus uses *Dimension Door* to reposition, targets spellcasters
- Champions form shield wall, protect mages
- Soldiers rain arrows from safety
- Mages use battlefield control spells (*Wall of Fire*, *Ice Storm*)

**Allied Army:** Takes heavy casualties but eventually overwhelms Unbound soldiers (after 5 rounds, minions are defeated) ::

**Success Condition:** Defeat Malthus and Champions (others flee) ::

**Casualties:** Lose 30-50% of allied forces in this encounter ::

**PHASE 3: THE FINAL APPROACH** ::

##### Read Aloud:
::
{{description,note
*The path is clear. Bodies litter the field, yours and theirs. Your army is bloodied but unbroken. Ahead, the Assembly Site beckons. Lord Shadows stands at its center, watching you approach. The Lich hovers beside him. Two Components rest on their pedestals, the Stone Crown and the Storm Eye, and three pedestals stand empty for the three you carry. He's not running. He's been waiting for you.*
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**Transition to Final Confrontation** ::

**APPROACH B: STEALTH INFILTRATION (High Risk, Low Casualties)** ::

**Overview:** Small team (heroes only) sneaks through Unbound camp to reach Lord Shadows. Avoids major battle but incredibly dangerous if caught.

##### Read Aloud:
:
{{description,note
*You leave the army behind, hidden in the foothills. Just your core group, moving like shadows. The Unbound don't expect infiltrators: they're preparing for siege warfare. But one wrong step, one failed check, and you'll be surrounded by hundreds of enemies with nowhere to run.*
}}

**STEALTH CHALLENGE: 6-PHASE SKILL CHALLENGE** ::

**Phase 1: The Outer Perimeter** ::
- **Stealth DC 14:** Slip past outer patrols
- **Failure:** Alarm raised, guards investigate (can still hide)
- **Critical Failure (by 5+):** Spotted, combat begins

**Phase 2: The Minefield** ::
- **Perception DC 15:** Spot magical alarm wards (glowing runes)
- **Arcana DC 14:** Disarm wards without triggering
- **Alternative:** *Dispel Magic* (auto-success)
- **Failure:** Wards trigger, alert nearby mages

**Phase 3: Patrol Encounter** ::
- **Perception DC 16:** Hear patrol approaching (15 seconds to hide)
- **Stealth DC 17:** Hide while patrol passes
- **Alternative:** *Invisibility*, *Pass Without Trace*
- **Failure:** Must fight or bluff way through

**If Combat Begins:** ::
- **4 Unbound Soldiers** (CR 1/8)
- **1 Unbound Mage** (CR 6)
- Must kill silently or alarm raised
- *Silence* spell prevents alarm

**Phase 4: The Central Camp** ::
- **Most dangerous section**
- **Stealth DC 18:** Navigate through tents
- **Perception DC 15:** Avoid stumbling into command tent accidentally
- **Insight DC 14:** Identify which tent is Lord Shadows's

**Complications:** ::
- Gravity shift (DC 15 Dex save or fall into tent)
- Reality tear opens (1d4 elementals appear, distraction)
- Time distortion (suddenly 10 minutes have passed, patrols rotated)
\column
**Phase 5: The Lich's Vigil** ::
- **Lich patrols Assembly Site perimeter**
- **Perception DC 20:** Notice Lich's patrol pattern (find 30-second window)
- **Stealth DC 20:** Slip past Lich during window
- **Alternative:** *Invisibility* vs. Lich's Truesight (DC 19 Arcana to hide magical aura)
- **Failure:** Lich detects you, raises alarm

**If Lich Detects You:** ::
- Lich doesn't attack immediately
- Telepathic message: *"Impressive. My master will speak with you. Come."*
- Allows approach but watches carefully

**Phase 6: Reaching Lord Shadows** ::
- **Final dash to Assembly Site (60 feet)**
- **Stealth DC 16:** Reach Lord Shadows undetected by general camp
- **Success:** Arrive at Lord Shadows, surprise parley
- **Failure:** Noticed, Unbound surround you (trapped but not attacked)

**OUTCOME:** ::
- **Full Success (all phases):** Heroes reach Lord Shadows completely undetected, massive tactical advantage
- **Partial Success (4-5 phases):** Reach Lord Shadows, Lich aware, some guards alerted
- **Minimal Success (3 phases):** Reach Lord Shadows but surrounded, must fight if negotiations fail
- **Failure (0-2 phases):** Captured or forced into combat in middle of camp

**APPROACH C: DIPLOMATIC PARLEY (Peaceful but Tense)** ::

**Overview:** Heroes request formal parley with Lord Shadows. He accepts (he wants to convince them one last time). ::

##### Read Aloud:
:
{{description,note
*You send a messenger forward, a white flag, a request for parley. The Unbound are surprised but intrigued. After tense minutes, a reply arrives: "Lord Shadows Blackwood, rightful heir of House Blackwood, grants your request. Come to the Assembly Site at sunset. Come armed or unarmed, your choice. Come alone or with companions. But come ready to hear truth."*
}}

**PARLEY MECHANICS:** ::

**Approach to Assembly Site:** ::
- Unbound part to let heroes through (intimidating corridor of enemies)
- No one attacks but tension is extreme
- Heroes can bring full party or just representatives

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

##### Read Aloud:
:
{{description,note
*The Unbound army watches in silence as you walk through their camp. Hundreds of eyes on you. Weapons held ready. You pass cookfires, tents, faces twisted by belief in their cause. Most of them look at you with hatred. One or two, though, look at you with something you did not expect. Hope? Finally, you reach the Assembly Site. And there he stands. Corvus Blackwood. Lord Shadows. The Last Heir. Tired. Human. And absolutely determined.*
}}

**INITIAL PARLEY:** ::

Lord Shadows stands, unarmed but for his shadow magic, flanked by the Lich.

**Corvus's Opening:** ::
::
{{description,note
*"You came. I respect that. You could have tried stealth. Could have attacked with your army. But you came to TALK. That... means something."*

*(He gestures at Components)* *"Here they are. The World-Splitter. What kings feared, what my family died protecting. I'm going to assemble it. Not to destroy, though I could, but to REMAKE. To tear down kingdoms built on murder and rebuild them on truth."* 

*"But I'll offer you one last chance. Join me. Help me. Together, we can make this world better. Or refuse, and I do it anyway. But at least you'll have had the choice."* 
}}

**NEGOTIATION OPTIONS:** ::

**1. Persuade Him to Stand Down (DC 22 Persuasion):** ::
- **Arguments that work:**
  - "Your family wanted peace, not more destruction"
  - "You'll prove the kings RIGHT about Blackwoods if you do this"
  - "We'll expose the truth without the Worldrend. We HAVE the evidence"
  - "Your mother's message: don't let hate consume you"

##### If Successful:
::
{{description,note
*He falters. For just a moment, you see the 12-year-old boy, terrified, watching his family burn. Then he breaks. "I'm so tired," he whispers. "So tired of hating. Of fighting. Of being the monster they said we were." He steps back from the Components. "Do it. Take them. End this. Just... promise me the truth comes out. That my family's name is cleared. That's all I ever wanted."*
}}

- **Peaceful resolution achieved**
- **Lord Shadows surrenders**
- **Campaign ends without boss battle**
- **Best possible ending**

**2. Convince Him to Delay (DC 18 Persuasion):** ::
- "Give us time to prove reform is possible"
- "Let us try diplomacy with the kingdoms first"
- "One month, if nothing changes, we won't stop you"

##### If Successful:
::
{{description,note
*"One month. You have ONE MONTH to prove that justice can exist without catastrophe. If you fail... I finish this." He withdraws Components from pedestals. "But know this: I'll be watching. And if you betray me, if you hide the truth again, I'll make the Second Worldrend look merciful."*
}}

- **Temporary truce**
- **Campaign continues into political intrigue arc**
- **Heroes must reform kingdoms in 30 days**

**3. Join Him (Immediate Success):** ::
{{description,note
*His eyes widen. "You... you mean it? You'll help me?" He smiles, genuinely, for first time. "Then we do this RIGHT. Carefully. Precisely. We reshape the world without destroying it. We become the change we want to see. Together."*
}}
- **Campaign ending shifts to revolutionary arc**
- **Epilogue involves controlled use of World-Splitter**
- **Morally ambiguous but potentially good outcome**

**4. Refuse and Demand Components (Insight vs. His Deception):** ::
*"No. I didn't think so." His expression hardens. "Then we're done talking. Lich. Prepare for battle. Heroes, last chance to walk away." He places hands on Components. "Choose."* ::

- **Negotiation fails**
- **Boss battle begins**
- **Transition to Quest 3.5**

**APPROACH D: ALLIED ASSAULT WITH HERO SPEARHEAD (Epic Scale)** ::

**Overview:** Full military engagement. Allied army engages Unbound forces while heroes lead elite strike team to Lord Shadows.

##### Read Aloud:
:
{{description,note
*The horns of war sound across the Rift valley. Your army, hundreds strong, banners flying, advances in disciplined formation. The Unbound scramble to meet you. This is it. The final battle, and it was never only heroes against a villain. Two convictions about what the world owes the people crushed underneath it, and no room left for both. And it will be decided here, at the place where the world nearly ended, over a thousand years ago.*
}}

**MASS COMBAT RULES:** ::

Rather than track every soldier, use simplified system:

**ALLIED FORCES:** ::
- **Total Strength:** 400 combatants (if all recruited)
- **Morale:** 80/100 (heroes can boost with speeches)
- **Combat Power:** 180 (used for opposed rolls)

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**UNBOUND FORCES:** ::
- **Total Strength:** 150 combatants
- **Morale:** 60/100 (wavering, many doubt)
- **Combat Power:** 120

**BATTLE ROUNDS (10-minute intervals):** ::

**Round 1-3: Initial Engagement** ::
- Both armies clash at perimeter
- Opposed Combat Power checks each round
- Winner deals 10d10 casualties to loser
- Heroes can influence by completing objectives

**Round 4-6: Turning Point** ::
- Heroes' actions determine battle flow
- If heroes defeat key enemy (Malthus, Champions), allied morale +20
- If heroes are wounded badly, allied morale -15

**Round 7+: Victory or Defeat** ::
- When one side reaches 0 morale or loses 70%+ forces, they break

**HEROES' OBJECTIVES DURING MASS COMBAT:** ::

**Objective 1: Eliminate Enemy Champions** ::
- **Encounter:** Captain Malthus + 4 Champions (see Approach A)
- **Success:** Allied Combat Power +30, enemy morale -20

**Objective 2: Disrupt Enemy Mages** ::
- **Encounter:** 3 Unbound Mages (CR 6) casting AoE spells
- **Success:** Allied casualties reduced 50%, enemy Combat Power -20

**Objective 3: Rally Allied Forces** ::
- **Persuasion/Performance DC 16:** Inspire troops
- **Success:** Allied morale +15, combat power +20 for 3 rounds

**Objective 4: Breach Ritual Circle** ::
- **Combat Challenge:** Fight through 15 Unbound Guards to reach Assembly Site
- **Success:** Clear path to Lord Shadows

**TIMELINE:** ::
- Objectives 1-3 can be done in any order
- Objective 4 requires completing at least 2 others first
- Each objective takes 1 battle round (10 minutes)
- After 4 battle rounds, the Champions reach the party's Component bearers

**OUTCOME:** ::
- **Heroic Victory:** Objectives completed, allies triumph, low casualties, heroes reach Lord Shadows before ritual completes
- **Costly Victory:** Allies win but 50%+ casualties, heroes exhausted (start final battle with -20 HP each)
- **Pyrrhic Victory:** Allies destroyed but heroes reach Lord Shadows
- **Defeat:** Allies broken, heroes must fight through entire Unbound army alone

#### ENVIRONMENTAL HAZARDS - DETAILED MECHANICS

As heroes approach/fight near the Rift, these hazards occur:

**GRAVITY DISTORTIONS (Every 1d4 rounds):** ::

**Random Gravity Shift:** ::
| d8 | Gravity Shift |
|:--:|:-------------:|
|1| North - Everything "falls" north 20 ft. |
|2| South - Everything "falls" south 20 ft. |
|3| East - Everything "falls" east 20 ft. |
|4| West - Everything "falls" west 20 ft. |
|5| Up - Everyone floats upward 20 ft. |
|6| Down - Double falling damage this round |
|7| Spiral - Everyone spins 1d4x90 degrees, disoriented (disadvantage next turn) |
|8| Zero-G - Weightlessness for 1 round (flying speed 30 ft., difficult maneuvering) |

**Dexterity Save DC 15:** Take 2d6 bludgeoning damage from impact, or avoid/control fall ::

**TIME DISTORTIONS (Every 1d6 rounds):** ::

**Random Time Effect:** ::
| d6 | Time Effect |
|:--:|:-------------:|
|1| **Time Skip:** Suddenly 5 minutes passed (ongoing effects advance) |
|2| **Time Rewind:** Last round repeats exactly (déjà vu) |
|3| **Time Stop (Self):** One random creature frozen for 1 round |
|4| **Time Acceleration:** All creatures gain extra action this round |
|5| **Time Dilation:** Everything moves in slow motion (all speeds halved) |
|6| **Initiative Reversal:** Turn order reverses |

**Wisdom Save DC 14:** Avoid disorientation (disadvantage on attacks if fail) ::

**REALITY TEARS (10% chance per round):** ::

**Reality Rift Opens:** ::
| d6 | Time Effect |
|:--:|:-------------:|
|1| **Fire Elemental** (CR 5) |
|2| **Air Elemental** (CR 5) |
|3| **Gibbering Mouther** (CR 2) - Lovecraftian horror |
|4| **Barlgura Demon** (CR 5) |
|5| **Temporal Echo** - Copy of random PC from alternate timeline (use PC stats, attacks original) |
|6| **Nothing** - Rift stabilizes immediately |

**Creatures are CONFUSED:** Attack nearest target (friend or foe) ::

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

#### PRE-CONFRONTATION: THE FINAL MOMENTS

Regardless of approach, heroes eventually reach Assembly Site. Before final confrontation:

##### Read Aloud:
::
{{description,note
*You stand at the edge of the Assembly Site. The ancient stone circle hums with power. Corvus's two Components glow on their pedestals, and the three in your packs answer them, pulsing, CALLING across the open ground. They WANT to be united. Three pedestals stand empty and waiting. And in the center, Lord Shadows Blackwood turns to face you.*
}}

{{description,note
*He's removed his mask. No more Lord Shadows. Just Corvus. Just a man, tired, scarred, hair gone gray from stress, a man only in his mid-fifties. His eyes meet yours. Human eyes. Desperate eyes.*
}}

{{description,note
*"So. It comes to this."* 
}}

**PAUSE FOR PLAYER DISCUSSION:** ::
- Allow heroes to speak among themselves
- Make final preparations
- Decide approach: negotiate, attack, or join

**THE FINAL OFFER:** ::

**CORVUS'S COMPLETE MONOLOGUE:** ::
::
{{description,note
*"Look around you. See this place? Twelve hundred years ago the Circle of Seven put their hands into the ley lines and reality came apart. Not Primordials. Not monsters out of a nursery tale. Seven mages who were certain they knew better. The continent split in two. Thirty million dead in three days. This canyon is one of the wounds they left.* 
:
*"But the Components did not die with the mages who misused them. They were parcelled out to guardian houses and guardian orders, and they sat there for eleven centuries doing nothing but being guarded.* 
:
*"Then a Crown that wanted them back found it easier to call the guardians conspirators than to admit it was stealing. A hundred and fifty-eight years ago they planted Components in my family's vaults and charged us with plotting a SECOND Worldrend. Dark pacts. Treason. Lies. ALL LIES. But convenient lies. Lies that let kings seize power, seize lands, build kingdoms on blood and murder.* 
:
*"My family were GUARDIANS. We protected the World-Splitter Components, kept them SEPARATE so they couldn't be misused. We died protecting them. And for that, history calls us traitors.* 
:
*(He lifts the Stone Crown from its pedestal)* *"I was twelve years old when they came. King Aldric III, father of your current king, sent Prince Aldric to 'secure the dangerous artifacts.' My father refused. We'd taken oaths. Sworn to protect them.* 
}}
\column
{{description,note
*"So they killed us. Burned us. I watched my mother die screaming. Watched my father's throat cut. A loyal servant fled into the dark with my infant brother Marcus. Where he is now is the one thing I will not tell you, and I have not told anyone for forty-three years. Do not ask me twice."*

*"And I hid. Coward that I was, I HID while my family died.* 
:
*(His voice breaks)* *"Forty-three years. That's how long I've lived with that. Forty-three years planning this. Not revenge, I don't want revenge. I want TRUTH. I want justice. I want the kingdoms to ANSWER for what they did.* 
:
*(Sets the Storm Eye beside it)* *"The World-Splitter can do that. Not destroy, I don't want to kill millions. But REMAKE. Reshape. Tear down corrupt systems and build better ones. Make nobility SERVE instead of rule. Make truth MATTER. Make my family's sacrifice MEAN SOMETHING.* 
:
*(Looks at heroes)* *"You've seen it. You KNOW I'm right. The kingdoms ARE corrupt. The systems ARE broken. Justice doesn't exist for people like me, like the Goldshore Keepers, like the countless others crushed by power.* 
:
*"I'm going to change that. With your help or without it. But I'm asking (BEGGING) join me. Help me do this RIGHT. Help me build something better from the ashes of something rotten.* 
:
*(Looks at the three Components you carry)* *"Or refuse. And I'll do it anyway. And millions WILL die. And it will be YOUR fault for choosing a broken system over justice.* 
:
*(Desperate, almost crying)* *"Please. I'm so tired of being the villain. Just once... let me be right. Let me be the hero of my own story."* 
}}

**PAUSE FOR HEROES' RESPONSE:** ::

This is the ULTIMATE moral choice. There's no clear "right" answer. Options:

**1. JOIN HIM:** ::
- Campaign becomes revolutionary arc
- Use World-Splitter carefully
- Remake kingdoms
- Morally gray but potentially good ending

**2. REFUSE:** ::
- "We'll expose the truth WITHOUT destroying the world"
- Offer to help clear his name through evidence
- Promise systemic reform
- **DC 20 Persuasion check** (see Approach C)

**3. ATTACK:** ::
- "You've become what you hated"
- "Justice through genocide isn't justice"
- "Your family would be ashamed"
- **Initiative rolled, boss battle begins**

**4. THIRD WAY:** ::
- "Take the truth public, resign Components, let US handle kingdoms"
- "Become symbol of justice without becoming tyrant"
- **DC 22 Persuasion or Insight check**

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**CORVUS'S REACTIONS:** ::

##### If Persuaded to Stand Down:
{{description,note
*(Sags, exhausted)* *"Okay. Okay. You're right. My mother... she'd be horrified by what I've become. Take them. Take the Components. End this nightmare. Just... promise me. Promise me the truth comes out. That my family isn't remembered as monsters. That's all I want. All I ever wanted."*
}}

- **Peaceful resolution**
- **No boss battle**
- **Best ending unlocked**

##### If Refused/Attacked:

{{description,note
*(Hardens)* *"Then we're done talking. I gave you a chance. I tried. But you chose them over me. Over truth. Over justice." (Sets his two Components on their pedestals and turns three empty ones toward you) "Then watch. Watch as I tear down everything you're trying to protect. LICH! CHAMPIONS! TO ME!"*
}}

- **Boss battle begins**
- **Transition to Quest 3.5**

**XP AWARDS:** ::

- **Reaching Rift:** 2,000 XP
- **Completing Approach (any method):** 3,000 XP
- **Mass Combat Victory:** 2,000 XP (if applicable)
- **Surviving Environmental Hazards:** 1,000 XP
- **Making Moral Choice:** 2,000 XP
- **Total:** 8,000-10,000 XP

**Level Up:** Party should reach Level 14 before final battle (Quest 3.5) ::

**TRANSITION TO QUEST 3.5:** ::

If heroes choose combat, immediate transition:
{{description,note
*"So be it." ::
Corvus's eyes harden. The Components pulse, begin melting together. Reality SCREAMS. The Rift tears open wider. And from it, something VAST awakens. The Primordial Entity, drawn by the World-Splitter's assembly. Lord Shadows laughs, or cries, you can't tell. "Then we ALL end together. As it should be."* ::
}}

**Proceed to Quest 3.5: The Final Battle**

### Quest 3.5: The Final Battle (Level 14-15)

**Location:** The Primordial Rift, Assembly Site  
**Difficulty:** APOCALYPTIC (CR 7-8 per PC)  

**This is the campaign's climactic encounter** ::

#### THE FINAL BOSS ENCOUNTER

**Phase 1: The Unbound Leadership** ::

Enemies:
- **Lord Shadows Blackwood** (CR 14, full power)
- **The Lich of Raven's Keep** (CR 17)
- **Captain Malthus Voidcaller** (CR 13, if alive)
- **Sister Mortua** (CR 11, if alive)
- **4 Unbound Champions** (CR 5 each, scaled as above)

**Battlefield:** 120 ft. diameter ritual circle, difficult terrain from reality distortions ::
:
**Encounter Budget:** As listed, Phase 1 totals 53,900 XP, roughly 80,850 adjusted for eight combatants, against a Deadly threshold of 25,600 for four 15th-level PCs. Malthus and Mortua are both flagged "if alive" for exactly this reason; with both dead the remaining six enemies total 36,700 XP with no action-economy multiplier. ::

**FRAMING - MASS BATTLE, THREE WAVES:** ::
Eight enemies at three times Deadly in one initiative is a slaughter, and it is not what the circle is doing. The ritual is the reason everybody is here, and it dictates who can leave it. Run Phase 1 as three waves off the pedestals. The full roster stays on the page.
- **Wave 1, rounds 1 to 3. The grapple for the Components.** 4 **Unbound Champions**, plus **Captain Malthus Voidcaller** directing them from the circle's edge if he is alive. 17,200 XP raw at five creatures, x1, which is exactly Hard for four 15th-level characters, against Deadly 25,600. With Malthus already dead it is 7,200 and the wave is a speed bump. **The Champions grapple and loot rather than kill**, per the DM note above, and **Malthus never closes to melee.** **The Lich, Mortua and Corvus stay on the pedestals feeding Components into the circle** and take no offensive action this wave
- **Wave 2, rounds 4 to 6. The Lich comes off its pedestal.** **The Lich of Raven's Keep**, with **Sister Mortua** moving up to heal and buff if she is alive. 25,200 XP raw at two creatures, counted at face value with no action-economy discount, which lands just under the 25,600 Deadly line. With Mortua dead it is the Lich alone at 18,000, Hard. **Corvus does not fight during this wave.** He is holding the circle open, which is why *Power Word Kill* and *Disintegrate* arrive without him
- **Wave 3, round 7 onward. Corvus alone.** 11,500 XP raw, well under Deadly on the sheet, because **the Rift is the other half of the encounter by now**: Primordial Echoes phasing in each round, gravity shifting on initiative 20, and the World-Splitter's own 1d6 tears. Count those as the missing 14,000 XP and do not add bodies. This is the wave the Persuasion DC 22 stand-down belongs to
- **Total across the three waves: 53,900 XP, every enemy on the list, none cut.** The party never faces more than five at once, and never more than Hard plus hazards

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

- **Clock:** ten rounds to full charge, as the World-Splitter Charging rule states. Three waves at three rounds each is the whole budget. If the party is still on Wave 1 at round 7, Corvus triggers Phase 2 early and the fight changes shape rather than grinding on
- **If the DM runs all eight at once:** 80,850 adjusted against 25,600, with a CR 17 lich and a CR 14 assassin acting in the same round. That is a TPK on round two and the campaign ends in the wrong ending for the wrong reason ::

**Tactics:** ::
- Lich casts *Power Word Kill* and *Disintegrate* at full power
- Lord Shadows uses mobility and shadow-step to isolate a single target, then strikes for a kill. He is an assassin, not an artillery mage, and never trades ranged fire
- Malthus coordinates Champions
- Sister Mortua heals and buffs allies
- Reality distortions create hazards (falling damage, time loops)

**Special Mechanics:** ::

**World-Splitter Charging:** ::
- Each round, Components pulse with power (roll 1d6)
- On 5-6: Reality tear opens, summons 1d4 elementals or demons
- After 10 rounds: World-Splitter fully charges, Lord Shadows can trigger Worldrend
:
**DM Note (who holds what):** Corvus arrives with two Components, the Stone Crown and the Storm Eye. The party carries the other three. The circle cannot charge past its two pedestals until all five are inside it, so Phase 1 is Corvus trying to take the missing three: the Lich targets whoever carries them, Champions grapple rather than kill, and a downed hero is looted, not finished. If the party has only two Components because the Unbound escaped Quest 3.2 with one, Corvus starts with three and needs two. Phase 2 cannot begin until the set is complete. ::

**Primordial Echoes:** ::
- Each round, 1d3 creatures from other times phase in
- These are echoes of Pre-Worldrend era heroes/monsters
- They attack everyone (treat as random encounters)

**Gravity Shifts:** ::
- Initiative 20 (no roll): Gravity randomly shifts
- All creatures make DC 15 Dex save or "fall" 30 ft. in new direction

**Phase 1 Victory Condition:** Reduce all enemies to 0 HP or convince Lord Shadows to stand down (DC 22 Persuasion during combat) ::

\column

#### Phase 2: The Primordial Awakens

**If Lord Shadows Reduced to 20 HP:** ::

He activates World-Splitter early:

*"If I can't have justice, NONE OF YOU WILL!"*

**WORLD-SPLITTER ACTIVATES** ::

**The Primordial Entity emerges:** ::

{{monster,frame
## AVATAR OF THE PRIMORDIAL RIFT
*Gargantuan elemental, unaligned*
___
**Armor Class** :: 20 (natural armor)
**Hit Points** :: 405 (30d20 + 90)
**Speed** :: 40 ft., fly 60 ft. (hover)
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|26 (+8)|14 (+2)|16 (+3)|8 (-1)|10 (+0)|20 (+5)|
___
**Saving Throws** :: Str +15, Con +10, Cha +12
**Damage Immunities** :: Poison; bludgeoning, piercing, slashing from nonmagical attacks
**Condition Immunities** :: Charmed, exhaustion, frightened, paralyzed, petrified, poisoned
**Senses** :: Truesight 120 ft., Passive Perception 10
**Languages** :: Primordial (doesn't speak)
**Challenge** :: 22 (41,000 XP)
___
___

***Reality Tear.*** Area within 60 ft. is difficult terrain. At start of its turn, all creatures within 60 ft. make DC 18 Strength save or be pulled 20 ft. toward it.

***Primordial Essence.*** Immune to spells below 4th level.

***Legendary Resistance (3/Day).*** Choose to succeed on failed save.
### ACTIONS
**Multiattack** :: Three slam attacks.
**Slam** :: Melee Weapon Attack: +15 to hit, reach 15 ft. *Hit: 3d10+8 bludgeoning plus 2d10 force damage.*
**Reality Wave (Recharge 5-6)** :: 90 ft. cone, DC 20 Dexterity save, 12d10 force damage (half on save), creatures who fail are teleported 2d10x10 ft. in random direction.
**Unmake Reality (1/Day)** :: Chooses 60 ft. radius within 120 ft. Everything in area makes DC 22 Constitution save or be disintegrated. Structures automatically destroyed.
### REACTIONS
**Deflect Magic** :: When targeted by spell, can use reaction to redirect it at caster (caster must save vs own spell).
### LEGENDARY ACTIONS (3/Turn):
**- Move** :: Move up to speed.
**- Slam** :: One slam attack.
**- Primordial Roar (Costs 2)** :: All creatures within 60 ft. make DC 18 Wisdom save or be frightened for 1 minute.
**- Dimensional Rift (Costs 3)** :: Creates portal that swaps positions of two creatures within 120 ft. (DC 20 Charisma save to resist).
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**Phase 2 Victory Condition:** ::

Heroes must either:
1. **Defeat the Avatar** (extremely difficult)
2. **Overload the World-Splitter from within** (the one-second window: requires touching all five Components simultaneously while the artifact is active - DC 18 Arcana check)
3. **Banish the Avatar** (*Banishment* spell at 9th level, or similar)
:
**DM Note:** Canon gives the overload a window of roughly one second. Phase 2 widens it to six rounds so the table gets a fight instead of a single roll. Anything short of the overload only stalls the artifact, it does not unmake it. ::

**Lord Shadows During Phase 2:** ::

Collapsed, dying. If heroes approach:

*"What have I done? I just... wanted truth. Wanted justice. I'm sorry. Please... stop it. Before it destroys everything."*

Can provide **Blackwood Bloodline Power** (action to give one hero advantage on checks to overload the World-Splitter)

**If Overloaded Successfully:** ::

- Avatar dissipates
- Rift begins closing
- The World-Splitter tears itself apart and takes its Components with it. Nothing is left on the pedestals but scorched stone. The threat is over, permanently
- Reality stabilizes

**If Not Overloaded Within 6 Rounds:** ::

- Second Worldrend Begins
- Ground splits apart
- Mountains fall
- Earthquakes across continent
- **Campaign becomes "surviving the Worldrend"**
- Very different ending

#### Epilogue Scenes (If Heroes Win)

**Immediate Aftermath:** ::

- Lord Shadows dying or unconscious
- Unbound forces scatter
- Heroes have all five Components
- Rift closing but stabilized

**Lord Shadows' Final Words (if dying):** ::

*"Tell them... tell them we were innocent. That's all I wanted. Just... the truth."*

:
**He hands heroes his journal - complete proof of House Blackwood's innocence and King Aldric III's betrayal.** 

**Heroes Must Decide Component Fate:** ::
- Destroy them (requires assembling and overloading the artifact inside the one-second window)
- Hide separately (repeat history)
- Give to trustworthy authority
- Keep them (dangerous but powerful)

### Campaign Epilogue

The following epilogue variants depend on how the campaign concluded. Choose the one that matches your party's choices, or blend elements from multiple endings.
:
**DM Note (Corvus and the blood curse):** Corvus is 55 at the finale and the Blackwood blood curse gives him perhaps five years away from Raven's Keep, marked by the black veins climbing from his left hand. Every epilogue below that keeps him alive past sixty needs that curse answered first. The intended answer is his brother: Marcus Blackwood is alive near Crossroads under an assumed name, and as the living head of house he is the one person who can grant a Blackwood permission to leave the ancestral seat. If the party finds Marcus and he gives that permission, the veins stop, and the long epilogues run as written. Epilogue 2 and Epilogue 3 both play that scene out under the heading **The Brother at Crossroads**; Epilogue 1 does not need it, because Corvus dies at the Rift there. If they never find him, cut every timeline at five years and let the curse take him. ::

## Epilogue 1: Heroic Victory (Traditional Ending)

*If heroes defeated Lord Shadows and stopped the Second Worldrend*

### The Immediate Aftermath

##### Read Aloud:
::
{{description,note
*The Primordial Rift shudders one final time and then... stops. The swirling colors fade. The gravity stabilizes. Time flows normally again. The Avatar is gone. The World-Splitter Components lie separated, inert, no longer calling to each other. You stand victorious, bloody, exhausted. Around you, the remnants of the Unbound army flee into the mountains. And at your feet, Corvus Blackwood lies dying.*
}}

**Corvus's Final Moments:** ::

If heroes approach him:

{{description,note
*He looks up at you, blood on his lips, eyes dimming. "Did you... did you stop it?" You nod. A smile crosses his face, genuine, relieved. "Good. I... I didn't really want to destroy everything. I just... wanted them to know. To admit what they did."*
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

{{description,note
*(He coughs, winces)* *"Here." He reaches into his coat, pulls out a leather-bound journal. His hands shake. "My family's journal. Forty-three years of research. Proof. Everything. Take it. Make them... make them remember us as we really were. Not monsters. Just... guardians who tried to do right."* ::

*(His voice fades to whisper)* *"Tell my mother... tell her I tried. Tell her I'm sorry I couldn't... couldn't let go of the hate..." (His eyes close) "I'm so tired..."* ::
}}

**Medicine DC 15:** He can be stabilized. He'll survive, unconscious but alive.

**If Not Stabilized:** He dies peacefully, a small smile on his face, finally at rest.

### The Journey Home (One Week Later)

##### Read Aloud:
:
{{description,note
*The march back to Kaer Thandros is slower than your departure. Your allied army is battered but victorious. Soldiers sing songs of the battle. Already embellished, already becoming legend. You carry the five Components of the World-Splitter, carefully separated, wrapped in cloth blessed by priests. And you carry Corvus's journal.*
}}

{{description,note
*Word spreads ahead of you. By the time you reach the capital, the entire city has turned out. Thousands line the streets. The cheering starts at the gate and runs ahead of you like a wave, and underneath it, quieter, is weeping: for those who didn't return, for the truth you carry, for the end of an age and the beginning of another.*
}}
**Encounter Along the Road:** ::

**Survivors of the Unbound:** A group of twenty Unbound members, unarmed, approach under white flag.

*"We surrender," their leader says, a woman missing an arm, tears streaming. "We were wrong. Not about the truth, Corvus was right about that, but about the method. Can you... can you forgive us?"* ::

**Party's Choice:** ::
- **Mercy:** Accept surrender, promise they'll face fair trial. They become witnesses for the truth.
- **Justice:** Arrest them for crimes. They're imprisoned but treated humanely.
- **Vengeance:** Execute them as traitors. Dark choice, but within law.

### The Throne Room (Two Weeks Later)

##### Read Aloud:
:
{{description,note
*King Aldric IV sits on his throne, looking ten years older. The entire court is assembled: nobles, generals, priests, merchants. You stand before them, the five Components on a velvet cushion, Corvus's journal in hand. The king's voice is quiet, almost broken: "Show us. Show us the truth."*
}}

**The Revelation:** ::

You present Corvus's evidence. As you speak, reactions ripple through the court:

**Evidence Presented:** ::
1. Arcturus's testimony (if he wrote it down)
2. Lady Nerida Deepwater's witness (if she gave proof)
3. Corvus's journal with meticulous research
4. The Components themselves (proof families were guardians, not villains)
5. Testimony from reformed Unbound

**King Aldric IV's Reaction:** ::

{{description,note
*He reads silently, face growing paler. Finally, he looks up, voice shaking: "My father... King Aldric III... was a murderer. Prince Aldric, my own brother, was an assassin. Everything our kingdom was built on..." (He struggles to continue) "A lie. All of it. A lie."*
}}

{{description,note
*(He stands, removes his crown, sets it on the throne)* *"I am unworthy to wear this. My family's legitimacy... it's built on the ashes of innocents."* 
}}

{{description,note
*(He looks at you)* *"What would you have me do? You saved the world. You uncovered truth. The kingdom is yours to reshape. Should I abdicate? Stand trial? What justice is there for sins I inherited?"* 
}}

### The Great Choice: Resolving the Kingdom

**This is the party's final major decision. Present four options:** ::

**OPTION 1: FULL PUBLIC REVELATION** ::

Heroes demand complete public disclosure. The truth will be proclaimed from every town square.

**Immediate Consequences:** ::
- Political crisis erupts
- Noble houses aligned with Aldric III panic
- Some provinces threaten succession
- Riots in major cities
- House Blackwood officially exonerated; the murdered Goldshore Keepers entered into the record, and House Goldshore told what became of the cousins it never knew it had

**King Aldric IV's Fate:** ::
- Offers to abdicate
- If party insists: Steps down, enters monastery
- If party allows: Remains king but as "constitutional monarch" with limited power
- Establishes Truth Commission to investigate all historical injustices

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**One Month Later:** ::
{{description,note
*The kingdom teeters on the edge of chaos. Three noble houses have declared independence. But something else is happening too: people are talking. Questioning. Demanding accountability from their rulers. The old order is dying, painful and messy, but a new one is being born. One built on truth, not convenient lies.*
}}
**One Year Later:** ::
{{description,note
*The Kingdom of Thaldros has transformed. King Aldric IV rules, but the nobles no longer own their positions by birthright alone. A Parliament has formed, common folk, merchants, even former Unbound members, sitting alongside nobility. It's imperfect, messy, full of corruption still... but it's better. And it's getting better.*
}}
**Ten Years Later:** ::
{{description,note
*Historians call it "The Reckoning", the decade when Tirvandor confronted its lies and emerged stronger. The Blackwood Memorial stands in Kaer Thandros's central square: a mother, a father, and a son, carved from black marble. Corvus's name is listed not as "Lord Shadows," but as "Corvus Blackwood, Guardian of Truth." Thousands visit yearly. They leave flowers at the base, and, far more often than the sculptor ever expected, written apologies.*
}}


**OPTION 2: PRIVATE JUSTICE** ::

Heroes negotiate quiet reform. Truth is acknowledged privately but not publicized to prevent chaos.

**Immediate Consequences:** ::
- King Aldric IV privately pardons House Blackwood and acknowledges the Keepers' murder
- Reparations paid to descendants (if any survive)
- Subtle reforms begin
- Public doesn't know full truth (yet)

**King Aldric IV's Actions:** ::
- Creates secret tribunal to review other historical injustices
- Begins slow, careful reforms
- Invites heroes to serve as royal advisors
- Commits to generational change

**Moral Complexity:** ::
{{description,note
*You've chosen stability over truth. Is that cowardice? Or wisdom? The kingdom doesn't tear itself apart. But the lies continue, just smaller ones, more comfortable ones. You wonder sometimes: would Corvus approve? Or would he see you as traitors to everything he died for?*
}}
**One Year Later:** ::
{{description,note
*The changes are subtle. New laws protecting "historical guardians." Tax reforms favoring commoners. Fewer abuses of power. Most citizens don't know why things are improving. They just know they are. Is hidden justice still justice? You debate this among yourselves often.*
}}
**Ten Years Later:** ::
{{description,note
*A small memorial stands in Raven's Keep, the ruins of the Blackwood estate. Few know what it represents. Those who do make pilgrimages quietly. King Aldric IV the Reformer, history will call him. And in private rooms, in hushed voices, people tell the true story. Truth, it seems, cannot be fully buried. It seeps out, slowly, like water through stone.*
}}

**OPTION 3: REVOLUTIONARY CHANGE** ::

Heroes use the truth as weapon to completely restructure the kingdom. Nobility system abolished.

**Immediate Consequences:** ::
- King Aldric IV abdicates willingly
- Provisional government formed (heroes may lead it)
- All noble titles revoked
- Land redistribution begins
- Some nobles flee; others resist violently

**Civil Conflict:** ::
{{description,note
*Three months of violence. The old nobility doesn't surrender easily. Blood is spilled. Cities burn. But when the smoke clears, something new stands: The Republic of Tirvandor. No kings. No inherited power. Just laws, and people trying to govern themselves. It's messy. It's imperfect. But it's theirs.*
}}
**Heroes' Roles:** ::
- May serve as First Council (if they choose)
- May decline power (wise choice)
- May become military protectors during transition

**One Year Later:** ::
{{description,note
*The Republic struggles. Turns out governing is harder than revolution. Factions form. Arguments rage. Some wonder if the old system was better, at least it was stable. But there's something else: hope. For the first time in centuries, a commoner can become a leader. A farmer's daughter can learn magic. The world is open.*
}}

**Ten Years Later:** ::
{{description,note
*The Republic of Tirvandor stands as a beacon. Across the Sundering Sea the Circle of Speakers watches nervously as Aethorian citizens start asking dangerous questions. The heroes who started it, you, are legends now. In one town they toast your name and in the next they spit it. But no one can deny: you changed the world forever.*
}}

**OPTION 4: THE COVER-UP (Dark Choice)** ::

Heroes choose to bury the truth again. Stability matters more than justice.

**Immediate Consequences:** ::
- Corvus's journal destroyed
- Evidence hidden
- House Blackwood remains "traitors" in history, and the Keepers stay a plague statistic

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

- Kingdom continues as before
- Heroes become complicit in the lie

**King Aldric IV's Reaction:** ::
{{description,note
*He stares at you, horrified. "You would have me do what my father did? Bury truth to preserve power?" But he's also... relieved. The kingdom is saved from chaos. He takes the journal from you, hands shaking, and throws it into the fire. You watch forty-three years of research burn. Corvus's life's work. Gone. "May the gods forgive us," the king whispers. "I never will."*
}}
**Moral Weight:** ::
{{description,note
*This choice will haunt you. You saved thousands of lives by preventing civil war. But at what cost? You've become what Corvus fought against. Sometimes, in dreams, you see him, not Lord Shadows, but twelve-year-old Corvus, watching his family burn, asking you: "Why? Why did you let them win?"*
}}
**One Year Later:** ::
{{description,note
*The kingdom prospers. Trade flourishes. No civil war. Citizens are happy, ignorant. And you carry the secret like a stone in your chest. You are heroes to the public, traitors to truth itself. One or two of you cannot live with it and leave, seeking redemption elsewhere. The rest rationalize: "We saved more lives this way." Neither answer brings peace.*
}}
**Ten Years Later:** ::
{{description,note
*History repeats. Another family is scapegoated. Another injustice buried. And you realize: by choosing stability over truth, you guaranteed nothing would change. The kingdom is still corrupt. Still built on lies. Just different lies. Corvus died for nothing. You wonder if you did the right thing. You'll never know.*
}}

### What Happens to the Components

Regardless of political choice, heroes must decide the Components' fate:

**OPTION A: THE ONE-SECOND WINDOW** ::

Assemble the artifact, activate it, and overload it from within. Temples ward the site; they cannot unmake the Components themselves.

**The Ritual:** ::
{{description,note
*High Priestess Ysolde Marrowen holds the wards while the five Components lock together. The World-Splitter wakes. For one heartbeat it is whole and awake and hungry, and in that heartbeat you pour every scrap of power you have into it. The artifact resists. It WANTS to exist. Then it tears itself apart. Reality screams. Then silence. The World-Splitter is gone. Forever. The threat is ended.*
}}

**Consequence:** No more threat, but also no more option to use them for good. Permanent solution. Miss the window and the Second Worldrend begins instead, so run this only if the party has earned it.

**OPTION B: SEPARATE HIDING** ::

Hide Components in different locations, guarded by trusted groups.

**Locations Chosen:** ::
- First Component: Deep in Dwarven vaults (Iron Council guards it)
- Second Component: Silverpine Magical Academy archives (Professor Miranda researches safely)
- Third Component: Returned to Deepwater ruins, protected by water magic

**Consequence:** Repeats history. Safe for now, but future generations might find them. Cycle continues. ::

**OPTION C: KEEP THEM** ::

Party retains Components personally. Become new guardians.

**Result:** ::
{{description,note
*You are now targets. Every kingdom, cult, and power-seeker wants them. You must guard them with your lives. The responsibility is crushing. But at least they're in hands you trust: your own.*
}}
**Consequence:** Hooks for future campaigns. Party must defend Components from threats. ::

---

**OPTION D: ASSEMBLE AND CONTROL (Dangerous)** ::

Keep World-Splitter assembled but under strict control. Study it, learn from it.

**Result:** ::
{{description,note
*Professor Miranda leads research. Slowly, carefully, she unlocks secrets. The World-Splitter was never only a weapon. It is a tool. It can reshape small areas, terraform wastelands, create resources. Used carefully, with oversight, it could solve famines, droughts, disasters. But the temptation... the temptation is always there.*
}}
**Consequence:** Ultimate power, ultimate responsibility. Can use for good, but corruption risk is constant. ::

### Personal Epilogues: Where Are They Now?

*Each major NPC gets closure based on campaign events:*

**HIGH MAGE ARCTURUS (Ghost)** ::

*If Testified for Heroes:*
*"I've waited two and a half centuries to see justice done. Now I can rest." His spirit fades peacefully, smiling, finally freed from his oath. Before vanishing: "Thank you. You gave my eternity meaning."* ::

*If Didn't Testify:*
{{description,note
*Remains in Black Archive, bitter, disappointed. "Nothing changes. Truth doesn't matter. Power does." A tragic waste of a noble soul.*
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**PROFESSOR MIRANDA QUESTSEEKER** ::

*If Survived:*
{{description,note
*Publishes seventeen books about the World-Splitter. Becomes most famous scholar in Tirvandor. Drives her research team insane with enthusiasm. Visits heroes yearly: "YOU HAVE TO SEE MY NEW DISCOVERY!" Never marries: married to her work. Dies at age ninety-two, mid-sentence, explaining quantum planar theory.*
}}

*If Died During Campaign:*
{{description,note
*The Silverpine Magical Academy establishes "Miranda Questseeker Prize for Reckless Brilliance." Every year, they award it to the scholar who took the biggest intellectual risk. Her final words become the Academy's motto: "But what if we tried?"*
}}

**MASTER HUNTER KAEL DRAGONSBANE** ::

*If Survived Dragon Encounter:*
{{description,note
*Finally has purpose beyond revenge. Opens school for young hunters. Teaches them: "Hunt monsters, not for glory, but to protect. And know when to show mercy." Lives to old age, surrounded by students. Dies peacefully, dreaming of Thornwatch as it was.*
}}
*If Died Fighting Dragon:*
{{description,note
*Gets his death wish, dies saving heroes from Infernalix. His final words: "Thornwatch... I kept my promise." Becomes legend among hunters. Statues erected. Songs sung. His sacrifice mattered.*
}}
*If Never Recruited:*
{{description,note
*Hears about dragon battle, realizes he missed his chance. Falls into depression. Eventually finds redemption helping rebuild areas damaged in campaign. Quiet ending, but meaningful.*
}}

**CAPTAIN THALIA LIGHTBRINGER (Paladin)** ::

*If Recruited:*
{{description,note
*Becomes Lord Commander of Reformed King's Guard. Implements "Justice Before Loyalty" doctrine. Root out corruption ruthlessly but fairly. Many attempt assassination, all fail. Retires at fifty to write her memoirs: "Oaths Worth Keeping." Becomes required reading for all paladins.*
}}
*If Not Recruited:*
{{description,note
*Watches from afar, regrets not joining. Later approaches heroes: "I should have stood with you. I chose order over justice. I'm sorry." Spends rest of career making amends, defending the powerless.*
}}
\column
**SAGE CORNELIUS** ::

*If Given His Book:*
{{description,note
*Publishes definitive history of Pre-Worldrend era. Finally gets the recognition he deserved. Spends final years content, knowing he was right all along. Leaves massive donation to libraries. His funeral is attended by hundreds of scholars. They all say: "He was right. We should have listened."*
}}

*If Never Given Book:*
{{description,note
*Dies shortly after campaign, still dismissed as senile. His unpublished research is found after death, proves he was right about everything. Tragic waste. Heroes feel guilt for not helping him.*
}}

**ARCHDRUID SILVARIS OAKENHEART** ::

*If Oath Taken Regarding Dragon:*
{{description,note
*Checks in yearly to ensure heroes kept their promise. If they did: grants them Blessing of the Wild, animals aid them always. If they broke oath: "Nature remembers. And nature never forgives." Becomes distant, disappointed.*
}}
*If No Oath:*
{{description,note
*Continues tending forest. Occasionally sends cryptic messages to heroes via animal messengers. "The world is changing. The trees remember you. They approve."*
}}

**GARRETT STONE (The Redeemed Widower)** ::

*If Shown Mercy:*
{{description,note
*Becomes vocal advocate against cult recruitment. "I know how they prey on grief, on pain. Let me help others avoid my mistakes." Saves dozens from joining dangerous groups. Eventually finds new love, remarries. Names son after the hero who showed him mercy. Lives meaningful, good life.*
}}

*If Killed/Arrested Harshly:*
{{description,note
*Becomes martyr for Unbound cause. "See? The kingdoms show no mercy. Corvus was right." His death recruits more to extremism than his life ever did. Heroes regret harsh treatment.*
}}

**CAPTAIN LYRA SWIFTWIND (Silverpine Watch Captain)** ::

*If Survived:*
{{description,note
*Promoted to Regional Commander. Never forgets the local heroes who saved her town. Retires honorably after twenty more years of service. Her grandchildren grow up hearing stories: "And then the heroes came..."*
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

*If Died Protecting Town:*
{{description,note
*Silverpine builds statue in town square. Every Watch Captain swears oath before it: "I will protect the innocent, as Lyra did." Legacy of duty.*
}}

**ELDER THOM OAKHEART (Elder of Silverpine's Human Quarter)** ::

*If Nephew Rescued:*
{{description,note
*Merrin becomes priest, dedicating life to helping cult victims. Thom lives to see him ordained. Dies peacefully, knowing his faith in heroes was justified. Last words: "Thank you for saving my boy."*
}}
*If Nephew Died:*
{{description,note
*Thom becomes broken, bitter old man. Blames heroes for not acting faster. Spends final years drinking, muttering about "if only..." Tragic end.*
}}

**THE LICH OF RAVEN'S KEEP** ::

*If Destroyed:*
{{description,note
*Phylactery crumbles. Ancient soul finally free. In final moment, remembers who he was before undeath: a guardian, like Blackwoods, who waited too long for meaning. "Thank you... for ending my vigil..."*
}}
*If Survived:*
{{description,note
*Disappears into obscurity, which is the worst of the outcomes and should be played as one. He wanted Corvus's body and did not get it, and a lich who has waited three hundred years is patient enough to wait for the next Blackwood. Centuries later, rumors surface of a lich in distant lands, protecting villages from undead. Perhaps redemption is possible, even for the undead.*
}}

**KING ALDRIC IV** ::

*If Remains King:*
{{description,note
*Known as Aldric the Reformer. Spends reign making amends for father's crimes. Never fully escapes guilt. Dies believing he failed to make enough change. History judges him kindly. He tried.*
}}
*If Abdicates:*
{{description,note
*Enters monastery. Spends life in service, prayer, and charity. Anonymous monk who was once king. Finds peace he never had on throne. Dies believing he did right thing.*
}}
\column
**CORVUS BLACKWOOD / LORD SHADOWS** ::

*If Lived (Stabilized):*
{{description,note
*Spends years in recovery. Physical and mental. Eventually pardoned. Becomes advocate for peaceful reform. "I was wrong about the method. But not about the cause." Establishes charity for families wronged by nobility. Never fully recovers from trauma, but finds purpose helping others. The black veins finish their work five years on. Dies peacefully at sixty, surrounded by those he helped. Final words: "Mother... I kept trying... I hope you're proud..."*
}}

*If Died at Rift:*
{{description,note
*Becomes complex historical figure. To the pamphleteers he is a terrorist, to the ballad-singers the man who finally told the truth, and neither has it quite right. Memorials go up, a few in celebration and more in mourning. Heroes are asked often: "Was he villain or victim?" Answer: "Both."*
}}
*If Peacefully Convinced to Stand Down:*
{{description,note
*Best ending. Disbands Unbound peacefully. Becomes political activist. Writes books. Gives speeches. Challenges systems without violence. Lives to see real reforms. Becomes senator in new Republic (if formed). Dies old and satisfied, knowing he helped change world WITHOUT destroying it. This is the good ending he deserved.*
}}

### The Heroes: Your Personal Epilogues

**Rewards for All Heroes:** ::

**Titles Granted:** ::
- "Hero of Tirvandor"
- "Savior of the Two Continents"
- "Guardian of Truth" (if exposed history)
- "Defender of the Rift"

**Material Rewards:** ::
- 50,000 gold pieces each
- Estate/land grant in location of choice
- Lifetime pension from crown
- Free lodging in any royal establishment

**Magic Item Rewards:** ::
- Keep all found equipment
- One additional legendary item per PC (DM choice)
- Legendary boons related to their heroic deeds

**Social Status:** ::
- Nobility title (if desired, can refuse)
- Instant recognition anywhere in Thaldros or Aethoria
- Doors open everywhere
- People trust you implicitly

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**INDIVIDUAL EPILOGUE PROMPTS:** ::

*DM should personalize based on each PC's actions and player's preferences:*

**For the Leader:** ::
{{description,note
*Kingdoms seek your counsel. Future adventurers ask your advice. You've become more than hero: you're symbol. What do you do with that responsibility?*
}}
**For the Warrior:** ::
{{description,note
*Songs are sung about your battles. Soldiers train using your techniques. The Battle of the Primordial Rift enters military textbooks. How do you feel being a legend?*
}}
**For the Spellcaster:** ::
{{description,note
*The Silverpine Magical Academy offers position as Archmage. Your insights into Primordial magic are unprecedented. Scholars beg for your time. What discoveries will you pursue?*
}}
**For the Rogue:** ::
{{description,note
*You could retire wealthy beyond dreams. Or you could use your skills for greater causes. Thieves Guild wants you. King's spy network wants you. Revolution wants you. Which shadows will you walk in?*
}}
**For the Cleric/Paladin:** ::
{{description,note
*Your god is pleased. You upheld truth, showed mercy, fought for justice. You're offered leadership of your church. Or perhaps you prefer walking among people, helping quietly. What form will your faith take?*
}}
**For the Ranger/Druid:** ::
{{description,note
*Nature remembers you. Animals trust you. Ancient forests open for you. You could become legend among druids, or return to simple life in woods. Which calls to you?*
}}
**For Every Hero:** ::
{{description,note
*You saved the world. You dragged an old crime into daylight and made a kingdom look at it. You gave a voice to people history had erased, and you proved that being listened to matters, even when it arrives too late to help.*
}}

{{description,note
*But campaigns end. Heroes retire. Life continues.*
}}

{{description,note
*What will you do with the rest of your story?*
}}
\column
### One Year Later: The Anniversary

##### Read Aloud:
:
{{description,note
*One year to the day after the Battle of the Primordial Rift, you gather at the site. It's different now. The Rift has closed. Reality is stable. Grass grows. Birds sing. A memorial stands here: black marble obelisk listing names of all who died. Unbound and allied forces alike. "They died believing in something," the inscription reads. "May we honor all who seek justice, even when they seek it wrongly."*
}}

**Who Attends:** ::
- Surviving NPCs (Miranda, Kael, Thalia, whoever lived)
- King Aldric IV (or successor if abdicated)
- Reformed Unbound members
- Families of fallen soldiers
- The heroes

**Moment of Silence:** ::
{{description,note
*As sun sets, silence falls. Each person here lost something. But each also gained something: understanding that truth matters, that justice is complicated, that even enemies deserve to be heard. You think of Corvus: villain and victim, wrong and right, monster and man. And you realize: you understood him. You gave him what he wanted most. To be heard. That has to count for something.*
}}
**Final Scene:** ::

{{description,note
*As stars emerge, Professor Miranda approaches with flask. "To fallen friends?" You drink, to those who died fighting, to those who died believing, to those who changed the world. The flask passes person to person. Former enemies drinking together, acknowledging shared humanity. The Age of Lies is over. The Age of Truth has begun. It won't be easy. But it will be honest. And that's worth everything.*
}}

### Twenty Years Later: The Legacy

##### Read Aloud:
::
{{description,note
*Twenty years. A generation. Children born after the Battle of the Rift are coming of age. They don't remember Lord Shadows. They don't remember the old kingdoms, the old ways, the old lies. They grew up in world you created.*
}}

{{description,note
*History classes teach about the Shattered Oaths, the campaign that changed everything. Scholars debate whether heroes made right choices. Artists create plays, songs, stories about your adventures. Some are accurate. Most aren't. But that's how legends work.*
}}
{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

{{description,note
*You're older now. Grayer. Scars ache in cold weather. But you're still heroes. Still respected. Still sought for wisdom. Young adventurers approach you: "How did you do it? How did you save the world?"*
}}

{{description,note
*And you tell them truth: "We didn't save the world. We gave it a chance to save itself. We told it what had been done to the Blackwoods and the Keepers, and then we got out of its way. The world did the rest."*
}}

{{description,note
*"Can we do that too?" they ask, eager, idealistic.* ::
}}

{{description,note
*You smile. "Yes. That's what heroes do. Go. Find your own campaign. Create your own legends. The world always needs more truth-seekers."*
}}
\column
**The Final Image:** ::

{{description,note
*You watch them go, young adventurers, setting out, full of hope. Like you once were. And you realize: your campaign never really ended. It turned into something larger than any of you, and it is still going without you.*
}}

{{description,note
*Somewhere, Corvus Blackwood smiles. Not Lord Shadows, just Corvus, a boy who wanted his family remembered. And they are. They will be. Forever.*
}}

{{description,note
*You did it. You saved more than the world.*
}}

{{description,note
*You saved the truth.*
}}


{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

## Epilogue 2: The Revolutionary Ending (Heroes Joined Corvus)

*If heroes sided with Lord Shadows and helped him reshape the world*

### The Controlled Worldrend

##### Read Aloud:
::
{{description,note
*The World-Splitter activates. But this time, it's controlled. Precise. Corvus stands at the center, hands on all five Components, you beside him. Power flows, reality-bending, world-shaping power. But you're guiding it. Together.*
}}

{{description,note
*The Primordial Rift doesn't tear open. Instead, it becomes a lens, focusing the World-Splitter's power on specific targets: the corrupt noble holdings, the unjust laws carved into reality itself, the systems built on lies. And they... unmake. Carefully. Surgically.*
}}

{{description,note
*Corrupt nobles wake to find their estates transformed into public land. Unjust laws simply cease to exist, as if they never were. And across both continents, people feel it, a change in the fundamental nature of power. The old order is ending. A new one begins.*
}}

**The First Day:** ::

{{description,note
*Chaos erupts. Nobles who built fortunes on corruption find their wealth redistributed. Guards sworn to unjust laws find themselves oath-free, able to choose. Kings discover their absolute power has limits now. Enforced not by armies, but by reality itself.*
}}

{{description,note
*Some resist. Violence flares. But the World-Splitter's changes are absolute. You can't oppress when reality itself prevents it. You can't hoard when the world redistributes. It's not perfect, rushed, sometimes too harsh, but it's done. The Age of Lies is over.*
}}

**Corvus's Reaction:** ::

{{description,note
*He collapses, exhausted but smiling. "We did it. Not destruction, transformation. Justice without genocide. My family... they'd be proud." He looks at you, tears streaming. "Thank you. For believing I could be more than just revenge. For showing me there was another way."*
}}
\column
### The Brother at Crossroads

**The Hand He Keeps Gloved:** ::

{{description,note
*It is the hand that gives him away. Three weeks after the Rift, reaching for a water cup at a council table, Corvus lets the glove slip and you see the black tracing under the skin of his left wrist. It is further up the arm than it was at the Rift. He sees you see it. "Blackwood blood cannot leave the ancestral seat," he says, in the flat voice of a man reciting a sentence he has recited to himself for years. "Not without leave from the living head of the house." He puts the glove back on. "There is a living head of the house. I will not spend him to buy myself years. That is the whole of the joke." He is fifty-five years old, and the veins allow him five more.*
}}

**What You Find in the West:** ::

{{description,note
*He tells you where. It costs him more than the Rift did, because he has not said the name aloud in forty-three years and the whole of his caution was built around never saying it, but the black is past his wrist now and you have earned the asking. The town is Crossroads, which answers to the Iron Guild and not to any Crown, which is precisely why a Blackwood could live there unfound. You find the tent by asking after the man who feeds two hundred people a day. The shield is inside, propped against the tent pole where no Crown clerk passing on the road would ever see it: a raven on a dark field. The man is forty-three, sunburnt, and calls himself Marcus Ashford. He was still in swaddling when the purge came. He remembers nothing of his parents. He knows the name only because a servant carried him out of the fire and told him before she died.*
}}

**Leave to Go:** ::

{{description,note
*Corvus rides out to meet him and sits with him a full day before he says who he is. Marcus does not weep and does not embrace him. He listens. Then he asks what his brother came for, and Corvus tells him the truth, which is that he came to beg one sentence from the living head of House Blackwood. That is what Marcus is. He was the son the Royal Decree never named, so he is the one Blackwood the Crown never unmade, and the old blood counts him head of the house whether he wants it or not. He gives the sentence plainly. "Go where you like. You have my leave, and you had it before you asked for it."*
:
*The veins stop that night. They do not fade. Corvus's left hand stays marked black to the knuckle for the rest of his life, and he never wears the glove again. But they stop, and everything below happens because of a sentence spoken outside a tent at Crossroads.*
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

### The First Year: Chaos and Hope

**Immediate Consequences:** ::

**Political:** ::
- Thaldros in turmoil, Aethoria unsettled
- Great houses fall or bend; the Crown itself is in question
- New governments forming everywhere
- Assembly and council movements gain momentum in both realms

**Social:** ::
- Former nobles angry, displaced
- Commoners uncertain but hopeful
- Class system collapsing
- Massive social upheaval

**Economic:** ::
- Wealth redistribution causes short-term crisis
- Eventually stabilizes as economy democratizes
- Trade networks reorganize
- New opportunities for everyone

**Heroes' Role:** ::

{{description,note
*You're heroes no longer. You're architects of the new world, and the world cannot decide what to make of that. Saviors in the pamphlets, tyrants from the pulpits. "You used world-ending magic to enforce your vision," critics say. "How are you better than kings?"*
}}

{{description,note
*The question haunts you. Did you do right? Or did you become what you fought against, people imposing their will on others, even for "good" reasons? There's no easy answer.*
}}
**Corvus as Leader:** ::

{{description,note
*Lord Shadows Blackwood becomes First Speaker of the New Tirvandor Council. Not a king: he refuses crown. But a voice. An advocate. He's brilliant, passionate, committed. But also... traumatized. Sometimes his judgment is clouded by forty-three years of pain. You have to temper his zeal, remind him: "Justice, yes. But not vengeance."*
}}
---

### Five Years Later: The New World

##### Read Aloud:
::
{{description,note
*Five years. The dust has settled. The New Tirvandor is... complicated. Better in many ways, no more inherited nobility, justice system reformed, opportunities for all. But also messier. Turns out, perfect systems enforced by magic still depend on imperfect people to run them.*
}}

**The Good:** ::
- Education available to all
- Meritocracy replacing aristocracy
- Historical injustices being addressed
- Truth commissions operating transparently
- Former Unbound integrated into society

**The Bad:** ::
- New forms of corruption emerging
- Some areas resist change violently
- The Aethorian Harmony turns hostile, fearing the revolution crosses the sea
- Economic inequality still exists (different form)
- Power vacuums filled by opportunists

**The Complicated:** ::
{{description,note
*You saved the world. You built something better. But you also played god. Used ultimate power to enforce your vision. Some of you struggle with that. "Did we have the right?" you ask each other. "Yes," Corvus says. "When the alternative is continued oppression, we had the duty." But you're not always sure.*
}}
**Heroes' Personal Struggles:** ::

{{description,note
*One party member leaves. "I didn't sign up to remake the world in my image. I just wanted to stop bad guys." Another doubles down: "We did the right thing. The only thing." The rest of you exist in between, uncertain, doing your best.*
}}

### Twenty Years Later: Legacy of Revolution

##### Read Aloud:
::
{{description,note
*Twenty years since the Controlled Worldrend. History's judgment is... mixed. The New Tirvandor is undeniably better for common people. But you wonder sometimes: could you have achieved this without magic? Through gradual reform, persuasion, example? You'll never know.*
}}

**The New Tirvandor:** ::
- Elected councils govern in place of the old Crown
- Education and healthcare universal
- No noble class (officially)
- Economic opportunity widespread
- But: new elites emerging, systems show cracks

**Corvus at Seventy-Five:** ::
{{description,note
*He's older, grayer, tired. "I spend my life fighting to unmake kings," he tells you. "And now I realize: I became one. A benevolent tyrant is still a tyrant." He's resigned from Council leadership. Travels now, teaching, helping, trying to make amends for the harsh parts of the revolution. Still haunted. But finally at peace with who he is.*
}}

**Your Reputation:** ::
- Some view you as greatest heroes ever
- Others see you as dangerous radicals
- Most acknowledge: your intentions were good
- All agree: you changed everything

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page


**The Question:** ::

{{description,note
*A young scholar interviews you for her thesis. "Do you regret it? Using the World-Splitter?" You consider. "No," you say slowly. "But I'm not proud of it either. We saved millions from oppression. But we imposed our will on the world. That's... complicated. Would I do it again, knowing everything? Ask me in another twenty years."*
}}
---

### The Final Scene: Corvus's Epilogue

**Corvus's Last Years:** ::

{{description,note
*He dies at seventy-eight, peacefully in sleep. At his funeral, thousands attend: from former Unbound to reformed nobles to common citizens whose lives improved. No grand monument. He requested simple stone: "Corvus Blackwood. He tried. It mattered."*
}}
\column
**His Final Letter to You:** ::
::
{{description,note
*"Dear friends, by the time you read this, I'll be gone. Thank you. For believing I could be more than my trauma. For showing me revolution didn't require genocide. For helping me honor my family without dishonoring myself. We didn't create perfect world. But we created better one. That's enough. Rest now. You've earned it."*
:
-*Corvus* 
}}

**Your Reflection:**

{{description,note

*You stand at his grave, older now, grayer. "Was it worth it?" someone asks. You look at the world around you: imperfect, struggling, but freer. "Yes," you say. "It was worth it. Not because we were perfect. But because we tried to do better. And sometimes, that's all heroes can do."*
}}
{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

## Epilogue 3: Redemption Ending (Peaceful Resolution)

*If heroes convinced Corvus to stand down through dialogue*

### The Moment of Peace

##### Read Aloud:
::
{{description,note
*Corvus's hand hovers over the Components. For a long, terrible moment, everything balances on edge. Then... he steps back. "You're right," he whispers. "I've become what I hated. My mother would be ashamed." He falls to his knees, weeping. "I'm so tired of hating. So tired of being the villain."*
}}

{{description,note
*You approach slowly. No sudden movements. "You're not a villain," you say gently. "You're a victim seeking justice. There's a difference. Let us help you. Let us find another way."*
}}

{{description,note
*He looks up, tears streaming. "After everything I've done... you'd still help me?"*
}}

{{description,note
*"Yes."* 
}}

{{description,note
*He breaks completely. Forty-three years of rage and pain pouring out. The Unbound army watches, uncertain. Their leader is crying. Then, one by one, they lower their weapons. The battle is over. Not through violence. But through understanding.*
}}
---

### The Reconciliation (One Month Later)

##### Read Aloud:
::
{{description,note
*Kaer Thandros's throne room. But it's different. King Aldric IV has abdicated, not forced, but voluntarily. "I don't deserve this crown," he said. "Let someone worthy lead." A temporary council governs now. And standing before them: Corvus Blackwood, unarmed, unmasked, ready to face judgment.*
}}

**The Trial:** ::

{{description,note
*It's not a traditional trial. No execution awaiting. Instead: Truth and Reconciliation Commission. Corvus testifies for three days. Everything. His family's murder. His years of planning. The Unbound's crimes. His own crimes. He hides nothing.*
}}

{{description,note
*"I was right about the truth," he says. "Wrong about the method. I hurt innocent people. I cannot undo that. I can only... try to do better."* 
}}

\column

**The Verdict:** ::
{{description,note
*"Corvus Blackwood," the Council Speaker says, "you are guilty of rebellion, murder, and treason. But you are also victim of genocide, witness to historic injustice, and ultimately... someone who chose peace when you could have chosen destruction."* 
:
*"Your sentence: Twenty years of service. You will work to undo the damage you caused. You will help reform the systems you rebelled against. You will teach others that justice doesn't require violence. And at the end... if you've truly made amends... you'll be free."* 
:
*Corvus accepts. "Thank you. For giving me a chance to be more than my trauma."*
}}

### The Brother at Crossroads

**A Sentence He Cannot Serve:** ::

{{description,note
*In the corridor after the verdict he pulls off his left glove and shows you the hand. The black is past the wrist. "Twenty years," he says, with no self-pity in it at all. "The veins allow me five away from Raven's Keep, and the Rift was a month ago. Somebody ought to tell the Council their arithmetic is generous." Blackwood blood cannot leave the ancestral seat without leave from the living head of the house. He has known for forty-three years exactly who that is and exactly where to find him, and he has never once gone to ask, because asking means putting a thread in the Crown's hand that leads straight to the last Blackwood heir.*
}}

**The Raven on the Tent:** ::

{{description,note
*He gives you the name and the town, which is the first time in forty-three years he has given either to anyone. Crossroads answers to the Iron Guild and not to any Crown, which is precisely why a Blackwood could live there unfound that long. You find him in a refugee camp's meeting tent, and the shield is inside it rather than over the door: a raven on a dark field, turned to the canvas. He is forty-three years old, he calls himself Marcus Ashford, and he has been feeding two hundred people a day for six years without once using his own name. He was carried out of the fire in swaddling. He is the younger brother, and he is the last Blackwood the Royal Decree never named.*
}}

**Leave to Go:** ::

{{description,note
*Marcus comes back east with you. The reunion is quieter than you expected, two men who share nothing but a dead family and a name neither was permitted to keep. When Corvus finally explains the curse, Marcus laughs at him, gently, for having carried it alone so long. Then he gives the old blood-oath what it has always asked for from the living head of the house: that his brother may go where he pleases, for as long as he pleases, with the family's leave.*
:
*The veins stop spreading inside the week. Corvus serves all twenty years of his sentence and lives thirty-five past the Rift, and every one of those years is a gift from a man in a tent at Crossroads who was never told he was head of anything.*
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

### Five Years Later: The Reformer

**Corvus's Work:** ::

{{description,note
*He's tireless. Helping victims of the Unbound's violence. Advocating for reform. Speaking at truth commissions. Writing books about justice without violence. "I was wrong," he says publicly, repeatedly. "Let me show you better way."*
}}
**The Systemic Changes:** ::

- Truth Commissions established nationwide
- Historical injustices being addressed
- Nobility reforms (gradual but real)
- Reparations programs for wronged families
- Education about true history

**Heroes' Role:** ::

{{description,note
*You're advisors, advocates, bridges between old and new. You push for change while preventing chaos. It's slower than the revolutionary ending. Messier. But also... more sustainable. Legitimate. People accept reforms because they understand why, not because magic forced them.*
}}
**Corvus and King Aldric IV:** ::

{{description,note
*An unlikely friendship forms. The king who inherited crimes and the man who survived them. They work together on reforms. "Strange," Thandris says one day. "The person I feared most became my greatest ally." Corvus smiles sadly. "Because you gave me something I never had: hope that change was possible without blood."*
}}

### Twenty Years Later: Freedom Earned

##### Read Aloud:
:
{{description,note
*Twenty years of service complete. Corvus Blackwood stands before the Council again. Older now, seventy-five, gray-haired, worn from two decades of hard work. "Corvus Blackwood," the Speaker says, "you have fulfilled your sentence. You are hereby pardoned, freed, and... honored. You showed us that even the darkest paths can lead to light."*
}}

**The Celebration:** ::

{{description,note
*Thousands attend his pardon ceremony. Former Unbound members he rehabilitated. Families he helped reconcile. Students he taught. "This man," a former enemy says, "tried to destroy the world. Instead, he helped rebuild it. That's the definition of redemption."*
}}
**Corvus's Speech:** ::

{{description,note
*"I don't deserve this," he says quietly. "Every day I live, I remember those who died because of me. But I also remember those I've helped since. I can't balance the scales. Blood spilled can't be unspilled. But I can try. Every day, I can try to be the man my mother hoped I'd become. That's all any of us can do."* 
}}

### Thirty Years Later: The Legacy

**Corvus at Eighty-Five:** ::

{{description,note
*He's old now, but still active. Teaches at university. Advises on conflict resolution. "Tell me about Lord Shadows," students ask. He smiles sadly. "Lord Shadows was a frightened boy who grew into angry man. But with help... he became something better. Not hero. Not villain. Just... human. That's the most any of us can be."*
}}
**The Blackwood Institute:** ::

{{description,note
*He establishes research center: studying how to address historic injustice without violence. It becomes world-renowned. Other nations send students. The curriculum: "How to seek truth without destruction. How to demand justice without becoming unjust."*
}}
**His Death (Age 90):** ::

{{description,note
*Dies peacefully, surrounded by friends, former enemies, and you: the heroes who showed him another way. His final words: "Thank you. For seeing the boy behind the monster. For giving me chance to be better. Tell them... tell them anyone can change. Anyone."*
}}
**His Grave:** ::

{{description,note
*Simple stone in Blackwood family plot, reunited with his parents. Inscription: "Corvus Blackwood. Victim who became villain who became teacher. Proof that redemption is possible."*
}}

### Your Epilogue (Peaceful Ending):

**The Heroes' Reward:** ::

{{description,note
*You're remembered not for defeating a villain, but for redeeming one. That's rarer. Harder. More valuable. You proved that understanding matters more than victory. That dialogue works. That even the most broken souls deserve chance to heal.*
}}
**The World You Created:** ::

{{description,note
*Slower change than revolutionary ending. But more stable. More accepted. The reforms came from persuasion, not force. From example, not edict. It took longer. But it lasted. And that matters.*
}}
**The Final Reflection:** ::

{{description,note
*"We saved the world twice," you realize. "Once from the Second Worldrend. Again from the revenge cycle. We showed Corvus mercy. He showed the world redemption. Together, we proved that broken systems can be fixed without breaking everything else."* 
}}

{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

## Epilogue 4: Tragic Ending (If Second Worldrend Succeeded)

*If heroes failed to stop the World-Splitter in time*


### The World Breaks

##### Read Aloud:
::
{{description,note
*The six rounds pass. The World-Splitter completes. And reality... tears. Not controlled. Not careful. Just raw, cataclysmic power unleashed. The Primordial Rift splits wide. Mountains crumble. Seas boil. The ground beneath your feet literally SPLITS IN HALF.*
}}

{{description,note
*You run. Everyone runs. Unbound, allied forces, even the Primordial entity. Everything flees the epicenter of devastation. Behind you, the world is being unmade. Ahead... uncertain.*
}}
**The Immediate Aftermath:** ::

- Primordial Rift expands 100 miles in all directions
- Northern Thaldros Mountains collapse
- Earthquakes register across both continents
- Coastlines reshape
- Tens of thousands dead in initial event

**Corvus in the Chaos:** ::

{{description,note
*If still alive: "What have I done? WHAT HAVE I DONE?" He's broken, trying frantically to reverse it. But the World-Splitter is beyond anyone's control now. It will burn itself out... eventually. The question is: will there be a world left?*
}}

### The Long Night (One Year Later)

**Survival Campaign:** ::

{{description,note
*The campaign doesn't end. It transforms. From "save the world" to "survive the broken world." The Worldrend continues, slower now, but unstoppable. Reality tears open randomly. Primordial entities wander through rifts. Geography changes monthly. Nothing is stable.*
}}
**Your New Quest:** ::

- Protect refugees from reality tears
- Fight off Primordial creatures
- Search for way to seal the Rift permanently
- Unite scattered survivors
- Prevent total civilization collapse

**The Survivor Settlements:** ::

{{description,note
*Humanity endures. In protected valleys, in sealed cities, in floating islands where reality still works. You become wardens, guardians, leaders. Not of a kingdom. Of survival itself.*
}}
\column
**Corvus's Fate:** ::

*If survived:*
{{description,note
*He dedicates remaining life to finding solution. Eventually discovers way to create "stable zones", areas where reality is reinforced, protected from the Worldrend. Dies creating the first one, sacrificing himself to power the ward. His last words: "I broke the world. Let me fix one piece of it."*
}}


### Ten Years Later: The Shattered World

**The New Normal:** ::

{{description,note
*The Worldrend has stopped expanding. Primordial entity defeated or sealed. But damage is permanent. The world is... different. Shattered. Tirvandor is now dozens of island-realities, connected by dangerous "between-spaces" where physics doesn't work.*
}}
**What Remains:** ::

- Kaer Thandros (protected by massive magical wards)
- Aethermere (sunk partially, now amphibious city)
- Scattered settlements in stable zones
- Perhaps 40% of pre-Worldrend population
- New species entering through permanent rifts

**Your Role:** ::
:
{{description,note
*You're legends now. Not triumphant heroes, but survivors. "They fought Lord Shadows," people say. "They tried to stop it. It wasn't enough... but they tried." You're neither celebrated nor blamed. Just... remembered. The Heroes Who Were There When the World Broke.*
}}


### Thirty Years Later: The Adapted World

**Life Goes On:** ::
:
{{description,note
*Humanity is resilient. The Shattered World is dangerous, strange, but livable. New generation doesn't remember the old world. To them, reality tears and floating islands and Primordial creatures are just... normal. They've adapted.*
}}
**Your Legacy:** ::
:
{{description,note
*You're old now. The last people who remember united Tirvandor. Students ask: "What was it like? Before?" You tell them. About solid ground that stayed solid. About maps that didn't change. About a world that made sense. They listen, fascinated, but can't really imagine it.*
}}
{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

**The Final Lesson:** ::

*"Could you have stopped it?" someone asks. "Maybe," you say honestly. "We tried. But we weren't fast enough, or strong enough, or lucky enough. Sometimes heroes fail. Sometimes the world breaks despite your best efforts. The question isn't whether we failed. It's what we did after. We didn't give up. We helped people survive. We built new world from pieces of old. That's something."* ::

---

### Campaign Complete

**THE END** ::

*...or is it just the beginning?*

**Hooks for Future Campaigns:** ::
- Components remain (if not destroyed) - new threats emerge
- Political instability from reforms - heroes needed again
- Other historical injustices discovered - truth commissions find more
- Unbound remnants reform peacefully - but face persecution
- New villains exploit power vacuum - someone must stop them
- Cross-continental threats - Aethoria needs heroes too
\column
**But For Now:** ::

Your campaign is complete. Your heroes have earned their rest. The tale is told.

Thank you for playing **The Shattered Oaths**. ::

May your next adventure be equally memorable. ::

*The Shattered Oaths Campaign*  
*A Tale of Justice, Truth, and the Price of Both*

**THE END** ::
{{pageNumber,auto}}
{{footnote Act III: The Second Worldrend}}
\page

# Appendix A: Campaign NPCs

{{monster,frame,wide
## Lord Shadows Blackwood
*Medium Humanoid (Human), Lawful Neutral (trending chaotic)*
___
**Armor Class** :: 18 (studded leather +1, Dex, defensive)
**Hit Points** :: 120 (16d8 + 48)
**Speed** :: 30 ft.
![lord_shadows_blackwood](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-lord-shadows-blackwood.jpg){width:325px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|20 (+5)|16 (+3)|16 (+3)|14 (+2)|18 (+4)|
___
**Saving Throws** :: Dex +10, Int +8, Cha +9
**Skills** :: Acrobatics +10, Deception +14 (expertise), Insight +7, Intimidation +9, Investigation +8, Perception +7, Persuasion +14 (expertise), Sleight of Hand +10, Stealth +15 (expertise)
**Damage Resistances** :: Poison (built tolerance)
**Senses** :: Passive Perception 17
**Languages** :: Common, Thieves' Cant, Elvish, Dwarvish, Undercommon
**Challenge** :: 14 (11,500 XP)
___
**Cunning Action** :: Bonus action to Dash, Disengage, or Hide.
**Evasion** :: Take no damage on successful Dex save, half on failure.
**Uncanny Dodge** :: Reaction to halve damage from one attack.
**Reliable Talent** :: Treat rolls of 9 or lower as 10 on ability checks.
**Elusive** :: No attack rolls have advantage against him.
**Sneak Attack** :: Once per turn, deals extra 7d6 damage with advantage or ally nearby.
**Assassinate** :: Advantage on attack rolls vs. creatures that haven't acted yet in combat. Hits on surprised creatures are automatic crits.
**Infiltration Expertise** :: Can create false identity (background, profession, affiliations) that's nearly undetectable.
**Impostor** :: Can mimic speech, writing, behavior of anyone studied for 3+ hours, others have disadvantage on detecting.
**Action Surge (1/Rest)** :: Take additional action on turn.
**Second Wind (1/Rest)** :: Bonus action, regain 1d10+3 HP.
**Shadow Affinity (Innate Magic)** :: Corvus's Blackwood fey blood grants innate shadow magic (Charisma, spell save DC 17, no material components). At will: *minor illusion*, *darkness*. 3/day each: *misty step*, *dimension door*, *counterspell*, and *shadow step* (as *misty step*, but he may teleport up to 60 ft. between two areas of dim light or darkness). The bloodline is only half of it. The rest was bought: pacts made with things that live in the spaces between planes, at a price he has never named. He is a shadow-blooded assassin rather than a trained wizard, and this block gives him no prepared spellcasting.
**The Dying Curse** :: Black veins spread from his left hand toward his heart, the Raven's Keep curse slowly killing him (perhaps five years left). No combat effect, but it drives his desperation and, in the finale, his willingness to gamble everything.
### ACTIONS
**Multiattack** :: Makes three attacks with rapier or hand crossbow.
**Rapier +2 "Vengeance"** :: Melee Weapon Attack: +12 to hit, reach 5 ft., one target. *Hit: 1d8+7 piercing damage, plus 7d6 Sneak Attack if applicable, plus 2d6 poison damage (poisoned blade).*
**Hand Crossbow +1** :: Ranged Weapon Attack: +11 to hit, range 30/120 ft., one target. *Hit: 1d6+6 piercing damage, plus 7d6 Sneak Attack if applicable.*
**Assassin's Strike** :: If target is surprised, attack automatically crits. On crit, target must succeed DC 18 Constitution save or be reduced to 0 HP.
### REACTIONS
**Uncanny Dodge** :: Halve damage from one attack.
**Riposte** :: When enemy misses with melee attack, can make opportunity attack with advantage.
### LEGENDARY ACTIONS (2/Turn):
**- Hide** :: Attempts to hide.
**- Strike** :: Makes one weapon attack.
**- Escape** :: Uses Cunning Action to Disengage and moves up to speed.
:
**"They took my name, my lands, my family. But they couldn't take who I am."**
}}

{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

**DM Note (the Corvus ladder):** One ladder of Corvus stat blocks runs across both books, and a table only ever needs the rung that matches the scene. **CR 9, the recruiter mask:** the scholarly employer he wears in public. **CR 11, component-empowered:** Corvus with a World-Splitter Component in his hands. **CR 14, full:** the whole man, mask off, nothing held back. **The block above is the fourth rung, this book's assassin build.** It sits at CR 14 beside the full version, tuned for a killer who opens from stealth rather than a caster who trades spells, and it is the one Shattered Oaths uses from Quest 2.3 onward. Pick a rung before the session and stay on it. ::

### Basic Information
- **Race:** Human
- **Age:** 55
- **Location:** Raven's Keep (the ancestral Blackwood seat) and various hidden locations
- **Role:** Exiled Lord of House Blackwood, Rebel Leader
- **Alignment:** Lawful Neutral (trending chaotic as desperation grows)
- **Class:** Rogue 13 (Assassin) / Fighter 3, with innate Blackwood shadow magic

### Physical Description
Gaunt and weathered (6'0", 160 lbs), looking older than his years. Dark hair (graying prematurely) kept short for practicality. Gray eyes that hold both pain and determination. Numerous scars from years living rough. Wears dark, nondescript clothing - designed to blend in anywhere from noble court to street. Face is unmemorable by design - he's learned to be invisible.

### Equipment
- **Armor:** Studded Leather +1 "Shadow's Embrace" (dark, silent, +advantage on Stealth in dim light)
- **Primary Weapon:** Rapier +2 "Vengeance" (family heirloom, only thing saved from exile)
- **Secondary:** Hand Crossbow +1, 30 poisoned bolts
- **Cloak:** Cloak of Displacement (attackers have disadvantage, as Blur spell)
- **Ring:** Ring of Mind Shielding (protects thoughts, stores soul if killed)
- **Amulet:** Amulet of the Black Raven (immune to divination and scrying; he would sooner lose a limb than the amulet)
- **Staff:** The Void Staff (enhances necromantic and shadow magic cast through it; casts *hunger of Hadar* at will)
- **Other:** Disguise kit (masterwork), forgery kit, thieves' tools, numerous false identities, poison kit, coded journal
\column
### Personality
**Traits:** ::
- Distrustful of everyone until they prove themselves repeatedly
- Strategic thinker, always planning three moves ahead
- Bitter about his family's fall but channels it into purpose
- Charismatic despite circumstances - inspires loyalty

**Ideals:** ::
- **Justice:** "House Thandris destroyed my family. They will answer for it."
- **Legacy:** "House Blackwood will rise again, or I'll die trying."
- **Redemption:** "Our name was sullied. I'll restore it or destroy those who took it."

**Bonds:** ::
- The memory of his family (parents executed, estates seized)
- His younger sibling Marcus (the Lost Heir, hidden somewhere safe: now an adult leading refugees in the western frontier near Crossroads; see Blood & Coin campaign)
- Those who've helped him survive (small network of allies)
- The Blackwood family sigil (tattoo on his back, all he has left)

**Flaws:** ::
- Obsessed with revenge against House Thandris
- Paranoid - sees betrayal everywhere
- Pushes people away to protect them (and himself)
- Willing to sacrifice almost anything to restore his house

### Background & History
Lord Shadows Blackwood was born Corvus Blackwood in 1192 CR to a family living in hiding. His parents were descendants of House Blackwood survivors who had escaped the original rebellion's aftermath (1089-1092 CR) and lived for over a century under assumed names in the remote Silverwood.

In 1204 CR, when Corvus was twelve years old, Crown intelligence discovered his family's true identity. King Aldric III Thandris ordered the Second Blackwood Purge, the elimination of any remaining Blackwood bloodline. Soldiers came in the night. His parents were executed. Their hidden home was burned.

Young Corvus escaped through a secret passage his father had prepared for exactly this moment. He watched from the shadows as his family died, hearing them proclaim their innocence even as the flames consumed them. He fled into the wilderness with nothing but his name and his grief.

{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

For 43 years, he's lived as a ghost. "Lord Shadows" is what his followers call him: the shadow of House Blackwood, refusing to die. He's learned skills no noble should know: assassination, theft, forgery, dark magic. He's built a network of those wronged by the powerful, calling themselves "The Unbound."

His investigation into his family's fall revealed a terrible truth: House Blackwood wasn't destroyed for treason. They were destroyed because they were guardians of the First Component of the World-Splitter, and the Crown wanted it. The original rebellion of 1089 CR was manufactured. The Second Purge of 1204 CR was murder to tie up loose ends.

Now, at 55, he wants vindication more than he wants revenge. He seeks to recover the World-Splitter components, prove his family's innocence, and expose the Thandris dynasty's centuries of lies. If the world won't give him justice, he'll remake the world itself.

### Connections
- **The Lost Legacy:** Seeks proof of his family's role as Component guardians
- **Enemy:** House Thandris (especially King Aldric IV, who perpetuates the injustice)
- **Ally:** Lady Morgana Blackwater (provides intelligence, resources, for a price)
- **Contact:** Master Crimson (The Syndicate) - uneasy alliance
- **Followers:** The Unbound - those he's saved from similar injustices (growing network)
- **Mentor:** An old assassin who taught him survival (deceased, but legacy remains)

### Secrets
1. **The Component Location:** He knows where the First Component is hidden, in the deep vaults beneath Raven's Keep. Only Blackwood blood can open the final door.

2. **The Evidence:** Shadows has proof House Blackwood was framed. Forged documents, false witnesses, planted evidence. But the proof also shows who really orchestrated both the original rebellion accusations AND the Second Purge.

3. **The True Conspiracy:** Through his investigations, Shadows discovered that Prince Aldric (eldest son of King Aldric III) murdered the Goldshore Keepers to steal the Second Component and blamed the Blackwoods. King Aldric III covered up his son's crimes by ordering the Second Purge, then had Prince Aldric killed in a staged hunting accident when his instability threatened to expose everything. The current king, Aldric IV, is Prince Aldric's younger brother. He knows nothing of his family's crimes.

4. **The Thandris Secret:** The Crown of Thaldros holds the Fourth Component as a royal heirloom. Few know its true nature, including the current king.

5. **The True Motivation:** Despite his talk of the Second Worldrend, Shadows doesn't actually want to destroy the world. He wants justice, the truth exposed, his family exonerated, those responsible punished. The World-Splitter threat is leverage. But desperation might change that.

6. **The Vulnerability:** Shadows is dying. A curse placed on him during his escape (triggered by Blackwood blood leaving Raven's Keep without permission) is slowly killing him. He has maybe 5 years. This desperation drives his timeline.

### Plot Hooks
1. **The Recruitment:** Shadows approaches the party with a job: infiltrate a noble estate and steal evidence. Good pay, simple work. But the evidence relates to House Blackwood's fall and the Component conspiracy, and the party must decide whose side they're on.

2. **The Component Race:** Someone else is hunting for World-Splitter Components. Shadows needs the party to reach one before his rivals do. But retrieving it means confronting the terrible power these artifacts hold.

3. **The Truth Revealed:** The party discovers evidence proving House Blackwood's innocence, and the Crown's guilt. Do they expose it publicly, use it as leverage, or bury it to maintain stability?

4. **The Evidence Exchange:** Shadows offers the party his proof of House Blackwood's innocence and the Thandris conspiracy, in exchange for help recovering a Component. They must choose between justice, stability, or preventing catastrophe.

5. **The Dying Request:** Shadows is captured and mortally wounded. With his dying breath, he asks the party to find the truth, expose the conspiracy, and clear the Blackwood name. They inherit his evidence, his contacts, and his quest.

6. **The Alliance:** King Aldric IV secretly approaches the party: he's learned of the Component conspiracy and his family's dark history. He offers to help prove House Blackwood's innocence if they stop Shadows's more destructive plans. Is this genuine redemption or manipulation?

### Roleplaying Notes
- **Voice:** Quiet, controlled, rarely raised but commanding attention
- **Mannerisms:** Constantly watching exits, never sits with back to door, touches weapons when nervous
- **Catchphrase:** "Justice deferred is justice denied."
- **When stressed:** Becomes colder, more distant, eyes go flat
- **In combat:** Efficient, lethal, no mercy for those he deems guilty

{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

### Alternative Persona: The Scholar

When recruiting potential allies or presenting to those unfamiliar with his reputation, Corvus adopts a completely different persona: the visionary scholar. He wears robes instead of leather, speaks of philosophy instead of vengeance, and emphasizes his research rather than his combat skills. In this mode, he appears as a brilliant but harmless academic passionate about changing the world.

This "recruiter persona" is how he appears throughout the Blood & Coin campaign, where he approaches mercenaries as a potential employer. Players who encounter him there first may be shocked to discover the deadly assassin beneath the scholarly mask.

**Mechanical Note:** The CR 9 wizard-style Corvus in Blood & Coin is the same recruiter mask, built for that book's needs. This block is what he is in this one, when the mask drops. Neither is more true than the other; the two books are separate continuities.

### Notable Dialogue
- *"They took everything. Name, family, future. But they gave me purpose."*
- *"I'm not a villain. I'm an accountant, and the bill is due."*
- *To allies:* "Trust is expensive. I've paid that price. Have you?"*
- *About Thandris:* "They wear crowns built on graves. Time someone reminded them."*
- *When questioned:* "You want truth? Truth is dangerous. Sure you can handle it?"*
\column
### Notes for DMs
- Shadows is designed as morally complex NPC, victim seeking justice/vindication
- He's the "fallen noble turned avenger" archetype with legitimate grievances
- Can serve as quest-giver, ally, antagonist, or tragic figure
- His secrets provide major political intrigue hooks for levels 10-18
- Works for campaigns exploring justice vs. catastrophe themes
- The dying timeline adds urgency to his plots
- His connection to the World-Splitter Components ties him to cosmic-level threats
- Perfect for political intrigue and moral gray area campaigns
- Can be sympathetic villain or antihero depending on party alignment
- His relationship with the Lost Heir creates emotional stakes
- Can be saved/redeemed or become tragic fallen hero

{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page


{{monster,frame,wide
## The Lich of Raven's Keep (Arcanus the Undying)
*Medium Undead, Lawful Evil*
___
**Armor Class** :: 18 (natural armor + *robe of the archmagi*)
**Hit Points** :: 199 (22d8 + 100)
**Speed** :: 30 ft.
![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-arcanus-elder-lich.jpg){width:290px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|11 (+0)|16 (+3)|20 (+5)|22 (+6)|18 (+4)|18 (+4)|
___
**Saving Throws** :: Con +11, Int +12, Wis +10
**Skills** :: Arcana +18, History +12, Insight +10, Perception +10
**Damage Resistances** :: Cold, lightning, necrotic
**Damage Immunities** :: Poison; bludgeoning, piercing, slashing from nonmagical attacks
**Condition Immunities** :: Charmed, exhaustion, frightened, paralyzed, poisoned
**Senses** :: Truesight 120 ft., Passive Perception 20
**Languages** :: Common, Abyssal, Draconic, Elvish, Infernal, Primordial
**Challenge** :: 17 (18,000 XP)
___
**LICH ABILITIES** :: 
**Spellcasting** :: 18th-level wizard. DC 20, +12 to hit.
**Spells Prepared** :: 
**Cantrips** :: Mage Hand, Prestidigitation, Ray of Frost
**1st-5th** :: Full wizard spell list access
**6th** :: Disintegrate, Globe of Invulnerability
**7th** :: Finger of Death, Plane Shift
**8th** :: Power Word Stun
**9th** :: Power Word Kill
**Rejuvenation** :: If destroyed, reforms in phylactery in 1d10 days.
**Turn Resistance** :: Advantage on saves against Turn Undead.
**TRAITS:**
***Legendary Resistance (3/Day).*** If Arcanus fails a saving throw, he can choose to succeed instead.

***Rejuvenation.*** If destroyed, Arcanus's soul reforms at his phylactery in 1d10 days. The phylactery is hidden in a pocket dimension accessible only through specific ritual.

***Turn Resistance.*** Advantage on saves against Turn Undead.

***Master of the Dark Arts.*** Arcanus has advantage on saving throws against spells and magical effects.

***Spellcasting.*** Arcanus is an 18th-level spellcaster. His spellcasting ability is Intelligence (spell save DC 20, +12 to hit with spell attacks).
- **Cantrips (at will):** *chill touch*, *mage hand*, *prestidigitation*, *ray of frost*
- **1st level (4 slots):** *detect magic*, *magic missile*, *shield*, *thunderwave*
- **2nd level (3 slots):** *darkness*, *detect thoughts*, *invisibility*, *mirror image*
- **3rd level (3 slots):** *animate dead*, *counterspell*, *dispel magic*, *fireball*
- **4th level (3 slots):** *blight*, *dimension door*, *phantasmal killer*
- **5th level (3 slots):** *cloudkill*, *dominate person*, *scrying*
- **6th level (1 slot):** *circle of death*, *create undead*, *disintegrate*
- **7th level (1 slot):** *finger of death*, *forcecage*, *plane shift*
- **8th level (1 slot):** *dominate monster*, *power word stun*
- **9th level (1 slot):** *power word kill*, *time stop*

**ACTIONS:**
***Paralyzing Touch.*** Melee Spell Attack: +12 to hit, reach 5 ft., one creature. *Hit:* 10 (3d6) cold damage. Target must succeed DC 20 Constitution save or be paralyzed for 1 minute. Target can repeat save at end of each turn, ending effect on success.

***Void-Crystal Staff.*** Melee Weapon Attack: +9 to hit, reach 5 ft., one target. *Hit:* 6 (1d6 + 3) bludgeoning damage plus 14 (4d6) necrotic damage.

**LEGENDARY ACTIONS (3/round):**
- **Cantrip.** Arcanus casts a cantrip.
- **Paralyzing Touch (Costs 2).** Arcanus uses Paralyzing Touch.
- **Frightening Gaze (Costs 2).** One creature within 10 feet must succeed DC 20 Wisdom save or be frightened for 1 minute. Repeat save each turn.
- **Disrupt Life (Costs 3).** Each non-undead creature within 20 feet must make DC 20 Constitution save, taking 21 (6d6) necrotic damage on failure, half on success.

**LAIR ACTIONS (Initiative 20):**
When fighting in his sanctum, Arcanus can use lair actions:
- Summon 2d4 Shadows from nearby darkness
- One creature must succeed DC 18 Wisdom save or be *banished* to a demiplane until initiative 20 next round
- Necrotic energy fills a 20-foot radius; living creatures take 10 (3d6) necrotic damage, undead heal that amount
:
**"I serve House Blackwood beyond death itself."**
}}

**Secret:** Phylactery hidden in pocket dimension accessible only through Raven's Keep vault via specific ritual. Guards all Blackwood secrets and treasury.

{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page


{{monster,frame,wide
## Captain Malthus Voidcaller
*Medium Humanoid (Human), Lawful Evil*
___
**Armor Class** :: 20 (plate, shield)
**Hit Points** :: 153 (18d10 + 54)
**Speed** :: 30 ft.
![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-malthus-voidcaller.jpg){width:325px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|20 (+5)|12 (+1)|16 (+3)|12 (+1)|18 (+4)|14 (+2)|
___
**Saving Throws** :: Str +10, Con +8, Wis +9
**Skills** :: Athletics +10, Intimidation +7, Perception +9, Religion +6
**Senses** :: Passive Perception 19
**Languages** :: Common, Infernal
**Challenge** :: 13 (10,000 XP)
___
**FIGHTER ABILITIES** :: 
**Extra Attack (2)** :: Attacks three times.
**Action Surge (1/Rest)** :: Extra action.
**Indomitable (2/Day)** :: Reroll save.
**CLERIC ABILITIES (Death Domain)** :: 
**Spellcasting** :: 5th-level cleric. DC 17, +9 to hit.
**Spells Prepared** :: 
**Cantrips** :: Toll the Dead, Guidance, Sacred Flame
**1st (4)** :: Bane, False Life, Inflict Wounds
**2nd (3)** :: Blindness/Deafness, Ray of Enfeeblement, Spiritual Weapon
**3rd (2)** :: Animate Dead, Speak with Dead, Spirit Guardians
**Reaper** :: Can cast necromancy cantrip at two targets.
### ACTIONS
**Multiattack** :: Three longsword attacks.
**Voidblade (Longsword +2)** :: Melee Weapon Attack: +12 to hit. *Hit: 1d8+7 slashing plus 2d8 necrotic.*
**Cast a Spell** :: Casts cleric spell.
**Command Troops (Recharge 5-6)** :: All allies within 60 ft. gain advantage on attacks for 1 round.
### LEGENDARY ACTIONS (2):
**- Attack** :: Make weapon attack.
**- Tactical Move** :: Move ally 15 ft. without provoking opportunity attacks.
:
**"The system killed my family. I'll kill the system."**
}}

**Background:** Lost family in border conflicts. Military genius. Treats Unbound like professional army.

### Expanded Background & History
Born Marcus Thornwood to a minor noble family in the borderlands, Malthus served as a decorated captain in King Aldric III's royal guard. His military career was exemplary: strategic mind, beloved by his troops, unwavering loyalty to the Crown.

Everything changed when he was assigned to the Second Blackwood Purge in 1204 CR. What he witnessed that night (the slaughter of families, the screaming children, the priests blessing the massacre as "justice") broke something in him. He saw Prince Aldric (the king's eldest son) personally order the murders. He watched "heroes" become butchers.

He disappeared from military service, presumed dead. For twenty-six years he wandered, drinking, fighting, dying by inches in border towns. Then, in 1230 CR, Lord Shadows found him in a gutter in Crossvale and showed him the truth: every document, every forged testimony, every lie that had condemned the Blackwoods.

Lord Shadows offered him something the bottle never could: purpose. A chance to make the murderers pay. A cause worth dying for.

Now he serves as the Unbound's primary military commander, running field operations, training soldiers, and planning assaults. He believes absolutely in the cause, not because he blindly serves Shadows, but because he was there. He saw the "heroes" of the kingdom murder innocents. He will not let that stand.

### Connections
- **Commander:** Lord Shadows Blackwood (absolute loyalty: Shadows saved him from himself)
- **Peer:** Sister Mortua (respects her devotion, concerned about her methods)
- **Former Life:** Commander Thrain Ironoak (served together in the royal guard, now enemies)
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

- **Target:** Captain Thalia Lightbringer (represents everything he once believed in, and hates himself for)
- **Secret:** Has a daughter he's never met (see Secrets below)

### Secrets (DM Only)
1. **The Witness:** He personally witnessed Prince Aldric ordering the Blackwood murders. He has names, dates, methods memorized. If he ever testified publicly, the royal family's legitimacy would be destroyed.

2. **The List:** Keeps a list of every soldier who participated in the Purge. Has been systematically hunting them down for twenty years. Fourteen names crossed off. Eight remain. One is now a respected general in Kaer Thandros.

3. **The Doubt:** Sometimes wonders if Lord Shadows's methods have gone too far. The cause is just, but innocent people have died in Unbound operations. He suppresses these thoughts, but they're growing stronger with each civilian casualty.

4. **The Daughter:** Has a daughter he's never met: now 19 years old. Her mother fled when she discovered what Marcus had become. The daughter, Sera Thornwood, is now a paladin of Aethor actively hunting the Unbound. Malthus has been secretly protecting her from a distance, redirecting Unbound operations away from her assignments.

5. **The Exit Strategy:** If Lord Shadows ever orders intentional targeting of civilians, Malthus has a plan to assassinate him and take command of the Unbound. Redirecting them toward legitimate military targets only. He hopes it never comes to that.

### Plot Hooks
1. **The Confrontation:** Party captures Malthus. He offers information about Crown crimes in exchange for promise to investigate. Will they believe an Unbound commander?

2. **The Daughter:** The party encounters Sera Thornwood, a zealous young paladin hunting the Unbound. They discover her father leads the very organization she hunts. Does the party tell her? Use her? Protect her?
\column
3. **The List:** Party discovers Malthus's kill list. Some names are people they know, a kindly innkeeper, a retired guardsman, a beloved teacher. Do they warn the targets or let justice play out?

4. **The Defection:** If shown proof that Shadows plans mass civilian casualties, Malthus may switch sides, bringing troops, intelligence, and legitimacy to the party's cause.

5. **The Testimony:** He's willing to testify about the Purge publicly, but only if guaranteed safety. Who can protect someone from a king's assassins?

### Combat Tactics
- Opens with Command Troops to buff allies
- Uses Action Surge early for devastating burst damage
- Casts Spirit Guardians then wades into melee
- Legendary actions to reposition allies tactically
- Fights to protect his soldiers first, himself second
- Will retreat only to preserve valuable intelligence or protect key personnel

### Roleplaying Notes
**Voice:** Quiet, measured, tired. Speaks like someone who's seen too much but keeps going anyway. Military precision in every word. Never wastes syllables.

**Mannerisms:** ::
- Touches old scar on palm (from blood oath when he joined Unbound)
- Eyes always scanning, exits, threats, tactical positions
- Stands at parade rest even in casual conversation
- Calls Unbound soldiers "my people," never "cultists" or "followers"

**Quote:** *"I was a 'hero' once. Decorated. Praised. I know exactly what heroes are capable of in the dark."*

{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{monster,frame,wide
## Sister Mortua
*Medium Humanoid (Human), Lawful Neutral (believes she serves a righteous cause)*
___
**Armor Class** :: 18 (plate)
**Hit Points** :: 97 (13d8 + 39)
**Speed** :: 30 ft.
![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/sister-mortua-dark-priest.jpg){width:325px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|10 (+0)|16 (+3)|12 (+1)|20 (+5)|16 (+3)|
___
**Saving Throws** :: Con +7, Wis +9, Cha +7
**Skills** :: Insight +9, Medicine +9, Persuasion +7, Religion +5
**Senses** :: Passive Perception 15
**Languages** :: Common, Abyssal, Infernal
**Challenge** :: 11 (7,200 XP)
___
**GRAVE DOMAIN ABILITIES** :: 
**Spellcasting** :: 11th-level cleric (Grave Domain). DC 17, +9 to hit.
**Spells Prepared** :: 
**Cantrips** :: Guidance, Toll the Dead, Thaumaturgy
**1st (4)** :: Bane, False Life, Inflict Wounds, Ray of Sickness
**2nd (3)** :: Blindness/Deafness, Ray of Enfeeblement, Spiritual Weapon
**3rd (3)** :: Revivify, Spirit Guardians, Vampiric Touch
**4th (3)** :: Blight, Death Ward
**5th (2)** :: Antilife Shell, Raise Dead
**6th (1)** :: Harm, Heal
**Sentinel at Death's Door** :: Cancels a critical hit against an ally within 30 ft.
**Eyes of the Grave** :: Detects undead within 60 ft.
### ACTIONS
**Multiattack** :: Two mace attacks.
**Mace +1** :: Melee Weapon Attack: +7 to hit. *Hit: 1d6+3 bludgeoning.*
**Cast a Spell** :: Casts cleric spell.
**Path to the Grave (Channel Divinity)** :: Curses one creature within 30 ft. until the end of her next turn. The next time she or an ally hits it, that creature has vulnerability to all of that attack's damage, and the curse ends.
### REACTIONS
**Shield of Faith** :: Grant ally +2 AC as reaction.
:
**"Death comes for all. I merely arrange the meetings."**
}}

**Background:** Human, 45. Priestess of Mordain the Sentinel. Believes she guards the dead against violation and hunts those who disturb them. Recruited by the Unbound under false pretenses.

**DM Note (CR):** The GM Guide's canonical Sister Mortua is CR 5, AC 15, HP 65, DC 14, an 8th-level Grave cleric. This block is that character scaled up to CR 11, because the campaign uses her at three points where the party is level 7 or higher (Quest 2.3, Quest 3.2, and the Rift). Domain, domain features, spell school, alignment and biography all follow canon. If you want the canon numbers, run her at CR 5 and drop the four encounters that cite CR 11 down with her.
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{monster,frame,wide
## The Faceless Assassin
*Medium Humanoid, Lawful Evil*
___
**Armor Class** :: 18 (studded leather +1, Dex)
**Hit Points** :: 91 (14d8+28)
**Speed** :: 40 ft.
![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/bc-faceless-assassin.jpg){width:325px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|12 (+1)|20 (+5)|14 (+2)|14 (+2)|16 (+3)|10 (+0)|
___
**Saving Throws** :: Dex +9, Int +6
**Skills** :: Stealth +13, Perception +7, Deception +8
**Challenge** :: 11 (7,200 XP)
___
**Assassinate** :: Advantage vs. creatures that haven't acted, auto-crit on surprised
**Sneak Attack** :: +6d6 damage
**Death Strike** :: Double damage on surprised (DC 17 Con save)
**Faceless Mask** :: Identity completely erased by magic
### ACTIONS
**Shortsword +2** :: +11 to hit, 1d6+7 piercing plus 6d6 sneak attack
**Hand Crossbow** :: +9 to hit, poison (3d6 extra), range 30/120 ft.
:
**"You will never see me. You will never know why."**
}}

**Elite killer. Even Unbound don't know identity. Completely amoral.**
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page
{{monster,frame,wide
## The Ash Prophet
*Medium Humanoid (Genasi), Chaotic Neutral*
___
**Armor Class** :: 15 (mage armor)
**Hit Points** :: 84 (13d8+26)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|14 (+2)|14 (+2)|12 (+1)|16 (+3)|20 (+5)|
___
**Saving Throws** :: Con +6, Cha +9
**Skills** :: Insight +7, Perception +7, Religion +5
**Immunities** :: Fire Immunity
**Challenge** :: 12 (8,400 XP)
___
**Spellcasting** :: 12th-level sorcerer. DC 17, +9 to hit.
**Fire Spells** :: Fireball, Wall of Fire, Flame Strike, Meteor Swarm (1/day via Wild Magic)
**Sorcery Points** :: 12 | Metamagic: Empowered, Twinned
### ACTIONS
**Fire Bolt** :: +9 to hit, 3d10 fire damage
**Burning Hands (Enhanced)** :: 60 ft. cone, 6d6 fire (DC 17 Dex)
:
**"I have seen the cleansing flame. It is beautiful."**
}}
:
{{wide
**Fire genasi with genuine prophetic visions. Believes fire will purify the world.**
}}
:
{{monster,frame,wide
## Cultist-Commander Theron
*Medium Humanoid, Lawful Evil*
___
**Armor Class** :: 18 (chain mail, shield)
**Hit Points** :: 85 (10d10+30)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|17 (+3)|12 (+1)|16 (+3)|10 (+0)|14 (+2)|15 (+2)|
___
**Saving Throws** :: Str +6, Con +6
**Skills** :: Intimidation +5, Persuasion +5
**Challenge** :: 7 (2,900 XP)
___
**Extra Attack** :: Attacks twice
**Action Surge** :: Extra action
**Cult Leader** :: Advantage on Intimidation/Persuasion with cultists
### ACTIONS
**Longsword** :: +6 to hit, 1d8+3 slashing
**Command Cultists** :: All allies within 30 ft. gain advantage on next attack
:
**"We are legion. We are everywhere. We are coming."**
}}
:
{{wide
**Field operative leader. Recruits new members. Former paladin who lost faith.**
}}
:
{{monster,frame,wide
## The Whispering Void
*Medium Aberration, Chaotic Evil*
___
**Armor Class** :: 17 (natural armor)
**Hit Points** :: 112 (15d8+45)
**Speed** :: 0 ft., fly 40 ft. (hover)![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/){width:325px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|6 (-2)|18 (+4)|16 (+3)|20 (+5)|18 (+4)|20 (+5)|
___
**Saving Throws** :: Int +9, Wis +8, Cha +9
**Psychic Immunity, Damage Resistances** :: all except force
**Challenge** :: 12 (8,400 XP)
___
**Mind Blast (Recharge 5-6)** :: 60 ft. cone, DC 17 Int save or 4d8+5 psychic + stunned
**Possession** :: Can possess humanoids (DC 17 Cha save)
**Maddening Presence** :: 30 ft. aura, DC 17 Wis save or frightened + 1d6 psychic/turn
### ACTIONS
**Psychic Scream** :: 60 ft., one target, DC 17 Int save, 6d6 psychic
**Telekinesis** :: Lift/move objects or creatures
}}
:
{{wide
**Aberration bound to Unbound. Nobody knows what it really is.**
}}
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

## Necromancer Glacius
**"Cold preserves. Cold perfects. Death is warmth leaving."**

### Basic Information
- **Race:** Human (transformed)
- **Age:** Unknown (appears frozen in time)
- **Location:** Frostfell Crypts, Northern Wastes
- **Role:** Ice-themed Necromancer
- **Alignment:** Neutral Evil
- **Class:** Wizard (Necromancy) 12

### Physical Description
Pale as snow, veins visible beneath translucent skin. Frost forms where he walks. Eyes are chips of glacial ice. Formerly a scholar who sought to preserve knowledge forever, now preserves corpses instead.

### Personality
Clinical, detached, views death as simple thermodynamics. Genuinely believes cold preservation is superior to warm decay. Collects frozen specimens like a naturalist.

### Secrets
1. Was once a respected academy researcher before an expedition to ancient ice tombs
2. His frozen undead retain more personality than typical zombies. He considers this an improvement
3. Seeks the Everice Heart, an artifact that could freeze entire kingdoms

### Plot Hooks
- His frozen zombies are appearing far from his territory: is he expanding or fleeing something?
- A noble family wants their ancestor "unfrozen" from his collection
- He holds knowledge about pre-Worldrend frost giants that others desperately need

## Necromancer Kestra
**"Blood is life. I simply... redistribute it."**

### Basic Information
- **Race:** Human (vampiric tendencies)
- **Age:** Appears 30 (actually 200+)
- **Location:** Crimson Spire, Blood Marshes
- **Role:** Blood Magic Necromancer
- **Alignment:** Neutral Evil
- **Class:** Wizard (Necromancy) 12

\column

### Physical Description
Crimson-stained fingers, lips perpetually dark. Beautiful in a predatory way. Moves with liquid grace. Not a true vampire but uses blood magic that mimics their powers.

### Personality
Seductive, hungry, every word drips with barely contained appetite. Views mortals as resources but isn't wasteful. Has her own twisted ethics about consent and worthy prey.

### Secrets
1. Was turned away from a vampire clan, her blood magic was deemed "impure"
2. Seeks to create a new form of undeath superior to vampirism
3. Has a forbidden attraction to a paladin who hunts her

### Plot Hooks
- Offers to help defeat vampires in exchange for "samples"
- A blood plague spreading through a city bears her signature
- She's captured someone important and is conducting "experiments"

## Necromancer Mortis
**"Disease is nature's way. I merely accelerate the process."**

### Basic Information
- **Race:** Human (disease-touched)
- **Age:** Unknown (constantly decaying and regenerating)
- **Location:** Plague Warren, Thornmire Swamps
- **Role:** Plague-themed Necromancer
- **Alignment:** Chaotic Evil
- **Class:** Wizard (Necromancy) 12

### Physical Description
Covered in sores, wears layers of filthy robes. Flies constantly orbit. Somehow maintains cheerful demeanor about spreading death. His touch spreads disease, his breath carries contagion.

### Personality
Wheezing, punctuated by coughs, disturbingly friendly tone. Genuinely believes disease is natural selection and he's helping evolution. Fascinated by new plagues like a collector.
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

### Secrets
1. Was a healer who witnessed plague destroy his village: his mind broke
2. Carries samples of every disease he's encountered in specially preserved vials
3. Immune to disease but not to being hurt, very protective of his collection

### Plot Hooks
- A plague is spreading that only he can cure, but what's his price?
- He wants samples from ancient tombs that may contain primordial diseases
- A cure for a noble's child requires confronting him

## Necromancer Thraz
**"I was buried a slave. I rose a king."**

### Basic Information
- **Race:** Undead (skeletal)
- **Age:** 300+ years dead
- **Location:** The Bonefield, former slave burial grounds
- **Role:** Undead King of the Forgotten
- **Alignment:** Lawful Evil
- **Class:** Necromancer (unique undead)

### Physical Description
Skeleton in makeshift crown of finger bones. Built armies from mass graves. Has twisted sense of justice for the oppressed dead. Wears chains he died in as royal regalia.

### Personality
Rattling, commanding, speaks of liberation through undeath. Sees himself as revolutionary hero, freeing the dead from rest they never earned in life. Protective of "his people."

### Secrets
1. Remembers his slave life with perfect clarity, uses that rage
2. Will not raise nobles or slaveholders, only common dead
3. Seeks the graves of legendary slave heroes to raise as his generals

\column

### Plot Hooks
- His undead army threatens a city built on slave labor foundations
- A descendant of his former master seeks to destroy him, or negotiate
- He knows the location of a buried treasure from slave rebellion days

## Necromancer Varis
**"The living waste life. The dead serve purpose."**

### Basic Information
- **Race:** Human
- **Age:** 45
- **Location:** Academy of Forbidden Arts (hidden)
- **Role:** Academic Necromancer
- **Alignment:** Lawful Evil
- **Class:** Wizard (Necromancy) 11

### Physical Description
Typical necromancer appearance: pale, thin, permanently tired. Surrounded by smell of preservatives. Takes notes constantly. More professor than villain in demeanor.

### Personality
Dry, academic, treats necromancy as scholarly pursuit. Genuinely believes he's advancing magical knowledge. Frustrated that others don't appreciate the elegance of his work.

### Secrets
1. Was denied tenure at legitimate academy, turned to forbidden arts out of spite
2. His research actually has valid applications if separated from ethical violations
3. Keeps a journal addressing his dead mother, seeking her approval

### Plot Hooks
- His research notes could cure a plague, if heroes can stomach retrieving them
- A former colleague wants him brought back alive for questioning
- He's discovered something in his research that terrifies even him
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

# Unbound Allies and Agents
:
These NPCs serve The Unbound faction led by Lord Shadows Blackwood.

{{monster,frame
## Warlock Kael Voidwhisper
*Medium Humanoid, Chaotic Evil*
___
**Armor Class** :: 15 (studded leather, Dex)
**Hit Points** :: 91 (14d8+28)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|16 (+3)|14 (+2)|14 (+2)|12 (+1)|18 (+4)|
___
**Saving Throws** :: Wis +5, Cha +8
**Skills** :: Arcana +6, Deception +8, Intimidation +8
**Challenge** :: 10 (5,900 XP)
___
**Pact Magic** :: 10th-level Great Old One warlock. DC 16, +8 to hit. 2 5th-level slots.
**Spells** :: Eldritch Blast (2 beams, 1d10+4 each), Armor of Agathys, Hunger of Hadar, black tentacles
### ACTIONS
**Eldritch Blast** :: +8 to hit, range 120 ft., 2 beams, 1d10+4 force each
**Dagger +1** :: +8 to hit, 1d4+4 piercing
:
**"The void speaks. I listen. You should fear."**
}}

**Slowly going mad from pact. Unreliable but powerful.**

{{monster,frame
## Master Crimson (Shadow Syndicate)
*Medium Humanoid, Neutral Evil*
:

___
**Armor Class** :: 17 (studded leather +1, Dex)
**Hit Points** :: 78 (12d8+24)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|12 (+1)|18 (+4)|14 (+2)|16 (+3)|14 (+2)|17 (+3)|
___
**Saving Throws** :: Dex +8, Int +7
**Skills** :: Deception +11, Insight +6, Persuasion +11
**Challenge** :: 9 (5,000 XP)
___
**Sneak Attack** :: +5d6 damage
**Cunning Action** :: Bonus action Dash/Disengage/Hide
**Uncanny Dodge** :: Halve damage from one attack
### ACTIONS
**Rapier +1** :: +9 to hit, 1d8+5 piercing plus 5d6 sneak attack
**Hand Crossbow** :: +8 to hit, range 30/120 ft., 1d6+4 piercing
:
**"I invest in futures. This future is profitable."**
}}

**Corrupt noble funding Unbound. Plans to profit from chaos, has escape plan.**

{{monster,frame
## Captain Blacksail
*Medium Humanoid, Chaotic Neutral*
___
**Armor Class** :: 17 (studded leather +2, Dex)
**Hit Points** :: 93 (11d10+33)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|16 (+3)|16 (+3)|16 (+3)|12 (+1)|13 (+1)|14 (+2)|
___
**Saving Throws** :: Str +6, Con +6
**Skills** :: Athletics +6, Intimidation +5, Perception +4
**Challenge** :: 8 (3,900 XP)
___
**Extra Attack** :: Attacks twice
**Action Surge** :: Extra action 1/rest
**Second Wind** :: Regain 1d10+8 HP
### ACTIONS
**Cutlass +1** :: +7 to hit, 1d6+4 slashing
**Pistol (x2)** :: +6 to hit, range 30/90 ft., 1d10+3 piercing
:
**"The sea don't care who's king. Neither do I."**
}}

**Pirate fleet commander. Transports weapons for Unbound. In it for territory.**

{{monster,frame
## Scholar Aldric the Fallen
*Medium Humanoid, Neutral Evil*
___
**Armor Class** :: 12 (15 with mage armor)
**Hit Points** :: 55 (10d8+10)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|8 (-1)|14 (+2)|12 (+1)|20 (+5)|14 (+2)|11 (+0)|
___
**Saving Throws** :: Int +9, Wis +6
**Skills** :: Arcana +13, History +9, Investigation +9
**Challenge** :: 9 (5,000 XP)
___
**Spellcasting** :: 10th-level wizard. DC 17, +9 to hit.
**Spells** :: Full wizard list up to 5th level
### ACTIONS
**Quarterstaff** :: +3 to hit, 1d6-1 bludgeoning
- Cast a Spell
:
**"Knowledge without wisdom is damnation."**
}}

**Former professor. Expelled for forbidden research. Provides magical research.**

{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{monster,frame,wide
## Mercenary Captain Vex Ironscar
*Medium Humanoid, Neutral*
___
**Armor Class** :: 18 (plate)
**Hit Points** :: 93 (11d10+33)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|18 (+4)|14 (+2)|16 (+3)|12 (+1)|13 (+1)|10 (+0)|
___
**Saving Throws** :: Str +7, Con +6
**Skills** :: Athletics +7, Intimidation +3
**Challenge** :: 8 (3,900 XP)
___
**Extra Attack** :: Attacks twice
**Action Surge** :: Extra action
### ACTIONS
**Greatsword +1** :: +8 to hit, 2d6+5 slashing
:
**"I fight for coin. Unbound pay well."**
}}
:
{{wide
**Mercenary leader. Not ideological. Would betray for better offer.**
}}

{{monster,frame,wide
## Witch Morgana Shadowveil
*Medium Humanoid (Fey-Touched Human), Neutral Evil*
___
**Armor Class** :: 16 (natural armor)
**Hit Points** :: 97 (15d8+30)
**Speed** :: 30 ft.
![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-morgana-shadowveil.jpg){width:325px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|16 (+3)|14 (+2)|16 (+3)|14 (+2)|18 (+4)|
___
**Saving Throws** :: Wis +6, Cha +8
**Skills** :: Arcana +7, Deception +8, Stealth +7
**Challenge** :: 10 (5,900 XP)
___
**Spellcasting** :: Warlock/Hag hybrid magic. DC 16, +8 to hit.
### ACTIONS
**Claws** :: +7 to hit, 2d6+3 slashing plus curse (DC 16 Wis or disadvantage 24 hrs)
**Eldritch Blast** :: +8 to hit, 3 beams, 1d10+4 force each
:
**"Curses are just promises the universe keeps."**
}}
{{wide
**Hag-touched warlock. Creates cursed items for Unbound.**
}}

{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

# Appendix B: Magic Items
:
*Values follow the GM guide's rarity bands (Appendix: Treasure & Magic Items): Common 50-100 gp, Uncommon 101-500, Rare 501-5,000, Very Rare 5,001-50,000, Legendary 50,001+.*

## Legendary Items

### Amulet of the Black Raven
**Type:** Wondrous Item (Amulet)  
**Rarity:** Legendary  
**Requires Attunement:** Yes  
**Weight:** -  
**Value:** 50,001+ gp

**Description:** ::
A skull of a black raven carved from obsidian, eyes set with rubies. Worn on a silver chain. This was Lord Shadows Blackwood's focus, cut to channel the shadow magic of his fey-touched Blackwood blood and the Raven's Keep curse that runs in his veins. Despite its dark origins, the amulet is simply a tool - its morality determined by its wielder.

**Lore:** ::
Crafted by Corvus Blackwood to focus the shadow magic of his fey-touched Blackwood blood. The raven skull is bound to the same Raven's Keep curse that marks him, granting immense protective and spatial powers.

**Mechanical Properties:** ::

**Passive Benefits:** ::
- **Enhanced Protection:** +2 bonus to all saving throws
- **Charismatic Presence:** You have advantage on Charisma (Persuasion) and Charisma (Intimidation) checks
- **Mind Shield:** You are immune to divination magic and effects that would sense your emotions or thoughts
- **Primordial Sight:** You have darkvision out to 120 feet. If you already have darkvision, its range increases by 120 feet.

**Active Powers:** ::
- **Dimension Door (3 charges):** As an action, expend 1 charge to cast *Dimension Door* (no components required). The amulet regains 1d3 expended charges daily at dawn.
- **Shadow Step:** Once per short rest, as a bonus action, you can teleport up to 60 feet to an unoccupied space you can see that is in dim light or darkness.
- **Primordial Ward:** When you are hit by an attack, you can use your reaction to gain resistance to that damage type until the start of your next turn. Once used, this property cannot be used again until the next dawn.

**Curse (Optional for DMs):** ::
The amulet whispers to its wearer during long rests, showing visions of injustice and corruption. Make a DC 15 Wisdom saving throw after each long rest. On a failure, you become convinced that systematic change requires drastic action. The curse can be removed by *Remove Curse* cast at 7th level or higher.

**Destruction:** ::
The amulet can only be destroyed by exposing it to divine radiant energy from three different gods simultaneously, or by submerging it in Primordial essence at the exact location of a Worldrend event.

### Crown of the Depths
**Type:** Wondrous Item (Crown)  
**Rarity:** Legendary  
**Requires Attunement:** Yes  
**Weight:** 2 lbs  
**Value:** 55,000 gp

**Description:** ::
A platinum crown set with blue-green pearls and aquamarines, styled to resemble waves cresting. Once worn by House Deepwater's matriarch when conducting underwater ceremonies. The crown feels slightly cool to the touch and occasionally droplets of water form on its surface.

**Lore:** ::
Created by House Deepwater's master artificers in the age before the Worldrend using ancient aquatic magic and merfolk assistance. Deepwater Manor was built partly underwater, and this crown allowed the family to govern both surface and sea subjects equally.

**Mechanical Properties:** ::

**Passive Benefits:** ::
- **Water Breathing:** You can breathe underwater indefinitely
- **Aquatic Adaptation:** You gain a swimming speed of 60 feet
- **Pressure Immunity:** You are immune to damage from water pressure at any depth
- **Undersea Authority:** You have advantage on Charisma checks when interacting with aquatic creatures
- **Aquatic Communication:** You can speak with any creature with a swimming speed as if you shared a language

**Active Powers:** ::
- **Control Water (1/day):** As an action, you can cast *Control Water* (no components required, spell save DC 17)
- **Freedom of Movement (At Will):** As a bonus action, you can grant yourself the effects of *Freedom of Movement* for 1 hour. Once used, this property cannot be used again until you finish a long rest.
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

- **Summon Aquatic Ally (1/week):** As an action, you can summon a **Water Elemental** (as per *Conjure Elemental*) that is friendly to you and your allies. It remains for 1 hour or until dismissed.

**Special Properties:** ::
- While wearing this crown underwater, you are treated as royalty by most aquatic societies (sahuagin may still be hostile based on politics)
- The crown grants you knowledge of safe underwater routes and dangerous areas within 10 miles

**Destruction:** ::
The crown can only be destroyed by being left in the Elemental Plane of Fire for one year, or by being crushed beneath a mountain that has never touched the sea.

## Very Rare Items

### Vengeance, the Shadow Rapier (+2 Rapier)
**Type:** Weapon (Rapier)  
**Rarity:** Very Rare  
**Requires Attunement:** Yes  
**Weight:** 2 lbs  
**Damage:** 1d8 + 2 piercing + 2d8 necrotic  
**Value:** 12,000 gp

**Description:** ::
A masterwork rapier with a blade that seems to absorb light rather than reflect it. The hilt is wrapped in shadow-silk and topped with an obsidian pommel carved into a raven's head. When swung, the blade leaves trails of darkness in its wake.

**Lore:** ::
Forged by Lord Shadows Blackwood from Blackwood ancestral steel, quenched in the shadow magic of his cursed bloodline. The blade was originally his mother's dress sword, reforged in darkness after her murder.

**Mechanical Properties:** ::

**Offensive Powers:** ::
- **Magic Weapon:** +2 bonus to attack and damage rolls
- **Necrotic Strike:** Weapon deals an additional 2d8 necrotic damage on each hit
- **Shadowstrike:** When you hit a creature in dim light or darkness, you can force them to make a DC 15 Constitution saving throw. On a failure, they are blinded until the end of your next turn. Once used, this property cannot be used again until you finish a short rest.

**Utility Powers:** ::
- **Darkness (3 charges):** As an action, you can expend 1 charge to cast *Darkness* centered on a point within 60 feet (no components required). The amulet regains 1d3 expended charges daily at dawn.
- **Shadow Meld:** While in dim light or darkness, you can use a bonus action to become invisible until you move, attack, or cast a spell, or until you are in bright light. Once used, this property cannot be used again until you finish a short rest.

**Attunement Requirement:** ::
To attune to this weapon, you must spend a long rest in complete darkness and meditate on a personal grievance or injustice. The weapon feeds on justified anger.

**Destruction:** ::
The blade can be destroyed by exposing it to continuous sunlight for 30 days, or by using it to strike down someone you love while speaking their name.

### Deepwater Ancestral Blade (Frost Brand)
**Type:** Weapon (Longsword)  
**Rarity:** Very Rare  
**Requires Attunement:** Yes  
**Weight:** 3 lbs  
**Damage:** 1d8 + 2 slashing + 2d6 cold (one-handed) or 1d10 + 2 slashing + 2d6 cold (two-handed)  
**Value:** 10,000 gp

**Description:** ::
A beautiful longsword with a blade of blue-tinted steel that always feels cold to the touch. The crossguard is shaped like ocean waves, and the pommel contains a sapphire that seems to hold a frozen wave inside it. Frost occasionally forms on the blade even in warm weather.

**Lore:** ::
The ancestral sword of House Deepwater, passed down through eight generations. It was blessed by an ancient sea-god and tempered in water from the deepest ocean trench. The sword has defended Deepwater ships from pirates, sea monsters, and rival houses for generations, until the Worldrend drowned the house.

**Mechanical Properties:** ::

**Offensive Powers:** ::
- **Magic Weapon:** +2 bonus to attack and damage rolls
- **Frost Damage:** Weapon deals an additional 2d6 cold damage on each hit
- **Freezing Strike:** When you roll a 20 on an attack roll with this weapon, the target must succeed on a DC 15 Constitution saving throw or be restrained by ice until the end of your next turn

**Defensive Powers:** ::
- **Fire Immunity:** While attuned to this weapon, you have immunity to fire damage
- **Extinguish Flames:** As a bonus action, you can extinguish all nonmagical flames within 30 feet of you
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

- **Freezing Aura:** When in temperatures below freezing, the sword sheds bright light in a 40-foot radius and dim light for an additional 40 feet

**Special Properties:** ::
- The blade can freeze water it touches, creating an ice bridge 10 feet long and 5 feet wide that lasts for 1 minute
- Underwater, the weapon's glow increases visibility by 20 feet

**Attunement:** ::
The sword chooses its wielder. To attune, you must immerse the blade in salt water and speak an oath to protect the innocent from drowning or shipwreck.

### Voidblade +2 Longsword
**Type:** Weapon (Longsword)  
**Rarity:** Very Rare  
**Requires Attunement:** Yes  
**Weight:** 3 lbs  
**Damage:** 1d8 + 2 slashing + 2d8 necrotic (one-handed) or 1d10 + 2 slashing + 2d8 necrotic (two-handed)  
**Value:** 11,000 gp

**Description:** ::
A longsword with a matte black blade that seems to devour light. Runes of death glow faintly purple along the fuller. The crossguard is wrapped in void-silk, and the pommel is carved from dark crystal. Whispers emanate from the blade in combat.

**Lore:** ::
Captain Malthus Voidcaller commissioned this blade after losing his family in the border conflicts. He made a pact with a death god's herald, channeling his grief into the weapon. Each soul it takes feeds the void within, which is why it fights at +1 when the party first meets him in Act I and at +2 when they catch him in Act III. It has never left his hand and never will while he lives.

**Mechanical Properties:** ::

**Offensive Powers:** ::
- **Magic Weapon:** +2 bonus to attack and damage rolls
- **Necrotic Strike:** Weapon deals an additional 2d8 necrotic damage on each hit
- **Death's Touch:** When you score a critical hit with this weapon, the target must make a DC 16 Constitution saving throw. On a failure, they are paralyzed until the end of your next turn as necrotic energy courses through them.

**Soul Harvest (Dark Power):** ::
- When you reduce a creature to 0 hit points with this weapon, you gain temporary hit points equal to your character level that last until your next long rest
- The blade hungers for souls. If you go 7 days without killing an enemy with this weapon, you have disadvantage on attack rolls with it until you make a kill

**Special Properties:** ::
- **Void Sense:** While attuned, you can sense the presence of undead within 60 feet
- **Death's Whisper:** You can communicate telepathically with the weapon. It speaks in the voice of someone you've lost

**Curse:** ::
This weapon is cursed. While attuned to it, you have disadvantage on death saving throws. The curse can only be removed by *Remove Curse* cast at 7th level or higher, or by ritually destroying the weapon.

**Destruction:** ::
The blade must be destroyed by being thrust into the heart of a celestial being who willingly accepts this sacrifice, transforming the weapon's void energy into radiant power that dissipates.

## Rare Items

### Dragon-Warding Amulets
**Type:** Wondrous Item (Amulet)  
**Rarity:** Rare  
**Requires Attunement:** No  
**Weight:** -  
**Value:** 3,000 gp each

**Description:** ::
A small amulet made of dragonscale, enchanted with protective wards. Glows faintly when dragons are near. Each amulet is single-use but provides powerful protection.

**Lore:** ::
Crafted by Professor Miranda Questseeker using scales from a brass dragon ally. Designed specifically for the Unbound crisis when confronting Dragon Infernalix became necessary.

**Mechanical Properties:** ::

**Passive Benefits (While Worn):** ::
- **Dragon Sense:** You have advantage on Wisdom (Perception) checks to detect dragons
- **+2 AC vs Dragon Breath:** You gain a +2 bonus to AC against dragon breath weapon attacks
- **Frightful Presence Resistance:** You have advantage on saving throws against a dragon's Frightful Presence

**Active Power (Single Use):** ::
- **Breath Absorption:** When you would be hit by a dragon's breath weapon, you can use your reaction to activate the amulet. The amulet absorbs the entire breath weapon, negating all damage to you. The amulet is then consumed and destroyed in a flash of light.
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

**Special:** ::
- The amulet can absorb breath weapons of any dragon type (fire, cold, acid, lightning, poison, etc.)
- After absorbing a breath weapon, the wielder glows with energy of that type for 1 minute, dealing 1d6 damage of that type to any creature that touches them

**Creation:** ::
Crafting requires *dragonscale, enchanted gold wire, and a 3rd-level spell slot sacrifice*. DC 15 Arcana check, takes 8 hours, costs 1,500 gp in materials.

### +1 FLAMING LONGSWORD
**Type:** Weapon (Longsword)  
**Rarity:** Rare  
**Requires Attunement:** Yes  
**Weight:** 3 lbs  
**Damage:** 1d8 + 1 slashing + 1d6 fire (one-handed) or 1d10 + 1 slashing + 1d6 fire (two-handed)  
**Value:** 3,500 gp

**Description:** ::
A well-forged longsword with a blade that contains veins of red metal. When drawn, flames lick along the blade without consuming it. The crossguard is brass shaped like dragon wings.

**Lore:** ::
Forged in the Forge of Sorrows within Dragon Infernalix's lair. The eternal flames of that forge, fueled by dragon fire and Primordial heat, imbued the blade with fire.

**Mechanical Properties:** ::

**Offensive Powers:** ::
- **Magic Weapon:** +1 bonus to attack and damage rolls
- **Fire Damage:** Weapon deals an additional 1d6 fire damage on each hit
- **Ignite:** As a bonus action, you can cause the sword to shed bright light in a 20-foot radius and dim light for an additional 20 feet. The light lasts until you dismiss it (no action required).
- **Flame Burst:** Once per short rest, when you hit with this weapon, you can cause flames to explode from the blade. The target takes an additional 2d6 fire damage, and all creatures within 5 feet of the target must make a DC 13 Dexterity saving throw or take 2d6 fire damage.

**Attunement:** ::
Requires exposure to open flame during attunement. The blade must be held in fire for 1 minute (doesn't damage the wielder).

\column

### Cloak of Elvenkind (Tirvandor Variant)
**Type:** Wondrous Item (Cloak)  
**Rarity:** Rare  
**Requires Attunement:** Yes  
**Weight:** 1 lb  
**Value:** 3,000 gp

**Description:** ::
A cloak of mottled grays and dark greens that seems to shift patterns to match surroundings. Woven from shadowsilk by elven artisans of the Silverleaf Enclaves. Nearly silent when moving.

**Lore:** ::
Created by Silverleaf rangers for covert missions. The original was a gift to a Deepwater spy before the Worldrend, lost when the sea took the house. Recovered from the Shadow Vault.

**Mechanical Properties:** ::

**Passive Benefits:** ::
- **Enhanced Stealth:** You have advantage on Dexterity (Stealth) checks
- **Sound Dampening:** Your footsteps make no sound, regardless of surface
- **Chameleon:** The cloak subtly shifts colors to match your environment, granting a +2 bonus to AC when you are in dim light or darkness

**Active Power:** ::
- **Become Invisible:** As an action, you can pull the hood over your head to become invisible. You remain invisible until the hood is lowered or you attack or cast a spell. Once used, this property cannot be used again until you finish a short rest.

**Special Properties:** ::
- While wearing this cloak in natural environments (forests, mountains, caves), you leave no tracks
- Elves and fey creatures recognize the craftsmanship and know you carry an artifact of the Silverleaf Enclaves

### Ring of Protection (Tirvandor Variant)
**Type:** Ring  
**Rarity:** Rare  
**Requires Attunement:** Yes  
**Weight:** -  
**Value:** 3,000 gp

**Description:** ::
A platinum ring set with a small diamond that sparkles with inner light. Inscribed inside the band is a prayer to Aethor, The Liberator. Warm to the touch.
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

**Lore:** ::
Originally worn by Lord Deepwater, who drowned holding the manor's inner halls. His spirit wore it as a wraith until defeated. The ring retains the blessing he died under.

**Mechanical Properties:** ::

**Passive Benefits:** ::
- **Protection:** You gain a +1 bonus to AC and saving throws while wearing this ring
- **Divine Light:** The ring glows with faint light when undead are within 30 feet (does not reveal their location, just presence)

**Special Property:** ::
- If you are reduced to 0 hit points while wearing this ring, the diamond shatters and releases a burst of radiant energy. All hostile creatures within 10 feet must make a DC 14 Constitution saving throw or take 3d8 radiant damage (half on save). You are automatically stabilized. The ring becomes a mundane platinum band worth 100 gp.

## Uncommon Items

### Wand of Magic Missiles
**Type:** Wand  
**Rarity:** Uncommon  
**Requires Attunement:** Yes (by a spellcaster)  
**Weight:** 1 lb  
**Value:** 500 gp

**Description:** ::
A slender wand of dark wood inlaid with silver runes. The tip glows faintly blue when charges remain. Once carried by an Unbound Shadow Mage.

**Lore:** ::
Standard wand enchanted by Unbound mages for their soldiers. Mass-produced for the faction's growing army.

**Mechanical Properties:** ::

**Active Power:** ::
- **Magic Missiles:** This wand has 7 charges. While holding it, you can use an action to expend 1 or more of its charges to cast *Magic Missile* from it. For 1 charge, you cast the 1st-level version. You can increase the spell level by 1 for each additional charge you expend.
- **Recharge:** The wand regains 1d6 + 1 expended charges daily at dawn. If you expend the wand's last charge, roll a d20. On a 1, the wand crumbles into dust and is destroyed.

**Special Property:** ::
- The magic missiles from this wand glow dark purple instead of the usual bright blue, marking them as Unbound magic

### +1 MORNINGSTAR
**Type:** Weapon (Morningstar)  
**Rarity:** Uncommon  
**Requires Attunement:** No  
**Weight:** 4 lbs  
**Damage:** 1d8 + 1 piercing  
**Value:** 500 gp

**Description:** ::
A well-crafted morningstar with a black iron head and leather-wrapped handle. The spikes are unusually sharp and the weapon is perfectly balanced.

**Lore:** ::
Standard issue for Unbound Recruiters. Enchanted in small batches by faction mages. Serves as both weapon and symbol of rank.

**Mechanical Properties:** ::

**Offensive Powers:** ::
- **Magic Weapon:** +1 bonus to attack and damage rolls
- **Armor Breaker:** When you score a critical hit with this weapon against a creature wearing armor, their AC is reduced by 1 until they finish a short rest (does not stack with multiple hits)


### Necklace of Adaptation
**Type:** Wondrous Item (Necklace)  
**Rarity:** Uncommon  
**Requires Attunement:** Yes  
**Weight:** -  
**Value:** 500 gp

**Description:** ::
A silver necklace with a clear crystal pendant that seems to hold bubbles of air. Found in the Deepwater Manor fountain. Allows the wearer to adapt to hostile environments.

**Lore:** ::
Created by Deepwater artificers for their underwater expeditions. Allows breathing in any environment, making it invaluable for deep-sea exploration or toxic dungeons.

**Mechanical Properties:** ::

**Passive Benefits:** ::
- **Universal Breathing:** You can breathe normally in any environment (underwater, poisonous gas, smoke, even the vacuum of space)
- **Environmental Adaptation:** You ignore the effects of extreme heat or cold (but not damage from fire or cold sources)

**Limitation:** ::
This necklace does not provide immunity to drowning if restrained and prevented from moving (it provides air, but not the ability to escape bonds).
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

### Ring of Mind Shielding (Tirvandor Variant)
**Type:** Ring  
**Rarity:** Uncommon  
**Requires Attunement:** Yes  
**Weight:** -  
**Value:** 500 gp

**Description:** ::
A simple silver band with no decorations. Looks like a wedding ring. Slightly warm when worn. Recovered from an Unbound Sage's possessions.

**Lore:** ::
Created by paranoid Unbound leadership to prevent their plans being discovered through divination. Standard issue for ranking members.

**Mechanical Properties:** ::

**Passive Benefits:** ::
- **Mind Shielding:** While wearing this ring, you are immune to magic that allows other creatures to read your thoughts, determine whether you are lying, know your alignment, or know your creature type
- **Telepathic Link:** If you die while wearing this ring, your soul enters it unless it already houses a soul. You can remain in the ring or depart for the afterlife. While your soul is in the ring, you can telepathically communicate with any creature wearing it, and you can read that creature's thoughts (receiving only emotions if they're not intelligent)

**Special Property:** ::
- The ring can be used as a communication device. Two creatures attuned to separate rings of this type can communicate telepathically if within 100 miles of each other

## Consumables & Special Items

### Potion of Greater Healing
**Type:** Potion  
**Rarity:** Uncommon  
**Weight:** 0.5 lb  
**Value:** 150 gp  
**Effect:** Drink to regain 4d4 + 4 hit points

**Description:** ::
A swirling red liquid that glows faintly. Tastes of cinnamon and warmth. Commonly found throughout campaign.

### Potion of Fire Resistance
**Type:** Potion  
**Rarity:** Uncommon  
**Weight:** 0.5 lb  
**Value:** 300 gp  
**Effect:** Drink to gain resistance to fire damage for 1 hour

**Description:** ::
An orange liquid that bubbles gently. Tastes of smoke and peppers. Critical for dragon encounter.

### Dragon Slaying Arrows
**Type:** Ammunition (Arrow)  
**Rarity:** Rare  
**Weight:** 0.05 lb each  
**Value:** 750 gp each  
**Effect:** +2 to hit, normal damage + 2d6 extra damage vs dragons

**Description:** ::
Arrows with obsidian heads and shaft fletched with griffon feathers. Tips glow red when near dragons. Crafted by Master Hunter Kael Dragonsbane.

**Special:** Only 6 exist in campaign. Non-renewable resource.

## Item Acquisition Guide

### Act I (Levels 1-5)
- **+1 Morningstar** - Unbound Recruiter drop
- **Wand of Magic Missiles** - Shadow Mage drop
- **Ring of Mind Shielding** - Unbound Sage drop
- **+1 Longsword** - Unbound officer drop
- **Potions** - Common throughout

### Act II (Levels 5-10)
- **Amulet of Proof Against Detection** - Arcturus gift
- **Dragon-Warding Amulets** - Professor Miranda craft
- **Dragon Slaying Arrows** - Kael Dragonsbane gift
- **Staff of the Woodlands** - Archdruid Silvaris Oakenheart gift
- **Cloak of Elvenkind** - Shadow Vault loot
- **+1 Flaming Longsword** - Forge treasure
- **Vengeance**, the shadow rapier (+2) - Lord Shadows drop in Act II if he falls there; if he escapes or is spared, he still carries it at the Quest 3.5 climax

### Act III (Levels 10-15)
- **Necklace of Adaptation** - Deepwater fountain
- **Ring of Protection** - Wraith drop
- **Voidblade +2** - Captain Malthus drop (full power)
- **Deepwater Ancestral Blade** - Vault treasure
- **Crown of the Depths** - Vault treasure (legendary)
- **Amulet of the Black Raven** - Lord Shadows drop, Quest 3.5 (legendary; do not award before the campaign climax)
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

## Crafting Rules

**Dragon-Warding Amulets:** ::
- Requirements: Dragonscale, enchanted gold wire, 3rd-level spell slot
- DC 15 Arcana check
- Time: 8 hours
- Cost: 1,500 gp in materials
- The dragonscale is the limit, not the gold. Nobody sells it. However many scales the party can find is however many amulets exist

**Potions:** ::
- Greater Healing: DC 12 Arcana, 4 hours, 75 gp
- Fire Resistance: DC 14 Arcana, 6 hours, 150 gp

**Weapons (+1 Enchantment):** ::
- Requirements: Masterwork weapon, *Magic Weapon* spell
- DC 15 Arcana check
- Time: 1 week
- Cost: 250 gp in materials

## Balance Notes

**Power Curve:** ::
- Act I items provide solid +1 bonuses
- Act II introduces situational powerful items (dragon defense)
- Act III provides legendary endgame items

**Attunement Management:** ::
- Maximum 3 attuned items forces choices
- Legendary items compete for slots
- Balance utility vs. combat power

**Economic Impact:** ::
- Total treasure: ~90,000-135,000 gp across campaign
- Magic item shops should be limited
- Reward player creativity and alliances

**DM Guidance:** ::
- Don't give ALL items - let players choose paths
- Recruiting allies = different items
- Lord Shadows items only if defeated/looted
- Deepwater hoard is substantial reward for underwater risk

---

*Items designed for The Shattered Oaths Campaign*  
*All mechanics based on SRD content*  
*Flavor customized for Tirvandor*{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

# Appendix C: Monsters

## Standard Monsters Used

**From SRD, used without modification:** ::

**CR 0:** Commoner (civilians, villagers)  
**CR 1/8:** Guard, Cultist, Bandit  
**CR 1/4:** Acolyte, Skeleton, Zombie  
**CR 1/2:** Thug, Scout, Shadow  
**CR 1:** Spy, Specter  
**CR 2:** Cult Fanatic, Ogre  
**CR 3:** Knight, Veteran, Werewolf  
**CR 4:** Ettin, Black Pudding  
**CR 5:** Air Elemental, Wraith  
**CR 6:** Mage, Wyvern  
**CR 7:** Stone Giant  
**CR 8:** Assassin, Frost Giant  
**CR 9:** Cloud Giant, Bone Devil  
**CR 10:** Stone Golem  
**CR 11:** Horned Devil  
**CR 12:** Archmage  
**CR 13:** Adult Red Dragon (scaled)  

{{wide
## Custom/Modified Monsters
}}
{{monster,frame,wide
## Shadow Wraith
*Medium Undead, Chaotic Evil*
___
**Armor Class** :: 13
**Hit Points** :: 67 (9d8 + 27)
**Speed** :: 0 ft., fly 60 ft. (hover)
![shadow_wraith](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/portraits/tirvandor-monster-border-wraith.jpg){width:325px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|6 (-2)|16 (+3)|16 (+3)|12 (+1)|14 (+2)|15 (+2)|
___
**Damage Resistances** :: acid, cold, fire, lightning, thunder; bludgeoning, piercing, and slashing from nonmagical attacks that aren't silvered
**Damage Immunities** :: necrotic, poison
**Condition Immunities** :: charmed, exhaustion, grappled, paralyzed, petrified, poisoned, prone, restrained
**Senses** :: darkvision 60 ft., Passive Perception 12
**Languages** :: the languages it knew in life
**Challenge** :: 6 (2,300 XP)
___
**Incorporeal Movement.** The wraith can move through other creatures and objects as if they were difficult terrain. It takes 5 (1d10) force damage if it ends its turn inside an object.

**Sunlight Sensitivity.** While in sunlight, the wraith has disadvantage on attack rolls, as well as on Wisdom (Perception) checks that rely on sight.

**Shadow Step.** As a bonus action, the wraith can teleport up to 60 ft. to an unoccupied space it can see that is in dim light or darkness.

**Unbound Taint.** A humanoid slain by this wraith's Life Drain rises as a shadow under the wraith's control in 1d4 rounds.

### Actions
**Life Drain.** *Melee Weapon Attack:* +6 to hit, reach 5 ft., one creature. *Hit:* 21 (4d8 + 3) necrotic damage. The target must succeed on a DC 15 Constitution saving throw or its hit point maximum is reduced by an amount equal to the damage taken. This reduction lasts until the target finishes a long rest. The target dies if this effect reduces its hit point maximum to 0.

**Create Specter.** The wraith targets a humanoid within 10 feet of it that has been dead for no longer than 1 minute and died violently. The target's spirit rises as a specter in the space of its corpse or in the nearest unoccupied space. The specter is under the wraith's control. The wraith can have no more than seven specters under its control at one time.
}}

{{wide
**Role:** Unbound servants, drains life :: 
**Encountered:** Groups of 2-4 ::
**Lore:** Wraiths corrupted by Unbound magic. Serve Lord Shadows directly. ::
**Location:** Throughout campaign, especially near Unbound sites. ::
}}{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

{{monster,frame,wide
## Corrupted Guard
*Medium Humanoid (Human), Lawful Evil*
___
**Armor Class** :: 16 (chain shirt, shield)
**Hit Points** :: 16 (3d8 + 3)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|13 (+1)|12 (+1)|12 (+1)|10 (+0)|11 (+0)|10 (+0)|
___
**Skills** :: Intimidation +2, Perception +2
**Senses** :: Passive Perception 12
**Languages** :: Common
**Challenge** :: 1 (200 XP)
___
**Brutal.** The guard scores a critical hit on a roll of 19 or 20 when attacking a restrained or prone target.

### Actions
**Spear.** *Melee or Ranged Weapon Attack:* +3 to hit, reach 5 ft. or range 20/60 ft., one target. *Hit:* 4 (1d6 + 1) piercing damage, or 5 (1d8 + 1) piercing damage if used with two hands to make a melee attack.

**Shield Bash.** *Melee Weapon Attack:* +3 to hit, reach 5 ft., one target. *Hit:* 3 (1d4 + 1) bludgeoning damage. If the target is a Medium or smaller creature, it must succeed on a DC 11 Strength saving throw or be knocked prone.
}}
{{wide
**Role:** Thaldros oppression forces ::
**Encountered:** Patrols of 4-8 ::
**Lore:** Thaldros guards who've become cruel through oppression duty. ::
}}

{{monster,frame,wide
## Freedom Fighter
*Medium Humanoid (Human), Chaotic Good*
___
**Armor Class** :: 13 (leather armor)
**Hit Points** :: 16 (3d8 + 3)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|12 (+1)|14 (+2)|12 (+1)|10 (+0)|11 (+0)|13 (+1)|
___
**Skills** :: Stealth +4, Survival +2
**Senses** :: Passive Perception 10
**Languages** :: Common
**Challenge** :: 1/2 (100 XP)
___
**Guerrilla Tactics.** The freedom fighter has advantage on Dexterity (Stealth) checks made in natural terrain.

### Actions
**Shortsword.** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 5 (1d6 + 2) piercing damage.

**Light Crossbow.** *Ranged Weapon Attack:* +4 to hit, range 80/320 ft., one target. *Hit:* 6 (1d8 + 2) piercing damage.
}}
{{wide
**Role:** Aethoria rebels, sometimes allies ::
**Encountered:** Cells of 6-12 ::
**Lore:** Fighting for freedom against Thaldros tyranny. ::
}}

## Unbound Creatures

{{monster,frame,wide
## Shadow Cultist
*Medium Humanoid (Various), Chaotic Neutral*
___
**Armor Class** :: 10 (dark robes)
**Hit Points** :: 11 (2d8 + 2)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|10 (+0)|12 (+1)|11 (+0)|10 (+0)|11 (+0)|
___
**Skills** :: Religion +2
**Senses** :: Passive Perception 10
**Languages** :: Common
**Challenge** :: 1/4 (50 XP)
___
**Fanatic Devotion.** The cultist has advantage on saving throws against being frightened or charmed.

### Actions
**Scimitar.** *Melee Weapon Attack:* +2 to hit, reach 5 ft., one target. *Hit:* 3 (1d6) slashing damage.

**Shadow Bolt.** *Ranged Spell Attack:* +2 to hit, range 30 ft., one target. *Hit:* 4 (1d8) necrotic damage.
}}
{{wide
**Role:** Unbound foot soldiers ::
**Encountered:** Groups of 10-20 ::
**Lore:** Misguided believers in Lord Shadows' vision. ::
}}
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

{{monster,frame,wide
## Unbound Priest
*Medium Humanoid (Human), Neutral Evil*
___
**Armor Class** :: 13 (chain shirt)
**Hit Points** :: 27 (5d8 + 5)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|10 (+0)|12 (+1)|13 (+1)|16 (+3)|13 (+1)|
___
**Skills** :: Medicine +5, Persuasion +3, Religion +3
**Senses** :: Passive Perception 13
**Languages** :: Common, Abyssal
**Challenge** :: 4 (1,100 XP)
___
**Dark Devotion.** The priest has advantage on saving throws against being charmed or frightened.

**Spellcasting.** The priest is a 5th-level spellcaster. Its spellcasting ability is Wisdom (spell save DC 13, +5 to hit with spell attacks). The priest has the following spells prepared:
:
Cantrips (at will): *chill touch, thaumaturgy, toll the dead*
:
1st level (4 slots): *command, inflict wounds, shield of faith*
:
2nd level (3 slots): *blindness/deafness, hold person, spiritual weapon* (necrotic)
:
3rd level (2 slots): *animate dead, spirit guardians* (necrotic)

### Actions
**Mace.** *Melee Weapon Attack:* +2 to hit, reach 5 ft., one target. *Hit:* 3 (1d6) bludgeoning damage.
**Command Shadows (1/Day).** As a bonus action, the priest commands up to 3 shadow cultists within 30 feet to immediately move up to their speed or make one weapon attack.
}}
{{wide
**Role:** Unbound leadership ::
**Encountered:** 1-2 leading cultists ::
**Lore:** Dark priests who channel shadow magic for the Unbound cause. ::
}}

{{monster,frame,wide
## Reality Tear
*Large Aberration, Unaligned*
___
**Armor Class** :: 14
**Hit Points** :: 136 (16d10 + 48)
**Speed** :: 0 ft., fly 60 ft. (hover)
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|18 (+4)|14 (+2)|16 (+3)|6 (-2)|10 (+0)|14 (+2)|
___
**Damage Resistances** :: bludgeoning, piercing, and slashing from nonmagical attacks
**Damage Immunities** :: psychic
**Condition Immunities** :: charmed, exhaustion, frightened, prone
**Senses** :: blindsight 120 ft., Passive Perception 10
**Languages** :: —
**Challenge** :: 8 (3,900 XP)
___
**Reality Distortion.** Space bends around the tear. Ranged attacks made from more than 30 feet away have disadvantage against the tear.

**Unstable Form.** When the reality tear is reduced to 0 hit points, it explodes. Each creature within 10 feet must make a DC 15 Dexterity saving throw, taking 14 (4d6) force damage on a failed save, or half as much damage on a successful one.

### Actions
**Multiattack.** The reality tear makes two Reality Slam attacks.

**Reality Slam.** *Melee Weapon Attack:* +7 to hit, reach 10 ft., one target. *Hit:* 13 (2d8 + 4) force damage.

**Warp Space (Recharge 5-6).** The reality tear distorts a 30-foot cube of space within 60 feet. Each creature in that area must succeed on a DC 14 Wisdom saving throw or be teleported to a random unoccupied space within the cube.
}}
{{wide
**Role:** Unbound summons, reality distortion ::
**Encountered:** 1-2 in climactic battles ::
**Lore:** Tear in reality caused by Component use. Not truly alive. ::
}}
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

## Thaldros Forces

{{monster,frame,wide
## Royal Knight
*Medium Humanoid (Human), Lawful Neutral*
___
**Armor Class** :: 19 (plate, masterwork)
**Hit Points** :: 52 (8d8 + 16)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|16 (+3)|11 (+0)|14 (+2)|11 (+0)|11 (+0)|15 (+2)|
___
**Saving Throws** :: Con +5, Wis +3
**Senses** :: Passive Perception 10
**Languages** :: Common
**Challenge** :: 5 (1,800 XP)
___
**Brave.** The knight has advantage on saving throws against being frightened.

**Mounted Combat.** While mounted, the knight has advantage on melee attack rolls against unmounted creatures smaller than the mount. If the knight's mount is subjected to an effect that allows it to make a Dexterity saving throw to take only half damage, it instead takes no damage if it succeeds on the saving throw, and only half damage if it fails.

**Cavalry Charge.** If the knight is mounted and moves at least 20 feet straight toward a target and then hits it with a lance attack on the same turn, the target takes an extra 7 (2d6) piercing damage.

### Actions
**Multiattack.** The knight makes two melee attacks.

**Lance.** *Melee Weapon Attack:* +6 to hit, reach 10 ft., one target. *Hit:* 9 (1d12 + 3) piercing damage.

**Longsword.** *Melee Weapon Attack:* +6 to hit, reach 5 ft., one target. *Hit:* 7 (1d8 + 3) slashing damage, or 8 (1d10 + 3) slashing damage if used with two hands.

**Heavy Crossbow.** *Ranged Weapon Attack:* +3 to hit, range 100/400 ft., one target. *Hit:* 5 (1d10) piercing damage.

### Reactions
**Parry.** The knight adds 2 to its AC against one melee attack that would hit it. To do so, the knight must see the attacker and be wielding a melee weapon.
}}
{{wide
**Role:** Elite Thaldros cavalry ::
**Encountered:** Squadrons of 4-6 ::
**Lore:** Thaldros Kingdom's finest warriors. ::
}}

{{monster,frame,wide
## War Mage
*Medium Humanoid (Human), Lawful Evil*
___
**Armor Class** :: 12 (15 with *mage armor*)
**Hit Points** :: 40 (9d8)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|9 (-1)|14 (+2)|11 (+0)|17 (+3)|12 (+1)|11 (+0)|
___
**Saving Throws** :: Int +6, Wis +4
**Skills** :: Arcana +6, History +6
**Senses** :: Passive Perception 11
**Languages** :: Common, Draconic, Elvish
**Challenge** :: 7 (2,900 XP)
___
**War Caster.** The war mage has advantage on Constitution saving throws to maintain concentration on spells when taking damage.

**Spellcasting.** The war mage is a 9th-level spellcaster. Its spellcasting ability is Intelligence (spell save DC 14, +6 to hit with spell attacks). The war mage has the following spells prepared:
:
Cantrips (at will): *fire bolt, light, mage hand, prestidigitation*
:
1st level (4 slots): *mage armor, magic missile, shield*
:
2nd level (3 slots): *mirror image, misty step*
:
3rd level (3 slots): *counterspell, fireball, lightning bolt*
:
4th level (3 slots): *greater invisibility, stoneskin*
:
5th level (1 slot): *wall of force*

### Actions
**Dagger.** *Melee or Ranged Weapon Attack:* +5 to hit, reach 5 ft. or range 20/60 ft., one target. *Hit:* 4 (1d4 + 2) piercing damage.
}}

{{wide
**Role:** Thaldros magical support ::
**Encountered:** 1-2 supporting troops ::
**Lore:** Battle mages trained to support Thaldros military operations. ::
}}
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

## Aethoria Forces

{{monster,frame,wide
## Harmony Champion
*Medium Humanoid (Human), Neutral Good*
___
**Armor Class** :: 17 (splint)
**Hit Points** :: 58 (9d8 + 18)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|16 (+3)|13 (+1)|14 (+2)|10 (+0)|11 (+0)|14 (+2)|
___
**Saving Throws** :: Str +6, Con +5
**Skills** :: Athletics +6, Perception +3, Persuasion +5
**Senses** :: Passive Perception 13
**Languages** :: Common
**Challenge** :: 6 (2,300 XP)
___
**Inspirational Leader (3/Day).** As a bonus action, the champion grants one ally within 30 feet a d6 inspiration die. The ally can add the die to one attack roll, ability check, or saving throw within the next minute.

**Fighting for Freedom.** The champion has advantage on attack rolls when defending civilians or protecting the innocent.

**Never Surrender.** When reduced to 0 hit points, the champion can continue fighting for 1 round before falling unconscious. During this time, taking any damage causes instant death.

### Actions
**Multiattack.** The champion makes three longsword attacks.

**Longsword.** *Melee Weapon Attack:* +6 to hit, reach 5 ft., one target. *Hit:* 7 (1d8 + 3) slashing damage, or 8 (1d10 + 3) slashing damage if used with two hands.

**Heavy Crossbow.** *Ranged Weapon Attack:* +4 to hit, range 100/400 ft., one target. *Hit:* 6 (1d10 + 1) piercing damage.

### Reactions
**Rally.** When an ally within 30 feet is reduced to 0 hit points, the champion can use its reaction to grant that ally 1 hit point instead.
}}
{{wide
**Role:** Aethoria's heroes ::
**Encountered:** 1-2 leaders ::
**Lore:** Champions who fight for the Harmony's cause. ::
}}

{{monster,frame,wide
## Harmony Militia
*Medium Humanoid (Various), Neutral Good*
___
**Armor Class** :: 12 (padded armor)
**Hit Points** :: 11 (2d8 + 2)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|12 (+1)|12 (+1)|12 (+1)|10 (+0)|10 (+0)|11 (+0)|
___
**Senses** :: Passive Perception 10
**Languages** :: Common
**Challenge** :: 1/4 (50 XP)
___
**Strength in Numbers.** The militia member gains a +1 bonus to attack and damage rolls for each ally within 5 feet (maximum +3).

### Actions
**Spear.** *Melee or Ranged Weapon Attack:* +3 to hit, reach 5 ft. or range 20/60 ft., one target. *Hit:* 4 (1d6 + 1) piercing damage, or 5 (1d8 + 1) piercing damage if used with two hands to make a melee attack.

**Shortbow.** *Ranged Weapon Attack:* +3 to hit, range 80/320 ft., one target. *Hit:* 4 (1d6 + 1) piercing damage.
}}
{{wide
**Role:** Aethoria defenders ::
**Encountered:** Large groups (20-50) ::
**Lore:** Common folk fighting for freedom. ::
}}
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

## Final Battle Creatures

{{monster,frame
## Shadow Titan
*Huge Aberration, Chaotic Evil*
___
**Armor Class** :: 17 (natural armor)
**Hit Points** :: 230 (20d12 + 100)
**Speed** :: 40 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|23 (+6)|14 (+2)|20 (+5)|8 (-1)|12 (+1)|16 (+3)|
___
**Saving Throws** :: Str +10, Con +9
**Damage Resistances** :: bludgeoning, piercing, and slashing from nonmagical attacks
**Damage Immunities** :: necrotic, psychic
**Condition Immunities** :: charmed, frightened, paralyzed
**Senses** :: darkvision 120 ft., Passive Perception 11
**Languages** :: understands Abyssal but can't speak
**Challenge** :: 12 (8,400 XP)
___
**Magic Resistance.** The shadow titan has advantage on saving throws against spells and other magical effects.

**Shadow Form.** The shadow titan can move through other creatures and objects as if they were difficult terrain. It takes 5 (1d10) force damage if it ends its turn inside an object.

### Actions
**Multiattack.** The shadow titan makes two Slam attacks and uses Shadow Burst if available.

**Slam.** *Melee Weapon Attack:* +10 to hit, reach 10 ft., one target. *Hit:* 22 (3d10 + 6) bludgeoning damage plus 9 (2d8) necrotic damage.

**Shadow Burst (Recharge 5-6).** The shadow titan releases a burst of shadow energy. Each creature within 30 feet must make a DC 17 Constitution saving throw, taking 27 (6d8) necrotic damage on a failed save, or half as much damage on a successful one. Creatures that fail are also blinded until the end of their next turn.

**Life Drain.** *Melee Weapon Attack:* +10 to hit, reach 10 ft., one creature. *Hit:* 24 (4d8 + 6) necrotic damage. The target's hit point maximum is reduced by an amount equal to the damage taken. The shadow titan regains hit points equal to half the damage dealt.
}}

**Role:** Lord Shadows' ultimate summon ::
**Encountered:** 1 in final battle ::
**Lore:** Massive shadow creature summoned by Lord Shadows' power. ::

\column
::
{{monster,frame
## Reality Guardian
*Large Construct, Unaligned*
___
**Armor Class** :: 18 (natural armor)
**Hit Points** :: 178 (17d10 + 85)
**Speed** :: 30 ft., fly 30 ft. (hover)
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|22 (+6)|11 (+0)|20 (+5)|8 (-1)|12 (+1)|10 (+0)|
___
**Damage Immunities** :: poison, psychic; bludgeoning, piercing, and slashing from nonmagical attacks
**Condition Immunities** :: charmed, exhaustion, frightened, paralyzed, petrified, poisoned
**Senses** :: darkvision 120 ft., Passive Perception 11
**Languages** :: understands Common but can't speak
**Challenge** :: 10 (5,900 XP)
___
**Immutable Form.** The guardian is immune to any spell or effect that would alter its form.

**Magic Resistance.** The guardian has advantage on saving throws against spells and other magical effects.

### Actions
**Multiattack.** The guardian makes two Reality Slam attacks.

**Reality Slam.** *Melee Weapon Attack:* +10 to hit, reach 10 ft., one target. *Hit:* 19 (3d8 + 6) force damage.

**Warp Field (Recharge 5-6).** The guardian distorts space in a 20-foot radius around it. Each creature in that area must succeed on a DC 17 Wisdom saving throw or be teleported to a random unoccupied space within 30 feet.

**Protective Barrier (1/Day).** The guardian creates a *wall of force* (as the spell) around Lord Shadows. The barrier lasts for 10 minutes or until the guardian is destroyed.
}}

**Role:** Lord Shadows' protector ::
**Encountered:** 2 in final battle ::
**Lore:** Constructs powered by Components, protect Lord Shadows. ::
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

## Quick Reference by CR
:
**CR 0:** Commoner  
**CR 1/8:** Guard, Cultist  
**CR 1/4:** Shadow Cultist, Harmony Militia, Acolyte  
**CR 1/2:** Freedom Fighter, Thug, Scout  
**CR 1:** Corrupted Guard, Spy  
**CR 2:** Ogre, Cult Fanatic  
**CR 3:** Knight, Veteran  
**CR 4:** Unbound Priest, Black Pudding  
**CR 5:** Royal Knight, Wraith  
**CR 6:** Shadow Wraith (Enhanced), Harmony Champion, Mage  
**CR 7:** War Mage, Stone Giant  
**CR 8:** Reality Tear, Assassin  
**CR 10:** Reality Guardian, Stone Golem  
**CR 12:** Shadow Titan  

## Encounter Building Notes
:
**Early Campaign (Levels 1-4):** ::
- Guards, cultists, militia
- Shadow cultists in groups
- 1-2 Unbound priests as bosses

**Mid Campaign (Levels 5-8):** ::
- Royal knights, war mages
- Shadow wraiths (deadly!)
- Harmony champions
- Reality tears (boss fights)

**Late Campaign (Levels 9-12):** ::
- Mixed elite forces
- Reality guardians
- Shadow titans
- Final confrontation with Lord Shadows + support

## Appendix D: DM Quick Reference

## Relationship to Blood & Coin Campaign

Shattered Oaths and Blood & Coin are separate continuities. Both begin in 1247 CR, both use the same world, and neither assumes the other happened. Each book accounts for all five World-Splitter Components inside its own timeline. Run this one without reading that one.

**What happens after.** The World Guide describes Tirvandor as it stands in 1247 CR, and this campaign picks the timeline up from there. However your table ends it is what happened. If they carry on in Tirvandor afterward, they are carrying on in their own version of it, and the World Guide is the record of how the world looked before they got to it.

- **Shattered Oaths:** Central Thaldros and the Ironspine (Silverpine, Kaer Thandros, Raven's Keep)
- **Blood & Coin:** Western Thaldros frontier (Crossroads, Border of Judgment)

**Shared cast, separate plots:**
- **Corvus Blackwood** appears in both. In Blood & Coin, he presents as a scholarly recruiter. In Shattered Oaths, he's known as "Lord Shadows," the assassin rebel leader. Same man, different book.
- **The Unbound** operates cells across all of Thaldros. Each campaign shows different regional operations.
- **Marcus Blackwood** (Blood & Coin refugee leader) is Corvus's younger brother, the "Lost Heir" mentioned in this campaign.
- **The proxy war** between Thaldros and Aethoria-backed rebels (Blood & Coin's central conflict) serves as background context here.

**If running for players who've played Blood & Coin:** They may recognize Corvus and the Unbound. This is intentional. Reward their knowledge but don't assume it.

{{note
**Running Both in One World.** You do not have to. The two books are separate continuities by default, and each one's five Components are found, fought over and resolved inside its own timeline.

If you want them in a single shared world, settle two things before either table starts. Decide which party recovers which of the five Components, then rewrite the other book's acquisition scene as a report of something that already happened. Then decide how Corvus survives the earlier book, because Blood & Coin can kill him at the end of its Act II, which the party enters at level 10, and Shattered Oaths needs him alive and talking through level 15.
}}

## At-a-Glance Campaign Guide

## Campaign Structure

**Act I: Shadows in Silverpine** (Levels 1-5) ::
- Quest 1.1: Gathering the Heroes - Party formation, cult investigation
- Quest 1.2: The Shadowmark Conspiracy - Uncover Unbound recruitment
- Quest 1.3: Journey to Raven's Keep - Travel and discover Blackwood connection
- Quest 1.4: Raven's Keep Assault - Assault on Unbound fortress, find first component

**Act II: The Conspiracy Unveiled** (Levels 5-10) ::
- Quest 2.1: The Black Archive - Research the truth about House Blackwood
- Quest 2.2: Counsel of Allies - Recruit powerful allies for final battles
- Quest 2.3: Into the Dragon's Maw - Stop dragon awakening, learn more truth

{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

- Quest 2.4: The Truth Revealed - Discover full conspiracy, confront Lord Shadows

**Act III: The Second Worldrend** (Levels 10-15) ::
- Quest 3.1: The Depths Below - Descend to the drowned Deepwater estate ahead of the Unbound
- Quest 3.2: Deepwater Manor - Recover the Third Component from the sunken Deepwater ruins
- Quest 3.3: The Assembly - Unite kingdoms against Lord Shadows
- Quest 3.4: The Primordial Rift - Confront reality-warping magic
- Quest 3.5: The Final Battle - Stop Second Worldrend, defeat Lord Shadows

## Quick Session Breakdown

### Quest 1.1: Gathering the Heroes (Level 1, 1-2 sessions)
**Goal:** Form party, investigate disappearances ::
**Key NPCs:** Elder Thom Oakheart (CR 1/4), Tilda Applecross (CR 0) ::
**Encounters:** Unbound cultists (CR 1/8 each), shadow creatures (CR 1/2) ::
**Rewards:** 100-200 gp, village gratitude, black raven token (clue) ::
**Key Decision:** Pursue cult or report to authorities ::

### Quest 1.2: The Shadowmark Conspiracy (Level 2, 2 sessions)
**Goal:** Infiltrate Unbound recruitment meeting, capture recruiter ::
**Key NPCs:** Garrett the Mason (turned cultist, CR 2), Captain Lyra Swiftwind (CR 5) ::
**Encounters:** Unbound recruiters (CR 2), guards (CR 1) ::
**Rewards:** 300-500 gp, Garrett's testimony, map to Raven's Keep ::
**Key Decision:** Spare or execute Garrett (affects Act II) ::

### Quest 1.3: Journey to Raven's Keep (Level 3, 2-3 sessions)
**Goal:** Travel 75 miles through wilderness, survive ambush ::
**Key NPCs:** Alden Quickbarrow (merchant, CR 1/4), Unbound scouts (CR 3) ::
**Encounters:** Dire wolves (CR 1), Unbound ambush (CR 4-5) ::
**Rewards:** 350-450 gp, supplies, combat experience ::
**Key Decision:** Accept or decline Alden's business proposal ::

### Quest 1.4: Raven's Keep Assault (Level 3-4, 3-4 sessions)
**Goal:** Assault Unbound fortress, recover World-Splitter component ::
**Key NPCs:** Unbound Commander (CR 5), Vault Guardian (CR 6) ::
**Encounters:** Fortress assault (CR 4-6 per area), final vault battle ::
**Rewards:** 450-500 gp, Shadow Shard (First Component), level advancement ::
**Key Decision:** How to handle captured Unbound (mercy or justice) ::

### Quest 2.1: The Black Archive (Level 5, 2-3 sessions)
**Goal:** Infiltrate royal archives, uncover truth about House Blackwood ::
**Key NPCs:** High Mage Arcturus (ghost), Kaer Thandros city guard patrols (Thugs, CR 1/2) ::
**Encounters:** Infiltration of the capital, checkpoints, the midnight meeting. No required combat ::
**Rewards:** 2,000-3,500 gp, historical documents proving Blackwood innocence ::
**Key Decision:** Reveal truth publicly or keep it secret ::

### Quest 2.2: Counsel of Allies (Level 6, 1-2 sessions)
**Goal:** Recruit powerful allies for coming battles ::
**Key NPCs:** Prof. Miranda Questseeker (CR 9), Kael Dragonsbane (CR 7), Captain Thalia Lightbringer (CR 8), Sage Cornelius (CR 6), Archdruid Silvaris Oakenheart (CR 8) ::
**Encounters:** Persuasion challenges and favor scenes for each ally. No required combat ::
**Rewards:** 500-1,000 gp per ally, permanent NPC allies ::
**Key Decision:** Which 2-3 allies to prioritize (can't recruit all immediately) ::

### Quest 2.3: Into the Dragon's Maw (Level 7, 3-4 sessions)
**Goal:** Stop Lord Shadows from awakening ancient dragon Infernalix ::
**Key NPCs:** Lord Shadows (CR 14), Sister Mortua (CR 11), Fire Cultists (CR 3 each) ::
**Encounters:** Mountain climb, dragon lair exploration, dragon hazard (CR 24 Ancient Red Dragon, avoid combat) ::
**Rewards:** 3,500-5,000 gp, dragon hoard, Flame Heart (Second Component) ::
**Key Decision:** Kill or spare the dragon (if party succeeds in ritual interruption) ::

### Quest 2.4: The Truth Revealed (Level 8, 2-3 sessions)
**Goal:** Confront Lord Shadows with evidence, learn his true motivations ::
**Key NPCs:** Lord Shadows (CR 14), Scholar Aldric the Fallen, Unbound Champions (CR 3 each) ::
**Encounters:** Negotiation standoff, possible battle, revelations ::
**Rewards:** 4,000-5,000 gp, alliance option ::

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

**Key Decision:** Join Lord Shadows, oppose him, or seek third option ::

### Quest 3.1: The Depths Below (Level 10, 2-3 sessions)
**Goal:** Cross twenty miles of open sea and descend six hundred feet to Deepwater Manor ahead of the Unbound ::
**Key NPCs:** Sahuagin Baron Sshrek'thal, sahuagin priestess (CR 2), Unbound underwater scouts (CR 2) ::
**Encounters:** Descent hazards, deep-trench aboleth (CR 10, avoid combat), sahuagin territory, drowning and pressure rules ::
**Rewards:** 4,000-5,000 gp, passage to the manor, sahuagin alliance if negotiated ::

**Key Decision:** Pursue Lord Shadows or warn kingdoms ::

### Quest 3.2: Deepwater Manor (Level 11-12, 2-3 sessions)
**Goal:** Recover the Void Fragment (Third Component) from the sunken Deepwater ruins ::
**Key NPCs:** House Deepwater ghosts (CR 8-10), Goldshore refugee dead (CR 9-11) ::
**Encounters:** Drowned manor dungeon crawl, Unbound rivals (CR 11-12), vault guardian ::
**Rewards:** 12,000-18,000 gp, Void Fragment (Third Component), Crown of the Depths ::
**Key Decision:** Beat the Unbound to the Component or let them take it (affects Act III) ::

### Quest 3.3: The Assembly (Level 13, 2 sessions)
**Goal:** Decide what to do with the three Components the party holds, and get the Crown, the temples and the Academy behind that decision ::
**Key NPCs:** Professor Miranda Questseeker, High Mage Arcturus, High Priestess Ysolde Marrowen, King Aldric IV, Corvus by *Sending* ::
**Encounters:** Five consultation scenes and the Decision Council. No required combat ::
**Rewards:** 15,000-20,000 gp, Crown and temple backing, pledges of allied troops ::
**Key Decision:** Destroy, hide, use or surrender the Components. This sets the ending ::

### Quest 3.4: The Primordial Rift (Level 14, 3 sessions)
**Goal:** March north to the Primordial Rift and break through the Unbound army to the Assembly Site ::
**Key NPCs:** King Aldric IV, Captain Malthus Voidcaller (CR 13), Sister Mortua (CR 11), allied commanders ::
**Encounters:** Mass combat with roughly 400 allied combatants, reality-warp hazards on the approach, four routes into the Assembly Site ::
**Rewards:** 18,000-25,000 gp, very rare items ::
**Key Decision:** Which approach to the Assembly Site: assault, infiltration, parley, or a mix ::

### Quest 3.5: The Final Battle (Level 14-15, 3-4 sessions)
**Goal:** Stop Second Worldrend, defeat/redeem Lord Shadows ::
**Key NPCs:** Lord Shadows Blackwood (CR 14-17 multi-phase), the Lich of Raven's Keep (CR 17), allied NPCs ::
**Encounters:** Epic three-phase battle, kingdom-scale conflict ::
**Rewards:** 30,000-50,000 gp, the legendary Amulet of the Black Raven, world-shaping epilogue ::
**Key Decision:** Defeat Lord Shadows, redeem him, or allow partial success ::

## Key NPCs At-a-Glance

### Act I - Silverpine
- **Elder Thom Oakheart** (Human, CR 1/4) - Village elder, quest giver, lost nephew to cult
- **Tilda Applecross** (Halfling, 67, CR 0) - Innkeeper of The Broken Wheel, Silverpine; information source, safe haven
- **Alden Quickbarrow** (Halfling, CR 1/4) - Merchant, comic relief, business opportunity
- **Captain Lyra Swiftwind** (Half-Elf, CR 11 in the GM Guide; CR 5 ally block in Appendix C) - Watch captain, law enforcement ally
- **Garrett the Mason** (Human, CR 2) - Turned cultist, provides testimony if spared

### Act II - Allies & Truth
- **Professor Miranda Questseeker** (Human, CR 9) - Scholar, provides historical context
- **Kael Dragonsbane** (Human, CR 13 in the GM Guide; CR 7 ally block in Appendix C) - Hunter, combat ally, dragon expert
- **Captain Thalia Lightbringer** (Human, CR 11 in the GM Guide; CR 8 ally block in Appendix C) - Paladin, moral compass
- **Sage Cornelius the Elder** (Human, CR 10 in the GM Guide; CR 6 ally block in Appendix C) - Elderly wizard, magical support
- **Archdruid Silvaris Oakenheart** (Silverwood Circle) (Elf, 412, CR 15 in the GM Guide; CR 8 ally block in Appendix C) - Nature ally, healing support
- **Lord Shadows - First Encounter** (Human, CR 14) - Antagonist revealed, complex motivations

### Act III - Final Conflict
- **Lord Shadows Blackwood** (Human, CR 14, rising to CR 17 across the three finale phases) - Main antagonist, tragic villain
- **High Mage Arcturus** (Human ghost, CR 11) - Mentor, potential sacrifice

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

- **Old One-Eye** (Red Dragon, CR 13) - OPTIONAL ally, not used in the main campaign (a red-dragon ally conflicts with Infernalix; use only in a variant). Not Ryldak the Ancient, who is a chaotic evil CR 24 wyrm in the World Guide
- **Noble House Leaders** (Various, CR 8-10) - Political allies/obstacles
- **Unbound Lieutenants** (Various, CR 11-14) - Elite enemy commanders


## Important DCs

### Social Encounters
- Persuasion DC 12-14: Standard negotiations with commoners
- Persuasion DC 15-17: Difficult negotiations, minor nobles, merchants
- Persuasion DC 18-20: Very difficult, major nobles, faction leaders
- Persuasion DC 22+: Nearly impossible, changing core beliefs

- Deception DC 13-15: Routine lies to guards/civilians
- Deception DC 16-18: Complex deceptions, experts
- Deception DC 19-21: Deceiving major NPCs, high-stakes lies
- Deception DC 22+: Deceiving Lord Shadows or other masterminds

- Intimidation DC 14-16: Standard threats against commoners
- Intimidation DC 17-19: Intimidating dangerous NPCs, soldiers
- Intimidation DC 20-22: Intimidating elite enemies, bosses
- Intimidation DC 23+: Intimidating Lord Shadows (nearly impossible)

### Investigation & Exploration
- Investigation DC 11-13: Finding obvious clues in environments
- Investigation DC 14-16: Discovering hidden evidence, traps
- Investigation DC 17-19: Uncovering deeply buried secrets
- Investigation DC 20-22: Finding masterfully hidden information
- Investigation DC 23+: Discovering reality-warped secrets

- Perception DC 10-12: Noticing obvious threats, enemies
- Perception DC 13-15: Spotting hidden enemies, concealed doors
- Perception DC 16-18: Detecting expert concealment, invisible foes
- Perception DC 19-21: Noticing reality distortions, planar rifts
- Perception DC 22+: Detecting Lord Shadows' illusions

\column

### Stealth & Infiltration
- Stealth DC 12-14: Sneaking past regular guards
- Stealth DC 15-17: Infiltrating secure military locations
- Stealth DC 18-20: Avoiding elite security, magical detection
- Stealth DC 21-23: Evading Lord Shadows' detection magic
- Stealth DC 24+: Sneaking through reality-warped areas

### Arcana & Religion (Cult/Artifact Knowledge)
- Arcana DC 13-15: Understanding basic cult symbols
- Arcana DC 16-18: Identifying World-Splitter components
- Arcana DC 19-21: Comprehending Worldrend mechanics
- Arcana DC 22-24: Understanding reality manipulation
- Arcana DC 25+: Grasping time/space distortion magic

- Religion DC 14-16: Recognizing Unbound beliefs
- Religion DC 17-19: Understanding Pre-Worldrend theology
- Religion DC 20-22: Comprehending divine involvement in First Worldrend
- Religion DC 23+: Grasping gods' role in preventing/causing Worldrends

## Combat Encounters by CR

### Act I (Levels 1-5)
- CR 1/8: Unbound cultists, weak scouts (Quest 1.1-1.2)
- CR 1/2-1: Shadow creatures, guard patrols (Quest 1.1-1.2)
- CR 2-3: Unbound recruiters, Garrett, wilderness predators (Quest 1.2-1.3)
- CR 4-5: Unbound ambush, fortress guards (Quest 1.3-1.4)
- CR 6: Vault Guardian, Commander encounters (Quest 1.4)

### Act II (Levels 5-10)
- CR 1/2-2: City guard patrols, if the infiltration goes loud (Quest 2.1)
- No required combat: persuasion and favor scenes (Quest 2.2)
- CR 3-11: Fire Cultists, Unbound Champions, Sister Mortua (Quest 2.3)
- CR 3-14: Unbound Champions and Lord Shadows himself (Quest 2.4)

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Act III (Levels 10-15)
- CR 1/2-10: Sahuagin territory, deep-sea hazards, Unbound underwater scouts, a deep-trench aboleth to avoid (Quest 3.1)
- CR 11-13: Drowned guardians, Unbound divers, manor defenders (Quest 3.2)
- No required combat: consultation scenes and the Decision Council (Quest 3.3)
- CR 1/8-17: mass battle, Unbound Mages (CR 6), Champions (CR 5), Malthus (CR 13), Mortua (CR 11), the Lich (CR 17), reality-warp hazards (Quest 3.4)
- CR 14-17: Lord Shadows (three phases), final battle (Quest 3.5)

## Faction Relationships

### The Unbound
- **Leader:** Lord Shadows (Corvus Blackwood)
- **Values:** Truth, justice for House Blackwood, radical change
- **Conflicts with:** Current kingdom governments, conspirators
- **Allies:** Disaffected citizens, some historians, victims of injustice
- **Methods:** Recruitment, gathering World-Splitter, preparing Second Worldrend

### House Blackwood (Historical)
- **Status:** Falsely accused traitors, officially extinct; Corvus survives openly, his brother Marcus in hiding
- **Values:** Honor, loyalty, duty to kingdom
- **Legacy:** Scapegoated for First Worldrend conspiracy
- **Current:** Only Corvus remains, seeking vindication

### Kingdom of Thaldros
- **Status:** Traditional monarchy, partial conspirator
- **Values:** Order, tradition, royal authority
- **Conflicts with:** Aethoria, The Unbound, reformers
- **Secret:** Some nobles knew truth about Blackwood conspiracy
- **Current Crisis:** Dealing with Unbound threat, internal corruption

### The Circle of Seven Speakers
- **Status:** Elven-dominated council system under the Circle of Speakers, also complicit
- **Values:** Freedom, progress, consensus of all seven Speakers
- **Conflicts with:** Thaldros, traditionalists, The Unbound
- **Secret:** Speakers of an earlier Circle participated in the Blackwood cover-up
- **Current Crisis:** Balancing ideals with security needs

\column

### The Noble Houses
- **House Goldshore:** Merchants, conspirators, profit-driven
- **House Thandris:** Military tradition, honorable
- **House Silverleaf:** Scholars, truth-seekers
- **House Ironforge:** Craftsmen, neutral stance
- **Relationships:** Complex web of alliances and betrayals

## Treasure & Rewards Summary

### Act I (Levels 1-5)
- Quest 1.1: 100-200 gp + black raven token (evidence)
- Quest 1.2: 300-500 gp + Garrett's testimony + map
- Quest 1.3: 350-450 gp + supplies + combat experience
- Quest 1.4: 450-500 gp + Shadow Shard (First Component)
- **Total Act I:** ~1,200-1,650 gp + World-Splitter fragment

### Act II (Levels 5-10)
- Quest 2.1: 2,000-3,500 gp + historical documents (proof)
- Quest 2.2: 500-1,000 gp per ally + NPC support
- Quest 2.3: 3,500-5,000 gp + dragon hoard + Flame Heart (Second Component)
- Quest 2.4: 4,000-5,000 gp + major revelation
- **Total Act II:** ~10,500-16,500 gp + the Second Component + allies (Quest 2.2 counted at the 2-3 allies the quest expects)

### Act III (Levels 10-15)
- Quest 3.1: 4,000-5,000 gp + passage to Deepwater Manor
- Quest 3.2: 12,000-18,000 gp + Void Fragment (Third Component)
- Quest 3.3: 15,000-20,000 gp + unified army
- Quest 3.4: 18,000-25,000 gp + legendary items
- Quest 3.5: 30,000-50,000 gp + legendary rewards + world reshaping
- **Total Act III:** ~79,000-118,000 gp + campaign resolution

### Magic Items
- Uncommon: Quests 1.3, 1.4, 2.1, 2.2 (1-2 per quest)
- Rare: Quests 2.3, 2.4, 3.1, 3.2 (1-2 per quest)
- Very Rare: Quests 3.3, 3.4 (1-2 per quest)
- Legendary: Quest 3.5 (1 item only, at the campaign climax)

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

## Key Decision Points

### Quest 1.2: Garrett's Fate
**Impact:** Affects Garrett's role in Act II
- Spare Garrett → He provides testimony, helps in Act II
- Execute Garrett → Justice served, lose potential ally
- Imprison Garrett → Moderate option, some future help

### Quest 2.1: Truth Revelation
**Impact:** Determines public knowledge of conspiracy
- Reveal truth publicly → Chaos, but pressure on conspirators
- Keep truth secret → Stability, but allows cover-up to continue
- Selective revelation → Moderate path, strategic disclosure

### Quest 2.4: Lord Shadows Alliance
**Impact:** Major campaign branching point
- Join Lord Shadows → Alternative path, gray ending possible
- Oppose Lord Shadows → Traditional heroic path
- Seek third option → Best ending possible, hardest path
- This choice fundamentally changes Act III

### Quest 3.2: Conspiracy Exposure
**Impact:** Determines noble house support and kingdom stability
- Full exposure → Maximum justice, but kingdoms destabilized
- Partial exposure → Balance between justice and stability
- Minimal exposure → Stability, but conspirators escape

### Quest 3.5: Final Choice
**Impact:** Campaign epilogue and world state
- Defeat Lord Shadows (pure) → Traditional victory, cover-up persists
- Redeem Lord Shadows → Best ending, truth revealed, world healed
- Allow partial success → Compromise ending, complex outcome
- Join Lord Shadows → Dark ending, world fundamentally changed

\column

## Session Prep Checklist

### Before Each Session
<span class="cb"></span>Review last session's events and major player choices ::
<span class="cb"></span>Prepare NPC voices and personalities (especially Lord Shadows) ::
<span class="cb"></span>Have stat blocks ready for likely encounters ::
<span class="cb"></span>Print/prepare handouts (prophecies, historical documents, maps) ::
<span class="cb"></span>Review World-Splitter component status ::
<span class="cb"></span>Check which allies are currently with party ::
<span class="cb"></span>Set up battle maps if dungeon/combat expected ::

### During Session
<span class="cb"></span>Track World-Splitter assembly progress (if applicable) ::
<span class="cb"></span>Note player decisions affecting Lord Shadows' sympathy ::
<span class="cb"></span>Track initiative and conditions carefully ::
<span class="cb"></span>Award creative solutions and heroic roleplay ::
<span class="cb"></span>Monitor clue discovery (ensure players aren't stuck) ::
<span class="cb"></span>Track ally relationships (NPCs respond to party actions) ::

### After Session
<span class="cb"></span>Note unresolved plot threads and player questions ::
<span class="cb"></span>Update faction relationships based on actions ::
<span class="cb"></span>Calculate XP/treasure awarded ::
<span class="cb"></span>Plan consequences for major decisions ::
<span class="cb"></span>Update Lord Shadows tracker (sympathy level, knows party's goals) ::
<span class="cb"></span>Ask for player feedback on pacing and difficulty ::

## Campaign Themes

**Core Theme:** Justice vs. vengeance in response to historical wrongs
- Is Lord Shadows justified in his quest for vindication?
- Can the heroes stop catastrophe without perpetuating injustice?
- What is owed to victims of past conspiracies?
- Can truth and peace coexist?

**Secondary Themes:** ::
- Truth vs. official history (who controls the narrative)
- Legacy and inherited guilt (are descendants responsible)
- Heroism in morally complex situations
- Redemption and forgiveness vs. punishment

**Moral Questions:** ::
- If Lord Shadows is right about the injustice, is he wrong to act?
- Do the heroes serve justice or the status quo?
- Is preventing catastrophe more important than truth?
- Can you be a hero while perpetuating a lie?

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

## Improvisation Tips

### When Players Go Off-Script
1. Have 2-3 random Unbound cultists ready (names, ranks, motivations)
2. Keep generic combat encounters prepared (bandits, guards, monsters)
3. Remember: Lord Shadows is watching (can send agents anywhere)
4. Use prophecy fragments to guide players if lost
5. Allies can provide hints or support if needed

### Adjusting Difficulty
- **Too Easy:** Add Unbound reinforcements, environmental hazards, time pressure
- **Too Hard:** Allies arrive to assist, provide tactical advantages, scale enemies down
- **Just Right:** Players use resources, feel challenged, achieve victory

### Pacing
- **Session feels slow:** Unbound attack, prophecy vision, ally brings urgent news
- **Session feels rushed:** Add roleplay scene with ally, investigation moment
- **Players stuck:** Elder Thom or ally NPC provides hint, prophecy fragment appears

### If Lord Shadows Sympathy Unclear
- Have NPC debate Lord Shadows' methods vs. goals
- Show victims of both the conspiracy AND his revenge
- Present Lord Shadows as tragic figure, not pure villain
- Allow players to argue among themselves about right choice

## Random Encounter Tables

### Act I Random Encounters (d10)
| d10 | Encounter |
|:---:|:----------:|
|1| Unbound scouts observing party (Stealth vs Passive Perception) |
|2| Refugees fleeing cult recruitment (information opportunity) |
|3| Wild animal attack - dire wolves (CR 1 each) |
|4| Merchant caravan needing help (ally opportunity) |
|5| Mysterious hooded figure watching (Lord Shadows agent) |
|6| Ancient ruins with cryptic inscriptions (lore clue) |
|7| Village celebration or funeral (roleplay opportunity) |
|8| Bandits demanding toll (CR 1/2 each, 1d4+2 bandits) |
|9| Lost child or traveler needing assistance |
|10| Nothing - peaceful travel, good for roleplay |

### Act II Random Encounters (d10)
| d10 | Encounter |
|:---:|:----------:|
|1| Unbound assassination attempt (2-3 assassins, CR 5-6 each) |
|2| Kingdom patrol investigating Unbound (social encounter) |
|3| Magical phenomenon - reality distortion (foreshadowing) |
|4| Ancient dragon signs - scales, claw marks (Quest 2.3 hint) |
|5| Noble house messenger with urgent summons |
|6| Corrupted wildlife affected by World-Splitter (CR 6-7) |
|7| Ally NPC seeking party for help |
|8| Historian with information about House Blackwood |
|9| Reality rift - minor encounter with otherworldly creature (CR 8) |
|10| Lord Shadows illusion or message (communication opportunity) |

### Act III Random Encounters (d10)
| d10 | Encounter |
|:---:|:----------:|
|1| Reality-warped area - space/time distortion |
|2| Unbound elite squad hunting party (CR 11-12) |
|3| Mass civilian evacuation - escort mission |
|4| Allied forces requesting aid in battle |
|5| Planar creature breach (CR 13-14) |
|6| Noble house courier with vital intelligence |
|7| Lord Shadows personal message or parley request |
|8| Ancient guardian awakened by Worldrend energy (CR 13) |
|9| Collapsing reality - environmental hazard challenge |
|10| Ally NPC in mortal danger - rescue mission |

## Detailed Silverpine Encounters

Use these for richer interactions in Silverpine and academy-adjacent areas. Each includes full dialogue, multiple resolution paths, and consequences.

### 1. The Failed Experiment

##### Read Aloud:
::
{{description,note
*Screams echo from a side street. You round the corner to find chaos, a young woman in academy robes backs against a wall while three animated suits of armor advance on her, swords raised. Sparks of wild magic crackle around her hands.*
:
*"I didn't mean to! The binding was supposed to be TEMPORARY!"*
:
*The constructs show no mercy. One raises its blade for a killing blow.*
}}
**THE SITUATION:** ::
- Apprentice Lydia Thornweave's animation experiment went wrong
- Three Animated Armors (CR 1 each) are now hostile
- Her control amulet shattered: she can't dismiss them
- Academy guards are 3 rounds away

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

**RESOLUTION OPTIONS:** ::

**Combat (Direct):** ::
- 3 Animated Armors (MM p. 19)
- Lydia cowers, useless in fight
- Destroying them = problem solved, evidence destroyed

**Arcana DC 15:** ::
- Identify the binding weakness
- Can disrupt animation with targeted *dispel magic* or similar
- Or: Find remains of control amulet, DC 18 Arcana to jury-rig dismissal

**Protect and Delay:** ::
- Keep Lydia alive until guards arrive
- Guards have *dispel magic* scroll
- Lydia faces academy discipline either way

**IF LYDIA SURVIVES:** *"Thank you! I... I'm going to be expelled for this. Unless... could you say you found them already rampaging? That I was trying to STOP them?"* ::

**Lie for Her (Deception DC 13):** ::
- Guards believe story
- Lydia owes party significant favor
- She has access to academy library, restricted sections

**Tell Truth:** ::
- Lydia expelled, bitter
- Academy offers party 50 gold "hazard compensation"
- May encounter angry Lydia later (joined Unbound? Became hedge witch?)

**CONSEQUENCES:** ::
- Lydia as contact OR enemy depending on choice
- Academy reputation: "Helped with magical incident"
- Lying successfully = minor corruption (party covered up negligence)

### 2. The Forbidden Book

##### Read Aloud:
::
{{description,note
*An elderly man in threadbare robes intercepts you outside the Dusty Tome bookshop. His eyes dart nervously.*
:
*"You're adventurers, yes? I need... discretion. I have a book. A suppressed history of House Blackwood, written by someone who was there. The academy would confiscate it. The Crown would burn it. But the TRUTH deserves to survive."* 
:
*He clutches a leather-wrapped bundle to his chest.*
:
*"500 gold. And you never saw me."* 
}}
\column
**THE SITUATION:** ::
- Old Brennan is a former academy archivist
- Book is genuine: "The Blackwood Legacy: A True History"
- Contains evidence supporting Blackwood innocence
- Also contains dangerous magical theory (World-Splitter hints)

**RESOLUTION OPTIONS:** ::

**Buy the Book (500 gold):** ::
- Genuine historical document
- Reading takes 8 hours, grants advantage on History checks about Blackwoods
- Contains clue about Raven's Keep location
- Dangerous to possess, Crown agents hunt these texts

**Haggle (Persuasion DC 14):** ::
- Price drops to 300 gold
- Brennan is desperate, needs money to flee city

**Report to Academy:** ::
- 100 gold reward
- Brennan arrested (executed within week, treason)
- Book "lost" in academy vaults
- Party never learns its contents

**Report to Crown Agents:** ::
- 150 gold reward
- Same outcome as academy, but party flagged as "loyalists"
- Crown may approach for future work

**Take by Force:** ::
- Brennan is Commoner, no fight
- But he screams, city watch arrives in 2 rounds
- Murder charges if he dies

**Let Him Go:** ::
- Brennan disappears
- Book potentially surfaces later (Unbound have it?)
- Missed opportunity for crucial information

**IF PARTY READS THE BOOK:** *"House Blackwood served as guardians of the Shadow Shard for five centuries, sealed in the vaults beneath Raven's Keep. Their 'treason' was refusing to surrender it to the Crown of 1089, who sought the World-Splitter Components for 'safekeeping.' The Purge was not justice. It was theft, and murder to cover the theft..."* ::

**CONSEQUENCES:** ::
- Major plot advancement if book obtained
- Moral weight of Brennan's fate
- Crown becomes suspicious if party seen with forbidden texts

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### 3. The Unbound Recruiter

##### Read Aloud:
::
{{description,note
*The Silver Ear tavern is quiet this evening. A hooded figure slides into the seat across from you, uninvited. When they lower their hood, you see a middle-aged woman with kind eyes and a gentle smile.*
:
*"Please, don't be alarmed. I only want to talk. You've been asking questions about the old nobility, the Blackwoods. So have I. Perhaps we seek the same truth?"* 
:
*She places her hands flat on the table: no weapons, no threat.*
:
*"My name is Sister Solace. And I believe you've been lied to your whole life."* 
}}

**THE SITUATION:** ::
- Sister Solace is an Unbound recruiter (Spy stat block)
- She's genuinely sympathetic to Blackwood cause
- Her information is mostly accurate
- She's testing party for potential recruitment

**HER PITCH:** ::
::
{{description,note
*"House Blackwood protected something dangerous. The Crown wanted it. When the Blackwoods refused, they were branded traitors and slaughtered. Children, servants, everyone. The 'official history' is written by murderers."* 
:
*"We call ourselves the Unbound. We seek justice for the murdered, truth for the deceived. Lord Shadows leads us, the last Blackwood, seeking to clear his family's name."* 
:
*"I'm not asking you to join. I'm asking you to listen. To question. Is that so dangerous?"* 
}}

**RESOLUTION OPTIONS:** ::

**Listen Sympathetically:** ::
- Gain significant backstory information
- Sister Solace provides contact method for future
- NOT recruitment, just opens dialogue
- Insight DC 16: She believes what she says (she's a true believer, not manipulating)

**Reject Firmly:** *"Whatever your cause, we want no part of it."* ::
- Sister Solace nods sadly, leaves peacefully
- "If you change your mind, leave a white ribbon on the Merchant's Gate."
- No immediate consequences

**Threaten/Attack:** ::
- Sister Solace flees (Spy stat block, excellent at escape)
- Unbound now view party as hostile
- Escalates future encounters

**Pretend Interest, Then Report:** ::
- Deception DC 14 to fool her
- Can report to Captain Swiftwind or academy
- Sister Solace arrested if description good enough
- But: Her network warns other Unbound, party marked as threats

**Actually Consider Joining:** ::
- Sister Solace provides further contact (Quest 1.2 hook)
- Meeting with higher Unbound member arranged
- Party can infiltrate OR genuinely explore Unbound path

**CONSEQUENCES:** ::
- Major plot fork, relationship with Unbound established
- Information gained is genuine (confirms Blackwood innocence claims)
- How party treats Sister Solace reflects their moral compass

### 4. The Accusation

##### Read Aloud:
::
{{description,note
*"MURDERERS!"*
:
*An elderly woman points at your party, her face twisted with grief and rage. A crowd gathers.*
:
*"My son went adventuring with people like YOU! He never came back! You probably left him to die for his share of the treasure! GUARDS! ARREST THEM!"* 
}}

**THE SITUATION:** ::
- Widow Maren believes adventurers killed her son
- Her son Caden actually died in Thornwood (unrelated to party)
- She's grief-mad, not rational
- Crowd is uncertain, adventurers have mixed reputation

**RESOLUTION OPTIONS:** ::

**Calm Her Down (Persuasion DC 16):** *"Ma'am, we've never met your son. When did he disappear? We might be able to help find out what happened."* ::
- High DC because she's irrational with grief
- Success: She breaks down crying, crowd disperses
- Opportunity to actually investigate Caden's fate

**Let Guards Handle It:** ::
- Guards (Veterans) arrive, recognize party isn't guilty
- Widow taken home by neighbors
- Incident recorded but no charges
- Reputation: "Handled professionally"

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

**Flee:** ::
- Looks guilty, pursued
- Can escape (various skill checks)
- Wanted posters go up (mistaken identity subplot)

**Investigate Caden (Later):** ::
- Caden was killed by Unbound during recruitment gone wrong
- Finding evidence exonerates party AND exposes Unbound presence
- Widow Maren becomes grateful ally (apologizes profusely)
- Provides lodging, local knowledge, emotional support

**Ignore/Be Cruel:** *"Your son's death isn't our problem, woman."* ::
- Crowd turns hostile
- Reputation destroyed in Silverpine
- May face vigilante justice later

**CONSEQUENCES:** ::
- Tests party's patience and compassion
- Investigation subplot available
- Widow Maren as contact OR enemy
- Crowd's memory shapes local reputation

### 5. The Magical Malfunction

##### Read Aloud:
::
{{description,note
*The air shimmers. Reality TWISTS. Suddenly you're standing in the same street, but everything is wrong: buildings are different colors, the sun is green, and a three-headed cat is discussing philosophy with a floating teapot.*
}}
{{description,note
*"Ah, visitors!" the teapot says. "Splendid! We were just debating whether existence precedes essence, or vice versa. Your thoughts?"* 
:
*Around you, other pedestrians seem frozen mid-step.*
}}

**THE SITUATION:** ::
- Wild magic surge from academy experiment
- Party is trapped in pocket reality
- Lasts 1d10 minutes (or until resolved)
- Not dangerous, but VERY weird

**THE POCKET REALITY:** ::
- Physics works differently (can walk on walls, gravity optional)
- Creatures are fragments of imagination given form
- Time moves strangely (feels like hours, actually minutes)
- Way out: Find the "seam" in reality (Investigation DC 15)
\column
**STRANGE ENCOUNTERS INSIDE:** ::

**The Philosophical Teapot:** ::
- Asks genuinely interesting questions
- Correct philosophical answer (DM's choice) = advantage on next INT check
- Wrong answer = teapot is disappointed but not hostile

**The Three-Headed Cat:** ::
- Each head has different personality (grumpy, cheerful, paranoid)
- Knows where the "seam" is, but speaks in riddles
- Or: Just pet it. It purrs and points the way.

**The Memory Fragment:** ::
- Ghostly image of young boy crying
- "They killed my family. They called us traitors. But we weren't. We WEREN'T."
- Glimpse of young Corvus Blackwood (foreshadowing)

**FINDING THE EXIT:** ::

**Investigation DC 15:** ::
- Notice wall where colors don't quite match
- Push through = return to normal reality

**Arcana DC 13:** ::
- Recognize wild magic signature
- Can will yourself back (concentration check DC 10)

**Wait It Out:** ::
- Surge ends naturally in 1d10 minutes
- Party returns with strange memories
- Possible lingering effect: Dreams of pocket reality for 1d4 nights

**CONSEQUENCES:** ::
- Memorable, weird encounter (players will talk about this)
- Memory Fragment foreshadows Lord Shadows's trauma
- Academy may approach party about what they experienced
- Minor fame: "Survived a wild magic surge"

### 6. The Dying Messenger

##### Read Aloud:
::
{{description,note
*A young man staggers out of an alley, clutching his stomach. Blood streams between his fingers. He sees you and his eyes go wide with desperate hope.*
:
*"Please... the message... must reach... Elder Rowan... in Millbrook..."* 
:
*He presses a blood-stained scroll case into your hands.*
:
*"Unbound... they're coming... warn them..."* 
:
*He collapses.*
}}

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

**THE SITUATION:** ::
- Messenger Daven was carrying warning about Unbound attack
- Unbound assassins caught him, thought he was dead
- Millbrook village is in danger (Quest 1.1 hook)
- Assassins may still be nearby

**IMMEDIATE OPTIONS:** ::

**Heal Him (DC 15 Medicine or Healing Magic):** ::
- Stabilized but unconscious
- Can answer questions when he wakes (1 hour)
- Knows: Unbound planning to raid Millbrook for "recruits"

**Let Him Die:** ::
- He dies with message delivered
- Scroll contains same information (coded, DC 14 INT to decipher)
- Party must decide what to do with knowledge

**Search the Area (Investigation DC 13):** ::
- Find assassin's trail (two sets of boots)
- Can track them (Survival DC 14) to Unbound safe house
- Or: Assassins track party (noticed them helping Daven)

**THE MESSAGE (Decoded):** *"Elder Rowan, Unbound moving on Millbrook. Three days. They want the Miller boy. He has the Gift. Get him out or prepare to fight. Sera protect you. Brother Aldwyn"* ::

**RESOLUTION OPTIONS:** ::

**Rush to Millbrook:** ::
- 2 days travel
- Arrive in time to warn/prepare
- Directly into Quest 1.1 with advance knowledge

**Report to Authorities:** ::
- Captain Swiftwind mobilizes patrol
- Party may or may not be included
- Lose opportunity for personal involvement

**Investigate Safe House:** ::
- Side mission before main quest
- Find Unbound intelligence
- Risk: Alert Unbound to party's involvement

**Ignore:** ::
- Millbrook raided as planned
- Miller boy taken
- Party hears about it later (guilt?)
- Harder Quest 1.1 (must rescue instead of prevent)

\column

**CONSEQUENCES:** ::
- Direct hook into main campaign
- Party's choice affects Millbrook's fate
- Establishes Unbound as active threat
- Daven's survival creates grateful NPC contact


## Combat Tactics by Enemy Type

### Unbound Cultists (CR 1/8-2)
- Fight in groups, use hit-and-run tactics
- Call for reinforcements when outmatched
- Flee if leader captured or killed
- Morale breaks at 50% casualties
- Some surrender if offered mercy

### Unbound Recruiters (CR 2-4)
- Use Persuasion and Deception first
- Fight only if cornered or mission critical
- Protect intelligence and cult secrets
- Will sacrifice life to protect leaders
- Some carry poison for suicide if captured

### Unbound Elite Warriors (CR 5-10)
- Coordinated military tactics
- Focus fire on spellcasters
- Use terrain and cover effectively
- Fight to death for Lord Shadows
- Believe in cause, not just following orders

### Shadow Creatures (CR 1/2-5)
- Incorporeal abilities, hide in shadows
- Strength drain attacks
- Flee to darkness if losing
- Reform unless destroyed with light/radiant
- Summoned by Unbound mages

### Vault Guardians (CR 6-12)
- Protect specific locations/objects
- Don't pursue beyond assigned area
- Immune to mind-affecting magic
- Relentless, never flee or surrender
- Mechanical/construct tactics

### Dragon & Dragon Cultists (CR 7-10)
- Dragon uses breath weapon strategically
- Cultists provide support (healing, buffs)
- Dragon retreats if reduced below 30% HP
- Lair actions create environmental hazards
- Hoard is well-trapped and defended

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Lord Shadows Blackwood (CR 14-17)
- Brilliant tactical genius
- Uses illusions and misdirection
- Tests heroes before going lethal
- Respects worthy opponents
- Three phases: Testing → Serious → Desperate
- Can be talked to between phases
- May offer alliance if sufficiently impressed
- Uses reality manipulation in final phase

### Reality-Warped Creatures (CR 12-15)
- Unpredictable abilities, physics don't apply
- Teleportation and dimension shifting
- Resistance to normal damage
- Require creative solutions
- Environmental effects around them

## Key Item Quick Reference

### World-Splitter Components
- **Shadow Shard (First Component):** Found in Raven's Keep (Quest 1.4), a shard of crystallized void guarded for centuries by House Blackwood, radiates power
- **Flame Heart (Second Component):** Found in the Goldshore Keeper vault near the dragon's lair (Quest 2.3), a pulsing ember that grants dominion over fire
- **Void Fragment (Third Component):** Liquid darkness in solid form, with dominion over the void between things: depths, distance, and the thin places in reality (Quest 3.2)
- **Stone Crown (Fourth Component):** Embedded in the King's ceremonial helm and worn unknowingly by King Aldric IV, a circlet of primordial stone granting dominion over earth and authority over kingdoms
- **Storm Eye (Fifth Component):** Held at a secret Aethorian site by the Aethorian Guardians, a sphere of captured lightning granting dominion over sky and storm
- **Combined:** All five reunited and activated create the World-Splitter, capable of triggering Second Worldrend

### Common Quest Rewards
- **Healing Potion** (50 gp) - 2d4+2 HP
- **Potion of Greater Healing** (100 gp) - 4d4+4 HP (Act II onward)
- **Antitoxin** (50 gp) - Advantage on poison saves for 1 hour
- **Rope of Climbing** (uncommon) - 60 ft, climbs on command

\column

### Uncommon Magic Items (Quests 1.3-2.2)
- **+1 Weapon** - Standard combat upgrade
- **Cloak of Protection** - +1 AC and saves
- **Boots of Elvenkind** - Advantage on Stealth
- **Goggles of Night** - Darkvision 60 ft
- **Bag of Holding** - 500 lb capacity

### Rare Magic Items (Quests 2.3-3.2)
- **+2 Weapon** - Significant combat boost
- **Ring of Spell Storing** - 5 levels of spells
- **Periapt of Wound Closure** - Stabilize automatically, double healing
- **Wings of Flying** - Fly speed 60 ft
- **Flame Tongue** - +2d6 fire damage weapon

### Very Rare Magic Items (Quests 3.3-3.4)
- **+3 Weapon** - Very rare tier weapon
- **Robe of Stars** - +1 to saving throws, stores 6 levels of *magic missile*
- **Belt of Giant Strength** (Fire) - Strength 25
- **Ring of Telekinesis** - Cast *telekinesis* at will

### Legendary Items (Quest 3.5)
- **Blackwood Family Sword** - Adaptive weapon, +3, extra radiant damage vs evil
- **Crown of the Worldrend** - Control over reality rifts, prevent future Worldrends
- **Mirror of Truth** - See through any deception, including historical lies

## NPC Stat Block Quick Reference

**Note:** These are simplified "ally support" stat blocks optimized for quick reference during play. For full stat blocks with complete abilities, backgrounds, and plot hooks, see the GM Guide. Some NPCs have higher CR versions in the GM Guide representing their full power, and the CRs here reflect their effectiveness as party allies: Kael Dragonsbane is CR 13 there, Captain Thalia Lightbringer CR 11, Sage Cornelius the Elder CR 10, Archdruid Silvaris Oakenheart of the Silverwood Circle CR 15, and Captain Lyra Swiftwind CR 11. Lyra in particular is CR 11 in the GM Guide as a Fighter 10 / Rogue 3; the CR 5 block below is her holding back inside city limits with a watch detachment at her back, and Act I is priced on it. Where the body of the campaign quotes a GM Guide CR it says so. ::

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Elder Thom Oakheart (CR 1/4)
**HP:** 16 | **AC:** 10 | **Speed:** 30 ft ::
**Attacks:** Club +2 (1d4) ::
**Skills:** History +4, Insight +4, Persuasion +3 ::
**Special:** Village elder, provides quest hooks and wisdom ::
**Tactics:** Non-combatant, flees if attacked ::

### Garrett the Mason (Turned Cultist) (CR 2)
**HP:** 27 | **AC:** 13 (leather) | **Speed:** 30 ft ::
**Attacks:** Shortsword +4 (1d6+2), Light Crossbow +4 (1d8+2) ::
**Special:** Sneak Attack 1d6, Can provide testimony if captured ::
**Tactics:** Flee if possible, surrender if cornered ::
**Key Info:** Knows recruitment methods, Raven's Keep location ::

### Captain Lyra Swiftwind (CR 5, scaled down for Act I)
**HP:** 58 | **AC:** 18 (studded leather +2, shield) | **Speed:** 35 ft ::
**Attacks:** Longsword +6 (1d8+3) ::
**Special:** Battle Master maneuvers (Riposte, Trip, Precision), Action Surge, Second Wind, Indomitable ::
**Note:** The GM Guide prints her at **CR 11** (AC 19, HP 110, three longsword attacks). This block is her holding back inside city limits; use the CR 11 block if she is ever fighting for her life ::
**Tactics:** Defensive, protects civilians, honorable combat ::
**Ally Benefit:** Can provide town guard support ::

### Unbound Commander (CR 5)
**HP:** 65 | **AC:** 16 (breastplate) | **Speed:** 30 ft ::
**Attacks:** Longsword +6 (1d8+3), Heavy Crossbow +5 (1d10+2) ::
**Special:** Extra Attack, Tactical Leader (allies get +2 to hit) ::
**Tactics:** Commands troops, focuses party spellcasters ::
**Key Loot:** Orders from Lord Shadows, component location ::

### Professor Miranda Questseeker (CR 9)
**HP:** 78 | **AC:** 13 (16 with *mage armor*) | **Speed:** 30 ft ::
**Attacks:** Dagger +7 (1d4+3), Spells +9 to hit ::
**Spells:** 9th-level Divination wizard - divination and utility focus ::
**Special:** Historical Expert (+13 to History/Arcana/Investigation checks), Encyclopedic Memory ::
**Tactics:** Support caster, stays at range, provides crucial information ::
**Ally Benefit:** Research assistance, decodes ancient texts, network of student contacts ::

### Kael Dragonsbane (Hunter Ally) (CR 7)
**HP:** 88 | **AC:** 16 (studded leather) | **Speed:** 30 ft ::
**Attacks:** Dragonpiercer (longsword +2) +9 (1d8+6), Dragonbone Bow (longbow +1) +8 (1d8+5) ::
**Special:** Extra Attack, Hunter's Mark, Colossus Slayer ::
**Tactics:** Ranged focus, marks biggest threat, mobile skirmisher ::
**Ally Benefit:** Tracking, survival, dragon knowledge ::

### Captain Thalia Lightbringer (CR 8)
**HP:** 110 | **AC:** 18 (plate) | **Speed:** 30 ft ::
**Attacks:** Longsword +7 (1d8+4 + 4d8 radiant Divine Smite) ::
**Special:** Divine Smite, Lay on Hands (65 HP), Aura of Protection (+3) ::
**Tactics:** Frontline tank, protects allies, smites powerful foes ::
**Ally Benefit:** Healing, moral support, protection aura ::

### Old One-Eye (Red Dragon Ally) (CR 13) [OPTIONAL - not part of the main campaign]
**HP:** 212 | **AC:** 19 (natural) | **Speed:** 40 ft, fly 80 ft ::
**Attacks:** Bite +12 (2d10+7 + 2d6 fire), Claws +12 (2d6+7) × 2 ::
**Special:** Fire Breath (18d6, DC 19 Dex), Legendary Actions (3/round) ::
**Tactics:** Aerial superiority, breath weapon opener, legendary tail/wing ::
**Ally Benefit:** Transportation, ancient knowledge, final battle support ::
**Note:** Will sacrifice self for heroes if necessary ::

### Lord Shadows Blackwood (CR 14, three-phase finale scaling to CR 17)
**HP:** 120 (+~40 per component-empowered phase) | **AC:** 18 | **Speed:** 30 ft ::
**Attacks:** Rapier +2 "Vengeance" +12 (1d8+7 + 7d6 Sneak Attack + 2d6 poison), Hand Crossbow +1 +11 (1d6+6 + 7d6 Sneak) ::
**Special:** Assassinate (auto-crit vs. surprised; DC 18 Con save or drop to 0), Evasion, Uncanny Dodge, Elusive, Shadow Affinity (*darkness, misty step, dimension door, shadow step, counterspell*), the dying Raven's Keep curse ::
**Three Phases (the components he carries empower him):** ::
- Phase 1 (CR 14): the deadly assassin unmasked, strikes from shadow, takes the party's measure
- Phase 2 (CR 16): shadow magic lashes out, minions rise, he stops holding back

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

- Phase 3 (CR 17): the World-Splitter's power distorts the ground around him, desperate and all-out
**Tactics:** open from stealth to land Assassinate; teleport between shadows with *shadow step*; *counterspell* the party's key spells; never stand in the open; he is a killer, not an artillery mage ::
**Key Weakness:** can be reasoned with between phases; sympathy affects difficulty ::
**Legendary Actions (2/turn):** Hide; Strike (one weapon attack); Shadow Step (teleport between shadows); Cast a shadow spell ::

## Status Effect Quick Reference

### Common Conditions
- **Blinded:** Can't see, auto-fail sight checks, attacks disadvantage, attacks against advantage
- **Charmed:** Can't attack charmer, charmer has advantage on social checks
- **Frightened:** Disadvantage on checks/attacks while source visible, can't move closer
- **Grappled:** Speed 0, ends if grappler incapacitated
- **Paralyzed:** Incapacitated, auto-fail Str/Dex saves, attacks within 5ft are crits
- **Poisoned:** Disadvantage on attack rolls and ability checks
- **Prone:** Disadvantage on attacks, melee attacks against advantage, ranged disadvantage
- **Restrained:** Speed 0, disadvantage on attacks and Dex saves, attacks against advantage
- **Stunned:** Incapacitated, auto-fail Str/Dex saves, attacks against advantage
- **Unconscious:** Incapacitated, auto-fail Str/Dex saves, attacks within 5ft are crits

### Reality-Warped Conditions (Act III)
- **Temporal Displacement:** Skip next turn (save ends)
- **Spatial Distortion:** Teleport 30 ft random direction at turn start
- **Probability Shift:** Reroll one d20 per turn, DM chooses which result applies
- **Dimensional Phasing:** 50% miss chance on all attacks against/by you

### Exhaustion Levels
1. Disadvantage on ability checks
2. Speed halved
3. Disadvantage on attack rolls and saving throws
4. Hit point maximum halved
5. Speed reduced to 0
6. Death

\column

## Quick Rules Reminders

### Action Economy
- **Action:** Attack, Cast Spell, Dash, Disengage, Dodge, Help, Hide, Ready, Search, Use Object
- **Bonus Action:** Specific abilities only (class features, bonus action spells)
- **Reaction:** Opportunity Attack, Ready action trigger, specific abilities (Shield, Counterspell)
- **Movement:** Can split before/after action, difficult terrain costs 2 ft per 1 ft
- **Free:** Drop item, brief communication (6 seconds), interact with one object

### Advantage/Disadvantage
- Roll 2d20, take higher (advantage) or lower (disadvantage)
- Multiple sources don't stack
- Any advantage + any disadvantage = straight roll

### Cover
- **Half Cover:** +2 AC and Dex saves (low wall, furniture)
- **Three-Quarters Cover:** +5 AC and Dex saves (portcullis, arrow slit)
- **Full Cover:** Can't be targeted directly (completely behind wall)

### Stealth & Invisibility
- Heavily Obscured = Blinded condition for creatures trying to see you
- Lightly Obscured = Disadvantage on Perception checks to see you
- Hidden = Advantage on attack, attacks against have disadvantage, location unknown
- Invisible = As Hidden, but remain invisible even after attacking until effect ends

### Concentration
- Many spells require concentration
- Can only concentrate on one spell at a time
- Concentration breaks if: caster casts another concentration spell, takes damage (DC 10 or half damage, whichever higher Con save), incapacitated, killed, or DM-determined distraction
- Spells like *counterspell* and *dispel magic* can end concentration spells

## Downtime Activities

### Between Quests (1-7 days)
- **Training:** Learn tool, language, or skill (250 days total, 1 gp/day minimum)
- **Crafting:** Create magic items or equipment (progress varies by rarity)

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

- **Research:** Learn about Blackwood history, Worldrend mechanics, Lord Shadows (100 gp per week, INT check)
- **Carousing:** Make contacts in settlements (25 gp per week, potential complications)
- **Crime:** Risky income (25-50 gp per week, risk of arrest/combat)
- **Work:** Safe income (1-5 gp per day for skilled labor)
- **Rally Support:** Gain allies for final battle (Persuasion checks, various costs)

### Between Acts (Weeks-Months)
- Ally relationships deepen (potential romances, deep friendships)
- Research House Blackwood extensively
- Build political connections
- Establish safe houses and supply caches
- Prepare for final confrontation (gather intelligence, study enemy)
- Train NPCs or militia for final battle

### Special Downtime - Truth Investigation
- **Interviewing Witnesses:** Find elderly people who remember the Blackwood trial (History/Investigation)
- **Archive Diving:** Research old records (Investigation/Arcana)
- **Building Public Support:** Prepare public for truth revelation (Persuasion/Performance)
- **Counter-Propaganda:** Fight kingdom lies about House Blackwood (Deception/Persuasion)

## NPC Motivations & Secrets

### Act I NPCs

**Elder Thom Oakheart** ::
- Motivation: Protect village, find truth about nephew Merrin's disappearance
- Secret: Blames himself for not taking Marcus's concerns seriously
- Will Help: Anyone investigating Unbound or stopping cult
- Won't Help: Those who endanger innocent villagers

**Garrett the Mason** ::
- Motivation: Was seeking purpose, fell for Unbound recruitment
- Secret: Doesn't fully believe in Lord Shadows' plan, joined out of desperation
- Will Help: If shown mercy, provides crucial intelligence
- Won't Help: If executed or permanently imprisoned without trial
\column
**Captain Lyra Swiftwind** ::
- Motivation: Maintain law and order, protect citizens
- Secret: Suspects kingdom nobles are corrupt, loses sleep over it
- Will Help: Lawful parties fighting clear threats
- Won't Help: Criminals or those who threaten stability

### Act II NPCs

**Professor Miranda Questseeker** ::
- Motivation: Uncover historical truth, academic integrity
- Secret: Her research already suggested Blackwoods were innocent
- Will Help: Anyone seeking truth about history
- Won't Help: Those who want to bury the truth

**Kael Dragonsbane** ::
- Motivation: Protect people from monsters (including dragons)
- Secret: Respects dragons as worthy opponents, not evil
- Will Help: In hunting/tracking, fighting monsters
- Won't Help: Senseless slaughter of creatures

**Captain Thalia Lightbringer** ::
- Motivation: Uphold justice, protect innocent
- Secret: Struggles with orders that conflict with conscience
- Will Help: Truly heroic causes
- Won't Help: Unjust causes, even if legal

**Lord Shadows (Early Encounters)** ::
- Motivation: Vindicate House Blackwood, punish conspirators
- Secret: Not actually evil, just deeply wounded and angry
- Will Help: Those who acknowledge Blackwood innocence
- Won't Help: Those who deny truth or defend conspirators

### Act III NPCs

**Lord Shadows (Final Form)** ::
- Motivation: Complete his family's vindication, reshape unjust world
- Secret: Still has capacity for redemption if shown genuine justice
- Will Stop: If heroes can prove justice without catastrophe is possible
- Won't Stop: If heroes defend conspirators or deny Blackwood innocence

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

**High Mage Arcturus** ::
- Motivation: Mentor heroes, ensure world survives
- Secret: Knows more about First Worldrend than he admits
- Will Sacrifice: His life to save heroes or world
- Won't Sacrifice: The truth or his principles

**Old One-Eye** ::
- Motivation: Believes in heroism, wants to die meaningfully
- Secret: Tired of living, sees this as his last great purpose
- Will Sacrifice: Himself in final battle to give heroes advantage
- Won't Betray: Those he deems worthy heroes

## Moral Dilemma Examples

### Quest 1.2 Dilemma: Garrett's Fate
**Situation:** Captured cultist, provides vital intelligence but committed crimes ::
**Choice 1:** Execute immediately - Justice for victims, lose intelligence source ::
**Choice 2:** Spare and release - Mercy, possible redemption, he may return to cult ::
**Choice 3:** Imprison and question - Information gathering, but delays justice ::
**DM Tip:** No perfect answer. Sparing him creates ally later, executing loses opportunities. ::

### Quest 2.1 Dilemma: Truth Revelation Timing
**Situation:** Have proof of Blackwood innocence, but revelation could cause chaos ::
**Choice 1:** Reveal immediately - Truth and justice, but kingdoms destabilize ::
**Choice 2:** Suppress indefinitely - Stability, but perpetuate injustice ::
**Choice 3:** Strategic revelation - Balance, but morally compromised position ::
**DM Tip:** Players should feel weight of "when to reveal truth" not "whether to reveal." ::

### Quest 2.4 Dilemma: Lord Shadows' Offer
**Situation:** Lord Shadows offers alliance - "Help me get justice, then we stop Worldrend together" ::
**Choice 1:** Accept alliance - Gray path, possible best ending, morally complex ::
**Choice 2:** Refuse and fight - Traditional heroic path, but truth may stay buried ::
**Choice 3:** Fake alliance, betray later - Tactical, but dishonorable ::
**DM Tip:** This should be agonizing choice. Lord Shadows is NOT lying about wanting justice. ::


### Quest 3.2 Dilemma: Conspiracy Exposure Scope
**Situation:** Can expose some conspirators or all, but full exposure collapses kingdoms ::
**Choice 1:** Full exposure - Maximum justice, kingdoms may fall into civil war ::
**Choice 2:** Partial exposure - Balance, but guilty nobles may escape ::
**Choice 3:** Minimal exposure - Stability, but injustice largely unpunished ::
**DM Tip:** Consequences should match choice scope. More justice = more chaos. ::

### Quest 3.5 Dilemma: Final Choice with Lord Shadows
**Situation:** Can defeat Lord Shadows, redeem him, or join him ::
**Choice 1:** Pure defeat - Traditional victory, but cover-up may continue ::
**Choice 2:** Redemption path - Best ending, requires proving justice is possible ::
**Choice 3:** Partial success - Allow some vindication, compromise solution ::
**Choice 4:** Join Lord Shadows - Dark ending, radical change to world ::
**DM Tip:** Redemption should be HARD but achievable. Requires earlier prep work. ::

## Session Zero Guidance

### Set Expectations
- This is a HEROIC campaign with MORAL COMPLEXITY
- Players should create genuinely heroic characters
- The villain has legitimate grievances (not pure evil)
- No guaranteed happy ending - choices have consequences
- Themes: justice, truth, vengeance, redemption
- Historical injustice and how to address it

### Establish Safety Tools
- X-Card: Any player can stop scene, no explanation required
- Lines & Veils: Establish topics to avoid or de-emphasize
- Check-ins: Pause regularly if heavy themes emerge
- Topic warnings: Betrayal, historical injustice, tragic villains

### Character Creation Guidelines
- Heroic motivations (not mercenary or amoral)
- Willing to investigate and pursue justice
- Open to moral complexity (not black-and-white thinkers)

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

- Backstory connections to Silverpine or Thaldros welcome
- Consider: Why would your character care about historical injustice?

### Party Cohesion
- Establish shared values (justice, truth, protection of innocent)
- Define why characters trust each other
- Agree on approach to moral dilemmas (discuss openly in-game)
- Accept that party may disagree on major decisions
- Establish: "We're heroes, even when it's complicated"

### Key Questions for Players
1. Is your character more justice-focused or stability-focused?
2. How does your character feel about historical wrongs?
3. Would your character join a villain with just cause?
4. What line won't your character cross, even for good reasons?

## Alternate Endings Overview

### Ending 1: The Pure Victory
**Requirements:** Defeat Lord Shadows without alliance, prevent Second Worldrend ::
**Outcome:** World saved, but truth about Blackwoods may remain buried ::
**Epilogue:** Traditional victory, heroes celebrated, status quo maintained ::
**Player Reward:** Gold, magic items, hero status, but moral ambiguity remains ::

### Ending 2: The Redemption
**Requirements:** Redeem Lord Shadows, expose conspiracy, prevent Second Worldrend ::
**Outcome:** Best possible ending - truth revealed, justice served, no catastrophe ::
**Epilogue:** Blackwood name cleared, political reforms, age of truth begins ::
**Player Reward:** Maximum rewards, legendary status, fundamental world improvement ::
**Note:** This is the hardest ending to achieve, requires perfect execution throughout campaign ::

### Ending 3: The Compromise
**Requirements:** Partial alliance with Lord Shadows, selective conspiracy exposure ::
**Outcome:** Second Worldrend prevented, some truth revealed, some justice served ::
**Epilogue:** Mixed outcome - stability maintained but incomplete justice ::
**Player Reward:** Good rewards, but sense of incompleteness, world improves moderately ::

### Ending 4: The Partial Success
**Requirements:** Stop Second Worldrend but Lord Shadows escapes or dies unredeem ::
**Outcome:** World saved but at great cost, truth may die with Lord Shadows ::
**Epilogue:** Pyrrhic victory, reforms minor, heroes haunted by moral questions ::
**Player Reward:** Standard rewards, but bittersweet victory ::

### Ending 5: The Tragedy
**Requirements:** Fail to stop Second Worldrend ::
**Outcome:** Second Worldrend occurs, continents begin separating again, mass casualties ::
**Epilogue:** World enters new dark age, civilizations collapse, heroes blamed or celebrated depending on why they failed ::
**Player Reward:** Survival itself, artifacts of old world, responsibility to rebuild ::
**Note:** Only occurs if players truly fail or intentionally join Lord Shadows ::

### Ending 6: The Dark Path
**Requirements:** Actively assist Lord Shadows in Second Worldrend ::
**Outcome:** World fundamentally reshaped, kingdoms destroyed, Lord Shadows' vision achieved ::
**Epilogue:** New world order, heroes become legends (heroes or villains depending on perspective) ::
**Player Reward:** Dark power, position in new order, dramatic world change ::
**Note:** Only if players actively choose this path ::

## Adapting for Your Table

### If Players Are More Traditionally Heroic
- Emphasize Lord Shadows' villainous actions more than motivations
- Make Unbound more threatening and less sympathetic
- Provide clear "good vs evil" framing while maintaining depth
- Redemption ending still available but less emphasized
- Focus on "stopping catastrophe" over "understanding why"

### If Players Are More Morally Flexible
- Emphasize Lord Shadows' legitimate grievances
- Show victims of original conspiracy more prominently

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

- Make kingdom authorities more obstructively corrupt
- Present alliance option earlier and more clearly
- Redemption path should be central storyline

### If Players Are Investigation-Focused
- Add more historical documents and archaeological sites
- Expand archive sequences with complex puzzles
- Provide more NPCs with historical knowledge
- Make truth-seeking rewarding mechanically (XP, magic items)
- Create detailed conspiracy web to unravel

### If Players Are Combat-Focused
- More Unbound encounters throughout Acts I-II
- Expand fortress/dungeon assault sequences
- Add more arena/tournament opportunities
- Create side quests with pure combat focus
- Still maintain story beats but accelerate between fights

### If Campaign Going Off Rails
- Remember: Lord Shadows is monitoring heroes (can adapt plans)
- Allies can bring party back to main storyline
- Prophecy visions can redirect if needed
- World-Splitter assembly creates urgency (ticking clock)
- Worst case: Time skip to next major plot point

## Memorable Moments to Create

### Act I Highlights
- First seeing Silverpine (a living forest-city, cozy but anxious)
- Elder Thom's grief over nephew Merrin
\column
- Discovering black raven tokens (ominous clue)
- First encounter with shadow creatures (supernatural horror)
- Garrett's testimony (moral complexity introduced)
- Journey through wilderness (adventure bonding)
- Raven's Keep fortress assault (epic dungeon crawl)
- Finding the Shadow Shard (major artifact discovery)
- Realizing scale of Unbound operation

### Act II Highlights
- Black Archive infiltration (heist/stealth sequence)
- Discovering historical proof (truth revelation moment)
- Meeting powerful allies (assembling the team)
- Dragon's lair exploration (classic TTRPG moment)
- First true meeting with Lord Shadows (villain reveal)
- Lord Shadows explaining his motivation (sympathetic villain)
- The Flame Heart's recovery (a step toward the World-Splitter)
- Alliance offer (campaign-defining choice)

### Act III Highlights
- Underground pursuit (desperate chase)
- Deepwater Manor politics (intrigue and assassination)
- Uniting kingdoms (diplomatic triumph)
- Reality rifts appearing (world breaking down)
- Old One-Eye's sacrifice (variant only) (if applicable - emotional)
- Final confrontation with Lord Shadows (epic three-phase battle)
- Redemption scene (if achieved - powerful catharsis)
- Epilogue - showing new world shaped by choices

### Emotional Beat Goals
- Make players care about Elder Thom's nephew
- Make players angry about Blackwood injustice
- Make players conflicted about stopping Lord Shadows
- Make players feel weight of their choices
- Make players proud of heroic redemption (if achieved)
- Make players mourn fallen allies (if any die)

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

## Player Handout: Silverpine Rumors

![parchment](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/decorative/tirvandor-decorative-quote-box.png){position:absolute,top:100px,left:-100px,height:800px,width:1100px}

*Give this to players during Quest 1.1*
{{padding-top:250px}}
{{wide
##### "Five people vanished in two weeks. No bodies, no blood. Just... gone."
:
##### "Young Bran was the best hunter in Silverpine. If something got him, it's dangerous."
:
##### "I saw hooded figures near the old Thornwood shrine. Haven't seen anyone go there in decades."
:
##### "They say cult symbols have been appearing on doors. Black ravens. Bad omen."
:
##### "Garrett the mason has been asking strange questions about old ruins."
:
##### "Elder Thom's nephew Merrin was the first to disappear. Left a note about a 'meeting.'"
:
##### "Strange chanting in the forest on moonless nights. Makes your blood run cold."
:
##### "The Unbound? Heard whispers. Secret society. Promise truth and justice to those who join."
:
##### "Whatever's happening, the City Watch captain seems nervous. She knows more than she's saying."
:
##### "They're targeting the desperate - people who've lost hope, who want change."
}}

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

## Player Handout: House Blackwood Historical Summary

*Give this to players after Quest 2.1*

**House Blackwood - Historical Record** ::

**Official History (Kingdom Version):** ::
- Ancient noble house, served the kingdom for five hundred years
- Over a century and a half ago: Accused of conspiracy to trigger Second Worldrend
- Evidence: Found with World-Splitter components
- Trial: Convicted of high treason
- Punishment: Entire house executed, lands seized, name cursed
- Conclusion: Traitors who sought world destruction

**Newly Discovered Truth (Black Archive Documents):** ::
- House Blackwood was investigating corruption in noble houses
- They discovered conspiracy to hide First Worldrend's true cause
- World-Splitter components were planted as evidence
- Trial was rigged - key witnesses intimidated or killed
- Real conspirators: Coalition of noble houses covering up their ancestors' crimes
- House Blackwood was scapegoated to protect the guilty
- Only one known survivor: Young Corvus Blackwood, now Lord Shadows (the Crown believes they eliminated everyone else; they were wrong)

**Implications:** ::
- Current kingdom leadership built on lie
- Unbound leader has legitimate grievance
- Stopping Second Worldrend may perpetuate injustice
- Heroes must choose between stability and truth
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

## Campaign-Specific Dashboard

### World-Splitter Status

**Components:** ::
- **Shadow Shard (First):** <span class="cb"></span>Party Has  <span class="cb"></span>Enemy Has  <span class="cb"></span>Unknown Location
- **Flame Heart (Second):** <span class="cb"></span>Party Has  <span class="cb"></span>Enemy Has  <span class="cb"></span>Unknown Location
- **Void Fragment (Third):** <span class="cb"></span>Party Has  <span class="cb"></span>Enemy Has  <span class="cb"></span>Unknown Location
- **Stone Crown (Fourth):** <span class="cb"></span>Party Has  <span class="cb"></span>Enemy Has  <span class="cb"></span>Unknown Location
- **Storm Eye (Fifth):** <span class="cb"></span>Party Has  <span class="cb"></span>Enemy Has  <span class="cb"></span>Unknown Location

**Activation Progress:** ____% 

**WARNING:** At 100%, Lord Shadows triggers Second Worldrend!

**Time Until Activation:** _______ sessions (estimated)

### Lord Shadows (Corvus Blackwood) Tracker

- **Current Location:** ______________________
- **Status:** <span class="cb"></span>Active  <span class="cb"></span>In Hiding
- **Minions Defeated:** ___/___
- **Power Level:** ____%
- **Party Knows True Identity:** <span class="cb"></span>Yes  <span class="cb"></span>No
- **Knows Party's Goal:** <span class="cb"></span>Yes  <span class="cb"></span>No
- **Sympathy Level:** <span class="cb"></span>Villain  <span class="cb"></span>Anti-Hero  <span class="cb"></span>Tragic Figure  <span class="cb"></span>Justified

*(Track how players view him - affects final confrontation!)*

### Prophecy Fragments

- **Fragment 1:** <span class="cb"></span>Found  <span class="cb"></span>Decoded  <span class="cb"></span>Understood | Location: ________________
- **Fragment 2:** <span class="cb"></span>Found  <span class="cb"></span>Decoded  <span class="cb"></span>Understood | Location: ________________
- **Fragment 3:** <span class="cb"></span>Found  <span class="cb"></span>Decoded  <span class="cb"></span>Understood | Location: ________________

**Full Prophecy Meaning:** <span class="cb"></span>Unknown  <span class="cb"></span>Partially Known  <span class="cb"></span>Fully Understood

### Noble House Alliances

| House | Status | Influence |
|-------|--------|-----------|
| House Goldshore | <span class="cb"></span>Allied <span class="cb"></span>Neutral <span class="cb"></span>Enemy | ___/10 |
| House Thandris | <span class="cb"></span>Allied <span class="cb"></span>Neutral <span class="cb"></span>Enemy | ___/10 |
| House Blackwood | <span class="cb"></span>Allied <span class="cb"></span>Neutral <span class="cb"></span>Enemy | ___/10 |
| House Ironforge | <span class="cb"></span>Allied <span class="cb"></span>Neutral <span class="cb"></span>Enemy | ___/10 |
| House Silverleaf | <span class="cb"></span>Allied <span class="cb"></span>Neutral <span class="cb"></span>Enemy | ___/10 |

**Political Balance:** <span class="cb"></span>Thaldros <span class="cb"></span>Aethoria <span class="cb"></span>Balanced <span class="cb"></span>Chaos

\column

### The Worldrend Investigation

**Clues About Original Worldrend:** ___/15

- <span class="cb"></span>It was not natural
- <span class="cb"></span>Weapon of mass destruction existed
- <span class="cb"></span>Cover-up by current rulers
- <span class="cb"></span>Could happen again
- <span class="cb"></span>Gods were involved in First Worldrend
- <span class="cb"></span>World is still breaking
- <span class="cb"></span>Bloodlines matter
- <span class="cb"></span>Choice: Save world or get justice?
- <span class="cb"></span>Royal family knows truth
- <span class="cb"></span>Blackwoods were framed
- <span class="cb"></span>Someone activated it deliberately twelve centuries ago
- <span class="cb"></span>Other continents may exist
- <span class="cb"></span>Can be prevented this time
- <span class="cb"></span>True villains still alive (or descendants)
- <span class="cb"></span>Prophecy is accurate

**Party's Current Theory:** ____________________________________________

### Endgame Choice Tracker

**Party Leaning Towards:** ::

- <span class="cb"></span>Stop Lord Shadows at all costs (Traditional hero ending)
- <span class="cb"></span>Help Lord Shadows get justice, then stop Worldrend (Gray ending)
- <span class="cb"></span>Let him succeed - world deserves to burn (Dark ending)
- <span class="cb"></span>Find third option - save both Corvus and the world (Best ending)

**Required for Best Ending:** ::

- <span class="cb"></span>Prove Blackwood innocence
- <span class="cb"></span>Earn Corvus's trust
- <span class="cb"></span>Unite all noble houses
- <span class="cb"></span>Expose true villains/conspirators
- <span class="cb"></span>Find way to disable World-Splitter without killing Corvus
- <span class="cb"></span>All party members and key allies survive

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

{{wide
### Ally Status

| Ally Name | Status | Location | Current Task |
|-----------|--------|----------|--------------|
| High Mage Arcturus | <span class="cb"></span>Alive <span class="cb"></span>Injured <span class="cb"></span>Dead | _____________ | _____________ |
| Miranda Questseeker | <span class="cb"></span>Recruited <span class="cb"></span>Available <span class="cb"></span>Unavailable | _____________ | _____________ |
| Kael Dragonsbane | <span class="cb"></span>Recruited <span class="cb"></span>Available <span class="cb"></span>Unavailable | _____________ | _____________ |
| Thalia Lightbringer | <span class="cb"></span>Recruited <span class="cb"></span>Available <span class="cb"></span>Unavailable | _____________ | _____________ |
| Old One-Eye (Dragon) | <span class="cb"></span>Allied <span class="cb"></span>Neutral <span class="cb"></span>Hostile | _____________ | _____________ |
| Sage Cornelius | <span class="cb"></span>Recruited <span class="cb"></span>Available <span class="cb"></span>Unavailable | _____________ | _____________ |
| Archdruid Silvaris Oakenheart | <span class="cb"></span>Recruited <span class="cb"></span>Available <span class="cb"></span>Unavailable | _____________ | _____________ |
}}

### Truth Revelation Status

**Public Knowledge:** ::
- <span class="cb"></span>Blackwood conspiracy is public knowledge
- <span class="cb"></span>Some nobles exposed as conspirators
- <span class="cb"></span>Historical documents released publicly
- <span class="cb"></span>Kingdoms acknowledging injustice
- <span class="cb"></span>Reforms enacted

**Secret Knowledge (Party Knows):** ::
- <span class="cb"></span>Full list of conspirator families
- <span class="cb"></span>Mechanism of First Worldrend
- <span class="cb"></span>Location of the Shadow Shard vault beneath Raven's Keep
- <span class="cb"></span>Lord Shadows' true identity
- <span class="cb"></span>How to stop Second Worldrend without killing

### Session Tracker

**Current Session:** _____  
**Current Quest:** _____  
**Party Level:** _____

**Last Session Cliffhanger:** _________________________________

**Next Session Prep:** ::
- <span class="cb"></span>Prepare NPC voices/personalities
- <span class="cb"></span>Print handouts (if any)
- <span class="cb"></span>Set up battle maps
- <span class="cb"></span>Review stat blocks
- <span class="cb"></span>Plan consequences of last session's choices

---

**Remember: The goal is not to "win" - it's to make choices that define the kind of hero your party wants to be!**

{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

# Appendix E: Player Handouts
:
This section contains printable handouts to enhance immersion. Each handout includes:
- **Ready-to-print version** with proper formatting
- **DM notes** on when and how to use it
- **Space for artwork**, if you want to illustrate it

---

## The Black Raven Token

*Give to players when they find cult symbols (Quest 1.1)*

{{note
**PHYSICAL PROP SUGGESTION:** Print on cardstock, cut into a circle (2" diameter), and paint/color black. Or use a black poker chip with a raven drawn in silver.
}}

<div class="col-img">![Black Raven Token](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/handouts/tirvandor-so-raven-token.png){width:100%,center}</div>

{{description,note
*A cold metal disc, barely larger than a coin. One side bears the image of a raven in flight, wings spread wide, rendered in tarnished silver against black iron. The other side is smooth except for three words etched in an ancient script:*

**"TRUTH UNBINDS ALL"**

*The metal seems to drink in light, and holding it too long makes your fingers feel numb.*
}}

**DM Note:** This is the Unbound's recognition symbol. Members carry these to identify each other. Finding one on a cultist or at a crime scene confirms Unbound involvement.

\column

## Silverpine Rumors

*Give to players during Quest 1.1 investigation*

{{note
**USAGE:** Cut into strips and hand out one rumor at a time as players talk to villagers, or give the full sheet after thorough investigation.
}}

{{description,note
### What the Locals Are Saying

**At the Broken Wheel Inn:**
*"Five people, gone in two weeks. No bodies, no blood. Just... gone. Young Bran was the last, finest hunter in Silverpine. If something got HIM, gods help us all."*

**From the Blacksmith:**
*"Hooded figures near the old Thornwood shrine. Haven't seen anyone go there in decades. Whatever they're doing, it ain't prayers to the Seven."*

**Whispered at the Market:**
*"Black raven symbols appearing on doors. Folk who find 'em on their homes? They're next to vanish. Bad omen. Real bad."*

**From a Nervous Merchant:**
*"The Unbound, they call themselves. Secret society. Promise truth and justice to those who join. Prey on the desperate, people who've lost everything."*

**Overheard at the Guard Post:**
*"Captain Swiftwind knows more than she's saying. Seen her burning letters late at night. Whatever's coming, she's scared of it."*

**From Elder Thom:**
*"My nephew Merrin was the first taken. Left a note about a 'meeting that would change everything.' That was three weeks ago. I just want him back."*
}}

**DM Note:** These rumors point toward the Thornwood Shrine (Encounter 1.1B), Garrett Stone as a potential informant, and hint at the Unbound's recruitment tactics.


{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

# Threatening Letter to Merchants
{{wide
*Found during Quest 1.2 or given by intimidated shopkeepers*
}}

![Threatening Letter](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/handouts/tirvandor-so-raven-letter.png){position:absolute,right:0px,width:60%}
<div style="width:85%">

{{description,note
*The letter is written on rough paper in harsh, angular handwriting. A black raven symbol is stamped at the bottom in what might be dried blood.*

:

*To the merchant of this establishment,*

*The kingdoms have failed you. Your taxes feed corrupt nobles while your children go hungry. Your labor enriches those who despise you. You know this. We know this.*

*The Unbound offer you a choice.*

*Leave 200 gold pieces at the old mill by Thornwood Creek. Midnight. Three days hence. In exchange, your business will be protected when the reckoning comes. Your family will be spared. Your name will be remembered among those who chose wisely.*

*Refuse, and you choose the side of tyrants. When the truth is unbound, so too shall be our judgment.*

*We are watching.*

*We are everywhere.*

*We are THE UNBOUND.*

:

*, By order of Lord Shadows*
}}



**DM Note:** This establishes the Unbound's methods: part extortion, part recruitment. The gold funds their operations; the fear spreads their influence.

</div>

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

![Royal Decree](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/handouts/tirvandor-so-royal-decree.png){position:absolute,top:100px,right:-20px,width:58%}

# Royal Decree, Destruction of House Blackwood

<div style="width:90%">

*Found in Black Archive (Quest 2.1) or royal libraries*

{{description,note

*A formal document bearing the royal seal of Thaldros: a mountain crowned with an iron circlet, pressed into black and red wax, now cracked with age. The parchment is thick, official, preserved behind glass for over a century and a half.*

:

### BY ROYAL DECREE OF THE CROWN OF THALDROS
#### In the 1092nd Year of Common Reckoning

:

**WHEREAS** House Blackwood has been found guilty of HIGH TREASON against the Crown and peoples of Thaldros;

**WHEREAS** evidence proves beyond doubt their conspiracy to trigger a SECOND WORLDREND through forbidden artifacts;

**WHEREAS** their actions threatened the very existence of our realm and all who dwell within;

**BE IT THEREFORE DECREED:**

**I.** All lands, holdings, and properties of House Blackwood are hereby SEIZED by the Crown.

**II.** All titles, honors, and noble privileges are hereby REVOKED in perpetuity.

**III.** All members of House Blackwood, by blood or marriage, are sentenced to DEATH for their crimes.

**IV.** The name "Blackwood" is hereby FORBIDDEN. Speaking it in defense of traitors is itself treason.

**V.** Any who shelter, aid, or show sympathy to Blackwood survivors shall share their fate.

*Let this decree stand as warning to all who would threaten our realm.*

:

*Signed and sealed this day, by the hand of the Crown,*
***THE ROYAL CHANCELLOR OF THALDROS***
*By the authority of the Iron Throne*
}}



**DM Note:** This is the "official" history, and it is the *first* lie, not the second. The 1089 rebellion was manufactured so the Crown could seize the Shadow Shard, and the evidence behind this decree was planted. The Second Purge of 1204, the one that killed Corvus's parents, was a separate crime a hundred and twelve years later, covering for Prince Aldric. Players who have learned the truth know both.

</div>

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

![Corvus Letter](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/handouts/tirvandor-so-corvus-letter.png){position:absolute,top:150px,right:-25px,width:70%}

# Corvus Blackwood's Letter (Before He Became Lord Shadows)
:
*Found in Corvus's personal effects or given by sympathetic NPC (Quest 2.4)*

<div style="width:70%">

{{description,note
*The letter is old, the paper soft with handling, but carefully preserved. The handwriting starts neat and controlled but becomes increasingly desperate toward the end. Water stains blur some words. Tears, perhaps.*

:

*My Dearest Brother Marcus,*

*If you're reading this, I am either dead or have become something you would not recognize. Either way, I am sorry.*

*I was twelve years old when they came for us. I remember Father's face when he realized there would be no trial, no justice, only fire and swords. I remember the old cook shoving me into the wine cellar, screaming at me to run. I remember hiding in the cold and the dark while our home burned.*

*I remember their screams.*

*For forty-three years, I have carried those screams. I have tried to forget. Tried to build a new life. Tried to believe that justice exists somewhere in this world.*

*It doesn't.*

*The kingdoms murdered our family to hide their own sins. They branded us traitors to protect the real traitors. And they sleep peacefully in their palaces while I wake every night to the smell of smoke and the sound of Mother calling my name.*

*I cannot let this stand, Marcus. I will not.*

*I have found others: others wronged by the same corruption that destroyed us. Together, we will force the truth into the light. The kingdoms will confess their crimes, or I will tear them down stone by stone.*

*I know you would tell me that vengeance isn't justice. That Father would want me to find peace. But peace is a luxury for those who haven't watched everything they love burn.*

*If I become a monster, know that monsters are made, not born. And know that I loved you until the very end.*

*Your brother, now and always,*
***Corvus***
}}

**DM Note:** This humanizes Lord Shadows. He's not evil. He's broken. Players who read this should feel conflicted about stopping him.

</div>

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

# Prophecy Fragment
{{wide
*Found in Thornwood Shrine (Encounter 1.1B) or ancient temple*
}}
![Prophecy Fragment](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/handouts/tirvandor-so-codex-fragment.png){position:absolute,top:60px,right:-25px,width:67%}

<div style="width:75%">

{{description,note
*A fragment of ancient scroll, edges burned and crumbling. The text is in Old Common, barely legible, written in faded ink that might once have been red.*

:

### From the Codex of Endings

*...when shadows wear the face of justice...*
*...and vengeance claims the name of truth...*
*...five fragments sundered shall seek reunion...*
*...the wound that broke the world shall bleed again...*

:

*...the last of the fallen house shall rise...*
*...bearing grief older than kingdoms...*
*...and the choice shall fall to strangers...*
*...to heal the wound or let it consume all...*

:

*...for the Splitter of Worlds knows no master...*
*...only vessels for its hunger...*
*...and in the moment of reunion...*
*...even gods shall hold their breath...*

:

*[The remainder is too damaged to read]*
}}

**DM Note:** This prophecy foreshadows the entire campaign. 
:
"Shadows wearing justice" = Lord Shadows. 
:
"Five fragments" = World-Splitter Components. 
:
"Last of fallen house" = Corvus, or, as the World Guide reads it, his hidden brother Marcus, the Lost Heir. Leave it ambiguous until Act III. 
:
"Choice falls to strangers" = the party.

</div>

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

![World-Splitter Components](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/items/tirvandor-item-world-splitter.jpg){position:absolute,top:160px,right:2px,width:65%}

# World-Splitter Component Illustration
{{wide
*Reference for players after learning about the Components (Quest 2.1)*
}}

<div style="width:65%">

{{description,note
### The Five Components of the World-Splitter

*Primordial artifacts, older than gods, forged to reshape reality itself. Separated after the First Worldrend to prevent their reunion.*

:

**THE SHADOW SHARD** *(First Component)*
Guardian: House Blackwood
Domain: Darkness, Command, Dominion over Shadows
*A fragment of crystallized void, drinking all light that touches it.*

:

**THE FLAME HEART** *(Second Component)*
Guardian: Goldshore Keepers
Domain: Fire, Awakening, Command over Dragons
*A pulsing ember that never dies, warm as a heartbeat.*

:

**THE VOID FRAGMENT** *(Third Component)*
Guardian: House Deepwater
Domain: The Void Between Things (depths, distance, the thin places in reality)
*Liquid darkness in solid form, cold as ocean trenches.*

:

**THE STONE CROWN** *(Fourth Component)*
Guardian: Crown of Thaldros
Domain: Earth, Dominion, Authority over Kingdoms
*A circlet of primordial stone, heavier than mountains.*

:

**THE STORM EYE** *(Fifth Component)*
Guardian: Aethorian Harmony
Domain: Sky, Destruction, Fury of the Elements
*A sphere of captured lightning, crackling with contained apocalypse.*

:

**WARNING:** *Reuniting all five Components allows activation of the World-Splitter. The resulting cataclysm, the Second Worldrend, would reshape continents and end civilizations.*
}}

</div>

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

# House Blackwood Historical Summary

{{wide
*Give to players after Quest 2.1 (Black Archive revelation)*
}}

{{description,note,wide

### House Blackwood, The Truth Revealed

::

**OFFICIAL HISTORY (Kingdom Version):**
- Ancient noble house, served Thaldros for five hundred years
- Year 1089 CR: Accused of conspiracy to trigger Second Worldrend
- Evidence: Found possessing World-Splitter Components
- Trial: Convicted of high treason by royal tribunal
- Sentence: Entire house executed, lands seized, name forbidden
- Conclusion: Traitors who sought world destruction for power

::

**THE ACTUAL TRUTH (Black Archive Documents):**

*The fall, 1089 to 1092 CR:*
- House Blackwood were *guardians*, not thieves, sworn to protect the Shadow Shard
- The Crown wanted the Shard and could not lawfully take it from its guardians
- The "evidence" was planted; the trial was theater
- Raven's Keep fell in 1092 and the house was declared extinct

*The Second Purge, 1204 CR, forty-three years ago:*
- Prince Aldric (King Aldric III's eldest son) discovered the Goldshore Keeper vaults
- Prince Aldric murdered the Keepers to steal the Flame Heart
- King Aldric III scapegoated the hidden Blackwood survivors to cover his son's crimes
- The Crown believes it killed everyone that night. It was wrong: two boys escaped, Corvus Blackwood, now Lord Shadows, and his infant brother

::

**WHAT THIS MEANS:**
- The Unbound leader has a *legitimate grievance*
- The current kingdom is built on murder and lies
- Stopping the Second Worldrend may perpetuate injustice
- King Aldric IV is ignorant: his father kept the secret
- There are no clean choices, only difficult ones
::

}}
{{wide
**DM Note:** This is THE major revelation. Players now understand why Lord Shadows does what he does, and why stopping him isn't simple heroism.
}}

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

# Wanted Poster. Lord Shadows
:
*Found in any major town or city*

![Wanted Poster](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/handouts/tirvandor-so-wanted-poster-lord-shadows.png){position:absolute,top:125px,right:-25px,width:70%}

<div style="width:75%">

{{description,note

# WANTED
## BY ORDER OF THE CROWN

:

### "LORD SHADOWS"
#### Leader of the Terrorist Faction "THE UNBOUND"

:

**CRIMES:**
- High Treason against the Crown
- Murder of Royal Soldiers and Officials
- Conspiracy to Trigger Second Worldrend
- Theft of Crown Artifacts
- Sedition and Incitement of Rebellion

:

**DESCRIPTION:**
- Human male, approximately 50-60 years of age
- Always wears black mask concealing face
- Burn scars reported on face and hands
- Commands shadow magic of unknown origin
- Extremely dangerous, DO NOT APPROACH ALONE

:

**REWARD:**
## 10,000 GOLD PIECES
*For information leading to capture*

## 25,000 GOLD PIECES
*For delivery of Lord Shadows, alive*

:

*Report all information to your nearest Guard Captain*
*The Crown protects those who serve justice*
}}

**DM Note:** The irony is thick, the Crown calls him a terrorist while covering up the terrorism committed against his family. Players who know the truth will read this very differently.

</div>

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

![Undercity Map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/handouts/tirvandor-so-undercity-map.png){position:absolute,top:50px,right:-30px,width:66%}

# Arcturus's Map of the Undercity
{{wide
*Given by High Mage Arcturus (Quest 2.1)*
}}
<div style="width:75%">

{{note
**PHYSICAL PROP SUGGESTION:** Hand-draw this on parchment paper, tea-stain it, and mark the dragon's lair with a red X. Add cryptic warnings in margins.
}}


{{description,note
*A map drawn in ghostly silver ink that glows faintly in darkness. The lines are precise but ancient. Drawn from memory centuries old.*

:

### THE UNDERCITY BENEATH KAER THANDROS
*"Older than the palace above. Older than the kingdom. Walk carefully."*

:

**MARKED LOCATIONS:**

**[A] Palace Cellars**: *Modern. Guards patrol. Avoid.*

**[B] The Sunken Temple**, *Pre-Worldrend. Collapsed. Impassable.*

**[C] The Primordial Passage**: *Safe route. Watch for cave-ins.*

**[D] The Keeper Vaults**, *Goldshore guardians died here. Ghosts remain.*

**[E] The Dragon's Maw**, *HERE SLEEPS INFERNALIX. DO NOT WAKE.*

**[F] The Component Chamber**, *Your objective. Behind the dragon.*

:

*Margin note in shaky script:*
*"The dragon has slept for decades. One wrong step, one loud noise, one flash of light, and it wakes. You cannot fight it. You can only die."*
}}

**DM Note:** This map guides players through the Quest 2.3 dungeon. The warnings about the dragon should create genuine tension.

</div>

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

## Letter of Introduction to Professor Miranda

*Given by Arcturus (Quest 2.1)*

{{description,note
*A letter written in silver ink that shimmers like moonlight. The seal is the symbol of the Order of the Unveiled Truth, an open book beneath a crescent moon.*

:

*Dear Miranda,*

*If you're reading this, my gamble has paid off and the heroes I've chosen haven't gotten themselves killed yet. Small victories.*

*These individuals carry knowledge of the World-Splitter Components and the conspiracy that ended House Blackwood. They need your expertise in Primordial artifacts and your discretion in matters the Crown would prefer stay buried.*

*Yes, I know you're technically supposed to report any mention of forbidden artifacts to the university authorities. I also know you haven't reported anything to anyone in fifteen years because, and I quote, "bureaucrats wouldn't know historical significance if it bit them."*

*Help them. The fate of continents may depend on it. No pressure.*

*Try not to get too excited. I know how you get.*

*Eternally (literally),*
***Arcturus***
*High Mage, Order of the Unveiled Truth*
*Currently: Dead but opinionated*

:

*P.S.. They may mention a dragon. Try to contain yourself.*
}}

**DM Note:** This introduces Professor Miranda's personality before they meet her: brilliant, irreverent, and dangerously curious.

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

![Unbound Manifesto](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/handouts/tirvandor-so-unbound-manifesto.png){position:absolute,right:-30px,width:70%}

# The Unbound Manifesto

{{wide
*Found on captured cultists or in Unbound hideouts*
}}

<div style="width:70%">

{{description,note
*A pamphlet, mass-produced by magical means, distributed in secret throughout Thaldros. The black raven symbol adorns the cover.*

:

### THE TRUTH THEY HIDE

:

*Citizens of Thaldros,*

*You have been lied to.*

*Your kings are not protectors: they are thieves. Your nobles are not leaders. They are parasites. Your history is not truth: it is propaganda written by murderers to justify murder.*

*For over a century and a half, you have been told that House Blackwood were traitors who sought to destroy the world. This is a LIE.*

*House Blackwood were GUARDIANS. They protected the realm from the very artifacts they were accused of misusing. They were murdered (men, women, and children) to hide the REAL traitors: the royal family itself.*

*They did it twice. In 1089 they planted the evidence and took the Shadow Shard. Forty-three years ago King Aldric III's own son murdered the Goldshore Keepers, and the king blamed the Blackwood survivors to bury it. The nobles stayed silent both times. And an innocent family burned.*

*We are THE UNBOUND.*

*We do not seek power. We seek TRUTH.*

*We do not seek destruction. We seek JUSTICE.*

*Join us, and learn what your rulers fear most: an informed populace.*

*The reckoning comes. Choose your side.*

:

***: LORD SHADOWS***
*Last Son of House Blackwood*
*Seeker of Truth, Bringer of Justice*
}}

**DM Note:** This is propaganda, but it's *accurate* propaganda. The Unbound's cause is just: their methods are the problem.

</div>

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

# Sessions Zero Handouts

## World Primer (Player Version)

*Give to all players at Session Zero*

{{description,note
### WELCOME TO TIRVANDOR
#### A World Broken and Rebuilt

:

**THE BASICS:**
Over a thousand years ago, a cataclysm called THE WORLDREND shattered the single continent into pieces. Now there are two main landmasses separated by the Sundering Sea.

:

**THALDROS** *(Western Continent)*
- Capital: Kaer Thandros
- Government: Hereditary monarchy
- Known for: Knights, military tradition, rigid social order
- Current ruler: King Aldric IV
- Tensions: Growing unrest, rumors of rebellion

**AETHORIA** *(Eastern Continent)*
- Capital: Aethermere
- Government: Aethoria is a confederation of allied free states. The largest is the Aethorian Harmony, an elven-led council system under High Queen Aelindra Aethermere, where the Circle of Seven Speakers acts only by the consensus of all seven. The High Queen is chosen by the world-trees, not born to the throne
- Known for: Magic, trade, scholarship
- Current leaders: the Circle of Seven Speakers (most influential: Speaker Ellandris Starweaver) and High Queen Aelindra Aethermere
- Tensions: Border disputes with Thaldros

:

**THE SEVEN ASCENDED** *(The Gods)*
Thandros (Justice), Aethor (Liberation), Moira (Fate & Knowledge), Kael (Travel & Luck), Sera (Healing), Mordain (Death), Sylvara (Nature)

:

**CURRENT EVENTS:**
- Strange disappearances in border towns
- Cult activity reported throughout Thaldros
- Tensions between kingdoms at all-time high
- Rumors of ancient artifacts resurfacing
- Something is coming. No one knows what.

:

**YOUR STORY BEGINS:**
You find yourselves in SILVERPINE, a forest city of thirty thousand that has recently become... less quiet.
}}

\column

## Character Connection Worksheet

*Give to each player at Session Zero*

{{description,note
### CHARACTER CONNECTIONS
#### Building Your Party's History

:

**MY CHARACTER:** _________________________________

**CLASS/BACKGROUND:** _________________________________

:

**CONNECTIONS TO OTHER PARTY MEMBERS:**
*(Fill in after discussing with other players)*

**Connection to _______________:**
- <span class="cb"></span>We met during _______________
- <span class="cb"></span>We're related (how?) _______________
- <span class="cb"></span>We share a secret: _______________
- <span class="cb"></span>They saved my life when _______________
- <span class="cb"></span>I owe them a debt because _______________
- <span class="cb"></span>We served together in _______________
- <span class="cb"></span>Other: _______________

:

**Connection to _______________:**
*(Repeat for each party member)*

:

**SHARED PARTY EXPERIENCE:**
*Something all characters experienced together before the campaign:*
_______________________________________________

:

**PERSONAL GOAL:**
*What does your character want more than anything?*
_______________________________________________

:

**DARK SECRET:**
*What is your character hiding?*
_______________________________________________
}}

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

# Campaign Tone & Expectations
{{wide
*Discuss at Session Zero*
}}
{{description,note
### Shattered Oaths, What to Expect

:

**CAMPAIGN TONE:**
- **Heroic** but with **moral complexity**
- Not all enemies are evil; not all allies are good
- Your choices matter and have consequences
- The "right" answer isn't always clear
- Violence has weight, killing isn't casual

:

**THEMES:**
- Justice vs. Vengeance
- Truth vs. Stability  
- Loyalty vs. Morality
- What makes a hero? What makes a villain?

:

**CONTENT EXPECTATIONS:**
- Violence: Yes (fantasy combat)
- Character death: Possible (but fair)
- Dark themes: Yes (injustice, grief, moral gray areas)
- Romance: Player-driven, fade-to-black
- Horror elements: Occasional (undead, cults)

:

**PLAYER EXPECTATIONS:**
- Engage with moral dilemmas (no "I attack" solutions to everything)
- Respect other players' moments
- Communicate concerns to DM privately
- Keep party cohesion (find reasons to work together)
- Take notes (or designate a note-taker)

:

**DM PROMISES:**
- I will challenge you, not punish you
- Your backstory will matter
- Major NPCs won't die off-screen
- I will telegraph deadly encounters
- If I make a mistake, I'll own it
}}

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

## World-Splitter Component Tracker

*Give to players after Quest 2.1*

{{description,note,wide
### World-Splitter Status

:

**The Five Components:**

| Component | Guardian | Location | Status |
|:----------|:---------|:---------|:-------|
| Shadow Shard | House Blackwood | Raven's Keep | <span class="cb"></span>Party <span class="cb"></span>Enemy <span class="cb"></span>Unknown |
| Flame Heart | Goldshore Keepers | Kaer Thandros Vaults | <span class="cb"></span>Party <span class="cb"></span>Enemy <span class="cb"></span>Unknown |
| Void Fragment | House Deepwater | Sunken Manor | <span class="cb"></span>Party <span class="cb"></span>Enemy <span class="cb"></span>Unknown |
| Stone Crown | Crown of Thaldros | Royal Treasury | <span class="cb"></span>Party <span class="cb"></span>Enemy <span class="cb"></span>Unknown |
| Storm Eye | Aethorian Harmony | Across the Sea | <span class="cb"></span>Party <span class="cb"></span>Enemy <span class="cb"></span>Unknown |

:

**ASSEMBLY PROGRESS:**
<span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span>(Mark each component Lord Shadows obtains)

:

**WARNING:**
If Lord Shadows obtains all five Components, he can trigger the Second Worldrend. Millions will die. Continents will shatter.

*But also: His family was murdered. The kingdoms lied. Is stopping him justice... or protecting injustice?*

:

**YOUR CHOICE MATTERS.**
}}


## NPC Relationship Tracker

*For players to track important characters*

{{description,note,wide
### KEY CHARACTERS

:

**ALLIES:**

**Captain Lyra Swiftwind**, Silverpine Watch Captain
Attitude: _______________ Trust Level: <span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span>
Notes: _______________________________________________

**High Mage Arcturus**, Ghost of the Black Archive
Attitude: _______________ Trust Level: <span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span>
Notes: _______________________________________________

**Professor Miranda Questseeker**, Silverpine Magical Academy
Attitude: _______________ Trust Level: <span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span>
Notes: _______________________________________________

:

**ENEMIES:**

**Lord Shadows (Corvus Blackwood)**: Leader of the Unbound
Attitude: _______________ Threat Level: <span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span>
Notes: _______________________________________________

**Captain Voidcaller**, Unbound Military Commander
Attitude: _______________ Threat Level: <span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span><span class="cb"></span>
Notes: _______________________________________________

:

**UNCERTAIN:**

**King Aldric IV**, Ruler of Thaldros
Attitude: _______________ 
Notes: _______________________________________________

:

*Add more characters as you meet them!*
}}

{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page

# Appendix F: Maps

## 1. Blackwood Family Estate Ruins
**Type:** Ruined manor and family crypt  
**Use:** Acts 1-2 - Discovering Corvus Blackwood's tragic past  
**Features:** ::
- Collapsed manor house with multiple rooms
- Family crypt entrance
- Courtyard with memorial stones
- Overgrown gardens

**Encounters:** ::
- Blackwood family ghosts
- Scavenger ghouls
- Memory echoes of the massacre

\column

<div class="col-img">![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/blackwood-family-estate-ruins_converted.jpg){position:absolute,top:275px,right:20px,width:58%}</div>


{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

## 2. Final Confrontation Chamber
**Type:** Underground magical chamber  ::
**Use:** Act 3 - Climactic battle with Lord Shadows  ::
\column
**Features:** ::
- Central ley line nexus with glowing magical energy
- Four chambers/alcoves
- Stone pillars and platforms
- Vertical lightning/energy beams

**Encounters:** ::
- Lord Shadows (Corvus Blackwood) final battle
- Ley line energy hazards
- Possible collapsing chamber mechanics

{{wide
![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/final-confrontation-chamber_converted.jpg){position:absolute,bottom:98px,left:50px,width:90%}
}}
{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

## 3. Refugee Camp
**Type:** Temporary settlement  ::
**Use:** Act 1-2 - Meeting displaced civilians  ::

**Features:** ::
- Multiple tents
- Supply crates and barrels
- Campfires
- Wagon/cart
- Open layout for roleplay

**Encounters:** ::
- Roleplay with refugees
- Possible bandit raid
- Information gathering

{{wide
![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/refugee-camp_converted.jpg){position:absolute,bottom:98px,left:50px,width:90%}
}}{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

## 4. Ancient Precursor Ruins (Interior)
**Type:** High-tech ancient structure  ::
**Use:** Act 3 - Discovering Worldrend secrets ::
**Features:** ::
- Glowing cyan runes and ley line channels
- Four symmetrical chambers
- Central circular nexus
- Ancient technology/magic fusion aesthetic
- Multiple guardian statues/constructs

**Encounters:** ::
- Ancient Guardian (CR 8)
- Prophecy Keeper (CR 6)
- Environmental puzzles
- Lore revelations about the Worldrend


![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/ancient-precursor-ruins-interior_converted.jpg){position:absolute,top:275px,right:20px,width:58%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

## 5. Border Fortress Battle
**Type:** Fortress under siege  ::
**Use:** Act 2 - Defending against Thaldros attack  ::
**Features:** ::
- Corner towers with ballistas
- Courtyard and multiple rooms
- Stone walls and defenses
- Open field outside fortress

**Encounters:** ::
- Thaldros soldiers (multiple waves)
- War Mage of Thaldros
- Iron Crown Knight
- Siege combat mechanics

{{wide
![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/border-fortress-battle-day_converted.jpg){position:absolute,bottom:98px,left:50px,width:90%}
}}
{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

## 6. Kaer Thandros Throne Room
**File:** kaer-thandros-throne-room.png  
**Type:** Underground throne chamber  
**Use:** Act 3 - Confronting Thaldros leadership or alternate ending  
**Features:** ::
- Grand throne on raised dais
- Red carpet approach
- Stone pillars
- Braziers/torches for lighting
- Cave-like architecture

**Encounters:** ::
- Marshal Varius
- Royal Guard Elite (multiple)
- Political negotiation or combat
- Potential alternate resolution path


![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/kaer-thandros-throne-room_converted.jpg){position:absolute,top:250px,right:20px,width:60%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

## 7. Ley Line Nexus Ritual Site
**File:** ley-line-nexus-ritual-site.png  
**Type:** Outdoor ritual circle  
**Use:** Act 3 - Disrupting or using ley line magic  
**Features:** ::
- Seven standing stones with glowing runes
- Central magical circle with geometric patterns
- Ley line energy flowing from stones
- Natural grassland setting

**Encounters:** ::
- Ritual interruption combat
- Ley line channeling skill challenge
- Possible demon/elemental summoning
- Environmental magical hazards

{{wide
![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/ley-line-nexus-ritual-site_converted.jpg){position:absolute,bottom:98px,left:50px,width:90%}
}}{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

## 8. Dragon Infernalix's Lair
**File:** dragon-infernalixs-lair.jpg  
**Type:** Natural cave system with dragon hoard  
**Use:** Act 2 - Retrieving Second World-Splitter Component  
**Features:** ::
- Large irregular cavern
- Multiple treasure piles (hoard locations)
- Dark pools/lava vents
- Natural rock formations for cover
- Multiple entrances

**Encounters:** ::
- Dragon Infernalix (Ancient Red Dragon, CR 24 - AVOID COMBAT)
- Stealth/negotiation challenge
- Treasure retrieval without waking dragon
- Potential ally recruitment beforehand

{{wide
![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/dragon-infernalixs-lair_converted.jpg){position:absolute,bottom:250px,left:50px,width:85%,transform:rotate(270deg)}
}}{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page


## 9. The Black Archive
**File:** the-black-archive.jpg  
**Type:** Underground library/vault  
**Use:** Act 2 - Learning truth about House Blackwood  
**Features:** ::
- Circular central chamber with ritual circle
- Multiple connected rooms with bookshelves
- Archive storage rooms
- Study areas
- Defensive positions

**Encounters:** ::
- Arcturus (ghost guide, friendly)
- Possible Unbound agents
- Knowledge/Investigation checks
- Lore revelations

{{wide
![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/the-black-archive_converted.jpg){position:absolute,bottom:250px,left:50px,width:90%,transform:rotate(90deg)}
}}{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page


## 10. Void Rift Location
**File:** void-rift-location.png  
**Type:** Planar tear/corruption site  
**Use:** Act 3 - Alternate ending or additional threat  
**Features:** ::
- Purple void energy crackling upward
- Cracked/corrupted ground
- Dark, ominous atmosphere
- Floating debris

**Encounters:** ::
- Void creatures/aberrations
- Corruption Spawn (CR 7)
- Reality-warping effects
- Potential world-ending threat

{{wide
![map](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/void-rift-location_converted.jpg){position:absolute,bottom:98px,left:50px,width:90%}
}}{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

# Appendix G: Campaign-Specific NPCs

{{monster,frame,wide
## The Hidden Cousin (Elowen Gray)
*Medium humanoid (human), neutral good*
___
**Armor Class** :: 16 (Mage Armor, Dex)
**Hit Points** :: 45 (10d6 + 10)
**Speed** :: 30 ft.
![The Hidden Cousin (Elowen Gray)](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-the-lost-heir-elowen-gray.jpg){width:305px,mix-blend-mode:multiply}
___
|STR|DEX|CON|INT|WIS|CHA|
|:---:|:---:|:---:|:---:|:---:|:---:|
| 10 (+0) | 16 (+3) | 12 (+1) | 20 (+5) | 16 (+3) | 14 (+2) |
___
**Saving Throws** :: Intelligence +8, Wisdom +6
**Skills** :: Arcana +11 (expertise), History +11 (expertise), Insight +6, Investigation +8, Perception +6, Sleight of Hand +6, Stealth +6
**Senses** :: Passive Perception 16
**Languages** :: Common, Elvish, Dwarvish, Draconic, Celestial, Ancient Blackwood Dialect (doesn't realize this is unusual)
**Challenge** :: 8 (3,900 XP)
___
***Portent (2/Day).*** :: After long rest, rolls 2d20. Can replace any attack roll, save, or ability check with these rolls.
***Expert Divination.*** :: When casting divination spell of 2nd+, regains one spell slot (up to 5th level).
***The Third Eye (1/Rest).*** :: Can gain darkvision, see invisible, read all languages, or see into Ethereal Plane for 10 minutes.
***Cunning Action.*** :: Bonus action to Dash, Disengage, or Hide.
***Sneak Attack.*** :: Once per turn, 1d6 extra damage with advantage.
***Suppressed Memories.*** :: Has vague feelings of "knowing" things but can't remember why. DC 25 Wisdom save to recall fragments (usually fails). Strong emotional triggers might lower DC.
***Spell Save DC.*** :: 16, Spell Attack Bonus: +8
***Cantrips.*** :: Fire Bolt, Mage Hand, Message, Prestidigitation, Minor Illusion
***1st Level (4 slots).*** :: Detect Magic, Identify, Mage Armor, Shield, Alarm
***2nd Level (3 slots).*** :: Detect Thoughts, Locate Object, See Invisibility, Misty Step
***3rd Level (3 slots).*** :: Clairvoyance, Counterspell, Dispel Magic
***4th Level (2 slots).*** :: Arcane Eye, Divination, Greater Invisibility
### Actions
***Quarterstaff.*** :: Melee Weapon Attack: +3 to hit, reach 5 ft., one target. ***Hit.*** 1d6 bludgeoning damage (rarely uses - prefers magic).::
***Dagger.*** :: Melee or Ranged Weapon Attack: +6 to hit, reach 5 ft. or range 20/60 ft. ***Hit.*** 1d4+3 piercing damage.::
***Spellcasting.*** :: Casts one of her prepared spells.
### Reactions
***Shield.*** :: +5 AC until start of next turn as reaction.
***Counterspell.*** :: Counter enemy spell (auto-success up to 3rd level).
***Portent.*** :: Replace any d20 roll with portent die.
*"Every book I read feels like remembering something I forgot. Why?"*
}}

#### Basic Information
- **Race:** Human
- **Age:** 48
- **Location:** Silverpine (Academy quarter, lives in small apartment near library)
- **Role:** Scholar/Librarian (true identity: a surviving Blackwood cousin, not the heir; her memory magically suppressed)
- **Alignment:** Neutral Good
- **Class:** Wizard 8 (School of Divination) / Rogue 2
\column
### Physical Description
Slight and bookish (5'7", 130 lbs) with the kind of beauty that goes unnoticed behind spectacles and simple clothing. Dark brown hair usually in messy bun, often has ink stains on fingers. Warm brown eyes that light up when discussing books or history. Wears practical scholar's robes - blues and grays. Has a birthmark on left shoulder blade - the Blackwood family sigil, but doesn't know its significance.

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

### Equipment
- **Robes:** Scholar's Robes (plain, practical)
- **Staff:** Quarterstaff (doubles as walking stick and focus)
- **Dagger:** Small utility knife (for cutting pages, not combat)
- **Spectacles:** Actually magical - Goggles of Night (darkvision 60 ft., disguised as reading glasses)
- **Satchel:** Contains spellbook, research notes, historical texts she's "borrowing"
- **Amulet:** Hidden under clothing - Blackwood family heirloom (doesn't know what it is, just feels drawn to it, found it in a market years ago)
- **Other:** Scholar's supplies, ink and quill, too many books

### Personality
**Traits:** ::
- Curious and inquisitive, always asking "why"
- Empathetic and kind, helps others naturally
- Socially awkward but genuinely tries to connect
- Surprisingly brave when defending knowledge or people she cares about

**Ideals:** ::
- **Truth:** "Knowledge should be shared, not hoarded."
- **Justice:** "History shows us patterns. We can learn from past mistakes."
- **Kindness:** "Everyone has a story. Everyone deserves to be heard."

**Bonds:** ::
- The University library (her sanctuary)
- Historical research (feels compelled to study nobility and treason trials, doesn't know why)
- Her few close friends (small circle, fiercely loyal)
- A mysterious feeling that she's missing something important

**Flaws:** ::
- Naive about danger - lives in world of books, not reality
- Trusts too easily - believes people are fundamentally good
- Obsessive about research - loses track of time, forgets to eat
- Haunted by dreams and feelings she doesn't understand

### Background & History

**DM Note - The Lost Heir:** The true "Lost Heir" of House Blackwood is Corvus's younger brother, **Marcus Blackwood** (see the Blood & Coin campaign and the World Guide), hidden away as an infant and raised under an assumed name on the frontier. Elowen Gray is a more distant Blackwood cousin who also survived the 1204 purge with her memory suppressed. She is Blackwood blood, but she is **not** in the line of succession and is not the heir. Use her as a poignant "hidden relation" whose story runs parallel to Marcus's, never as a rival claimant.

Elowen Gray remembers her life starting at age 5. She was found wandering near Silverpine, no memory of before, taken in by a kindly scholar couple, Blackwood loyalists of the old network that long predates Lord Shadows. They raised her, discovered her intelligence, encouraged her education.

**The Hidden Survivor:** During the 1204 purge, a five-year-old girl of a minor Blackwood cousin-line was spirited away by a Blackwood loyalist mage, who performed a deep memory suppression ritual. The child's identity was completely erased. She didn't know she was a Blackwood, so she couldn't reveal it under questioning or torture. The Crown's agents had no record of this cadet branch; their intelligence was incomplete. Elowen vanished into anonymity, her existence unknown to anyone hunting Blackwood blood. She is a cousin, not a sibling, and not the heir, but Corvus, learning of her decades later, has quietly watched over the last stray drop of his family's blood.

She excelled at University - particularly history and magic. She became fascinated with political intrigue, nobility, and particularly with cases of supposed treason. She doesn't know why these topics draw her so strongly.

She's had recurring dreams all her life - fire, shouting, people being taken away, a older boy telling her everything will be okay. She thinks they're nightmares. They're memories trying to surface.

Recently, the dreams have intensified. She's discovered gaps in historical records about House Blackwood. The more she researches, the more she feels she's on edge of remembering something crucial. She's experiencing déjà vu constantly around nobility and heraldry.

She's also noticed she's being watched. Someone's been following her. She doesn't know it's Shadows, checking on her from distance, making sure she's safe.

### Connections
- **Kinsman:** Lord Shadows Blackwood (a distant cousin; she doesn't remember the family, but might feel an inexplicable connection if they meet)
- **Guardians:** The scholar couple who raised her (dead now, deaths seemed natural but may have been silenced)
- **Mentor:** Archmage Veridian Starweaver (University, sees potential, suspects something unusual about her)
- **Friend:** Professor Elara Moonwhisper (Divination professor, notices her natural prophetic gifts)
- **Admirer:** A student who has crush on her (she's oblivious)
- **Watcher:** Shadows (she doesn't know she's being watched over)

{{pageNumber,auto}}
{{footnote Appendix G: Campaign-Specific NPCs}}
\page

{{descriptive
#### Secrets (DM Only)
1. **The True Identity:** She is a surviving cousin of House Blackwood, not the heir (that is Corvus's brother, Marcus). Her memories were magically suppressed at age 5 for her protection. The suppression is slowly failing - hence the dreams and feelings. Full restoration is possible but traumatic.

2. **The Hidden Talent:** Her divination magic is unusually powerful because it's partly trying to divine her own past. If her memories restore, her prophetic abilities might explode in power - or disappear entirely.

3. **The Bloodline Power:** As a Blackwood by blood, she has latent noble bloodline magic - currently dormant. If activated (by memory restoration or crisis), she'd gain significant powers tied to House Blackwood's legacy.

4. **The Research Discovery:** Her historical research has actually uncovered evidence of her family's innocence. She doesn't realize it relates to her, thinking it's just academic work. She has puzzle pieces but doesn't see the picture.

5. **The Artifact:** The "random amulet" she found is actually a Blackwood family heirloom that only responds to family bloodline. It's been subtly protecting her, influencing divination magic, and trying to restore her memories. If someone identifies it, her identity is exposed.

6. **The Guardian Network:** Unknown to her, she's been protected by a network of people loyal to House Blackwood. Scholars, guards, merchants around her - many are actually agents ensuring her safety. She thinks she's lucky. She's actually heavily guarded.
}}

### Plot Hooks
1. **The Memory Trigger:** Something breaks the suppression - a traumatic event, magical accident, or deliberate dispelling. Elowen remembers everything. Now what? Does she embrace her identity or reject it? Can she handle the truth?

2. **The Research Discovery:** The party is hired to steal Elowen's research (by those who want House Blackwood's truth buried). They must decide whether to take it, warn her, or help her understand what she's found.

3. **The Assassination Attempt:** Someone tries to kill Elowen (eliminating a surviving Blackwood). The party intervenes. They must figure out who she really is and why she's targeted, possibly before she remembers.

4. **The Kinsman's Return:** Shadows reveals himself to Elowen without restoring memories. He is her cousin, not her brother. He asks party to help him decide - tell her the truth and risk breaking her, or let her live in ignorance. What's more cruel?

5. **The Heritage Claim:** House Blackwood's lands are being redistributed. If a heir came forward with proof, they'd have legal claim. Should the party find Elowen, restore her memories, and help her reclaim birthright? Even if she doesn't want it?

6. **The Prophecy:** Elowen has a prophetic vision - about herself, though she doesn't realize it. She sees the Blackwood heir at crossroads, choosing between justice and peace. The party must help her interpret it - and maybe prevent it.

### Roleplaying Notes
- **Voice:** Soft, thoughtful, gets excited when discussing books
- **Mannerisms:** Adjusts spectacles when thinking, fidgets with books, reads while walking
- **Catchphrase:** "That's odd... why do I feel like I know this?"
- **When stressed:** Retreats into books, researches obsessively
- **If memories restore:** Personality shifts - becomes more serious, conflicted, questioning everything

### Notes for DMs
- Elowen is designed as innocent character thrust into complex situation
- She's the "hidden royalty" trope with amnesia angle
- Can be protected, revealed, or kept hidden depending on campaign
- Her secrets provide major plot hooks for levels 5-15
- Memory restoration is powerful emotional moment
- Works as innocent bystander, quest object, or eventual ally
- Perfect for political intrigue and identity/family themes
- Her relationship with Shadows creates dramatic potential
- Can remain scholar or become noble - player choice matters
- Her research ties into larger House Blackwood plot

{{pageNumber,auto}}
{{footnote Appendix G: Campaign-Specific NPCs}}
\page

{{descriptive
#### DM Note: A False Legend (Apocryphal NPCs)
The two figures on the following pages, **Lord Aldric Blackwood "the Rebel"** and **Lady Corvina Blackwood "the Survivor,"** belong to a *false* history of House Blackwood: a lurid tale of an inwardly corrupt family riddled with murders and invented crimes. This story is propaganda, the very slander the Crown spread to justify branding the Blackwoods traitors. The two people named here are fabrications. Note that the **Whispering Patron itself is real**: the founder Lord Garrett Blackwood made that pact, and the whisper runs in the bloodline 
(see the GM Guide). What the propaganda gets wrong is the conclusion, 
}}
\column
{{descriptive
not the pact. A house can carry an old shadow and still be innocent 
of what the Crown charged it with. In the canon of Tirvandor, House Blackwood were innocent guardians of the Shadow Shard, framed for a crime they did not commit.

Use these two only as a *red herring*: rumors, forged journals, and planted "witnesses" that the party can investigate and ultimately expose as fabrications. Proving them false is itself a satisfying step toward vindicating House Blackwood. (Corvus's mother was Lady **Elaine** Blackwood. "Lady Corvina" is a propaganda invention with no counterpart in the family's real history.) If you would rather keep the campaign's history clean, cut both entries entirely.
}}

{{monster,frame,wide
## Lord Aldric Blackwood (The Rebel)
*Medium humanoid (human), chaotic neutral*
___
**Armor Class** :: 18 (breastplate, shield)
**Hit Points** :: 142 (15d10 + 60)
**Speed** :: 30 ft.
![Lord Aldric Blackwood (The Rebel)](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-lord-aldric-blackwood.jpg){width:325px,mix-blend-mode:multiply}
___
|STR|DEX|CON|INT|WIS|CHA|
|:---:|:---:|:---:|:---:|:---:|:---:|
| 18 (+4) | 14 (+2) | 18 (+4) | 14 (+2) | 12 (+1) | 16 (+3) |
___
**Saving Throws** :: Strength +8, Constitution +8, Charisma +7
**Skills** :: Athletics +8, Deception +7, History +6, Intimidation +7, Persuasion +7
**Senses** :: Passive Perception 11
**Languages** :: Common
**Challenge** :: 12 (8,400 XP)
___
***Blackwood Curse.*** :: Hears whispers in moments of crisis. Can gain advantage on one roll per short rest, but takes 2d10 psychic damage.
***Rebel Leader.*** :: Allies within 30 ft. have advantage on saves against being frightened.
***Action Surge (1/Rest).*** :: Can take additional action.
***Indomitable (2/Rest).*** :: Can reroll failed save.
### Actions
***Multiattack.*** :: Makes three attacks with longsword.
***Longsword +2.*** :: Melee Weapon Attack: +10 to hit, reach 5 ft. ***Hit.*** 1d8+6 slashing plus 1d6 necrotic damage (cursed blade).::
***Rallying Cry (Recharge 5-6).*** :: Each ally within 60 ft. regains 15 HP and can move up to half their speed without provoking.
***Shadow Strike (3/Day).*** :: Teleports up to 30 ft. to target and makes attack with advantage. If hits, extra 4d6 necrotic damage.
### Reactions
***Parry.*** :: Adds +4 AC against one melee attack.
*"Better to die free than live enslaved to tyrants."*
}}

{{pageNumber,auto}}
{{footnote Appendix G: Campaign-Specific NPCs}}
\page

### Background & History
Aldric was born to privilege and raised to rule, the heir to House Blackwood at the height of its power. He had everything: wealth, influence, a beautiful wife, children who adored him. The Whispering Patron that plagued his ancestors barely touched him; he seemed blessed.

Then he discovered the truth about his house's wealth. The journals, the murders, the pacts, everything his ancestors had done to build Blackwood's power. Most heirs accepted these revelations as the price of nobility. Aldric was disgusted.

His rebellion began quietly: redirecting funds to victims' descendants, sabotaging family businesses built on blood money, working to undo centuries of harm. When his family discovered his betrayal, they acted swiftly. His wife was "tragically killed in an accident." His children were taken "for their protection." Aldric himself was declared mad and imprisoned.

He escaped and spent years building a network dedicated to destroying House Blackwood from within. His work contributed to the house's eventual downfall, though he didn't live to see it. The Whispering Patron finally claimed him, driving him to suicide rather than let him complete his mission.

### Connections
- **House Blackwood:** The family he tried to destroy; they considered him their greatest shame
- **Lord Shadows (Corvus):** His nephew, who inherited after Aldric's "madness"
- **Lady Corvina:** His niece, the only family member who understood his motives
- **The Resistance Network:** The organization he built to fight Blackwood; some members still operate
- **The Whispering Patron:** The entity that ultimately destroyed him

\column

{{descriptive
#### Secrets (DM Only)
1. **The Network Survives:** Aldric's anti-Blackwood organization still exists, now dedicated to stopping Lord Shadows.
2. **The True Journals:** He made copies of the family journals before his imprisonment. They're hidden somewhere.
3. **The Patron's Weakness:** In fighting the Whispering Patron, Aldric learned things about it, weaknesses, limitations, perhaps how to destroy it.
4. **His Children:** Aldric's children were raised by distant relatives. They don't know their true heritage, or their father's sacrifice.
5. **The Unfinished Work:** His final plan to destroy House Blackwood was never completed. The components are still in place.
}}

### Plot Hooks
1. **The Network Contact:** Aldric's old organization reaches out to the party. They have resources and information.
2. **The Journal Hunt:** Finding Aldric's copies of the family journals could expose Lord Shadows.
3. **The Patron's Secrets:** Aldric's research into the Whispering Patron might be the key to stopping it.
4. **The Lost Children:** Aldric's descendants still live. Finding them, and deciding whether to tell them the truth, is complicated.
5. **The Final Plan:** The components of Aldric's unfinished plan still exist. Completing it could end House Blackwood forever.

{{pageNumber,auto}}
{{footnote Appendix G: Campaign-Specific NPCs}}
\page

{{monster,frame,wide
## Lady Corvina Blackwood (The Survivor)
*Medium humanoid (human), true neutral*
___
**Armor Class** :: 16 (studded leather)
**Hit Points** :: 91 (14d8 + 28)
**Speed** :: 30 ft.
![Lady Corvina Blackwood (The Survivor)](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-lady-corvina-blackwood.jpg){width:325px,mix-blend-mode:multiply}
___
|STR|DEX|CON|INT|WIS|CHA|
|:---:|:---:|:---:|:---:|:---:|:---:|
| 12 (+1) | 18 (+4) | 14 (+2) | 16 (+3) | 16 (+3) | 14 (+2) |
___
**Saving Throws** :: Dexterity +8, Intelligence +7, Wisdom +7
**Skills** :: Deception +6, Insight +7, Perception +7, Stealth +12, Survival +7
**Senses** :: Darkvision 60 ft. (curse-born), Passive Perception 17
**Languages** :: Common, Thieves' Cant
**Challenge** :: 9 (5,000 XP)
___
***Blackwood Curse (Controlled).*** :: Has learned to use whispers selectively. Can cast Detect Thoughts at will but must succeed DC 15 Wis save or take 1d10 psychic damage.
***Survivor's Instinct.*** :: Can't be surprised. Has advantage on initiative rolls.
***Evasion.*** :: No damage on successful Dex save, half on failure.
***Sneak Attack (5d6).*** :: Extra damage with advantage or ally nearby.
### Actions
***Multiattack.*** :: Makes two attacks with dagger.
***Dagger +2.*** :: Melee or Ranged Weapon Attack: +10 to hit, reach 5 ft. or range 20/60 ft. ***Hit.*** 1d4+6 piercing plus 2d6 poison damage.::
***Vanish.*** :: Becomes invisible until end of next turn or until attacks.
***Shadow Escape (Recharge 5-6).*** :: Teleports up to 60 ft. to any space in dim light or darkness she can see.
### Reactions
***Uncanny Dodge.*** :: Halves damage from one attack she can see.
*"For my children, I will endure anything."*
}}

### Background & History
Corvina watched her house tear itself apart and chose to survive by becoming invisible. When her uncle Aldric rebelled, she was young enough to be overlooked. When her father died mysteriously, she made herself useful to whoever held power. When her cousin Corvus became Lord Shadows, she became his most trusted advisor, and his most careful observer.

She understood the Whispering Patron better than most Blackwoods because she listened without answering. The whispers told her secrets about everyone. Family, rivals, potential threats. She used this knowledge not for power but for survival, always staying one step ahead of those who might eliminate her.

Now she serves Lord Shadows as his spymaster and conscience. She's the one who reminds him of limits, who suggests mercy when expedient, who keeps his schemes from becoming too destructive. He thinks she's loyal. She's actually waiting, for him to go too far, for an opportunity to escape, for the right moment to destroy everything he's built.

She carries her uncle Aldric's legacy: his copies of the journals, his network contacts, his hatred of what Blackwood has become. But unlike Aldric, she's patient. She'll wait decades if necessary.

### Connections
- **Lord Shadows (Corvus):** Her cousin, whom she serves and secretly opposes
- **Lord Aldric's Memory:** Her uncle, whose mission she's inherited
- **The Resistance Network:** She's their most valuable inside source
- **The Whispering Patron:** She hears it but doesn't obey, a dangerous position
- **House Blackwood:** The last legitimate member besides Corvus

{{pageNumber,auto}}
{{footnote Appendix G: Campaign-Specific NPCs}}
\page

{{descriptive
#### Secrets (DM Only)
1. **The Double Agent:** She's been feeding information to Aldric's network for twenty years. Lord Shadows has no idea.
2. **The Journal Copies:** She has the journals her uncle hid, plus her own additions documenting Corvus's crimes.
3. **The Escape Plan:** Has multiple contingencies for when things fall apart: new identities, hidden resources, safe locations.
4. **The Patron's Offer:** The Whispering Patron has offered her power repeatedly. Each refusal makes the next harder.
5. **The Mercy Killings:** She's "arranged accidents" for several people Lord Shadows wanted tortured. Quicker deaths than they would have received.
}}
\column
### Plot Hooks
1. **The Inside Contact:** Corvina reaches out to the party. She has information, but the risks of contact are extreme.
2. **The Extraction:** She's decided the time has come to flee. Getting her out safely won't be easy.
3. **The Journal Transfer:** She wants to get the journals to someone who can use them before she's discovered.
4. **The Patron's Pressure:** The Whispering Patron is getting more insistent. She needs help resisting, or escaping its reach.
5. **The Final Betrayal:** Lord Shadows's next plan is too terrible. Corvina needs help stopping it from inside.
{{pageNumber,auto}}
{{footnote Appendix G: Campaign-Specific NPCs}}
\page

{{index,wide,columns:3;
##### Index

- The Aethorian Harmony
  - also 29, 33, 43, 108, 168, 174, 176
- Alden Quickbarrow
  - also 18, 142, 143
- Amulet of the Black Raven
  - item description, 128
  - also 68, 115, 133, 143
- Arcanus the Undying
  - profile, 118
  - also 32
- Archdruid Silvaris Oakenheart
  - also 44, 53, 57, 61, 143, 162
- The Ash Prophet
  - profile, 123
- The Black Archive
  - main entry, 35
  - also 34, 39, 102, 142, 165, 185
- Black Raven Token
  - item description, 163
  - also 5, 6, 9
- The Blackwood curse
  - also 99, 107, 110
- Blackwood Rebellion, 15
- The Bound Ancients
  - also 50, 52, 55
- The Broken Wheel Inn
  - main entry, 4
  - also 5, 9, 10, 46, 143, 163
- Captain Blacksail
  - profile, 126
- Captain Lyra Swiftwind
  - also 4, 9, 34, 142, 152, 153, 155, 176
- Captain Thalia Lightbringer
  - also 44, 47, 120, 142, 143, 152, 155, 162
- Cassiel the Elder
  - also 28, 29, 30, 31, 35, 41
- The Circle of Seven
  - also 85, 96, 145, 174
- The Circle of Seven Speakers
  - also 101, 145, 174
- Corvus Blackwood
  - profile, 114
  - also 1, 31, 81, 109, 149, 193
- Crossroads
  - main entry, 107
  - also 67, 99, 110, 115, 141
- Crown of the Depths
  - item description, 128
  - also 84, 133, 143
- Deepwater Ancestral Blade
  - item description, 129
  - also 84, 133
- Deepwater Manor
  - main entry, 76
  - also 2, 74, 79, 128, 142, 158
- Dragon Infernalix
  - also 2, 42, 48, 58, 103, 184
- Dragon-Warding Amulets
  - item description, 130
  - also 45, 133, 134
- Elder Thom Oakheart
  - also 4, 15, 46, 143, 147, 155, 158, 163
- Elowen Gray
  - profile, 187
  - also 188, 189
- The Faceless Assassin
  - profile, 122
- Flame Heart
  - also 21, 33, 76, 142, 145, 158, 161, 176
- The Forest Guard, 15
- Garrett the Mason
  - also 5, 13, 40, 144, 156, 190
- Goldreach
  - also 4, 29
- The Goldshore Keepers
  - also 33, 66, 82, 100, 168, 176
- High Mage Arcturus
  - also 39, 44, 69, 90, 156, 185
- House Blackwood
  - also 2, 34, 83, 142, 168, 192
- House Deepwater
  - also 29, 33, 70, 76, 128, 129, 168, 176
- House Goldshore
  - also 29, 41, 66, 100, 145, 161
- House Thandris
  - also 37, 115, 116, 145, 161
- The Iron Guild
  - also 107, 110
- Kael Dragonsbane
  - also 44, 46, 63, 133, 143, 152, 155, 162
- Kael Voidwhisper
  - profile, 126
- Kaer Thandros
  - main entry, 182
  - also 2, 35, 47, 64, 101, 176
- King Aldric III
  - also 29, 43, 78, 99, 116, 173
- King Aldric IV Thandris
  - also 42, 67, 88, 102, 143, 176
- The Lightbringers, 89
- Malthus Voidcaller
  - profile, 119
  - also 6, 33, 81, 95, 130, 144
- Marcus Blackwood
  - also 99, 107, 110, 141, 188
- Morgana Shadowveil
  - profile, 127
- The One-Second Window, 86
- Palace Port
  - also 70, 76, 88
- The Primordial Rift
  - main entry, 88
  - also 2, 84, 87, 99, 107, 143
- The Primordials
  - also 2, 57, 85, 96, 118, 172
- Prince Aldric
  - also 41, 76, 82, 100, 119, 169
- Professor Miranda Questseeker
  - also 34, 47, 85, 103, 143, 176
- Prophecy Fragment
  - item description, 161
  - also 8, 167
- Raven's Keep
  - main entry, 15
  - also 2, 21, 62, 99, 141, 176
- Sage Cornelius the Elder
  - also 44, 50, 54, 55, 142, 143, 152, 162
- Scholar Aldric Moonshadow
  - profile, 126
  - also 65, 142
- The Second Purge
  - also 10, 19, 41, 115, 116, 119, 165, 169
- The Second Worldrend
  - also 2, 72, 85, 99, 112, 176
- Shadow Shard
  - also 21, 142, 152, 161, 169, 190
- The Shadow Syndicate, 126
- Silverpine
  - main entry, 2
  - also 3, 16, 29, 43, 103, 188
- The Silverwood
  - also 2, 15, 35, 52, 64, 152
- Sister Mortua
  - profile, 121
  - also 60, 62, 81, 97, 142, 144
- Stone Crown
  - also 21, 33, 84, 92, 152, 176
- Storm Eye
  - also 21, 33, 84, 92, 152, 176
- The Sundering Sea
  - also 2, 67, 70, 71, 73, 88, 101, 174
- Thornwood Shrine
  - main entry, 7
  - also 40, 163, 167
- Tilda Applecross
  - also 4, 10, 15, 46, 142, 143
- Torin Ironforge
  - also 10, 15
- The Unbound
  - also 2, 33, 71, 99, 136, 185
- Vengeance (rapier)
  - item description, 129
  - also 2, 68, 100, 114, 115, 133, 153, 175
- Vex Ironscar
  - profile, 127
- Void Fragment
  - also 21, 29, 76, 83, 143, 145, 161, 176
- The Void Staff, 115
- Voidblade
  - item description, 130
  - also 33, 80, 81, 119, 133
- The War of Shattering
  - also 57, 85
- The Whispering Void
  - profile, 123
- The Worldrend
  - also 2, 64, 84, 101, 142, 180
- The World-Splitter
  - also 2, 45, 84, 103, 147, 184
}}

{{pageNumber,auto}}
{{footnote Index}}
\page
# Legal Notices and Licenses

---

## Copyright Notice

**Shattered Oaths: Campaign Guide**

Copyright © 2026 Janky Games LLC. All rights reserved.

Author: Jason Scheponik. Published by Janky Games LLC.

This work contains original content created for the Tirvandor campaign setting. All world lore, character names, place names, organization names, plot elements, artwork, and other creative content specific to Tirvandor are the intellectual property of Janky Games LLC and are designated as Product Identity under the terms of the Open Game License v1.0a, as set out below.

---

## System Reference Document Attribution

This work includes material from the **System Reference Document 5.1 ("SRD 5.1")** by Wizards of the Coast LLC, available at https://dnd.wizards.com/resources/systems-reference-document. The SRD 5.1 is licensed under the **Open Game License version 1.0a**, reproduced in full below.

This product is compatible with fifth edition.

Portions of this work that are derived from the SRD 5.1 are used under the terms of that Open Game License.

---

## Product Identity

The following are designated as Product Identity under Section 1(e) of the Open Game License v1.0a and are not Open Game Content. No portion of this material may be reproduced in any form without written permission.

### Names & Marks
- The product and product line names Tirvandor, Shattered Oaths, and Blood & Coin
- The Janky Games LLC name, logo, and trade dress

### World Elements
- The name "Tirvandor" and all references to the Tirvandor campaign setting
- All proper names of locations, including Kaer Thandros, Goldreach, Silverpine, Aethermere, the Sundering Sea, the Contested Lands, Ironhold, and all settlement names
- All proper names of regions: Thaldros, Aethoria, and their subdivisions

\column

### Organizations & Factions
- The Iron Guild, The Unbound, The Shadow Syndicate, The Thornwood Syndicate, The Silver Circle, The Iron Legion
- All other faction names and organizational structures specific to Tirvandor

### Characters & Deities
- All character names appearing in this work, including NPCs and example characters
- The Seven Ascended (Thandros, Aethor, Moira, Kael, Sera, Mordain, and Sylvara)
- All deity names, domains, and mythologies specific to Tirvandor

### Historical Events
- The Worldrend and the Second Worldrend
- The Liberation of Aethoria
- All era names, timeline events and historical narratives specific to Tirvandor

### Names of Tirvandor Game Elements
- The names of all custom subclasses, spells, creatures, and magic items created for Tirvandor
- The name "ley line magic" and its descriptive text

### Creative Elements
- All artwork, maps, and illustrations included in this work
- All narrative text, flavor text, and descriptive passages specific to Tirvandor
- Plot hooks, adventure seeds, and campaign scenarios

{{pageNumber,auto}}
{{footnote Appendix G: Campaign-Specific NPCs}}
\page

## Open Game Content

The following is designated as Open Game Content under Section 1(d) of the Open Game License v1.0a: all game mechanics and statistics in this work, whether derived from the SRD 5.1 or original to Tirvandor, including but not limited to:
- Core character creation rules
- Standard race and class mechanics (ability score increases, traits, hit points, proficiencies, class features)
- The rules content of all Tirvandor subclasses, spells, backgrounds, creatures, and magic items
- Equipment statistics, spell mechanics, condition descriptions, combat and skill check rules

The **names** of those elements, and all accompanying descriptive, narrative, and flavor text, are Product Identity as designated above and are not Open Game Content.

These elements are Open Game Content as defined by the Open Game License v1.0a, reproduced below.

---

## OPEN GAME LICENSE Version 1.0a

The following text is the property of Wizards of the Coast, Inc. and is Copyright 2000 Wizards of the Coast, Inc ("Wizards"). All Rights Reserved.

### 1. Definitions

**(a) "Contributors"** means the copyright and/or trademark owners who have contributed Open Game Content;

**(b) "Derivative Material"** means copyrighted material including derivative works and translations (including into other computer languages), potation, modification, correction, addition, extension, upgrade, improvement, compilation, abridgment or other form in which an existing work may be recast, transformed or adapted;

**(c) "Distribute"** means to reproduce, license, rent, lease, sell, broadcast, publicly display, transmit or otherwise distribute;

**(d) "Open Game Content"** means the game mechanic and includes the methods, procedures, processes and routines to the extent such content does not embody the Product Identity and is an enhancement over the prior art and any additional content clearly identified as Open Game Content by the Contributor, and means any work covered by this License, including translations and derivative works under copyright law, but specifically excludes Product Identity;

**(e) "Product Identity"** means product and product line names, logos and identifying marks including trade dress; artifacts; creatures characters; stories, storylines, plots, thematic elements, dialogue, incidents, language, artwork, symbols, designs, depictions, likenesses, formats, poses, concepts, themes and graphic, photographic and other visual or audio representations; names and descriptions of characters, spells, enchantments, personalities, teams, personas, likenesses and special abilities; places, locations, environments, creatures, equipment, magical or supernatural abilities or effects, logos, symbols, or graphic designs; and any other trademark or registered trademark clearly identified as Product identity by the owner of the Product Identity, and which specifically excludes the Open Game Content;

**(f) "Trademark"** means the logos, names, mark, sign, motto, designs that are used by a Contributor to identify itself or its products or the associated products contributed to the Open Game License by the Contributor;

**(g) "Use", "Used" or "Using"** means to use, Distribute, copy, edit, format, modify, translate and otherwise create Derivative Material of Open Game Content;

**(h) "You" or "Your"** means the licensee in terms of this agreement.

### 2. The License

This License applies to any Open Game Content that contains a notice indicating that the Open Game Content may only be Used under and in terms of this License. You must affix such a notice to any Open Game Content that you Use. No terms may be added to or subtracted from this License except as described by the License itself. No other terms or conditions may be applied to any Open Game Content distributed using this License.

### 3. Offer and Acceptance

By Using the Open Game Content You indicate Your acceptance of the terms of this License.

### 4. Grant and Consideration

In consideration for agreeing to use this License, the Contributors grant You a perpetual, worldwide, royalty-free, non-exclusive license with the exact terms of this License to Use, the Open Game Content.

### 5. Representation of Authority to Contribute

If You are contributing original material as Open Game Content, You represent that Your Contributions are Your original creation and/or You have sufficient rights to grant the rights conveyed by this License.

### 6. Notice of License Copyright

You must update the COPYRIGHT NOTICE portion of this License to include the exact text of the COPYRIGHT NOTICE of any Open Game Content You are copying, modifying or distributing, and You must add the title, the copyright date, and the copyright holder's name to the COPYRIGHT NOTICE of any original Open Game Content you Distribute.

{{pageNumber,auto}}
{{footnote Legal Notices}}
\page

### 7. Use of Product Identity

You agree not to Use any Product Identity, including as an indication as to compatibility, except as expressly licensed in another, independent Agreement with the owner of each element of that Product Identity. You agree not to indicate compatibility or co-adaptability with any Trademark or Registered Trademark in conjunction with a work containing Open Game Content except as expressly licensed in another, independent Agreement with the owner of such Trademark or Registered Trademark. The use of any Product Identity in Open Game Content does not constitute a challenge to the ownership of that Product Identity. The owner of any Product Identity used in Open Game Content shall retain all rights, title and interest in and to that Product Identity.

### 8. Identification

If you distribute Open Game Content You must clearly indicate which portions of the work that you are distributing are Open Game Content.

### 9. Updating the License

Wizards or its designated Agents may publish updated versions of this License. You may use any authorized version of this License to copy, modify and distribute any Open Game Content originally distributed under any version of this License.

### 10. Copy of this License

You MUST include a copy of this License with every copy of the Open Game Content You Distribute.

### 11. Use of Contributor Credits

You may not market or advertise the Open Game Content using the name of any Contributor unless You have written permission from the Contributor to do so.

### 12. Inability to Comply

If it is impossible for You to comply with any of the terms of this License with respect to some or all of the Open Game Content due to statute, judicial order, or governmental regulation then You may not Use any Open Game Material so affected.

### 13. Termination

This License will terminate automatically if You fail to comply with all terms herein and fail to cure such breach within 30 days of becoming aware of the breach. All sublicenses shall survive the termination of this License.

### 14. Reformation

If any provision of this License is held to be unenforceable, such provision shall be reformed only to the extent necessary to make it enforceable.

### 15. Copyright Notice

**Open Game License v 1.0a** Copyright 2000, Wizards of the Coast, LLC.

**System Reference Document 5.1** Copyright 2016, Wizards of the Coast, Inc.; Authors Mike Mearls, Jeremy Crawford, Chris Perkins, Rodney Thompson, Peter Lee, James Wyatt, Robert J. Schwalb, Bruce R. Cordell, Chris Sims, and Steve Townshend, based on original material by E. Gary Gygax and Dave Arneson.

**Shattered Oaths: Campaign Guide** Copyright 2026, Janky Games LLC; Author Jason Scheponik.

## End of License

{{pageNumber,auto}}
{{footnote Legal Notices}}
\page

{{backCover,wide}}

# Shattered Oaths

*What happens when a hero's oath conflicts with a hero's heart?*
___

:
**Lord Corvus Blackwood** watched his family burn. The nobles who ordered it were never punished. Now, as **Lord Shadows**, he commands an army of the wronged and vengeful. 
:
His cause is just. His methods are monstrous.
:
In **Shattered Oaths**, you will face impossible choices:
- Can you condemn a man who fights for justice?
- Can you defend a kingdom that committed atrocities?
- How many innocents must die before the guilty pay?
- What does heroism mean when there are no clear heroes?

:
This is not a story of good versus evil. This is a story of **pain versus pain**, **justice versus mercy**, and the terrible price of doing what's right.
:
*When every oath you've sworn pulls you in different directions, which one do you break?*

![background](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-final-battle.png){position:absolute,bottom:0,left:0,height:100%}

{{logo

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/janky-games-llc-logo.png){position:absolute,left:50px}

![](https://homebrewery.naturalcrit.com/assets/naturalCritLogoWhite.svg){position:absolute,right:110px}
 :: 
 ::
Homebrewery.Naturalcrit.com
}}

\page