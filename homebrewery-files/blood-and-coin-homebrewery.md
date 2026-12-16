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
    color: gol;         /* Fixed typo from 'gol' */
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

.page#p24:after, .page#p25:after, .page#p26:after {
  background-image: none;
}
  
</style>

{{frontCover}}




{{banner 5th Edition Compatible Campaign}}

{{footnote
The Morally Gray Campaign | Everyone has a price
}}

![bc_campaign_cover](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/tirvandor-cover-blood-and-coin-campaign.jpg){position:absolute,top:0px,left:0px,width:100%}

\page

{{insideCover}}

# Blood & Coin
## Campaign Guide
___

**A 5th Edition Campaign for Levels 1-15**

*You're not heroes. You're professionals.*

![bc_banner](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/banners/tirvandor-banner-blood-and-coin.png){position:absolute,top:280px,left:0px,height:500px,width:110%}

{{padding-top:465px}}

#### Copyright & Attribution

**Tirvandor Blood & Coin Campaign Guide**

Copyright © 2025 Jason "Mixologee" Scheponik. All rights reserved.

All original content including world lore, characters, locations, storylines, and artwork are the exclusive property of the author.

#### Attribution

This work includes material taken from the System Reference Document 5.1 (SRD 5.2) by Wizards of the Coast LLC and available at https://www.dndbeyond.com/srd.

The SRD 5.2 is licensed under the Creative Commons Attribution 4.0 International License available at https://creativecommons.org/licenses/by/4.0/legalcode.

#### Product Identity

The following are designated as Product Identity: Tirvandor, all proper names of characters, locations, organizations, and factions; all storylines, plots, and narrative elements; all original artwork and maps; the Seven Ascended concept; the Seven Bound Ancients concept; all original magic items; the Worldrend event and timeline; all campaign content.

{{skipCounting}}
\page
{{toc,wide
# Contents

- ### [{{ Introduction}}{{ 9}}](#p11)
  - #### [{{ Campaign Overview}}{{ 9}}](#p11)
    - [{{ Campaign Themes}}{{ 9}}](#p11)
    - [{{ Tone}}{{ 9}}](#p11)
    - [{{ Level Progression}}{{ 9}}](#p11)
    - [{{ The Western Conflict}}{{ 9}}](#p11)
    - [{{ Relationship to Shattered Oaths Campaign}}{{ 9}}](#p11)
- ### [{{ Blood & Coin: Act I - Blood for Coin}}{{ 10}}](#p12)
  - #### [{{ The Morally Gray Campaign - Levels 1-5}}{{ 10}}](#p12)
  - #### [{{ Act I Overview}}{{ 10}}](#p12)
    - [{{ The Premise}}{{ 10}}](#p12)
    - [{{ What Act I Teaches}}{{ 10}}](#p12)
    - [{{ Starting Setup}}{{ 10}}](#p12)
  - #### [{{ Crossroads - The Mercenary Town}}{{ 10}}](#p12)
    - [{{ Overview}}{{ 10}}](#p12)
    - [{{ Key Locations}}{{ 11}}](#p13)
    - [{{ Factions in Crossroads}}{{ 11}}](#p13)
  - #### [{{ Quest 1.1: Welcome to Crossroads}}{{ 12}}](#p14)
    - [{{ Opening - Arrival at Crossroads}}{{ 12}}](#p14)
    - [{{ Scene 1: The Copper Dragon}}{{ 12}}](#p14)
    - [{{ Interaction: Lucky Finn's Advice}}{{ 12}}](#p14)
    - [{{ Scene 2: The Iron Guild Hall}}{{ 13}}](#p15)
    - [{{ Interaction: Varak's Offer}}{{ 13}}](#p15)
    - [{{ The Contract Board}}{{ 13}}](#p15)
    - [{{ Quest 1.1A: Rat Problem}}{{ 14}}](#p16)
    - [{{ Moral Choice}}{{ 14}}](#p16)
    - [{{ Returning to Varak}}{{ 15}}](#p17)
    - [{{ Quest 1.1B: Debt Collection}}{{ 15}}](#p17)
    - [{{ Returning to Vareth}}{{ 17}}](#p19)
    - [{{ Returning to Varak}}{{ 17}}](#p19)
    - [{{ Quest 1.1C: Caravan Guard}}{{ 17}}](#p19)
    - [{{ The Journey}}{{ 17}}](#p19)
    - [{{ Combat Tactics (If Fight Occurs)}}{{ 18}}](#p20)
    - [{{ Returning to Varak}}{{ 19}}](#p21)
  - #### [{{ Iron Guild Membership}}{{ 19}}](#p21)
    - [{{ Membership Benefits:}}{{ 19}}](#p21)
    - [{{ Alternative: Decline Membership}}{{ 19}}](#p21)
  - #### [{{ Transition to Quest 1.2}}{{ 20}}](#p22)
    - [{{ The Next Contract}}{{ 20}}](#p22)
  - #### [{{ DM Guidance Notes}}{{ 20}}](#p22)
    - [{{ Quest 1.1 Design Philosophy}}{{ 20}}](#p22)
    - [{{ Adapting to Player Choices}}{{ 20}}](#p22)
    - [{{ Pacing Notes}}{{ 20}}](#p22)
    - [{{ Difficulty Adjustments}}{{ 20}}](#p22)
    - [{{ Branching Consequences}}{{ 21}}](#p23)
  - #### [{{ Quest 1.2: The Price of Loyalty}}{{ 21}}](#p23)
    - [{{ Quest Setup}}{{ 21}}](#p23)
    - [{{ The Competing Clients}}{{ 21}}](#p23)
    - [{{ Client A: Baron Darius Thornhill}}{{ 21}}](#p23)
    - [{{ Client B: Thomas Redwood}}{{ 22}}](#p24)
    - [{{ The Decision Moment}}{{ 22}}](#p24)
    - [{{ The Choice}}{{ 23}}](#p25)
    - [{{ Investigating The Truth}}{{ 23}}](#p25)
    - [{{ The Truth Revealed}}{{ 24}}](#p26)
  - #### [{{ Branching Paths}}{{ 24}}](#p26)
    - [{{ Path A: Working For The Baron}}{{ 24}}](#p26)
    - [{{ Path B: Working For Thomas}}{{ 25}}](#p27)
    - [{{ Path C: Mediation (Rare Success Path)}}{{ 27}}](#p29)
    - [{{ Path D: Refuse Both Contracts}}{{ 27}}](#p29)
  - #### [{{ Aftermath & Epilogue}}{{ 28}}](#p30)
    - [{{ Varak's Debrief}}{{ 28}}](#p30)
    - [{{ Reputation Impact}}{{ 28}}](#p30)
    - [{{ Quest Rewards Summary}}{{ 28}}](#p30)
    - [{{ Lingering Consequences}}{{ 28}}](#p30)
    - [{{ Level Up}}{{ 28}}](#p30)
  - #### [{{ DM Guidance: Quest 1.2}}{{ 28}}](#p30)
    - [{{ Key Themes}}{{ 28}}](#p30)
    - [{{ Running the Negotiation Scene}}{{ 28}}](#p30)
    - [{{ Combat Difficulty}}{{ 28}}](#p30)
    - [{{ Adjusting Difficulty}}{{ 29}}](#p31)
    - [{{ Moral Complexity Notes}}{{ 29}}](#p31)
    - [{{ Player Agency}}{{ 29}}](#p31)
  - #### [{{ Quest 1.3: BLOOD MONEY}}{{ 29}}](#p31)
    - [{{ Quest Setup}}{{ 29}}](#p31)
    - [{{ Client Presentation}}{{ 30}}](#p32)
    - [{{ The Military Advisor}}{{ 30}}](#p32)
    - [{{ The Decision Point}}{{ 31}}](#p33)
    - [{{ Investigation Phase}}{{ 31}}](#p33)
  - #### [{{ Branching Paths}}{{ 33}}](#p35)
    - [{{ Path A: Hunt the Red Wolf}}{{ 33}}](#p35)
    - [{{ Negotiation Paths}}{{ 34}}](#p36)
    - [{{ Combat Encounter (If Attacked)}}{{ 34}}](#p36)
    - [{{ Path B: Refuse Contract (Walk Away)}}{{ 35}}](#p37)
    - [{{ Path C: Expose The Consortium}}{{ 35}}](#p37)
    - [{{ Path D: Complete Contract (Deliver Her Head)}}{{ 36}}](#p38)
  - #### [{{ Aftermath & Rewards}}{{ 36}}](#p38)
    - [{{ Quest Completion Summary}}{{ 36}}](#p38)
    - [{{ Experience & Level Up}}{{ 36}}](#p38)
    - [{{ Reputation Tracking}}{{ 36}}](#p38)
    - [{{ NPC Outcomes}}{{ 36}}](#p38)
    - [{{ Long-Term Consequences (Act II)}}{{ 37}}](#p39)
  - #### [{{ DM Guidance: Quest 1.3}}{{ 37}}](#p39)
    - [{{ Key Themes}}{{ 37}}](#p39)
}}

{{skipCounting}}
\page

{{toc,wide
## Contents
  -
    - [{{ Running the Investigation}}{{ 37}}](#p39)
    - [{{ The Moral Dilemma}}{{ 37}}](#p39)
    - [{{ Combat Adjustments}}{{ 37}}](#p39)
    - [{{ Non-Combat Resolution}}{{ 37}}](#p39)
    - [{{ The Weight of Choice}}{{ 37}}](#p39)
  - #### [{{ DM Guidance: Quest 1.3 (continued)}}{{ 38}}](#p40)
    - [{{ Design Philosophy}}{{ 38}}](#p40)
    - [{{ Key DMing Points}}{{ 38}}](#p40)
    - [{{ Difficulty Adjustments}}{{ 38}}](#p40)
    - [{{ Roleplaying Elara}}{{ 38}}](#p40)
    - [{{ Common Player Questions}}{{ 38}}](#p40)
    - [{{ This Quest Tests:}}{{ 39}}](#p41)
  - #### [{{ Quest 1.4: The Black Ledger}}{{ 39}}](#p41)
    - [{{ Blood & Coin Campaign - Act I}}{{ 39}}](#p41)
    - [{{ Quest Setup}}{{ 39}}](#p41)
    - [{{ Lord Pembroke's Estate}}{{ 39}}](#p41)
    - [{{ Infiltration Options}}{{ 40}}](#p42)
    - [{{ The Complication: Whisper}}{{ 40}}](#p42)
    - [{{ The Black Ledger}}{{ 40}}](#p42)
    - [{{ Escape and Consequences}}{{ 40}}](#p42)
    - [{{ Quest Resolution}}{{ 41}}](#p43)
  - #### [{{ Quest 1.5: The Trial}}{{ 41}}](#p43)
    - [{{ Blood & Coin Campaign - Act I Finale}}{{ 41}}](#p43)
    - [{{ Quest Setup}}{{ 41}}](#p43)
    - [{{ Marcus Blackwood's Situation}}{{ 41}}](#p43)
    - [{{ The Three Days Before Trial}}{{ 42}}](#p44)
    - [{{ The Trial}}{{ 42}}](#p44)
    - [{{ Trial Mechanics}}{{ 42}}](#p44)
    - [{{ Verdict and Consequences}}{{ 43}}](#p45)
    - [{{ Alternative Paths}}{{ 43}}](#p45)
    - [{{ Quest Resolution}}{{ 43}}](#p45)
- ### [{{ Blood & Coin: Act II - Power Plays}}{{ 44}}](#p46)
  - #### [{{ Quest 2.1: The Recruiters}}{{ 44}}](#p46)
  - #### [{{ Blood & Coin Campaign - Act II Opening}}{{ 44}}](#p46)
  - #### [{{ Quest Setup}}{{ 44}}](#p46)
  - #### [{{ The Three Messages}}{{ 44}}](#p46)
    - [{{ Message 1: Royal Seal}}{{ 44}}](#p46)
    - [{{ Message 2: Republican Paper}}{{ 44}}](#p46)
    - [{{ Message 3: Blank Envelope}}{{ 44}}](#p46)
  - #### [{{ The Wayward Inn}}{{ 44}}](#p46)
    - [{{ Location}}{{ 44}}](#p46)
  - #### [{{ Meeting 1: Commander Helena Dawnblade (Noon)}}{{ 45}}](#p47)
    - [{{ The Setting}}{{ 45}}](#p47)
    - [{{ Dawnblade's Pitch}}{{ 46}}](#p48)
    - [{{ Questions & Answers}}{{ 46}}](#p48)
    - [{{ Dawnblade's Secret Agenda}}{{ 46}}](#p48)
  - #### [{{ Meeting 2: Envoy Marcus Valen (2pm)}}{{ 46}}](#p48)
    - [{{ The Setting}}{{ 46}}](#p48)
    - [{{ Valen's Pitch}}{{ 47}}](#p49)
    - [{{ Questions & Answers}}{{ 48}}](#p50)
    - [{{ Valen's Secret Agenda}}{{ 48}}](#p50)
  - #### [{{ Meeting 3: Corvus Blackwood (4pm)}}{{ 48}}](#p50)
    - [{{ The Setting}}{{ 48}}](#p50)
    - [{{ Corvus's Pitch}}{{ 50}}](#p52)
    - [{{ Questions & Answers}}{{ 50}}](#p52)
    - [{{ Corvus's Secret Agenda}}{{ 50}}](#p52)
  - #### [{{ The Investigation Phase}}{{ 51}}](#p53)
    - [{{ Gathering Information}}{{ 51}}](#p53)
    - [{{ Information Gathering Results}}{{ 51}}](#p53)
    - [{{ Talking to Act I NPCs}}{{ 51}}](#p53)
  - #### [{{ The Choice}}{{ 52}}](#p54)
    - [{{ Option 1: JOIN THALDROS}}{{ 52}}](#p54)
    - [{{ Option 2: JOIN AETHORIA}}{{ 52}}](#p54)
    - [{{ Option 3: Join The Unbound}}{{ 52}}](#p54)
    - [{{ Option 4: PLAY MULTIPLE SIDES (Double/Triple Agent)}}{{ 52}}](#p54)
    - [{{ Option 5: REFUSE ALL}}{{ 52}}](#p54)
  - #### [{{ Rewards}}{{ 53}}](#p55)
  - #### [{{ DM Guidance}}{{ 53}}](#p55)
    - [{{ Running the Three Meetings}}{{ 53}}](#p55)
    - [{{ If Players Try to Delay}}{{ 53}}](#p55)
    - [{{ If Players Can't Agree}}{{ 53}}](#p55)
    - [{{ The "Right" Choice}}{{ 53}}](#p55)
  - #### [{{ Transition to Quest 2.2}}{{ 53}}](#p55)
  - #### [{{ Quest 2.2: The First Mission}}{{ 53}}](#p55)
  - #### [{{ Blood & Coin Campaign - Act II}}{{ 53}}](#p55)
  - #### [{{ Quest Structure}}{{ 53}}](#p55)
  - #### [{{ Quest 2.2-T: The Convoy}}{{ 53}}](#p55)
  - #### [{{ Thaldros Mission}}{{ 53}}](#p55)
    - [{{ Mission Briefing}}{{ 53}}](#p55)
    - [{{ The Payment}}{{ 54}}](#p56)
    - [{{ Travel to Greymarch Valley}}{{ 54}}](#p56)
    - [{{ The Truth}}{{ 54}}](#p56)
    - [{{ Confrontation}}{{ 55}}](#p57)
    - [{{ The Moral Choice}}{{ 55}}](#p57)
    - [{{ Aftermath}}{{ 56}}](#p58)
  - #### [{{ Quest 2.2-A: The Defector}}{{ 57}}](#p59)
  - #### [{{ Aethoria Mission}}{{ 57}}](#p59)
    - [{{ Mission Briefing}}{{ 57}}](#p59)
    - [{{ The Payment}}{{ 57}}](#p59)
    - [{{ Travel to Thornfield Manor}}{{ 57}}](#p59)
    - [{{ Thornfield Manor}}{{ 58}}](#p60)
    - [{{ Meeting General Thorne}}{{ 58}}](#p60)
    - [{{ General Marcus Thorne}}{{ 58}}](#p60)
}}
{{skipCounting}}
\page
{{toc,wide
## Contents
  -
    - [{{ The Escape}}{{ 58}}](#p60)
    - [{{ The Riverside Survivors}}{{ 59}}](#p61)
    - [{{ The Moral Choice}}{{ 59}}](#p61)
    - [{{ Aftermath}}{{ 60}}](#p62)
  - #### [{{ Quest 2.2-U: The Component}}{{ 61}}](#p63)
  - #### [{{ Unbound Mission}}{{ 61}}](#p63)
    - [{{ Mission Briefing}}{{ 61}}](#p63)
    - [{{ The Payment}}{{ 61}}](#p63)
    - [{{ Travel to the Vault of Whispers}}{{ 61}}](#p63)
    - [{{ The Vault of Whispers}}{{ 62}}](#p64)
    - [{{ Vault Entry}}{{ 62}}](#p64)
    - [{{ Vault Interior - The Halls of Whispers}}{{ 62}}](#p64)
    - [{{ The Vault Guardian}}{{ 63}}](#p65)
    - [{{ The Component}}{{ 63}}](#p65)
    - [{{ The Moral Choice}}{{ 63}}](#p65)
    - [{{ Aftermath}}{{ 64}}](#p66)
  - #### [{{ Multiple Factions Option}}{{ 65}}](#p67)
    - [{{ The Juggling Act}}{{ 65}}](#p67)
  - #### [{{ Quest Completion}}{{ 65}}](#p67)
    - [{{ Experience & Rewards}}{{ 65}}](#p67)
  - #### [{{ DM Guidance}}{{ 65}}](#p67)
    - [{{ Running Parallel Missions}}{{ 65}}](#p67)
    - [{{ No Right Answers}}{{ 65}}](#p67)
    - [{{ Consequences Matter}}{{ 65}}](#p67)
  - #### [{{ Transition to Quest 2.3}}{{ 65}}](#p67)
  - #### [{{ New Items For Compendium}}{{ 66}}](#p68)
    - [{{ World-Splitter Component #2}}{{ 66}}](#p68)
    - [{{ Ancient Vault Artifacts}}{{ 66}}](#p68)
  - #### [{{ Quest 2.3: The Double Cross}}{{ 66}}](#p68)
  - #### [{{ Blood & Coin Campaign - Act II}}{{ 66}}](#p68)
  - #### [{{ Quest Setup}}{{ 66}}](#p68)
  - #### [{{ The Revelation}}{{ 66}}](#p68)
  - #### [{{ If Working For Thaldros}}{{ 66}}](#p68)
  - #### [{{ The Document}}{{ 66}}](#p68)
  - #### [{{ The Meeting}}{{ 67}}](#p69)
    - [{{ Confrontation With Dawnblade}}{{ 68}}](#p70)
    - [{{ The CHOICE (Thaldros Path)}}{{ 68}}](#p70)
  - #### [{{ If Working For Aethoria}}{{ 69}}](#p71)
  - #### [{{ The Document}}{{ 69}}](#p71)
  - #### [{{ The Meeting}}{{ 69}}](#p71)
    - [{{ Confrontation With Valen}}{{ 69}}](#p71)
    - [{{ The CHOICE (Aethoria Path)}}{{ 69}}](#p71)
  - #### [{{ If Working For The Unbound}}{{ 70}}](#p72)
  - #### [{{ The Document}}{{ 70}}](#p72)
  - #### [{{ The Meeting}}{{ 71}}](#p73)
    - [{{ Confrontation With Corvus}}{{ 71}}](#p73)
    - [{{ The CHOICE (Unbound Path)}}{{ 72}}](#p74)
  - #### [{{ Universal Elements (All Paths)}}{{ 73}}](#p75)
    - [{{ Regardless of faction, this quest includes:}}{{ 73}}](#p75)
  - #### [{{ Aftermath}}{{ 73}}](#p75)
  - #### [{{ Level Up}}{{ 74}}](#p76)
  - #### [{{ New NPCs For Compendium}}{{ 74}}](#p76)
  - #### [{{ DM Guidance}}{{ 74}}](#p76)
    - [{{ Running The Betrayal}}{{ 74}}](#p76)
    - [{{ The Confrontation Scene}}{{ 74}}](#p76)
    - [{{ Player Agency}}{{ 74}}](#p76)
    - [{{ Consequences}}{{ 74}}](#p76)
  - #### [{{ Transition to QUEST 2.4}}{{ 74}}](#p76)
  - #### [{{ Quest 2.4: The Heist}}{{ 74}}](#p76)
  - #### [{{ Blood & Coin Campaign - Act II}}{{ 74}}](#p76)
  - #### [{{ Quest Setup}}{{ 75}}](#p77)
  - #### [{{ The Royal Vault}}{{ 75}}](#p77)
    - [{{ Location}}{{ 75}}](#p77)
  - #### [{{ The Mission Briefing}}{{ 75}}](#p77)
    - [{{ If Working For Thaldros:}}{{ 75}}](#p77)
    - [{{ If Working For Aethoria:}}{{ 75}}](#p77)
    - [{{ If Working For Unbound:}}{{ 75}}](#p77)
    - [{{ IF INDEPENDENT:}}{{ 75}}](#p77)
  - #### [{{ Phase 1: Intelligence Gathering}}{{ 75}}](#p77)
    - [{{ Research Checks}}{{ 75}}](#p77)
    - [{{ Casing The Vault}}{{ 76}}](#p78)
    - [{{ Gathering Specialists}}{{ 76}}](#p78)
  - #### [{{ The Rival Teams}}{{ 76}}](#p78)
    - [{{ Team 1: The Shadows (Professional Thieves)}}{{ 76}}](#p78)
    - [{{ Team 2: The Fanatics (Unbound Cultists)}}{{ 76}}](#p78)
    - [{{ Team 3: The Betrayers (Your Former Faction)}}{{ 76}}](#p78)
  - #### [{{ Phase 2: The Plan}}{{ 77}}](#p79)
    - [{{ Four Approaches}}{{ 77}}](#p79)
  - #### [{{ Phase 3: The Infiltration}}{{ 77}}](#p79)
    - [{{ Getting Inside}}{{ 77}}](#p79)
  - #### [{{ Phase 4: The Vault}}{{ 78}}](#p80)
    - [{{ Level 1-4: Upper Levels}}{{ 78}}](#p80)
    - [{{ Level 5: The Inner Vault}}{{ 78}}](#p80)
  - #### [{{ The Three-Way Encounter}}{{ 78}}](#p80)
  - #### [{{ Multi-Faction Combat}}{{ 78}}](#p80)
    - [{{ Enemy: The Shadows}}{{ 78}}](#p80)
    - [{{ Enemy: The Fanatics}}{{ 78}}](#p80)
    - [{{ Enemy: The Revenge Squad}}{{ 78}}](#p80)
    - [{{ Enemy: The Vault Guardian}}{{ 79}}](#p81)
  - #### [{{ The Heist Chaos}}{{ 79}}](#p81)
    - [{{ Possible Actions}}{{ 79}}](#p81)
  - #### [{{ The Targets}}{{ 80}}](#p82)
    - [{{ Primary Targets}}{{ 80}}](#p82)
}}
{{skipCounting}}
\page
{{toc,wide
## Contents
  -
    - [{{ Secondary Targets}}{{ 80}}](#p82)
    - [{{ Magic Items Available}}{{ 80}}](#p82)
  - #### [{{ The Discovery}}{{ 80}}](#p82)
  - #### [{{ The Choice}}{{ 80}}](#p82)
  - #### [{{ The Escape}}{{ 81}}](#p83)
    - [{{ Getting Out}}{{ 81}}](#p83)
  - #### [{{ Aftermath}}{{ 81}}](#p83)
    - [{{ The DECISION}}{{ 81}}](#p83)
  - #### [{{ Rewards}}{{ 81}}](#p83)
  - #### [{{ Level Up}}{{ 82}}](#p84)
  - #### [{{ Transition to QUEST 2.5}}{{ 82}}](#p84)
  - #### [{{ Quest 2.5: The Breaking Point}}{{ 82}}](#p84)
  - #### [{{ Blood & Coin Campaign - Act II Finale}}{{ 82}}](#p84)
  - #### [{{ Quest Setup}}{{ 82}}](#p84)
  - #### [{{ The Five Possible Outcomes}}{{ 82}}](#p84)
  - #### [{{ Opening Scene: The Summons}}{{ 82}}](#p84)
    - [{{ Message From Thaldros}}{{ 82}}](#p84)
    - [{{ Message From Aethoria}}{{ 83}}](#p85)
    - [{{ Message From The Unbound}}{{ 83}}](#p85)
  - #### [{{ The Choice Point}}{{ 83}}](#p85)
  - #### [{{ Path 1: Thaldros Victory}}{{ 83}}](#p85)
  - #### [{{ The Battle}}{{ 83}}](#p85)
    - [{{ Deployment}}{{ 83}}](#p85)
    - [{{ Phase 1: The CHARGE}}{{ 83}}](#p85)
    - [{{ Phase 2: The PURSUIT}}{{ 83}}](#p85)
    - [{{ Phase 3: The Final Stand}}{{ 83}}](#p85)
    - [{{ Outcome: Thaldros Victory}}{{ 84}}](#p86)
  - #### [{{ Path 2: Aethoria Victory}}{{ 84}}](#p86)
  - #### [{{ The Defense}}{{ 84}}](#p86)
    - [{{ Deployment}}{{ 84}}](#p86)
    - [{{ Phase 1: The DEFENSE}}{{ 84}}](#p86)
    - [{{ Phase 2: The COUNTER-ATTACK}}{{ 84}}](#p86)
    - [{{ Phase 3: The ROUT}}{{ 84}}](#p86)
    - [{{ Outcome: Aethoria Victory}}{{ 85}}](#p87)
  - #### [{{ Path 3: Unbound Apocalypse}}{{ 85}}](#p87)
  - #### [{{ The Heist During Battle}}{{ 85}}](#p87)
    - [{{ The Plan}}{{ 85}}](#p87)
    - [{{ Phase 1: STEAL COMPONENT #4 (Thaldros King)}}{{ 85}}](#p87)
    - [{{ Phase 2: STEAL COMPONENT #5 (Rebel General)}}{{ 85}}](#p87)
    - [{{ Phase 3: The RITUAL}}{{ 85}}](#p87)
    - [{{ The Final Choice}}{{ 85}}](#p87)
  - #### [{{ Path 4: Peace Achieved}}{{ 87}}](#p89)
  - #### [{{ The Diplomatic Mission}}{{ 87}}](#p89)
    - [{{ The CHALLENGE}}{{ 87}}](#p89)
    - [{{ Phase 1: Expose The Conspiracy}}{{ 87}}](#p89)
    - [{{ Phase 2: Negotiation}}{{ 87}}](#p89)
    - [{{ Negotiation Rounds}}{{ 87}}](#p89)
    - [{{ Phase 3: Assassination Attempts}}{{ 87}}](#p89)
    - [{{ Outcome: Peace Achieved}}{{ 88}}](#p90)
  - #### [{{ Path 5: Total War}}{{ 88}}](#p90)
  - #### [{{ The Stalemate}}{{ 88}}](#p90)
    - [{{ Phase 1-3: Endless Battle}}{{ 88}}](#p90)
    - [{{ Outcome: Total War}}{{ 88}}](#p90)
  - #### [{{ Act II Ending}}{{ 88}}](#p90)
  - #### [{{ Level Up & Transition}}{{ 88}}](#p90)
  - #### [{{ Closing Epilogues: Paths A, B, C and E}}{{ 89}}](#p91)
    - [{{ Path A: Thaldros Victory}}{{ 89}}](#p91)
    - [{{ Path B: Aethoria Victory}}{{ 89}}](#p91)
    - [{{ Path C: Unbound Apocalypse}}{{ 89}}](#p91)
    - [{{ Path E: Total War}}{{ 89}}](#p91)
  - #### [{{ Act II Complete Summary}}{{ 90}}](#p92)
    - [{{ What PCs Accomplished:}}{{ 90}}](#p92)
    - [{{ Total Possible Gold (Act II):}}{{ 90}}](#p92)
    - [{{ Reputation Earned:}}{{ 90}}](#p92)
    - [{{ Act III Setup:}}{{ 90}}](#p92)
  - #### [{{ DM Guidance}}{{ 90}}](#p92)
    - [{{ Running the Finale}}{{ 90}}](#p92)
    - [{{ The Five Outcomes}}{{ 90}}](#p92)
    - [{{ Player Agency}}{{ 90}}](#p92)
  - #### [{{ Transition to Act III}}{{ 90}}](#p92)
- ### [{{ Blood & Coin: Act III - Empire of Ashes}}{{ 90}}](#p92)
  - #### [{{ Quest 3.1: The Peacekeepers}}{{ 90}}](#p92)
  - #### [{{ Blood & Coin Campaign - Act III (Peace Path)}}{{ 90}}](#p92)
  - #### [{{ Act III Opening}}{{ 90}}](#p92)
  - #### [{{ The Three Crises}}{{ 91}}](#p93)
  - #### [{{ Crisis 1: The Border Incident}}{{ 91}}](#p93)
    - [{{ Arrival}}{{ 91}}](#p93)
    - [{{ Investigation}}{{ 91}}](#p93)
    - [{{ The TRUTH}}{{ 91}}](#p93)
    - [{{ The RESOLUTION}}{{ 91}}](#p93)
  - #### [{{ Crisis 2: The Trade Dispute}}{{ 92}}](#p94)
    - [{{ The SITUATION}}{{ 92}}](#p94)
    - [{{ Investigation}}{{ 92}}](#p94)
    - [{{ The TRUTH}}{{ 92}}](#p94)
    - [{{ The RESOLUTION}}{{ 92}}](#p94)
  - #### [{{ Crisis 3: The Assassination Attempt}}{{ 93}}](#p95)
    - [{{ The SCENE}}{{ 93}}](#p95)
    - [{{ Investigation}}{{ 93}}](#p95)
    - [{{ The TRUTH}}{{ 93}}](#p95)
    - [{{ The RESOLUTION}}{{ 93}}](#p95)
  - #### [{{ The Pattern}}{{ 94}}](#p96)
  - #### [{{ Aftermath}}{{ 94}}](#p96)
  - #### [{{ Rewards}}{{ 94}}](#p96)
}}
{{skipCounting}}
\page
{{toc,wide
## Contents

  - #### [{{ Level Up}}{{ 94}}](#p96)
  - #### [{{ DM Guidance}}{{ 94}}](#p96)
    - [{{ Running Multiple Crises}}{{ 94}}](#p96)
    - [{{ The Investigation Layer}}{{ 94}}](#p96)
    - [{{ Peace is Hard}}{{ 94}}](#p96)
  - #### [{{ Transition to Quest 3.2}}{{ 95}}](#p97)
  - #### [{{ Quest 3.2: The Underground}}{{ 95}}](#p97)
  - #### [{{ Blood & Coin Campaign - Act III (Peace Path)}}{{ 95}}](#p97)
  - #### [{{ Quest Setup}}{{ 95}}](#p97)
  - #### [{{ The Hunt Structure}}{{ 95}}](#p97)
  - #### [{{ Phase 1: Cell Alpha (Urban Terrorists)}}{{ 95}}](#p97)
    - [{{ Intelligence Gathering}}{{ 95}}](#p97)
    - [{{ The SAFEHOUSE}}{{ 95}}](#p97)
    - [{{ Approach Options}}{{ 95}}](#p97)
    - [{{ The Intelligence}}{{ 96}}](#p98)
    - [{{ The CHOICE}}{{ 96}}](#p98)
  - #### [{{ Phase 2: Cell Beta (Border Guerrillas)}}{{ 96}}](#p98)
    - [{{ The Journey}}{{ 96}}](#p98)
    - [{{ The Old Thornwood Camp}}{{ 96}}](#p98)
    - [{{ Reconnaissance}}{{ 96}}](#p98)
    - [{{ Approach Options}}{{ 97}}](#p99)
    - [{{ The INTELLIGENCE}}{{ 98}}](#p100)
  - #### [{{ Phase 3: Cell Gamma (Leadership)}}{{ 98}}](#p100)
    - [{{ The DESCENT}}{{ 98}}](#p100)
    - [{{ Infiltration Options}}{{ 98}}](#p100)
    - [{{ The PROPHET}}{{ 99}}](#p101)
    - [{{ The CONFRONTATION}}{{ 99}}](#p101)
    - [{{ The Final Choice}}{{ 100}}](#p102)
  - #### [{{ Operation Collapse}}{{ 100}}](#p102)
  - #### [{{ Aftermath}}{{ 100}}](#p102)
  - #### [{{ Rewards}}{{ 100}}](#p102)
  - #### [{{ Level Up}}{{ 101}}](#p103)
  - #### [{{ Transition to QUEST 3.3}}{{ 101}}](#p103)
  - #### [{{ Quest 3.3: The Alliance}}{{ 101}}](#p103)
  - #### [{{ Blood & Coin Campaign - Act III (Peace Path)}}{{ 101}}](#p103)
  - #### [{{ Quest Setup}}{{ 101}}](#p103)
  - #### [{{ The External Threat}}{{ 101}}](#p103)
    - [{{ The DREADHOST}}{{ 101}}](#p103)
  - #### [{{ The Intelligence}}{{ 101}}](#p103)
  - #### [{{ Phase 1: Forge The Alliance}}{{ 101}}](#p103)
    - [{{ The Political Challenge}}{{ 101}}](#p103)
    - [{{ Challenge 1: Unified Command}}{{ 102}}](#p104)
    - [{{ Challenge 2: Troop Integration}}{{ 102}}](#p104)
    - [{{ Challenge 3: Resource Allocation}}{{ 102}}](#p104)
  - #### [{{ Phase 2: The First Battle}}{{ 103}}](#p105)
    - [{{ The BATTLEFIELD}}{{ 103}}](#p105)
    - [{{ The Battle Structure}}{{ 103}}](#p105)
  - #### [{{ Phase 3: The Counter-Strategy}}{{ 104}}](#p106)
    - [{{ The Strategic Situation}}{{ 104}}](#p106)
  - #### [{{ Chosen Strategy: Decapitation Strike}}{{ 104}}](#p106)
    - [{{ The Plan}}{{ 104}}](#p106)
    - [{{ The Infiltration}}{{ 105}}](#p107)
  - #### [{{ Final Boss: The Dread King}}{{ 105}}](#p107)
    - [{{ Battle Phases}}{{ 106}}](#p108)
  - #### [{{ Aftermath}}{{ 106}}](#p108)
  - #### [{{ The Choice}}{{ 106}}](#p108)
  - #### [{{ Rewards}}{{ 106}}](#p108)
  - #### [{{ Level Up}}{{ 106}}](#p108)
  - #### [{{ Transition to Quest 3.4}}{{ 107}}](#p109)
  - #### [{{ Quest 3.4: The Unification}}{{ 107}}](#p109)
  - #### [{{ Blood & Coin Campaign - Act III (Peace Path)}}{{ 107}}](#p109)
  - #### [{{ Quest Setup}}{{ 107}}](#p109)
  - #### [{{ The Voyage North}}{{ 107}}](#p109)
    - [{{ Day 1-2: Normal Sailing}}{{ 107}}](#p109)
    - [{{ Day 3: The Ice Field}}{{ 107}}](#p109)
    - [{{ DAY 4-5: The MARCH}}{{ 107}}](#p109)
  - #### [{{ The Frozen Kingdom}}{{ 107}}](#p109)
    - [{{ Investigation Phase}}{{ 107}}](#p109)
  - #### [{{ The Throne Room}}{{ 108}}](#p110)
    - [{{ The Trap}}{{ 108}}](#p110)
  - #### [{{ Final Boss: The Dread King (Empowered)}}{{ 108}}](#p110)
    - [{{ The Real Challenge}}{{ 108}}](#p110)
    - [{{ Battle Strategy}}{{ 108}}](#p110)
    - [{{ Alternative Approaches}}{{ 108}}](#p110)
  - #### [{{ Crown Destruction Scene}}{{ 109}}](#p111)
  - #### [{{ The Return}}{{ 109}}](#p111)
  - #### [{{ The Proposal}}{{ 109}}](#p111)
    - [{{ Option 1: REQUEST GOLD}}{{ 109}}](#p111)
    - [{{ Option 2: Propose Full Unification}}{{ 109}}](#p111)
    - [{{ Option 3: REJECT BOTH}}{{ 109}}](#p111)
    - [{{ Option 4: Make Specific Requests}}{{ 110}}](#p112)
  - #### [{{ Rewards}}{{ 110}}](#p112)
  - #### [{{ Level Up}}{{ 110}}](#p112)
  - #### [{{ The Epilogue Preview}}{{ 110}}](#p112)
  - #### [{{ New Items For Compendium}}{{ 110}}](#p112)
    - [{{ The Dread King's Staff}}{{ 110}}](#p112)
    - [{{ The DREAD CROWN (only if it survives Quest 3.4)}}{{ 110}}](#p112)
    - [{{ Ice Golem Heart}}{{ 110}}](#p112)
  - #### [{{ DM Guidance}}{{ 110}}](#p112)
    - [{{ Running the Final Dread King Fight}}{{ 110}}](#p112)
    - [{{ The Unification Proposal}}{{ 111}}](#p113)
    - [{{ Legacy Considerations}}{{ 111}}](#p113)
  - #### [{{ Transition to Quest 3.5}}{{ 111}}](#p113)
}}
{{skipCounting}}
\page
{{toc,wide
## Contents

  - #### [{{ Quest 3.5: The Mediator's Rest}}{{ 111}}](#p113)
  - #### [{{ Blood & Coin Campaign - Act III Finale (Peace Path)}}{{ 111}}](#p113)
  - #### [{{ Quest Setup}}{{ 111}}](#p113)
  - #### [{{ The Gathering}}{{ 111}}](#p113)
  - #### [{{ The Revelation}}{{ 111}}](#p113)
  - #### [{{ The Final Choice}}{{ 112}}](#p114)
    - [{{ Ending 1: Eternal Vigil}}{{ 112}}](#p114)
    - [{{ Ending 2: The Institution}}{{ 112}}](#p114)
    - [{{ Ending 3: Retirement}}{{ 112}}](#p114)
  - #### [{{ Personal Epilogues}}{{ 113}}](#p115)
    - [{{ Epilogue Scene for Each PC}}{{ 113}}](#p115)
  - #### [{{ The Reunion (20 Years Later)}}{{ 113}}](#p115)
  - #### [{{ The Final Summary}}{{ 113}}](#p115)
  - #### [{{ Rewards (Final)}}{{ 113}}](#p115)
  - #### [{{ The True Ending}}{{ 113}}](#p115)
  - #### [{{ Campaign Complete}}{{ 114}}](#p116)
  - #### [{{ Post-Campaign Options}}{{ 114}}](#p116)
    - [{{ Option A: Epilogue Adventures}}{{ 114}}](#p116)
    - [{{ Option B: NEXT GENERATION}}{{ 114}}](#p116)
    - [{{ Option C: ALTERNATE TIMELINE}}{{ 114}}](#p116)
    - [{{ Option D: TRUE ENDING}}{{ 114}}](#p116)
  - #### [{{ DM Notes: Delivering The Ending}}{{ 114}}](#p116)
  - #### [{{ Final Advice For DMs}}{{ 114}}](#p116)
  - #### [{{ Thank You}}{{ 115}}](#p117)
- ### [{{ Appendix A: Campaign NPCs}}{{ 116}}](#p118)
  - #### [{{ Quest 1.3: The Red Wolf}}{{ 118}}](#p120)
  - #### [{{ Quest 1.4: The Black Ledger}}{{ 119}}](#p121)
  - #### [{{ Quest 1.5: The Trial}}{{ 120}}](#p122)
  - #### [{{ Act II NPCs}}{{ 121}}](#p123)
  - #### [{{ Quest 2.1: The Recruiters}}{{ 121}}](#p123)
  - #### [{{ Quest 2.2: The First Mission}}{{ 123}}](#p125)
  - #### [{{ Quest 2.3: The Double Cross}}{{ 124}}](#p126)
  - #### [{{ Quest 2.5: The Breaking Point}}{{ 127}}](#p129)
  - #### [{{ Act III NPCs}}{{ 127}}](#p129)
  - #### [{{ Quest 3.1: The Peacekeepers}}{{ 127}}](#p129)
    - [{{ Captain Marcus Stone}}{{ 127}}](#p129)
    - [{{ Lieutenant Sara Brightwind}}{{ 127}}](#p129)
    - [{{ Admiral Viktor Seaworth}}{{ 127}}](#p129)
    - [{{ Diplomat Chen Aldermist}}{{ 127}}](#p129)
  - #### [{{ Quest 3.2: The Underground}}{{ 127}}](#p129)
  - #### [{{ Quest 3.3: The Alliance}}{{ 129}}](#p131)
  - #### [{{ Quest 3.4: The Unification}}{{ 130}}](#p132)
  - #### [{{ Quest 3.5: The Mediator's Rest}}{{ 130}}](#p132)
  - #### [{{ Quick Reference BY CR}}{{ 130}}](#p132)
- ### [{{ Appendix B: Magic Items}}{{ 130}}](#p132)
  - #### [{{ Act I Items}}{{ 130}}](#p132)
  - #### [{{ Quest 1.1: The Consortium Job}}{{ 130}}](#p132)
    - [{{ Elise's Glamoured Leather}}{{ 130}}](#p132)
    - [{{ Marcus's Family Shield}}{{ 131}}](#p133)
  - #### [{{ Quest 1.2: The Hunters}}{{ 131}}](#p133)
    - [{{ Kael's Poisoned Blades}}{{ 131}}](#p133)
    - [{{ Ring of Shadows}}{{ 131}}](#p133)
  - #### [{{ Quest 1.3: The Red Wolf}}{{ 131}}](#p133)
    - [{{ Red Wolf's Longbow}}{{ 131}}](#p133)
    - [{{ Cloak of the Thornwood}}{{ 131}}](#p133)
  - #### [{{ Quest 1.4: The Black Ledger}}{{ 131}}](#p133)
    - [{{ Lord Pembroke's Signet Ring}}{{ 131}}](#p133)
    - [{{ The Black Ledger (Quest Objective)}}{{ 131}}](#p133)
  - #### [{{ Quest 1.5: The Trial}}{{ 132}}](#p134)
    - [{{ Magistrate's Robes of Office}}{{ 132}}](#p134)
    - [{{ Scales of Justice (Court Artifact)}}{{ 132}}](#p134)
  - #### [{{ Act II Items}}{{ 132}}](#p134)
  - #### [{{ Quest 2.1: The Recruiters}}{{ 132}}](#p134)
    - [{{ The Dawnblade}}{{ 132}}](#p134)
    - [{{ Valen's Pendant of Eloquence}}{{ 132}}](#p134)
    - [{{ World-Splitter Component #1}}{{ 132}}](#p134)
  - #### [{{ Quest 2.2: The First Mission}}{{ 132}}](#p134)
    - [{{ World-Splitter Component #2 (Unbound Quest)}}{{ 132}}](#p134)
    - [{{ General Thorne's Plate Armor +1}}{{ 132}}](#p134)
  - #### [{{ Quest 2.3: The Double Cross}}{{ 133}}](#p135)
    - [{{ Infiltrator's Cloak}}{{ 133}}](#p135)
  - #### [{{ Quest 2.4: The Heist}}{{ 133}}](#p135)
    - [{{ World-Splitter Component #3 (Off-Screen Acquisition)}}{{ 133}}](#p135)
    - [{{ World-Splitter Component #4 (the Stone Crown)}}{{ 133}}](#p135)
    - [{{ Crown Jewels of Thaldros}}{{ 133}}](#p135)
    - [{{ Defender Longsword}}{{ 133}}](#p135)
    - [{{ Staff of Power}}{{ 133}}](#p135)
    - [{{ Ring of Spell Storing}}{{ 134}}](#p136)
    - [{{ Cloak of Invisibility}}{{ 134}}](#p136)
    - [{{ Amulet of Health}}{{ 134}}](#p136)
    - [{{ Belt of Giant Strength (Frost)}}{{ 134}}](#p136)
  - #### [{{ Quest 2.5: The Breaking Point}}{{ 134}}](#p136)
    - [{{ World-Splitter Component #5}}{{ 134}}](#p136)
  - #### [{{ Act III Items}}{{ 134}}](#p136)
  - #### [{{ Quest 3.2: The Underground}}{{ 134}}](#p136)
    - [{{ Elise's Scimitars of Vengeance}}{{ 134}}](#p136)
    - [{{ Component Fragment (from Prophet's defeat)}}{{ 134}}](#p136)
  - #### [{{ Quest 3.3: The Alliance}}{{ 135}}](#p137)
    - [{{ The Dread King's Staff}}{{ 135}}](#p137)
    - [{{ Necromancer Lord's Robes}}{{ 135}}](#p137)
  - #### [{{ Quest 3.4: The Unification}}{{ 135}}](#p137)
    - [{{ The Dread Crown (Phylactery)}}{{ 135}}](#p137)
    - [{{ Ice Golem Heart}}{{ 135}}](#p137)
    - [{{ Frozen Kingdom Treasures (various)}}{{ 135}}](#p137)
}}
{{skipCounting}}
\page
{{toc,wide
## Contents  
  - #### [{{ Quest 3.5: The Mediator's Rest}}{{ 136}}](#p138)
    - [{{ Peacekeepers' Badges}}{{ 136}}](#p138)
    - [{{ Monument Coins}}{{ 136}}](#p138)
  - #### [{{ Quick Reference Tables}}{{ 136}}](#p138)
  - #### [{{ By Rarity}}{{ 136}}](#p138)
  - #### [{{ Cursed Items}}{{ 136}}](#p138)
  - #### [{{ DM Notes}}{{ 136}}](#p138)
    - [{{ Item Balance:}}{{ 136}}](#p138)
    - [{{ Artifact Warnings:}}{{ 136}}](#p138)
    - [{{ Treasure Philosophy:}}{{ 136}}](#p138)
- ### [{{ Appendix C: Monsters}}{{ 137}}](#p139)
  - #### [{{ Standard Monsters Used}}{{ 137}}](#p139)
  - #### [{{ Custom/Modified Monsters}}{{ 137}}](#p139)
  - #### [{{ Act I Creatures}}{{ 137}}](#p139)
  - #### [{{ Act II Creatures}}{{ 138}}](#p140)
  - #### [{{ Act III Creatures}}{{ 139}}](#p141)
  - #### [{{ Undead Creatures (Act III)}}{{ 140}}](#p142)
    - [{{ Zombies (Quest 3.3, 3.4)}}{{ 140}}](#p142)
    - [{{ Skeleton Warriors (Quest 3.3, 3.4)}}{{ 140}}](#p142)
    - [{{ Wights (Quest 3.3, 3.4)}}{{ 140}}](#p142)
    - [{{ Wraiths (Quest 3.4)}}{{ 140}}](#p142)
  - #### [{{ Constructs}}{{ 141}}](#p143)
  - #### [{{ Special Encounters}}{{ 141}}](#p143)
    - [{{ Dreadhost Army (Quest 3.3)}}{{ 141}}](#p143)
  - #### [{{ Quick Reference by CR}}{{ 141}}](#p143)
  - #### [{{ DM Notes}}{{ 141}}](#p143)
    - [{{ Monster Usage Guidelines:}}{{ 141}}](#p143)
    - [{{ Scaling Encounters:}}{{ 141}}](#p143)
    - [{{ Moral Complexity:}}{{ 141}}](#p143)
- ### [{{ Appendix D: DM Quick Reference}}{{ 142}}](#p144)
    - [{{ CAMPAIGN STRUCTURE}}{{ 142}}](#p144)
  - #### [{{ QUICK SESSION BREAKDOWN}}{{ 142}}](#p144)
    - [{{ Quest 1.1: Welcome to Crossroads (Level 1, 1-2 sessions)}}{{ 142}}](#p144)
    - [{{ Quest 1.2: The Price of Loyalty (Level 2, 2-3 sessions)}}{{ 142}}](#p144)
    - [{{ Quest 1.3: Blood Money (Level 3, 2-3 sessions)}}{{ 142}}](#p144)
    - [{{ Quest 1.4: The Black Ledger (Level 4, 2-3 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 1.5: The Trial (Level 5, 2-3 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 2.1: The Recruiters (Level 6, 2-3 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 2.2: The First Mission (Level 7, 2-3 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 2.3: The Double Cross (Level 8, 3-4 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 2.4: The Heist (Level 9, 3-4 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 2.5: The Breaking Point (Level 10, 3-4 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 3.1: The Peacekeepers (Level 11, 2-3 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 3.2: The Underground (Level 12, 3-4 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 3.3: The Alliance (Level 13, 3-4 sessions)}}{{ 143}}](#p145)
    - [{{ Quest 3.4: The Unification (Level 14, 3-4 sessions)}}{{ 144}}](#p146)
    - [{{ Quest 3.5: The Mediator's Rest (Level 15, 2-3 sessions)}}{{ 144}}](#p146)
  - #### [{{ KEY NPCs AT-A-GLANCE}}{{ 144}}](#p146)
    - [{{ Act I - Crossroads}}{{ 144}}](#p146)
    - [{{ Act II - Faction Leaders}}{{ 144}}](#p146)
    - [{{ Act III - Final Conflict}}{{ 144}}](#p146)
  - #### [{{ IMPORTANT DCs}}{{ 144}}](#p146)
    - [{{ Social Encounters}}{{ 144}}](#p146)
    - [{{ Investigation & Exploration}}{{ 144}}](#p146)
    - [{{ Stealth & Infiltration}}{{ 144}}](#p146)
  - #### [{{ COMBAT ENCOUNTERS BY CR}}{{ 144}}](#p146)
    - [{{ Act I (Levels 1-5)}}{{ 144}}](#p146)
    - [{{ Act II (Levels 6-10)}}{{ 144}}](#p146)
    - [{{ Act III (Levels 11-15)}}{{ 145}}](#p147)
  - #### [{{ FACTION RELATIONSHIPS}}{{ 145}}](#p147)
    - [{{ Thaldros (Kingdom)}}{{ 145}}](#p147)
    - [{{ Aethoria (the Aethorian Harmony, backing the frontier rebels)}}{{ 145}}](#p147)
    - [{{ The Unbound}}{{ 145}}](#p147)
    - [{{ Thornwood Syndicate}}{{ 145}}](#p147)
    - [{{ Iron Guild}}{{ 145}}](#p147)
  - #### [{{ TREASURE & REWARDS SUMMARY}}{{ 145}}](#p147)
    - [{{ Act I (Levels 1-5)}}{{ 145}}](#p147)
    - [{{ Act II (Levels 6-10)}}{{ 145}}](#p147)
    - [{{ Act III (Levels 11-15)}}{{ 145}}](#p147)
    - [{{ Magic Items}}{{ 145}}](#p147)
  - #### [{{ KEY DECISION POINTS}}{{ 145}}](#p147)
    - [{{ Quest 1.5: The Trial}}{{ 145}}](#p147)
    - [{{ Quest 2.1: The Recruiters}}{{ 145}}](#p147)
    - [{{ Quest 2.5: Breaking Point}}{{ 145}}](#p147)
    - [{{ Quest 3.4: The Unification}}{{ 145}}](#p147)
  - #### [{{ SESSION PREP CHECKLIST}}{{ 146}}](#p148)
    - [{{ Before Each Session}}{{ 146}}](#p148)
    - [{{ During Session}}{{ 146}}](#p148)
    - [{{ After Session}}{{ 146}}](#p148)
  - #### [{{ CAMPAIGN THEMES}}{{ 146}}](#p148)
  - #### [{{ IMPROVISATION TIPS}}{{ 146}}](#p148)
    - [{{ When Players Go Off-Script}}{{ 146}}](#p148)
    - [{{ Adjusting Difficulty}}{{ 146}}](#p148)
    - [{{ Pacing}}{{ 146}}](#p148)
  - #### [{{ RANDOM ENCOUNTER TABLES}}{{ 146}}](#p148)
    - [{{ Act I Random Encounters (d10)}}{{ 146}}](#p148)
    - [{{ Act II Random Encounters (d10)}}{{ 146}}](#p148)
    - [{{ Act III Random Encounters (d10)}}{{ 147}}](#p149)
  - #### [{{ DETAILED CROSSROADS ENCOUNTERS}}{{ 147}}](#p149)
    - [{{ 1. THE CONTRACT DISPUTE}}{{ 147}}](#p149)
    - [{{ 2. THE DESPERATE VETERAN}}{{ 147}}](#p149)
    - [{{ 3. THE POISONED DRINK}}{{ 148}}](#p150)
}}
{{skipCounting}}
\page
{{toc,wide
## Contents
  -
    - [{{ 4. THE ARENA INVITATION}}{{ 148}}](#p150)
    - [{{ 5. THE GUILD SHAKEDOWN}}{{ 149}}](#p151)
    - [{{ 6. THE MIDNIGHT MESSAGE}}{{ 149}}](#p151)
  - #### [{{ COMBAT TACTICS BY ENEMY TYPE}}{{ 150}}](#p152)
    - [{{ Thugs (CR 1/2) & Bandits (CR 1/8)}}{{ 150}}](#p152)
    - [{{ City Watch (CR 1/8)}}{{ 150}}](#p152)
    - [{{ Assassins (CR 2-5)}}{{ 150}}](#p152)
    - [{{ Elite Guards (CR 5-8)}}{{ 150}}](#p152)
    - [{{ Undead (CR varies)}}{{ 150}}](#p152)
    - [{{ Necromancers (CR 12)}}{{ 150}}](#p152)
  - #### [{{ KEY ITEM QUICK REFERENCE}}{{ 150}}](#p152)
    - [{{ Common Quest Rewards}}{{ 150}}](#p152)
    - [{{ Uncommon Magic Items (Quests 1.3-2.1)}}{{ 150}}](#p152)
    - [{{ Rare Magic Items (Quests 2.2-3.1)}}{{ 150}}](#p152)
    - [{{ Very Rare Magic Items (Quests 3.2-3.4)}}{{ 151}}](#p153)
    - [{{ Legendary Items (Quests 3.2-3.5)}}{{ 151}}](#p153)
  - #### [{{ NPC STAT BLOCK QUICK REFERENCE}}{{ 151}}](#p153)
    - [{{ Varak Ironfist (CR 5)}}{{ 151}}](#p153)
    - [{{ Kael Shadowbane (CR 6)}}{{ 151}}](#p153)
    - [{{ Elara "Red Wolf" Thornwood (CR 7)}}{{ 151}}](#p153)
    - [{{ Commander Helena Dawnblade (CR 10)}}{{ 151}}](#p153)
    - [{{ Corvus Blackwood (CR 9/11/13)}}{{ 151}}](#p153)
    - [{{ Envoy Marcus Valen (CR 6)}}{{ 151}}](#p153)
  - #### [{{ STATUS EFFECT QUICK REFERENCE}}{{ 153}}](#p155)
    - [{{ Common Conditions}}{{ 153}}](#p155)
    - [{{ Exhaustion Levels}}{{ 153}}](#p155)
  - #### [{{ QUICK RULES REMINDERS}}{{ 153}}](#p155)
    - [{{ Action Economy}}{{ 153}}](#p155)
    - [{{ Advantage/Disadvantage}}{{ 153}}](#p155)
    - [{{ Cover}}{{ 153}}](#p155)
    - [{{ Stealth & Perception}}{{ 153}}](#p155)
  - #### [{{ DOWNTIME ACTIVITIES}}{{ 153}}](#p155)
    - [{{ Between Quests (1-7 days)}}{{ 153}}](#p155)
    - [{{ Between Acts (Weeks-Months)}}{{ 153}}](#p155)
  - #### [{{ NPC MOTIVATIONS & SECRETS}}{{ 154}}](#p156)
    - [{{ Act I NPCs}}{{ 154}}](#p156)
    - [{{ Act II Faction Leaders}}{{ 154}}](#p156)
  - #### [{{ MORAL DILEMMA EXAMPLES}}{{ 154}}](#p156)
    - [{{ Quest 1.2 Example}}{{ 154}}](#p156)
    - [{{ Quest 2.3 Example}}{{ 154}}](#p156)
    - [{{ Quest 3.2 Example}}{{ 154}}](#p156)
  - #### [{{ SESSION ZERO GUIDANCE}}{{ 154}}](#p156)
    - [{{ Set Expectations}}{{ 154}}](#p156)
    - [{{ Establish Safety Tools}}{{ 155}}](#p157)
    - [{{ Character Creation Guidelines}}{{ 155}}](#p157)
    - [{{ Party Cohesion}}{{ 155}}](#p157)
  - #### [{{ ALTERNATE ENDINGS OVERVIEW}}{{ 155}}](#p157)
    - [{{ Ending 1: Eternal Vigil}}{{ 155}}](#p157)
    - [{{ Ending 2: The Institution}}{{ 155}}](#p157)
    - [{{ Ending 3: Retirement}}{{ 155}}](#p157)
  - #### [{{ ADAPTING FOR YOUR TABLE}}{{ 155}}](#p157)
    - [{{ If Players Are More Heroic}}{{ 155}}](#p157)
    - [{{ If Players Are More Ruthless}}{{ 155}}](#p157)
    - [{{ If Players Are Stuck}}{{ 155}}](#p157)
    - [{{ If Campaign Going Off Rails}}{{ 155}}](#p157)
  - #### [{{ MEMORABLE MOMENTS TO CREATE}}{{ 155}}](#p157)
    - [{{ Act I Highlights}}{{ 155}}](#p157)
    - [{{ Act II Highlights}}{{ 156}}](#p158)
    - [{{ Act III Highlights}}{{ 156}}](#p158)
- ### [{{ Appendix E: Player Handouts}}{{ 157}}](#p159)
    - [{{ Crossroads Rumors}}{{ 157}}](#p159)
- ### [{{ Appendix F: Maps}}{{ 158}}](#p160)
    - [{{ Crossroads}}{{ 158}}](#p160)
    - [{{ Oleg's Warehouse}}{{ 159}}](#p161)
    - [{{ Forest Road Ambush}}{{ 160}}](#p162)
    - [{{ Elara's Cottage}}{{ 161}}](#p163)
    - [{{ Red Wolf's Bandit Camp}}{{ 162}}](#p164)
    - [{{ Pembroke Estate (Grounds + Ground Floor)}}{{ 163}}](#p165)
    - [{{ Pembroke Estate (Upper)}}{{ 164}}](#p166)
    - [{{ Courtroom / Trial Hall}}{{ 165}}](#p167)
    - [{{ Supply Convoy Route}}{{ 166}}](#p168)
    - [{{ Intelligence HQ / Safe House}}{{ 167}}](#p169)
    - [{{ Vault of Whispers (Entrance + Gallery)}}{{ 168}}](#p170)
    - [{{ Vault of Whispers (Bridge + Guardian)}}{{ 169}}](#p171)
    - [{{ Royal Vault Level 1 (Entry Hall)}}{{ 170}}](#p172)
    - [{{ Royal Vault Level 2 (Ward Zone)}}{{ 171}}](#p173)
    - [{{ Royal Vault Level 3 (Trap Gallery)}}{{ 172}}](#p174)
    - [{{ Royal Vault Level 4 (Puzzle Locks)}}{{ 173}}](#p175)
    - [{{ Royal Vault Level 5 (The Vault)}}{{ 174}}](#p176)
    - [{{ Judgment Border (Standoff)}}{{ 175}}](#p177)
    - [{{ Unbound Safehouse}}{{ 176}}](#p178)
    - [{{ Battlefield (Dreadhost Defense)}}{{ 177}}](#p179)
    - [{{ Frozen Kingdom (Dead City)}}{{ 178}}](#p180)
    - [{{ Dread King's Throne Room}}{{ 179}}](#p181)
    - [{{ The Mediator's Rest (Grand Hall)}}{{ 180}}](#p182)
- ### [{{ Legal Notices and Licenses}}{{ 181}}](#p183)
}}

{{skipCounting}}
\page

# Introduction

## Campaign Overview

**Blood & Coin** is a morally gray campaign where players take on the role of mercenaries navigating a world where everyone has a price and idealism gets you killed.

### **Campaign Themes**
- **Moral Ambiguity:** No clear heroes or villains
- **Consequences:** Every choice has repercussions
- **Survival:** Money matters, reputation matters more
- **Professional Ethics:** The code of the sellsword
- **Rising Stakes:** From street-level jobs to world-shaking events

### **Tone**
Gritty, realistic, consequences-driven. Violence is common but meaningful. Death is permanent. The world doesn't care about your intentions, only your actions.

### **Level Progression**
- **Act I (Levels 1-5):** Establishing yourselves as professionals
- **Act II (Levels 6-10):** Rising through the ranks, bigger jobs
- **Act III (Levels 11-15):** Power players, world-changing decisions

\column

### The Western Conflict

Blood & Coin takes place during a proxy war in western Thaldros. The Aethorian Harmony, across the Sundering Sea, funds, arms, and advises separatist movements in Thaldros's frontier territories. These rebels fight for Aethorian-style democracy against Crown rule.

**Important Geographic Note:** Thaldros and Aethoria are on separate continents divided by the Sundering Sea. There is no land border. The "Aethoria forces" referenced throughout this campaign are actually Thaldrosian rebels backed by Aethorian gold, weapons, and advisors. Envoy Valen and other Aethorian representatives are diplomats and military advisors embedded with the rebellion, not commanders of an Aethorian invasion force.

This distinction matters: it's a civil war with foreign backing, not a continental invasion.

### Relationship to Shattered Oaths Campaign

Blood & Coin and Shattered Oaths share a world and a year (1247 CR) but are separate continuities: neither assumes the other happened. To run both in one world, see Shattered Oaths, "Running Both in One World."

- **Blood & Coin:** Western Thaldros frontier (Crossroads, the Judgment Border)
- **Shattered Oaths:** Northwestern Thaldros (Silverpine, Kaer Thandros, Raven's Keep)

Both campaigns feature Corvus Blackwood and the Unbound, but from different angles.

**The Components.** This book's Component story is its own: who holds each of the five Components, and where the rest are found, follows Blood & Coin's timeline and doesn't follow Shattered Oaths.

{{pageNumber,auto}}
{{footnote Introduction}}
\page

# Blood & Coin: Act I - Blood for Coin
## The Morally Gray Campaign - Levels 1-5

**Campaign:** Blood & Coin  
**Act:** I - Blood for Coin  
**Level Range:** 1-5  
**Duration:** 9-14 sessions  
**Tone:** Gritty, morally gray, mercenary survival  
**Theme:** "Everyone's got to start somewhere"

## Act I Overview

### **The Premise**

You're not heroes. You're professionals. Sellswords. Problem-solvers for hire. You've come to **Crossroads**, a lawless mercenary town in the Border Marches of Thaldros, where the Crown's authority barely reaches, where the only laws are:

1. **Contracts are sacred** - Break your word, die
2. **Don't kill clients before they pay** - Bad for business
3. **Survive first, moralize later** - Idealism gets you killed

Welcome to the profession. You'll learn quickly that every job has a catch, every client lies, and coin is the only thing you can trust, until you can't.

### **What Act I Teaches**

By the end of Act I, players will understand:
\column
- There are no clear good guys or bad guys
- Every choice has consequences
- Money matters, survival matters more
- Reputation opens doors (and closes them)
- You can't please everyone
- Sometimes the "right" choice gets you killed

### **Starting Setup**

**Location:** Crossroads (Pop. ~2,400) - neutral mercenary town  
**Starting Level:** 1  
**Starting Gold:** 50gp each (more than standard - you're professionals)  
**PC Backgrounds:** All should have reason to be mercenaries (exiled, desperate, pragmatic, etc.)


## Crossroads - The Mercenary Town

![Crossroads Town](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-crossroads-town.png){position:absolute,bottom:-70px,left:0px,width:100%}

### **Overview**

Crossroads sits at the intersection of three trade routes, far from royal oversight. No official government, the **Iron Guild** runs things through contracts and reputation. Violence is common but regulated. Murder is allowed if you have a contract. Theft is punishable by death (bad for business). Lying is expected, getting caught is fatal.

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Population:** ~2,400 (fluctuates with seasonal campaigns)  
**Demographics:** 60% human, 15% dwarf, 10% half-orc, 10% halfling, 5% other  
**Government:** Iron Guild (mercenary guild)  
**Economy:** Mercenary work, black market, vice  
**Alignment:** True Neutral (officially), Chaotic Neutral (practically)

### **Key Locations**

![The Iron Guild Hall](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-iron-guild-hall.png){position:absolute,bottom:-50px,left:45px,width:90%}

**1. The Iron Guild Hall**
- Three-story stone building, fortified
- Contract Board (public jobs)
- Varak's Office (private contracts)
- Meeting rooms, barracks for members
- Training yard

**2. The Copper Dragon Inn**
- Largest inn/tavern in town
- Run by Mira Copperstone (information broker)
- 20 rooms (5sp-5gp/night)
- Common room always busy
- Best place for rumors

**3. The Gray Market**
- Open-air black market
- Anything can be bought/sold (no questions)
- Weapons, armor, poisons, information
- Fences operate openly here

**4. The Pit**
- Fighting arena
- Legal blood sport
- Betting, recruiting, entertainment
- Reputation-building opportunity
\column
**5. Temple of the Coin**
- Ironic "temple" to wealth
- Actually just gambling hall
- Loan sharks operate from back rooms
- Some healing available (expensive)

**6. The Refugee Camp**
- Tents on the edge of town
- A man called Marcus speaks for the refugees

### **Factions in Crossroads**

**The Iron Guild** (Dominant)
- Leader: Varak Ironfist (dwarf veteran), master of the Guild's largest chapter house; Guildmaster Roderic Ironfist rules from Goldreach
- Philosophy: Contracts sacred, honor in professionalism
- Members: ~400 active mercenaries
- Dues: 10% of contract earnings
- Benefits: Protection, lodging, contracts, reputation

**The Black Chains** (Rival)
- Leader: Captain Kael Darkwater (human mercenary)
- Philosophy: Efficiency over honor, strength over tradition
- Members: ~200 mercenaries (growing)
- Dues: 15% but higher-paying contracts
- Benefits: Better pay, fewer rules, more dangerous

**The Gray Merchants** (Economic)
- Leader: Various merchants, no central authority
- Philosophy: Profit above all
- Control: Black market, trade, vice
- Neutral to guild politics (profit from both)

**Unaffiliated Mercenaries** (Independent)
- No guild membership
- Lower pay, less protection
- More freedom, more risk
- Where most start

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

## Quest 1.1: Welcome to Crossroads

**Level:** 1  
**Duration:** 1-2 sessions  
**Objective:** Complete first contract, gain Iron Guild membership  
**Key NPCs:** Varak Ironfist, "Lucky" Finn, Mira Copperstone  
**Rewards:** 0-450gp depending on contract and choices, Iron Guild membership (if accepted)

### **Opening - Arrival at Crossroads**

Each PC arrives at Crossroads for their own reasons. Run individual cold opens for each PC (5-10 minutes each) showing why they're here:

**Example Hooks:**

##### The Exiled Noble
{{description,note
*The carriage dumped you at the crossroads at dawn. Your family's signet ring, the last tie to your old life, weighs heavy in your pocket. The magistrate's words echo: "Leave the kingdom or hang for treason." You chose exile. Now you need gold to survive, and pride won't feed you.*
}}

##### The Desperate Debtor
{{description,note
*Three months. That's how long until the loan shark sends his collectors. You owe 500 gold, might as well be 5,000. The only place that pays enough is Crossroads. Dangerous work, but dying in combat beats dying in a gutter with your kneecaps shattered.*
}}

##### The Pragmatic Sellsword
{{description,note
*You've been a soldier for ten years. Fought for three different armies. Watched nobles send peasants to die for "glory." You learned one thing: loyalty doesn't pay bills. Gold does. Crossroads is where professionals go when they're done pretending to be heroes.*
}}

##### The Outcast
{{description,note
*Your village cast you out for your "gift": the magic in your blood. They called you cursed, dangerous, unnatural. Fine. Let them fear you. Crossroads doesn't care what you are, only what you can do. Time to make them regret exiling someone useful.*
}}

### **Scene 1: The Copper Dragon**

After individual intros, PCs all end up at **The Copper Dragon** inn. This is where the campaign truly begins.

\column

##### Read Aloud:
{{description,note
*The Copper Dragon's common room reeks of smoke, sweat, and spilled ale. Two dozen mercenaries drink, gamble, and trade war stories. Most are armed, swords, axes, bows propped casually against tables. A few glance at you, assess you as threat or opportunity, then return to their drinks.*

*Behind the bar, a middle-aged halfling woman polishes a glass that will never be clean. Her eyes are sharp, calculating. She's seen a thousand sellswords walk through that door. She's wondering if you'll walk out.*

*A grizzled human in a battered leather coat sits alone in the corner, nursing an ale. One eye is covered by a patch, his face scarred. A veteran. He watches you with interest.*
}}

**NPCs Present:**

**Mira Copperstone** (Halfling, Neutral, Commoner)
- **Role:** Innkeeper and information broker
- **Appearance:** 40s, practical clothes, sharp eyes, friendly smile that doesn't reach her eyes
- **Personality:** Friendly but mercenary, knows everything, sells information
- **Dialogue:** *"New faces! Welcome to the Dragon. Rooms are 5 silver, meals are 1 silver, information is negotiable. What can I get you?"*

**"Lucky" Finn** (Human, Neutral Good, Veteran)
- **Role:** Retired mercenary, mentor figure, Iron Guild recruiter
- **Appearance:** 50s, eye patch, scarred face, still strong despite age
- **Personality:** Gruff but kind, wants to help new blood survive
- **Dialogue:** *"You lot look fresh. Too clean. The Crossroads will fix that. Sit down. Let me tell you how not to die."*

### **Interaction: Lucky Finn's Advice**

If PCs engage with Finn, he offers free advice (he's genuinely trying to help):

**Finn's Wisdom:**

*"Listen up. You want to survive Crossroads? Three rules:*

*One: Join the Iron Guild. Pay the dues, follow the contracts, and you get protection. Work outside the guild, you're on your own. Someone kills you over a disagreement? Nobody cares.*

*Two: Never break a contract. Ever. I don't care if the client lied, if you learned something new, if you had a moral revelation, you finish the job or you die. Reputation is everything here.*

*Three: Don't trust anyone. Not me, not Mira, not your drinking buddies, not your partners. Everyone's got an angle. Gold talks, friendship walks.*

*Follow those rules, you might last a month. Break them, you'll be dead in a week."*

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**If PCs ask about work:**
{{description,note

*"Go see Varak at the Iron Guild Hall. He's got the Contract Board, public jobs for new blood. Prove yourself, he'll offer membership. First month's dues waived if you're good enough. Get you access to better contracts, better pay, better protection."*
}}

**If PCs ask about Varak:**
{{description,note
*"Dwarf. Old school. Honorable to a fault, which is a weakness in this business. But he runs a tight guild. Pay your dues, follow the contracts, he'll back you. Break the rules? He'll kill you himself. Respect that."*
}}
### **Scene 2: The Iron Guild Hall**

PCs make their way to the Iron Guild Hall to find work.

##### Read Aloud:
{{description,note
*The Iron Guild Hall dominates the town square, three stories of dark stone, built like a fortress. Two mercenaries flank the entrance, arms crossed, weapons visible. They size you up as you approach. One nods. You're allowed to enter.*

*Inside, the hall is all business. The main room is a mix of meeting hall and armory. A dozen mercenaries cluster around a large wooden board covered in parchment, contracts, each sealed with wax. Arguments break out over who gets which job.*

*Behind a heavy oak desk sits a dwarf in well-maintained plate armor. His beard is braided with iron rings. His eyes are hard, calculating, measuring. He doesn't smile.*
}}

**NPC: Varak Ironfist**

![Varak Ironfist](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-varak-ironfist.jpg){width:200px,float:right,margin-left:10px}

*Medium humanoid (dwarf), lawful neutral*

**Appearance:** 180 years old (middle-aged for a dwarf), gray-streaked brown beard in tight braids, iron rings woven throughout, plate armor always worn, massive warhammer propped against desk, scarred hands

**Personality:**
- Gruff, no-nonsense, business-first
- Values honor (in contracts, not morality)
- Respects competence, despises incompetence
- Protective of guild members (they're assets)
- Zero tolerance for contract-breakers

**Stats:** Use the **Varak Ironfist** stat block (CR 5, Appendix A) or **Veteran** (CR 3), but he won't fight unless absolutely necessary

**Voice & Mannerisms:**
- Speaks bluntly, wastes no words
- Taps desk with iron ring when thinking
- Makes eye contact, holds it uncomfortably long
- Quotes prices and terms immediately

### **Interaction: Varak's Offer**

##### Read Aloud (Varak Speaks):
{{description,note
*"New blood. I can smell the desperation from here. Let me guess. You need gold, you're willing to kill for it, and you think that makes you special. It doesn't. There's a hundred sellswords in this town with the same story."*

*He leans forward, iron rings in his beard clinking.*

*"But I need bodies. The guild is expanding, and most of these idiots die before they're useful. So here's my offer: Complete one contract. Any contract from the board. Bring proof of completion. If you survive and don't screw it up, I'll offer Iron Guild membership. First month's dues waived. After that, 10% of your earnings."*

*He sits back.*

*"Questions?"*
}}
**If PCs ask about membership benefits:**
{{description,note
*"Protection. You wear the guild mark, other mercenaries know you're backed. Kill a guild member without a contract, the guild kills you. Simple. You also get access to the barracks, better contracts, and my network. I know who's hiring, who's reliable, who's a backstabbing bastard. That information keeps you alive."*
}}

**If PCs ask about the contracts:**
{{description,note
*"Three on the board right now. All entry-level. Pick one, complete it, come back. You can work alone or in a group, I don't care, as long as the job's done. Read the contracts carefully. Clients lie. Part of the business."*
}}

**If PCs ask if they can negotiate:**
{{description,note
*"With me? No. With the client? That's your business. Just remember: once you take a contract, you complete it. Break your word, the guild hunts you. We have a reputation to maintain."*
}}


### **The Contract Board**

Three contracts are available. PCs must choose ONE (or work together on one).

**Option A: Rat Problem** (Straightforward... at first)
- **Client:** Merchant Oleg Tharn
- **Target:** Clear giant rats from warehouse
- **Payment:** 50gp

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

- **Details:** "Rats infesting my warehouse. Killing my profits. Kill them all. Bring me their tails as proof."
- **Fine Print:** None listed
- **Truth:** Rats are protecting stolen goods the merchant fenced. Returning goods to rightful owner = 75gp reward + enemy. Keeping quiet = 50gp + dirty conscience.

**Option B: Debt Collection** (Morally uncomfortable)
- **Client:** Loan shark Vareth Goldtooth
- **Target:** Collect 100gp debt from "Thomas Redhill"
- **Payment:** 75gp
- **Details:** "Thomas owes me 100 gold. Three months overdue. Collect by any means necessary. Broken bones acceptable. Death is not. Dead men don't pay."
- **Fine Print:** "10gp bonus if you make an example of him (public beating)"
- **Truth:** Thomas is a widower with a sick child. Used loan for medicine. Child recovered but Thomas lost job. He's desperate, not malicious.

**Option C: Caravan Guard** (Hidden complications)
- **Client:** Merchant Cassia Valen
- **Target:** Escort cargo wagon to next town (20 miles)
- **Payment:** 60gp total (split among party)
- **Details:** "Simple escort duty. Leave at dawn, arrive by dusk. Standard bandit territory. Nothing special."
- **Fine Print:** "Contents of cargo not your concern"
- **Truth:** Cargo is smuggled narcotics. Bandits are actually law enforcement trying to intercept shipment. Help smuggler = profit but criminal. Help law = reputation damage with merchants.


**DM NOTE:** Let PCs read all three contracts. They can discuss, debate, and choose based on their characters' motivations. This choice reveals their priorities: profit (highest pay), morality (least harmful), or pragmatism (easiest job).

### **Quest 1.1A: Rat Problem**

**If PCs choose this contract:**

**Client Meeting:** Merchant Oleg Tharn

##### Read Aloud:
{{description,note
*Oleg Tharn's warehouse sits on the edge of town, a squat wooden building with a sagging roof. The merchant himself is rotund, sweating despite the cool morning. His smile is too wide, his eyes too shifty. He keeps glancing at the warehouse nervously.*

*"Ah, excellent! The guild sent help! Yes, yes, terrible rat problem. Vicious creatures. Killed my warehouse boy last week, terrible accident. Just go in there, kill them all, bring me proof. Their tails should do. I'll have your gold ready. Simple job!"*

}}

\column

**Insight DC 12:** Oleg is lying about something. He's more worried about what's IN the warehouse than the rats.

**Perception DC 13:** There's no damage to the warehouse consistent with rat infestation (no gnawed wood, no droppings near entrance).

**If PCs ask questions:**

**"What kind of cargo?":** *"Dry goods, cloth, nothing valuable! That's why I can't afford to lose it to rats!"*  
**"Why not hire an exterminator?":** *"Tried! Three exterminators quit after one look. Said the rats were too aggressive. That's why I need armed professionals!"*  
**"Can we see inside first?":** *"No, no! Too dangerous! The boy died, remember? Just go in, kill them, come out. I'll wait here. Very far away. Outside."*

#### The Warehouse

##### Read Aloud:
{{description,note
*The warehouse door creaks open. The stench hits you first. Rot, mold, and something metallic. Blood. Your eyes adjust to the darkness. The interior is a maze of crates and barrels. Scratching sounds echo from deeper within. Something moves in the shadows. Multiple somethings.*

}}

**Encounter:** 8 **Giant Rats** (CR 1/8 each)

**Tactics:**
- Rats attack in groups of 2-3
- Use Pack Tactics (advantage when ally is within 5 ft)
- Flee if more than 5 are killed
- Not defending territory. Defending something specific

#### The Discovery

Once rats are cleared (killed or driven off), PCs can investigate:

**Perception DC 14:** One section of floor is newer than the rest: recently replaced boards.

**Investigation DC 12:** Prying up boards reveals hidden cache underneath:
- **10 bolts of fine silk** (worth 50gp each, 500gp total)
- **Merchant's ledger** (shows silk stolen from "Cassia Valen" three weeks ago)
- **Crate of spices** (worth 100gp, also stolen from Valen)

**The Truth:** Oleg bought stolen goods from thieves. Silk merchant (Cassia Valen, same woman offering caravan job!) is looking for her stolen cargo. Rats nested in cache. Oleg hired PCs to kill rats without discovering the theft.

### **Moral Choice**

**Option 1: Complete Contract as Stated**
- Kill rats, collect tails, return to Oleg
- Get paid 50gp, no complications
- **Consequence:** Oleg keeps stolen goods, Valen never recovers losses
- **Alignment:** Neutral, pragmatic, "not my problem"

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Option 2: Expose Oleg**
- Take evidence to Cassia Valen
- She rewards you 75gp for recovery
- Oleg arrested, you make enemy of merchant network (they see you as rat)
- **Consequence:** +1 Reputation with honest merchants, -1 Reputation with gray market
- **Alignment:** Lawful, "do the right thing"

**Option 3: Blackmail Oleg**
- Confront Oleg with evidence
- Demand 100gp to keep quiet (Intimidation or Persuasion DC 14)
- Success: Oleg pays, you keep contract bonus too (150gp total)
- Failure: Oleg refuses, threatens to tell guild you're shaking down clients
- **Consequence:** +100gp but Oleg is lifelong enemy, no reputation change
- **Alignment:** Chaotic, opportunistic, "get paid twice"

**Option 4: Fence the Goods Yourself**
- Take the silk, sell it at Gray Market (DC 15 Persuasion, 400gp if successful)
- Tell Oleg the rats ate everything, no evidence
- Oleg suspects but can't prove anything
- Tell Valen you found nothing
- **Consequence:** Maximum profit (450gp total) but both clients suspect you
- **Alignment:** Chaotic Neutral, pure opportunism

**Option 5: Return Goods to Valen, Don't Report Oleg**
- Give silk to Valen, claim you "found it" during rat extermination
- Valen rewards you 75gp, grateful
- Don't tell her about Oleg (honor among thieves)
- Tell Oleg the rats destroyed the goods, collect 50gp
- **Consequence:** 125gp total, +1 Reputation with merchants (both), seen as discreet
- **Alignment:** Neutral Good, help victim without destroying thief

### **Returning to Varak**

Regardless of choice, PCs return to guild with rat tails (proof of completion).

**Varak's Response (varies by choice):**

**If completed cleanly:**
{{description,note
*"Rats dead. Client satisfied. You did the job. That's all that matters. Iron Guild membership approved. Here's your mark."*
}}

**If you exposed Oleg:**
{{description,note
*"Heard you turned in your client. Interesting choice. Merchants are gossiping about you, some love it, others won't work with a rat. Hope the righteousness was worth it. Still, you completed the contract technically. Membership approved."*
}}

**If you fenced the goods:**
{{description,note
*"I'm hearing rumors about extra goods being sold at the Gray Market. Same goods your client was worried about. Interesting timing. I don't care (not my business) but be careful. People remember opportunists."*
}}

**Other choices:** use the closest response above.

**Outcome:**
- Iron Guild membership granted
- Gold varies by choice (50-450gp)
- Reputation shifts based on actions
- Established moral compass (or lack thereof)

### **Quest 1.1B: Debt Collection**

**If PCs choose this contract:**

**Client Meeting:** Vareth Goldtooth

##### Read Aloud:
{{description,note
*Vareth's office is in the back of the Temple of the Coin, the gambling hall masquerading as a place of worship. The halfling sits behind a desk too large for him, surrounded by ledgers and counting gold. His fingers are literally covered in gold rings. His smile shows gold teeth. Everything about him screams "predator."*

*"Ah, debt collectors! Wonderful! Yes, yes, Thomas Redhill owes me 100 gold. Three months overdue. Very disappointing. I need you to collect, by any means necessary. Broken fingers, broken legs, whatever motivates him. Just don't kill him. Dead men don't pay."*

*He slides a small pouch across the desk.*

*"Your advance, 25 gold. Collect the debt, bring me the coin, I'll pay you the other 50. There's a 10 gold bonus if you make it public. Let people see what happens when you don't pay Vareth. Good for business."*
}}

**If PCs ask questions:**
:
**"Why doesn't he pay?":** *"Claims he doesn't have it! Can you believe that? Then he shouldn't have borrowed it. Not my problem. That's why I hire you: you make it his problem."*
:
**"What was the loan for?":** *"Medicine for his daughter. She was sick. Very tragic. But charity doesn't pay my bills. The girl lived. That's more than enough charity from me."*
:
**"What if he really doesn't have the money?":** *"Then you take collateral. His house. His tools. His fingers. I don't care. Just make sure he pays, or everyone sees what happens when you don't."*

**"Can we negotiate payment terms?":** *"With him? Sure, if you can get blood from a stone. With me? 100 gold, plus the interest that's accumulated. 125 total now. Non-negotiable."*

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**The Debtor's Home**

##### Read Aloud:
{{description,note

*Thomas Redhill's house is a small cottage on the poor side of town. The thatching needs repair. The windows are cracked. A child's toy lies forgotten in the muddy yard. Smoke rises from the chimney: someone's home.*

*You knock. After a long pause, the door cracks open. A man in his thirties peers out, gaunt, tired, afraid. His eyes go to your weapons. He knows why you're here.*
}}

**NPC: Thomas Redhill**  
*Medium humanoid (human), neutral good*

**Appearance:** Early 30s, thin from stress, carpenter's hands, haunted eyes, loves his daughter desperately

**Stats:** Use **Commoner**, will not fight (HP 4, AC 10)

**Personality:**  
- Desperate but not violent
- Loves his daughter more than life
- Willing to beg, grovel, anything to protect her
- Honest to a fault (admits he can't pay)

**Thomas's Story (if PCs talk instead of attack):**
{{description,note
*"I know why you're here. I know I owe Vareth. I'm not disputing it. My daughter was dying. Fever that wouldn't break. The healers wanted 100 gold upfront. I didn't have it. Vareth offered a loan.*

*The girl lived. Thank the gods, she lived. But then I lost my job: the carpenter I worked for went bankrupt. I've been looking for work, I swear. I can pay... just not yet. Please. Give me one more month. I'll pay the 125 he wants, interest and all. Just... please don't hurt my daughter. She's only seven."*
}}

**The Daughter:**

{{description,note
If PCs investigate, they can meet **Lily Redhill** (7 years old, innocent, friendly, completely unaware of danger). She's drawing pictures of flowers. Seeing her makes the situation very real.
}}

**The Choice**

**Option 1: Collect By Force**  
- Beat Thomas (Athletics or Intimidation check)
- Take what he has (~30gp in household goods)
- Break his fingers/hands (prevents him from working for months)
- Public beating for 10gp bonus
- **Consequence:** You're paid 75-85gp, Thomas and Lily destitute, your first step toward being a monster
- **Alignment:** Evil or Chaotic Neutral (pure pragmatism)

\column

**Option 2: Give Him More Time**  
- Tell Vareth that Thomas "needs one more month to gather funds"
- Vareth is suspicious but agrees (he wants to be paid, after all)
- Return in one month (side quest) to check
- **Consequence:** Vareth watches you closely, Thomas might actually pay or flee, you've shown mercy
- **Alignment:** Neutral Good, compassionate pragmatism

**Option 3: Pay His Debt Yourself**  
- Cover the 125gp from your own funds
- Tell Vareth the debt is paid, don't mention it was you
- Thomas never knows who saved him
- **Consequence:** You're out 125gp but gain nothing material, pure altruism, Vareth doesn't care who pays
- **Alignment:** Lawful Good, heroic sacrifice

**Option 4: Fake Intimidation**  
- Stage a beating (fake), Thomas plays along
- Take his "payment" (goods he was going to sell anyway ~30gp)
- Report to Vareth that Thomas is terrified and paying in installments
- **Consequence:** Vareth satisfied, Thomas keeps home, you've bent the rules, Thomas grateful
- **Alignment:** Chaotic Good, subverting system

**Option 5: Rob Vareth for Thomas**  
- Realize Vareth is the real villain
- Break into Vareth's office, steal 125gp
- Give it to Thomas, tell him to "find it" and pay Vareth
- **Consequence:** High risk (DC 18 Stealth to succeed), if caught you're hunted, if successful you're Robin Hood
- **Alignment:** Chaotic Good, vigilante justice

**Option 6: Negotiate with Vareth**  
- Return to Vareth, argue Thomas can't pay if he's broken (Persuasion DC 16)
- Propose payment plan: Thomas pays 15gp/month for 9 months
- Vareth accepts (he makes more on interest) if check succeeds
- **Consequence:** Everyone satisfied, practical solution, you're now middleman for future payments
- **Alignment:** Lawful Neutral, system-working mediator

**Option 7: Kill Thomas, Fake Evidence of Payment**  
- Murder Thomas (makes it look like he paid and fled)
- Forge evidence showing payment
- Tell Vareth the debtor "paid and left town"
- **Consequence:** the 25gp advance only (Vareth never sees his coin), murder of innocent, daughter becomes orphan, you've become hitman
- **Alignment:** Evil, sociopathic

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

### **Returning to Vareth**

**Vareth's Response (varies by choice):**

**If you collected by force:**
{{description,note
*"Good work! I can always count on professionals. People need to learn: don't borrow what you can't repay. Here's your gold. Come back anytime. I always have collection jobs."*
}}

**If you gave extension:**
{{description,note
*"One month. That's it. If he doesn't pay then, I expect you to break both his legs. Understand? Good. Here's your base pay. You'll get the bonus when he pays."*
}}

**If you negotiated installments:**
{{description,note
*"A payment plan? Interesting. More interest for me, less immediate cash. But you're right, can't squeeze blood from a corpse. You're thinking like a businessman. I appreciate that."*
}}

**If you paid his debt:**
{{description,note
*"Debt's paid. I don't care who paid it. Here's your collection fee. Though I notice Thomas didn't sell his house... Interesting. Whatever. Not my concern."*
}}


### **Returning to Varak**

**Varak's Response:**
{{description,note
*"Client satisfied. Debt handled. You completed the contract. Whether you did it with fists or diplomacy or your own coin: doesn't matter to me. You fulfilled the terms. That's what matters. Iron Guild membership approved."*
}}

**If you showed mercy:**
{{description,note
*"I'm hearing you went easy on the debtor. Soft, some would say. Others would say smart: hard to collect from a corpse. I'm in the second camp. Pragmatism beats brutality. Usually. Don't let it become a pattern, people will see you as weak."*
}}

**If you were brutal:**
{{description,note
*"You made an example of him. Message sent. Word's spreading: you're not someone to cross. That's good for business. Just remember: fear works until someone stops being afraid and starts being vengeful. Watch your back."*
}}

**Outcome:**
- Iron Guild membership granted
- Gold varies by choice (50-85gp, minus any you spent)
- Reputation: Ruthless OR Merciful OR Mediator
- First major moral choice defines character

\column

### **Quest 1.1C: Caravan Guard**

**If PCs choose this contract:**

**Client Meeting:** Merchant Cassia Valen

##### Read Aloud:
{{description,note
*Cassia Valen's wagon is parked near the town gate, loaded and ready. She's a sharp-featured woman in expensive traveling clothes, checking cargo lists with practiced efficiency. When you approach, she sizes you up with a merchant's eye, calculating your worth in gold.*

*"Guild mercenaries? Good. I need guards for a simple escort. The cargo goes to Harvest: twenty miles north. Standard bandit territory but nothing serious. We leave at dawn, arrive by dusk. Stay alert, keep the wagon safe, get paid. Simple enough for first-timers?"*
}}

**If PCs ask questions:**

**"What's in the wagon?":** *"Textiles and spices. Trade goods. Boring stuff but valuable to me. Contents aren't your concern: your concern is keeping bandits away from it."*
:
**"Why not hire cheaper guards?":** *"Because cheap guards let cargo get stolen. I'm paying for professionals. Don't make me regret it."*
:
**"What kind of bandits?":** *"The usual kind. Desperate men with swords. Maybe 4-6 if you're unlucky. Nothing you can't handle if you're competent."*
:
**"Payment terms?":** *"Half now, half on delivery. 30 gold now, 30 when we reach Harvest safely. Non-negotiable."*

**Investigation/Perception:**

- **DC 13 Perception:** One crate is sealed with extra locks, different markings
- **DC 15 Investigation:** The "textile" crates are heavier than they should be
- **DC 18 Insight:** Cassia is nervous about something, not the usual merchant worry


**If PCs press about the special crate:**

*"That's my personal cargo. Private. Not your concern. You're being paid to protect the wagon, not ask questions. Are we clear?"*

### **The Journey**

**Travel Time:** 6-8 hours (no time for a long rest on the road)

##### Read Aloud:
{{description,note
*The road north is well-traveled but lonely. Forests press close on both sides. Cassia drives the wagon in silence, eyes scanning the treeline. Morning passes without incident. Around midday, as you round a bend, you see them: six figures blocking the road ahead. Armed. Waiting.*
}}

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**The "Bandits"**

##### Read Aloud:
{{description,note
*The leader steps forward, a woman in plate armor, sword drawn but lowered. Her voice is clear, official, commanding:*

*"This is a Crown Inspection! By authority of the Kingdom of Thaldros, halt your wagon and prepare for cargo search! We have reason to believe you're transporting illegal contraband!"*

*Cassia's face goes pale. She mutters: "Shit. They know."*
}}

**The Truth:**

These aren't bandits. They're **Thaldros Revenue Officers** (the Crown's customs officers):

**Enemies:**  
- 1 **Officer Captain** (use Knight stats, CR 3)
- 5 **Officers** (use Guard stats, CR 1/8 each)

**They ARE:**  
- Lawful (mostly)
- Following legitimate orders
- Have arrest warrant for Cassia Valen (smuggling)
- Will try to arrest peacefully first
- Will fight if resisted

**Officer Captain's Demand:**
{{description,note
*"Cassia Valen, you're under arrest for smuggling narcotics across kingdom borders. Mercenaries: stand down. You're not wanted for anything. Walk away now and there's no charges. Defend a smuggler and you're accessories. Choose wisely."*
}}

**Cassia's Plea:**
{{description,note
*"Don't listen to them! They're trying to steal my cargo! I'm paying you to protect it. That's the contract! Do your job!"*
}}

**The Choice**

**Option 1: Defend the Wagon (Fight)**  
- Fight 6 law enforcement officers
- Combat (825 XP, over twice Deadly for four level-1 PCs; the officers try to subdue, not kill)
- If you win: Cassia pays you, but you're now wanted for assaulting officers
- If you lose: Arrested, fined, or forced to flee
- **Consequence:** 60gp, wanted status, contract honored, Cassia is ally
- **Alignment:** Chaotic Neutral, "contract is contract"

**Option 2: Surrender the Wagon (Betray Client)**  
- Let officers arrest Cassia
- Turn over the wagon
- Officers thank you for cooperating
- **Consequence:** No payment from Cassia (she's arrested), officers pay you 20gp "for your trouble," clean reputation with law, Cassia is enemy (if she escapes)
- **Alignment:** Lawful Neutral, "law is law"

**Option 3: Negotiate with Captain**  
- Persuasion DC 16: "Cassia wasn't fully honest with us about cargo. We're just hired guards. Let us walk away clean?"
- Success: Captain lets PCs leave, arrests Cassia, no charges filed against you
- Failure: Captain demands you help arrest Cassia or you're accessories
- **Consequence:** No payment, but no criminal record, neutral outcome
- **Alignment:** Neutral, self-preservation

**Option 4: Help Cassia Escape**  
- Create distraction (Deception/Performance DC 14)
- Cassia flees in confusion while officers focus on you
- You surrender peacefully after she's gone
- **Consequence:** Arrested briefly, fined 20gp, Cassia escapes and later rewards you 100gp secretly, you have friend in smuggling network
- **Alignment:** Chaotic Good, help client without killing officers

**Option 5: Bribe the Captain**  
- Offer captain half the cargo value (~200gp worth of narcotics)
- Persuasion DC 18 (risky: officer might be honorable)
- Success: Captain takes bribe, lets everyone go
- Failure: Captain arrests you for attempted bribery
- **Consequence:** If successful, Cassia pays you double (120gp) for "thinking fast," you've corrupted law enforcement
- **Alignment:** Chaotic Neutral, corruption

**Option 6: Report Cassia to Varak**  
- During journey, realize cargo is illegal
- Stop the wagon, tell Cassia you're returning to Crossroads
- Report her to Iron Guild for violating contract terms (she lied about cargo)
- Guild confiscates wagon, arrests Cassia
- **Consequence:** Guild appreciates your integrity, pays you 40gp from seized assets, Cassia imprisoned, you're "boy scout"
- **Alignment:** Lawful Good, guild honor

### **Combat Tactics (If Fight Occurs)**

**Officers' Tactics:**  
- Captain orders: "Take them alive if possible!"
- Use non-lethal attacks when PC drops below 5 HP
- Focus on disarming rather than killing
- Call for surrender after downing 1-2 PCs
- Retreat and call for reinforcements if losing badly

**Cassia's Actions:**  
- Stays on wagon, tries to escape during chaos
- Won't fight (she's a merchant, not a warrior)

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

- If wagon is about to be taken, she destroys evidence (burns the special crate)
- If captured, she blames PCs: "They knew! They were in on it!"

### **Returning to Varak**

**Varak's Response (varies wildly by choice):**

**If you fought officers:**
{{description,note
*"You assaulted kingdom revenue officers for a smuggler? Brave or stupid. I haven't decided. The contract said protect the cargo. You did. Technically. But now you're wanted. That complicates future contracts. Hope the coin was worth it. Membership approved, but watch your back."*
}}

**If you betrayed Cassia:**
{{description,note
*"You handed your client to the authorities. Pragmatic. Some clients won't hire you now: word spreads about mercenaries who turn on employers. But law-abiding clients will love you. Double-edged sword. Membership approved. Choose your reputation carefully."*
}}

**If you negotiated clean exit:**
{{description,note
*"You survived without fighting and without betraying anyone. Smart. Neutral parties respect neutrality. You showed discretion. That's valuable. Membership approved."*
}}

**If you helped her escape:**
{{description,note
*"Cassia's gone. Officers are angry. But you didn't assault anyone and you didn't get caught. Clever. Cassia's leaving you dead drops with payments: she's grateful. You made an ally in the smuggling world. Useful. Membership approved."*
}}

**Other choices:** use the closest response above.

**Outcome:**  
- Iron Guild membership (probably)
- Gold varies wildly by choice (0-120gp)
- Reputation: Law-Abiding OR Outlaw OR Neutral
- Learn that clients always lie

**The Lesson:**

After any contract, Varak concludes:
{{description,note
*"You just learned a valuable lesson: clients lie. Always. The warehouse merchant was fencing goods. The loan shark was a predator. The merchant was a smuggler. Everyone has an agenda. Your job isn't to judge: it's to decide what you can live with. Some mercenaries have lines they won't cross. Others don't. Figure out what kind you are before someone else figures it out for you."*
}}

## Iron Guild Membership

After completing Quest 1.1, PCs receive Iron Guild membership (assuming they didn't catastrophically fail).

### **Membership Benefits:**

**1. Guild Mark**  
- Iron brand on left wrist (or pendant if brand refused)
- Identifies you as guild member
- Killing guild member without contract = death sentence from guild

**2. Barracks Access**  
- Free basic lodging at guild hall
- Access to training yard
- Common meals (not fancy, but free)

**3. Contract Access**  
- Private contract board (better jobs, higher pay)
- Varak's network (he shares intel on clients)
- Priority for high-value contracts

**4. Protection**  
- Guild backs its members
- If someone attacks you without cause, guild investigates
- Guild has your back legally (to a point)

**5. Resources**  
- Basic healing available (potions at cost)
- Equipment maintenance at discount
- Access to guild blacksmith

**Membership Requirements:**

**Dues:** 10% of all contract earnings, paid monthly  
**Rules:**  
- Honor contracts (break one = death)
- Don't kill guild members without contract
- Don't steal from guild members
- Report major crimes to Varak (guild's reputation matters)

**Consequences of Breaking Rules:**

**Minor Infractions:** Fine (50-200gp)  
**Major Infractions:** Expulsion from guild  
**Contract Breaking:** Death (guild sends hunters after you)

### **Alternative: Decline Membership**

PCs can refuse guild membership if they want to stay independent.

**Benefits of Independence:**  
- No dues (keep 100% of earnings)
- No rules (except Crossroads' basic laws)
- More freedom

**Drawbacks:**  
- No protection (you're on your own)
- Fewer contracts (no access to private board)
- Higher risk (no backup if things go bad)

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Varak's Response if Refused:**
{{description,note
*"Your choice. Some mercenaries prefer independence. Just remember, when someone puts a knife in your back, don't come crying to me. The guild protects its own. If you're not one of us, you're on your own. Door's always open if you change your mind, if you're still alive."*
}}

PCs should reach **Level 2** after completing Quest 1.1.

## Transition to Quest 1.2

After completing Quest 1.1 and deciding on guild membership, the campaign enters a brief "downtime" phase (1-2 days in-game).

**Downtime Activities:**

PCs can spend this time:
- Exploring Crossroads
- Meeting more NPCs
- Shopping for gear
- Training (if desired)
- Rest and recovery
- Establishing routines

**Key NPCs to Meet:**

**Mira Copperstone** (information broker)  
- Sells rumors: 5-50gp depending on value
- Knows everyone's secrets
- Can provide intel on future contracts

**Captain Kael Darkwater** (rival recruiter)  
- Approaches PCs in tavern
- Offers to recruit them for Black Chains
- Higher-paying contracts (15% dues), ruthless reputation

**"Granny" Helga** (fence)  
- Runs stall at Gray Market
- Buys stolen goods, no questions
- Sells illegal items (poisons, etc.)

### **The Next Contract**

After 1-2 days, Varak summons the PCs to the guild hall: Quest 1.2 begins.

## DM Guidance Notes

### **Quest 1.1 Design Philosophy**

This quest teaches players the core themes of Blood & Coin:

1. **Clients Lie** - Every single contract has hidden truth
2. **No Clear Morality** - Every choice has pros and cons
3. **Consequences Matter** - Choices establish reputation
4. **Pragmatism vs Idealism** - Both are valid, both have costs
5. **Money Matters** - Gold differences actually mean something

### **Adapting to Player Choices**

The key to running this quest well is **not judging player choices**. The DM should:

- Present situations neutrally  
- Show consequences (not punishments)  
- Let PCs feel the weight of choices  
- Respect different moral frameworks  
- Track reputation changes for later use  

- Don't moralize at the table  
- Don't punish "evil" choices mechanically  
- Don't reward "good" choices artificially  
- Don't railroad toward specific outcome  

**DM Motto:** "I am neither judge nor jury, but a simple storyteller weaving your tale." - Jason "Mixologee" Scheponik

### **Pacing Notes**

**Session 1:**
- Character introductions (30 min)
- Arrival at Crossroads (15 min)
- Meeting Finn and Mira (30 min)
- Meeting Varak, choosing contract (45 min)

**Session 2:**
- Complete chosen contract (2-3 hours)
- Return to Varak, get membership
- Brief downtime, meet more NPCs
- Hook for Quest 1.2

### **Difficulty Adjustments**

**If Party Struggles:**
- Reduce rat count to 5-6
- Give Thomas 50gp in goods he can pay with
- Have officers be less competent fighters

**If Party Dominates:**
- Add 1-2 more rats
- Have Vareth demand more aggressive collection

### **Branching Consequences**

Track these for later quests:

**Reputation Types:**
- Ruthless (brutal methods)
- Merciful (showed compassion)
- Pragmatic (chose middle path)
- Law-Abiding (sided with authorities)
- Outlaw (opposed law)
- Opportunistic (maximized profit)

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Ally/Enemy Status:**
- Oleg Tharn (ally/enemy)
- Cassia Valen (ally/enemy)
- Thomas Redhill (grateful/dead/unaware)
- Vareth Goldtooth (satisfied/suspicious)
- Thaldros Officers (neutral/hostile)

These will come back in Acts II and III!



## Quest 1.2: The Price of Loyalty

**Level:** 2  
**Duration:** 2-3 sessions  
**Objective:** Choose between competing clients with opposite goals  
**Key NPCs:** Baron Darius Thornhill, Thomas Redwood, Elara Thornhill  
**Rewards:** 150-200gp (varies), permanent enemy made, lasting consequences  
**Theme:** "You can't serve two masters"

### **Quest Setup**

After 1-2 days of downtime following Quest 1.1, Varak summons the PCs to the guild hall. This time, things are different, there's tension in the air.

##### Read Aloud:
{{description,note
*You arrive at the guild hall to find it more crowded than usual. Two groups of mercenaries eye each other warily from opposite sides of the room. Hands rest on weapon hilts. The air crackles with potential violence.*

*Varak sits at his desk, jaw clenched, clearly irritated. Two men stand before him, both talking at once:*

*On the left: A nobleman in expensive clothing, mid-40s, imperious bearing, hand on his sword. His voice is commanding, entitled: "I offered first! The contract is MINE!"*
}}
:
{{description,note
*On the right: A younger man in merchant's clothing, nervous but determined, clutching a heavy coin purse: "I'm offering everything I have! That's how this works!"*

*Varak slams his fist on the desk. Silence falls.*

*"Enough. You both want mercenaries for the same target. Same woman. Different reasons. I don't care about your family drama: this is business. The guild doesn't take sides in personal disputes."*

*He turns to you.*

*"Two clients. Same target. Opposite goals. One wants her brought back. One wants her protected. Choose one contract. The other will hire someone else, probably to fight you. This is the business we're in. Choose wisely."*
}}

\column

### **The Competing Clients**

Both clients present their case. Let them argue, interrupt each other, appeal to the PCs. This should feel chaotic, uncomfortable, real.

---

### **Client A: Baron Darius Thornhill**

**NPC: Baron Darius Thornhill**

![Baron Darius Thornhill](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-baron-darius-thornhill.jpg){width:200px,float:right,margin-left:10px}

*Medium humanoid (human), lawful neutral (thinks he's lawful good)*

**Appearance:** Mid-40s, graying temples, expensive noble clothing, ornate longsword, military bearing, entitled but not cruel

**Personality:**
- Authoritarian father who "knows what's best"
- Genuinely loves his daughter (in his way)
- Views commoners as beneath his family
- Not evil, just classist and controlling
- Believes he's protecting his daughter

**Stats:** Use **Noble** stats with a longsword (+2 to hit, 4 (1d8) slashing) and 30 HP

**Baron's Pitch:**

{{description,note
*"My daughter, Elara, has been kidnapped, no, seduced, by a common merchant. A nobody. Thomas Redwood. He's filled her head with romantic nonsense about 'true love' and 'freedom.' She's nineteen, naive, doesn't understand the world.*
}}

{{description,note
*Three weeks ago, she disappeared. Left a note saying she was 'following her heart.' I have it on good authority she's hiding in a cottage five miles north with this... boy. He's probably using her for her family's money and connections.*

*Your job: Retrieve my daughter. Bring her home. Unharmed. I don't care about the boy. Kill him, let him go, whatever. Just bring Elara back. She belongs with her family.*

*Payment: 200 gold pieces. Plus, I'll owe you a favor, a noble's favor is worth more than gold in this kingdom."*
}}

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**If PCs ask questions:**

**"Why do you think she was kidnapped?":** *"Because she would never leave willingly. She knows her duty to the family. He must have enchanted her somehow: magic or manipulation, doesn't matter."*
:
**"What if she wants to stay with him?":** *"She's nineteen. She doesn't know what she wants. I'm her father. It's my duty to protect her from her own foolishness. She'll thank me when she's older."*
:
**"Will you hurt the merchant?":** *"If he resists? Yes. If he's smart enough to walk away? No. I'm not a monster. But if he's harmed my daughter in any way, I'll have him executed. Legally."*
:
**"What about Elara's wishes?":** *"She's a child. Children don't get to make adult decisions. This isn't about what she wants. It's about what's right. What's safe. What's proper."*
:
**Insight DC 14:** The Baron genuinely believes he's protecting his daughter. He loves her, but in a controlling, possessive way. He sees Thomas as a threat, not because he's evil, but because he's "inappropriate."

### **Client B: Thomas Redwood**

**NPC: Thomas Redwood** (not Thomas Redhill, the debtor from Quest 1.1)

![Thomas Redwood](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-thomas-redwood.jpg){width:200px,float:right,margin-left:10px}

*Medium humanoid (human), neutral good*

**Appearance:** Early 20s, merchant's son, clean-cut, earnest, scared but determined, wearing simple but quality clothing, obviously in love

**Personality:**  
- Genuinely loves Elara
- Not fortune hunter (his family is modestly wealthy)
- Idealistic, and out of his depth
- Willing to fight for love but prefers peace
- Fears the Baron but won't abandon Elara

**Stats:** Use **Commoner** with +2 Persuasion, +3 Insight (22 HP, 5d8)
\column
**Thomas's Pitch:**

{{description,note
*"Please, hear me out. The Baron is lying, or deluded. Elara wasn't kidnapped. She chose to leave. She chose me. We're in love. We want to marry.*

*But her father won't allow it because I'm a merchant's son, not nobility. As if love cares about bloodlines! We ran away three weeks ago because he threatened to marry her off to some old duke for political alliance.*

*She's not a child. She's nineteen, an adult. This is her choice. But I know the Baron. He'll send mercenaries. He'll send assassins. He'll never stop until he gets her back.*

*I'm offering 150 gold, everything I can raise, to protect us. To protect her. Just for a few weeks until we can reach the Contested Lands, where the Baron has no legal authority. Then we can start a new life.*

*Please. Don't let him take her back. She'll be trapped in a gilded cage for the rest of her life."*
}}
 
**If PCs ask questions:**

**"How do we know she really loves you?":** *"Talk to her yourself. She's at the cottage. She'll tell you. She chose this. She chose me."*
:
**"Why not just explain this to her father?":** *"We tried. He refused to listen. He called me a gold-digger, said I'd enchanted her. He had his guards beat me and throw me out. That's when we ran."*
:
**"What if the Baron attacks?":** *"That's why I need you. I can't fight trained soldiers. I'm a merchant, not a warrior. But I won't let her go back. I'd rather die."*
:
**"What about her family? Won't she miss them?":** *(Pained)* *"Yes. She misses her mother. But her father is a tyrant. He's never let her make her own choices. This is her first real decision, and it's to choose love over duty."*
:
**Insight DC 12:** Thomas is telling the truth. He's genuinely in love. He's not after money, his own family is comfortable. He's terrified but determined.


### **The Decision Moment**

Varak interrupts:

{{description,note
*"Enough. I've heard both sides. You're both paying customers. The guild doesn't judge morality. We judge contracts. Both are legitimate.*

*Here's how this works: The mercenaries choose one contract. The other client leaves and finds different mercenaries. Then you'll probably end up fighting each other over this girl. That's the business."*

*He looks at you.*

*"So. Baron offers 200 gold and a noble's favor. Merchant offers 150 gold and gratitude. Baron wants girl brought back. Merchant wants her protected. Choose. Now."*
}}

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Important:** Give players time to discuss. This is a major choice. Let them debate. Some might want the money. Others might care about morality. Some might try to negotiate (won't work, both clients are stubborn).

### **The Choice**

**Option 1: Accept Baron's Contract**  
- Work for the noble
- Higher pay (200gp + favor)
- Orders: Retrieve Elara, don't harm her, merchant is irrelevant
- Thomas hires rival mercenaries (a leader and two thugs) to protect them

**Option 2: Accept Thomas's Contract**  
- Work for the lovers
- Lower pay (150gp) but morally clearer
- Orders: Protect Elara and Thomas from Baron's mercenaries
- Baron hires rival mercenaries (a veteran, three guards and an infiltrator) to retrieve Elara

**Option 3: Refuse Both**  
- Walk away, no payment
- Both clients hire other mercenaries
- PCs stay out of it
- **Consequence:** Varak respects neutrality but warns you'll make enemies either way by not choosing

**Option 4: Try to Mediate** (Persuasion DC 20, very hard)  
- Attempt to broker peace between father and daughter
- If successful: Baron agrees to meet with Elara one time, no guards
- If failed: Both clients think you're wasting their time, both hire other mercenaries
- If mediation works (rare), both pay half (175gp combined), no one fights

### **Investigating The Truth**

Smart players might want to verify claims before choosing.

**Option: Visit the Cottage First**

Both clients agree (reluctantly) to let PCs investigate before deciding.

#### The Cottage

##### Read Aloud:
{{description,note
*The cottage is small but well-kept, five miles north of Crossroads. Smoke rises from the chimney. Flowers grow in window boxes: someone planted them recently. A young woman tends a small garden out front, humming to herself. She looks up as you approach.*
}}
:
{{description,note
*She's pretty: dark hair, noble features, but dressed in simple peasant clothing. Her hands are dirty from gardening. She looks... happy. Content. Free.*

*She sees you. Her hand goes to her belt, a small knife. Her expression hardens.*

*"More mercenaries? Did my father send you? Tell him I'm not going back."*
}}

**NPC: Elara Thornhill**


![Elara Thornhill](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-elara-thornhill.jpg){width:200px,float:right,margin-left:10px}

*Medium humanoid (human), neutral good*

**DM Note:** Not Elara Thornwood, the Red Wolf of Quest 1.3. If players mix the two up, call this one "the Baron's daughter."

**Appearance:** 19 years old, dark hair, noble features, simple clothing, sun-tanned (new for her), calloused hands from work, defiant eyes

**Personality:**  
- Strong-willed, not naive
- Knows what she wants
- Loves her mother but resents her father
- Has thought this through carefully
- Not being controlled or enchanted: this is her choice

**Stats:** Use **Commoner** (4 HP), will not fight but will run

**Elara's Truth:**

If PCs talk to her peacefully:

{{description,note
*"Let me guess: my father told you I was kidnapped? Enchanted? That I'm a silly girl who doesn't know her own mind?*

*I'm nineteen. I'm an adult. I know exactly what I'm doing. I love Thomas. He loves me. We want to build a life together. But my father sees me as property, a trading piece for political alliances.*

*He was arranging my marriage to Duke Harmond. The man is forty-five years old. He's buried two wives already. My father didn't ask my opinion, he just told me it was 'decided.'*

*So yes, I left. I chose Thomas. I chose freedom. I chose love over duty. And I'm not going back.*

*If you're here to drag me back... you'll have to tie me up and carry me. I won't go willingly. And I'll hate every mercenary who helps my father cage me again."*

}}

**Insight DC 10:** She's telling the truth. She's not enchanted, not manipulated. This is genuine choice.

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**If PCs ask about Thomas:**

*"Thomas is kind. He's gentle. He's the first person who ever asked what I wanted instead of telling me. His family is wealthy enough. He's not after my father's gold. He wants me. Just me. That's enough."*

**If PCs ask about her mother:**

*"I miss her. Gods, I miss her. But she won't stand up to father. She never has. She told me once, 'Sometimes we sacrifice freedom for security.' I refuse to make that trade."*

**If PCs mention Duke Harmond:**

*"He's not evil. Just... old. Boring. Entitled. He views me as decoration, a young wife to produce heirs. That's my entire value to these men. My father sees a political alliance. Harmond sees a breeding mare. Only Thomas sees Elara."*

### **The Truth Revealed**

After investigating, players should understand:

- Elara was NOT kidnapped  
- She chose to leave willingly  
- Thomas is genuinely in love, not a con artist  
- Baron is controlling but loves his daughter (in his way)  
- This is about freedom vs. family duty  
- No clear villain, just opposing values

**Now players must choose despite having all the facts.**

## Branching Paths

### **Path A: Working For The Baron**

If PCs accept Baron's contract:

**Phase 1: The Approach**

Baron provides:
- Map to cottage
- Description of Elara
- 100gp upfront, 100gp on delivery
- Orders: "Bring her back alive. Unharmed. Use force only if necessary."

##### Read Aloud:
{{description,note
*You approach the cottage at dusk. As expected, Thomas Redwood is outside, chopping firewood. He sees you coming. His face falls. He knows why you're here.*

*He drops the axe and sprints inside, shouting: "Elara! They're here! The Baron sent them!"*

*Moments later, Elara appears in the doorway. Behind her, three armed figures emerge from the cottage: mercenaries. Thomas hired protection.*

*One of them, a scarred woman with a longsword and shield, calls out: "You're trespassing. Leave now or we make you leave."*

}}

\column

**Encounter:** 3 **Rival Mercenaries** (Thomas's hired guards)

- 1 **Thug** (female leader, CR 1/2) - Uses longsword and shield (AC 13)
- 2 **Thugs** (Male guards, CR 1/2 each) - Use clubs, pack tactics

**Tactics:**  
- Mercenaries defend the cottage, don't pursue
- Leader shouts: "We don't want to fight! Just leave them alone!"
- If PCs attack, they defend but try for non-lethal (don't want murder charges)
- If leader drops below 10 HP, she calls retreat
- Thomas and Elara barricade inside cottage during fight

**Non-Combat Options:**

**Option: Negotiation** (Persuasion DC 16)  
- Offer rival mercenaries MORE money to walk away (requires 100gp bribe)
- Success: They leave, apologize to Thomas, "business is business"
- Failure: They refuse, see PCs as dishonorable

**Option: Intimidation** (DC 15)  
- Threaten rivals with guild backing or superior numbers
- Success: They back down, leave angry
- Failure: They attack out of pride

**Option: Deception** (DC 17)  
- Lie about Baron's intentions ("He just wants to talk!")
- Success: Rivals lower guard, can be surprised or convinced to mediate
- Failure: They attack, angry at deception

**Phase 2: Elara's Resistance**

Once rivals are dealt with (fought, bribed, or convinced), face Elara:

##### Read Aloud:
{{description,note
*The cottage door opens. Elara stands there, knife in hand, useless against armed mercenaries, but she's not going quietly. Thomas stands behind her, protective but helpless.*

*"So you chose him," Elara says bitterly. "You chose gold over doing the right thing. Typical. My father knew exactly what mercenaries to hire."*

*She raises the knife, not to attack, but to her own throat.*

*"I won't go back. I'd rather die free than live in a cage. You'll have to bring him my corpse. Tell him I loved him, but I loved freedom more."*
}}

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**The Hostage Situation:**

**Option 1: Call Her Bluff** (Insight DC 15)
- Success: you see she is not bluffing. If PCs call it anyway, she cuts herself (1 slashing damage) and demands you leave
- **DM Note:** She IS serious. This is her last stand.

**Option 2: Disarm Her** (Athletics, contested by her Athletics or Acrobatics)  
- Success: Grab the knife, restrain her
- Failure: She cuts herself (1 slashing damage), screams for Thomas

**Option 3: Convince Her** (Persuasion DC 18, very hard)  
- Argue that Baron loves her, will listen, she can negotiate terms
- Success: She agrees to meet father with YOU as mediators
- Failure: She refuses, threatens self-harm

**Option 4: Knock Her Out** (Non-lethal attack)  
- Hit her unconscious, tie her up
- Thomas attacks you (futilely, easily subdued)
- **Consequence:** Most brutal option, but "completes" contract

**Option 5: Walk Away**  
- Refuse to force her
- Return to Baron, report she'd rather die
- Baron is furious, refuses payment, hires assassins to target Thomas
- **Consequence:** Contract broken, reputation hit, but conscience clear
- Varak counts it a minor infraction, not a broken contract (the Baron misstated the job): a 50gp fine and a warning

**Phase 3: The Return**

If you successfully retrieve Elara (willing or not):

##### Read Aloud:
{{description,note
*Baron Thornhill waits at the guild hall. When you bring Elara through the door, his face floods with relief, then hardens when he sees her expression. Hatred. Pure, burning hatred.*

*"Father," she says coldly. "I hope you're happy. You've proven you can buy anything. Even your daughter's freedom."*

*The Baron reaches for her. She flinches away.*

*"Elara... I did this because I love you. You'll understand when..."*

*"When I'm older?" She laughs bitterly. "I understand now. You don't love me. You love controlling me. That's not the same thing."*

*She turns to you.*

*"Enjoy your blood money. I hope it buys you something worth selling your soul for."*
}}

**Baron's Payment:**

Baron pays the 100gp remainder (total: 200gp).

He offers his "favor" (can be called in later, Act II):
- Access to noble connections
- Letters of introduction
- Legal protection for one crime
- Invitation to high society events

**Consequence Tracking:**

- Quest complete, contract honored
- 200gp earned
- Reputation: see Reputation Impact
- Elara is returned against her will
- Thomas is heartbroken, possibly suicidal
- Baron believes he "saved" his daughter
- Elara will escape again within weeks (DM option for later)

**What Happens Next:**

One week later, PCs might hear:
- Thomas attempted suicide (survived, barely)
- Elara is locked in her room, refusing food
- Baron hired guards to watch her 24/7
- Rumors of forced marriage to Duke Harmond proceeding

:
**IF PCs feel guilty:** That's the point. Welcome to mercenary life. 

### **Path B: Working For Thomas**

If PCs accept Thomas's contract:

**Phase 1: The Preparation**

Thomas pays 75gp upfront (half) and the rest on success; his family's money covers supplies and bribes.

His plan:  
- Hide at cottage for 2 weeks
- Save enough gold to bribe border guards
- Flee into the Contested Lands, where the Baron has no authority
- Start new life under assumed names

**PCs must:**  
- Defend cottage from Baron's mercenaries
- Keep Elara and Thomas safe
- Prevent kidnapping

**Fortifying the Cottage:**

PCs have 1 day to prepare before attack. Options:

**Option: Set Traps** (Survival DC 13)  
- Pit traps, tripwires, caltrops around perimeter
- Success: Attackers have disadvantage on first round
- Failure: Traps ineffective or hurt you

**Option: Barricade Doors** (Athletics DC 12)  
- Reinforce cottage, create chokepoints
- Success: +2 AC while inside, advantageous terrain
- Failure: Minimal improvement

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Option: Gather Allies** (Persuasion DC 15)  
- Hire more mercenaries with Thomas's gold (50gp)
- Success: 2 **Guards** join as backup
- Failure: No one wants to fight against Baron

**Option: Create Escape Route** (Investigation DC 14)  
- Dig tunnel/secret exit for emergency escape
- Success: Can evacuate Elara if overwhelmed
- Failure: No escape route

**Phase 2: The Assault**

The next evening, Baron's mercenaries attack:

##### Read Aloud:
{{description,note
*Sunset. The forest around the cottage grows quiet, too quiet. Birds have stopped singing. Then you see them: Four armed figures emerging from the treeline. Professional. Military bearing. Better equipped than you expected.*

*The leader, a woman in splint armor, raises her hand. Her voice is firm, authoritative:*

*"By order of Baron Thornhill, surrender the girl! You're harboring stolen property! Resist and you'll be charged with kidnapping!"*

*Behind you, in the cottage, Elara whispers: "Please don't let them take me. Please."*

}}

**Encounter:** 4 **Baron's Mercenaries**  
- 1 **Veteran** (Female leader, CR 3) - Splint armor, longsword, heavy crossbow
- 3 **Guards** (Male soldiers, CR 1/8 each) - Chainmail, spears
- 1 **Thug** (rogue infiltrator, CR 1/2), Stealth +4, enters at round 3

**Tactics:**  
- Leader attempts peaceful surrender first
- If refused, guards advance while leader provides ranged support
- Focus on subduing, not killing (want Elara alive)
- If leader drops below 25 HP, calls retreat
- Guards surrender if leader falls

**Special Complication:**

Halfway through fight (round 3):

##### Read Aloud:
{{description,note
*Elara screams from inside the cottage. You spin, a fifth mercenary, a rogue, has infiltrated through a window! He has Elara in a headlock, knife to throat!*

*"Stop fighting or she dies! Baron wants her alive, but I'm authorized to wound her if necessary! Drop your weapons!"*
}}

**The Hostage Crisis:**

**Option 1: Negotiate** (Persuasion DC 14)  
- Offer gold to rogue (100gp)
- Success: He releases her, takes gold, vanishes
- Failure: He demands more or tightens grip

\column

**Option 2: Ranged Attack** (Attack roll at disadvantage)  
- Shoot rogue without hitting Elara
- Success (high roll): Rogue drops, Elara safe
- Failure (low roll): Might hit Elara (DM discretion)

**Option 3: Distraction** (Deception DC 13)  
- Create diversion, Thomas tackles rogue
- Success: Thomas and rogue grapple, Elara escapes
- Failure: Rogue cuts Elara (1 slashing damage), maintains control

**Option 4: Surrender**  
- Drop weapons, let them take Elara
- Contract failed, no payment
- But everyone lives
- Varak counts it a minor infraction, not a broken contract: a 50gp fine and a warning

**Resolution:**

If mercenaries are defeated or driven off:

##### Read Aloud:
{{description,note
*The Baron's mercenaries retreat, dragging wounded with them. Their leader shouts back:*

*"This isn't over! The Baron has resources! He'll send more! You can't protect her forever!"*

*Inside the cottage, Elara is shaking. Thomas holds her. She looks at you:*

*"Thank you. Thank you for choosing us. For choosing love over gold. I won't forget this."*
}}

**Thomas's Payment:**  
Pays the remaining 75gp (total: 150gp).

Also offers:
- Family heirloom: **Merchant's Signet Ring** (worth 100gp, or connections to merchant network)
- Gratitude: Will help PCs in future if possible
- Safe house: Can use cottage as hideout if needed

**Consequence Tracking:**

- Quest complete, contract honored
- 150gp earned (+ ring worth 100gp)
- Reputation: see Reputation Impact
- Elara and Thomas are safe (for now)
- Baron is furious, considers you enemies
- Baron may send assassins later (Act II hook)
- Lovers owe you their happiness

**What Happens Next:**

Two weeks later, PCs might hear:
- Elara and Thomas successfully fled into the Contested Lands
- Baron is raging, demanded guild hand over PCs (Varak refused)
- Baron posted 500gp bounty for information on daughter's location
- PCs are personae non gratae in noble circles

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**If PCs feel good:** Enjoy it. Moral victories are rare in this campaign.


### **Path C: Mediation** (Rare Success Path)

If PCs successfully mediate (DC 20 Persuasion, very difficult):

**The Meeting:**

Baron agrees to meet Elara, no guards, neutral ground (guild hall).

##### Read Aloud:
{{description,note
*Father and daughter face each other across Varak's desk. The tension could be cut with a knife. Elara's arms are crossed, defiant. The Baron looks older, tired, almost broken.*

*He speaks first: "Elara... I thought I'd lost you."*

*"You did lose me, Father. You lost me when you treated me like property."*

*"I was trying to protect you! The world is dangerous..."*

*"So you wanted to lock me in a tower? Marry me to a stranger? That's not protection. That's control."*

*Silence. The Baron's hand trembles. When he speaks again, his voice cracks:*

*"I love you. You're my daughter. My only daughter. I just... I don't want you to make mistakes that will hurt you."*

*"Then trust me to make my own mistakes. Trust that you raised me well enough to choose for myself."*

}}

**The Negotiation:**  
PCs can help mediate. Persuasion checks to find middle ground:

**Option A: Compromise** (DC 15)  
- Elara agrees to wait 6 months before marrying Thomas
- Baron agrees to meet Thomas, evaluate him fairly
- If Thomas proves himself worthy (business success), Baron gives blessing
- Both agree to this trial period

**Option B: Conditional Blessing** (DC 16)  
- Baron allows marriage IF Thomas proves financial stability
- Elara must visit family monthly
- No forced marriages to others
- Thomas must sign prenup protecting family assets

**Option C: Clean Break** (DC 18)  
- Baron releases Elara from family obligations
- She gets modest dowry (500gp) to start new life
- She renounces claim to inheritance
- They part on neutral terms, no hard feelings

\column

**If Successful:**

Both clients pay half their offered amounts:
- Baron pays 100gp
- Thomas pays 75gp
- Total: 175gp

Plus both are grateful:
- Baron's favor (can be called later)
- Thomas's ring and friendship

**Consequence Tracking:**

- Quest complete, both contracts satisfied
- 175gp earned + ring
- Reputation: see Reputation Impact
- No enemies made
- Family healing begins
- Rare "good" ending in gray campaign
- PCs learn sometimes talking beats fighting

### **Path D: Refuse Both Contracts**

If PCs walk away:

**Varak's Response:** 

{{description,note
*"Walking away. Interesting. Not cowardice: I saw you thinking it through. Sometimes refusing a contract is smarter than taking a bad one.*

*Both clients will hire other mercenaries. You'll probably watch them fight in the streets. Stay out of it or you'll make enemies of both sides.*

*No payment, but no blood on your hands either. Some mercenaries care about that. Most don't survive long, but some do."*

}}

**What Happens:**  
One week later, PCs witness the outcome:

##### Outcome Table

| d6 | Result | Description |
|:--:|:-------|:------------|
| 1-2 | **Baron Wins** | His mercenaries retrieved Elara by force. Thomas was beaten, left for dead. Elara is locked up, miserable. PCs could have prevented this. |
| 3-4 | **Thomas Wins** | His mercenaries fought off Baron's forces. Elara and Thomas escaped into the Contested Lands. Baron is furious, two mercenaries dead. PCs could have earned gold. |
| 5 | **Both Sides Bloody** | Mercenaries fought to mutual destruction. Multiple deaths, Elara wounded in crossfire. Thomas killed, Elara returned to Baron. Everyone loses. |
| 6 | **Unexpected Truce** | Mercenaries refused to fight (too bloody). Baron and Thomas negotiated directly. Compromise reached without PC help. Everyone lives, but PCs missed credit. |

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Consequence Tracking:**

- No quest completion
- 0gp earned
- Reputation: see Reputation Impact
- Outcome happens without PC involvement
- PCs learn some conflicts resolve themselves 
- Or don't, and people die

## Aftermath & Epilogue

Regardless of path chosen, Quest 1.2 concludes with:

### **Varak's Debrief**

##### Read Aloud:
{{description,note
*Varak pours himself a drink, rare for him. He gestures for you to sit.*

*"That was messy. Family disputes always are. You made a choice. Right or wrong doesn't matter. That's philosophy, not business. If you took a contract, what matters is that you honored it."*

*He leans forward.*

*"But here's the lesson: Every choice makes enemies. Work for the Baron? Thomas hates you. Work for Thomas? Baron hates you. Try to please everyone? They both distrust you. Walk away? They both think you're useless.*

*"There's no 'good' answer in this business. Only choices and consequences. Get used to it. This is what we do."*
}}


### **Reputation Impact**

Track these for future quests:

**If Worked for Baron:**  
- +1 Noble Ally
- -1 Common Folk Enemy
- Known as "Noble's Dog" by some
- Future noble clients more likely

**If Worked for Thomas:**  
- +1 Common Folk Ally
- -1 Noble Enemy
- Known as "Romantic" or "Rebel"
- Future noble clients less likely

**If Mediated:**  
- +1 Mediator
- Both sides respect but don't fully trust
- Known as "Peacemaker"
- Future clients seek you for negotiations

**If Refused:**  
- +1 Cautious
- -1 Both sides see as "unreliable"
- Known as "Picky" about contracts

### **Quest Rewards Summary**

**Path A (Baron):** 200gp + noble's favor  
**Path B (Thomas):** 150gp + ring (100gp value) + gratitude  
**Path C (Mediation):** 175gp + ring + noble's favor + both grateful  
**Path D (Refused):** 0gp + clean conscience  

### **Lingering Consequences**

This quest will echo through the campaign:

**Act II Possibilities:**  
- Baron calls in favor (if worked for him)
- Thomas asks for help again (if worked for him)
- Elara contacts PCs (if she escaped)
- Assassins target PCs (if Baron is enemy)
- Rival mercenaries remember you (if fought them)

### **Level Up**

PCs should reach **Level 3** after completing Quest 1.2.



## DM Guidance: Quest 1.2

### **Key Themes**

1. **No Clear Right Answer:** Both clients have valid perspectives
2. **Choose Your Enemies:** Every choice makes someone hate you
3. **Love vs Duty:** Explore the conflict between heart and obligation
4. **Consequences Matter:** This choice ripples through campaign

### **Running the Negotiation Scene**

- Let both clients argue passionately
- Make Baron sympathetic (he loves his daughter, just misguided)
- Make Thomas earnest (he's genuine, not a con artist)
- Make Elara strong-willed (not a damsel, an adult making choices)
- **Don't judge player choices** - present both as equally valid contracts

### **Combat Difficulty**

**If PCs Chose Baron:**  
- 3 rival mercenaries (1 Thug leader CR 1/2, 2 Thugs CR 1/2)
- 300 XP for four level-2 PCs = Easy (just under Medium)

**If PCs Chose Thomas:**  
- 4 Baron's mercenaries (1 Veteran CR 3, 3 Guards CR 1/8), plus the infiltrator (Thug CR 1/2) at round 3
- 775 XP for four level-2 PCs = Hard; 875 XP, Deadly, once the infiltrator joins
- Add fortification advantages to balance

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

### **Adjusting Difficulty**

**If Party Struggles:**  
- Reduce enemy numbers by 1
- Have reinforcements arrive late (PCs can escape)
- Rivals offer surrender earlier

**If Party Dominates:**  
- Add 1-2 more enemies
- Enemies have better tactics
- Add environmental hazards (fire, collapsing building)

### **Moral Complexity Notes**

**This quest works because:**  
- Baron isn't evil (controlling but loving)
- Thomas isn't perfect (idealistic, and out of his depth)
- Elara isn't naive (adult making informed choice)
- No one is lying (all three tell truth from their perspective)

**The conflict is VALUES, not good vs evil:**  
- Family duty vs personal freedom
- Tradition vs love
- Security vs autonomy
- Father's protection vs daughter's agency

### **Player Agency**

**Respect all choices:**  
- Working for Baron is valid (contract, money, order)
- Working for Thomas is valid (romance, freedom, right thing)
- Mediating is valid (peace, wisdom, creativity)
- Refusing is valid (no good option, stay neutral)

**Don't punish players for "wrong" choice because there isn't one.**

**NPCs to Add to Compendium:**  
- Baron Darius Thornhill (Noble with combat training)
- Thomas Redwood (Commoner, enhanced stats)
- Elara Thornhill (Commoner)
- Rival Mercenaries (Thugs)
- Baron's Mercenaries (Veteran, Guards)
- Rogue Infiltrator (Thug with stealth)

**Items to Add:**
- Merchant's Signet Ring (100gp value, merchant network access)
- Noble's Favor (political resource for Act II)

\column

## Quest 1.3: Blood Money

**Level:** 3   ::
**Duration:** 2-3 sessions   ::
**Objective:** Eliminate "bandit leader" terrorizing trade routes, or discover the truth   ::
**Key NPCs:** Elara Thornwood, Merchant Consortium Representatives, Captain Willem   ::
**Rewards:** 500gp (base), or 300gp + ally, or political power   ::
**Theme:** "One person's terrorist is another's freedom fighter" ::


**DM Note: The Merchant Consortium** ::

*The Merchant Consortium is a regional chapter of the continental Merchant League, operating out of Crossroads along the Thornwood trade routes. While the Merchant League as a whole is a legitimate trade organization (see World Guide), individual consortiums sometimes engage in less ethical practices. The Crossroads chapter includes merchants who participated in the fraudulent seizure of Thornwood lands, corruption that the larger League has either ignored or been unaware of. This subplot reflects how legitimate organizations can harbor corrupt elements.*


### **Quest Setup**

A week has passed since Quest 1.2. PCs have settled into guild life. Then Varak summons them with an unusual contract, high-paying, but there's something off about it.

##### Read Aloud:
{{description,note
*Varak's office is unusually crowded. Three merchants in expensive clothing stand before his desk, arguing over a map. Behind them, a tall man in armor, clearly military, listens with arms crossed. They all turn when you enter.*

*The lead merchant, a portly man with gold rings on every finger, steps forward. His smile is oily, practiced.*

*"Ah! The mercenaries! Excellent! We have a lucrative opportunity for competent professionals. Five hundred gold pieces to solve a problem that's been bleeding us dry for months. Interested?"*

**Varak's Briefing:**

*"High-paying contract. Merchant Consortium wants a bandit leader eliminated. This 'Red Wolf' has been hitting caravans for three months, stealing goods, disrupting trade. The consortium's tried hiring guards, doesn't work. They want the head of the snake cut off."*

*He leans forward.*

*"Before you ask, yes, I verified the contract. It's legitimate. The bandits ARE attacking caravans. People ARE getting hurt. This isn't a scam. But..."*

*He pauses.*

*"The pay is high. 500 gold for one bandit? That's suspicious. Either she's incredibly dangerous, or there's more to this story. Find out which before you commit."*
}}
{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

### **Client Presentation**

**NPC: Merchant Lord Castor Goldweave** ::

*Medium humanoid (human), lawful evil (thinks he's lawful neutral)*

**Appearance:** 50s, overweight, gold rings, expensive silk clothing, oily smile, calculating eyes ::

**Personality:** ::
- Greedy but not stupid
- Sees people as profit margins
- Hides behind "legitimate business"
- Actually corrupt but legal
- Believes money justifies everything

**Stats:** Use **Noble** (CR 1/8), will never fight ::

**Castor's Pitch:** ::

{{description,note
*"Gentlemen, ladies, let me explain the situation. For three months, a bandit calling herself 'Red Wolf' has terrorized the Thornwood trade route. She's stolen over 5,000 gold pieces worth of merchandise. Attacked twelve caravans. Three guards are dead.*

*We've tried hiring more guards. She avoids them. We've tried negotiating: she refuses. We've tried going through legal channels, the local magistrate is... unhelpful.*

*So we're hiring professionals to solve this permanently. Find her base. Kill her and her top lieutenants. Break the gang. We'll pay 500 gold pieces, 250 upfront, 250 when we see her head.*

*The Thornwood Forest is her territory. She strikes at night. She has maybe twenty bandits with her. Former soldiers, we think. Disciplined. Dangerous.*

*Questions?"*
}}

**If PCs ask questions:** ::

**"Why so much gold for one bandit?":** *"Because she's cost us ten times that! And she's organized, this isn't some desperate peasant. She's military-trained, tactical, effective. Worth the price to eliminate her."* ::

**"Who is she?":** *"Some disgraced noble, we hear. Calls herself 'Red Wolf' but rumors say her real name is Elara Thornwood, used to own the forest before... well, before she lost it."* ::

**"Lost it how?":** *"Legal disputes. Debts. Foreclosure. Not our concern, we bought the trade rights legally. But she apparently disagrees with the courts."* ::

**"What if she surrenders?":** *"We want her dead. She's a symbol now, other would-be bandits are watching. If she surrenders and walks away, we look weak. Make her disappear."* ::

**"What about her followers?":** *"Kill them, scare them off, we don't care. Just make sure Red Wolf doesn't come back."* ::

**Insight DC 14:** Castor is hiding something. He's nervous about PCs investigating too closely. ::

**Insight DC 18:** He specifically wants her dead quickly, before she can talk to authorities or make a public case.
\column
### **The Military Advisor**

**NPC: Captain Willem Hartstone**

![Captain Willem Hartstone](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-captain-willem-hartstone.jpg){width:200px,float:right,margin-left:10px}

*Medium humanoid (human), lawful neutral*

**Appearance:** 40s, military bearing, scarred face, practical armor, weary eyes ::

**Personality:** ::
- Former soldier, now mercenary captain
- Works for merchants but uncomfortable with it
- Honor-bound but pragmatic
- Knows something is wrong but needs the money
- Will help PCs if approached right

**Stats:** Use **Veteran** (CR 3) ::

**If PCs approach Willem privately:** ::

{{description,note
*Willem glances at the merchants to make sure they're not listening. He speaks quietly:*

*"Look, I don't like this contract. But I need the money, my company is broke, and these merchants pay well. Just... be careful. This 'Red Wolf' isn't what they're telling you.*

*I've fought her. Three times. She's former military: probably noble cavalry. She had training. And here's the thing: she doesn't kill unless cornered. She takes goods, lets merchants go. She's not a murderer.*

*And her 'bandits'? They're not bandits. They're peasants. Former farmers from Thornwood lands. They follow her willingly.*

*I don't know the whole story, but something isn't right. These merchants are hiding something. If I were you, I'd investigate before taking this contract at face value."*

**If PCs ask him to elaborate:**

*"Ten years ago, House Thornwood owned those forests, and the land, the villages, everything. Then the lord died. His heir, a young woman, suddenly had massive debts called in. The courts ruled against her. The land was auctioned. The Merchant Consortium bought it all for a fraction of its value.*

*The peasants said the debt was forged. Said the consortium bribed the judges. But who's going to believe peasants over merchants? House Thornwood lost everything. The girl vanished. Then, three months ago, 'Red Wolf' appeared.*

*You do the math."*

}}
:
**Insight DC 12:** Willem is telling the truth. He genuinely believes the Thornwood family was cheated.
{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

### **The Decision Point**

Varak interrupts before Willem can say more:

{{description,note
*"Enough speculation. Here's the contract. Read it. Sign it or don't. But decide now, the merchants won't wait forever. And other mercenaries are interested."*
}}

**The Contract:** ::
- **Client:** Merchant Consortium (Castor Goldweave, representative)
- **Target:** "Red Wolf" (real name possibly Elara Thornwood)
- **Objective:** Eliminate target and top lieutenants
- **Payment:** 500gp (250 upfront, 250 on proof of death)
- **Timeline:** 2 weeks maximum
- **Bonus:** +100gp if completed within 1 week

**Fine Print (Investigation DC 13 to notice):** ::
- "Contractor agrees to complete elimination without consulting local authorities"
- "Target must not be taken alive"
- "All evidence of target's death becomes property of client"

**If PCs point out the fine print:** ::

Castor smiles: *"Standard contract terms. We want proof of death, her head, or something identifiable. And we don't want local authorities involved because they're incompetent. That's why we're hiring you. Any other concerns?"*

**The Choice (Before Investigation):** ::

**Option 1: Accept Contract** ::
- Take 250gp upfront
- Hunt Red Wolf
- Complete as written

**Option 2: Refuse Contract** ::
- Walk away
- Someone else will take it
- Red Wolf's fate uncertain

**Option 3: Investigate First** ::
- Ask for time to scout the target
- Castor agrees (reluctantly)
- Gather more information before committing

**Option 4: Take Contract, Investigate Anyway** ::
- Accept upfront payment
- Hunt Red Wolf while investigating truth
- Decide based on what you learn

\column

### **Investigation Phase**

**Smart PCs will investigate before committing. Several options:** ::

**Option A: Talk to Local Villagers** ::

Visit villages near Thornwood Forest (half-day travel). ::

##### Read Aloud:
{{description,note
*The village of Oakshade sits at the forest's edge. Once prosperous, now it's withered, half the cottages empty, fields untended, people sullen. An old woman sits outside the tavern, watching you with suspicious eyes.*

}}

**NPC: Old Mira** (Use Commoner stats)

If PCs buy her ale and talk:

{{description,note
*"You're here about the bandits, aren't you? The merchants sent you. Of course they did. They always send people.*

*Let me tell you about those 'bandits.' They're my neighbors. My friends. People I've known for thirty years. They worked these lands when House Thornwood owned them. Fair wages, good treatment, protection.*

*Then the consortium came. New owners. They doubled rents. Cut wages. Took our tools as 'collateral.' Evicted families who couldn't pay. Twenty families, children included, forced off land they'd worked for generations.*

*When Lady Elara, that's the 'Red Wolf', came back, she didn't come to rob. She came to help. She takes from consortium caravans and gives to us. Food. Medicine. Tools. She's not a bandit. She's the forest's justice.*

*But you don't care, do you? You'll kill her for gold, just like they paid you to. That's what mercenaries do."*
}}

**If PCs probe deeper:**
{{description,note
*"House Thornwood was framed. Lord Thornwood died in hunting accident. Suspicious, but no proof. His daughter Elara inherited. Then suddenly, documents appeared showing massive debts to the consortium. Debts no one had heard of.*

*The consortium called them in. Elara couldn't pay: nobody could, the numbers were impossible. The courts ruled for the consortium. Auction. Elara lost everything.*

*She fled. We thought she was dead. Then three months ago, she came back. But she came back as Red Wolf, and she's been taking back what was stolen, bit by bit."*

}}

**Insight DC 11:** The old woman believes every word. This is her truth. ::

**Option B: Examine Legal Records** ::

Visit local magistrate's office (costs 10gp in bribes, Investigation DC 15).

**What You Find:** ::

- Lord Thornwood's death certificate (10 years ago, "hunting accident")
- Debt documents (signed by Lord Thornwood, dated 6 months before death)
- Foreclosure notice (debts called in immediately after death)
{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

- Auction records (Merchant Consortium won all lots, suspiciously low bids)
- **Investigation DC 18:** The debt signatures are forgeries (ink doesn't match period, handwriting slightly off)

**Option C: Talk to Local Authorities** ::

Visit the magistrate who ruled on the case.

**NPC: Magistrate Aldric Reeve** ::

![Magistrate Aldric Reeve](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-magistrate-aldric-reeve.jpg){width:200px,float:right,margin-left:10px}

*Medium humanoid (human), neutral evil*

**Appearance:** 60s, pompous, clearly well-paid by someone, nervous when questioned ::

**Personality:** ::
- Corrupt but cowardly
- Was bribed to rule for consortium
- Fears exposure but too deep to back out
- Will lie until caught, then crumble

**If PCs question him about the case:** ::

{{description,note
*"The case was straightforward. Lord Thornwood owed money. He died. The debt passed to his heir. She couldn't pay. The law is clear. Debts must be paid or assets seized. I ruled according to the law."*

}}

\column

**Intimidation DC 14 or Evidence of Forgery:** ::
He breaks down:

{{description,note
*"Fine! FINE! Yes, the consortium paid me! 5,000 gold to rule in their favor! But the debt documents were already there. I just... ignored certain irregularities. I didn't forge anything! I just looked the other way!*

*The consortium wanted the land. Thornwood wouldn't sell. So they created debt, called it in after the lord's convenient death, and took everything. But I didn't kill anyone! I just... processed paperwork!*

*Please don't report this. They'll kill me if I talk. Or worse. I'll lose everything too. Just take your contract and go!"*

}}

**The Truth Revealed:** ::
If PCs investigate thoroughly, they discover:

- Lord Thornwood was murdered (made to look like accident)  
- Debt documents were forged  
- Magistrate was bribed  
- Merchant Consortium stole Thornwood lands through fraud  
- Elara/Red Wolf is the legitimate heir  
- Her "bandits" are loyal peasants seeking justice  
- She only targets consortium goods (never kills unless forced)  
- She's trying to gather evidence to expose the conspiracy  

**The merchants want her dead before she can present her case publicly.** ::

![The Thornwood Forest Camp](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-thornwood-camp.png){position:absolute,bottom:-30px,left:0px,width:100%}
{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

## Branching Paths

### **Path A: Hunt the Red Wolf**

**If PCs accept contract and hunt Red Wolf:** ::

**Phase 1: Finding the Camp** ::

Tracking Red Wolf requires Survival checks:

**Survival DC 15:** Find recent bandit activity (3 days old)  
**Survival DC 18:** Track to general area (within 5 miles)  
**Survival DC 20:** Find exact camp location

**Alternatives:** ::
- **Persuasion DC 14 with villagers:** They'll reveal location if PCs promise not to hurt civilians
- **Interrogate captured bandit:** They're loyal, DC 18 Intimidation to break
- **Follow a caravan as bait:** Red Wolf attacks, follow her back (Stealth DC 16 to remain undetected)

**The Bandit Camp** ::

##### Read Aloud:
{{description,note
*Deep in Thornwood Forest, you find them. Not a bandit camp: a refugee settlement. Some twenty-five people, mostly families. Children play near campfires. Some mend clothes. Others sharpen farming tools repurposed as weapons. This isn't a gang of criminals. It's a community in exile.*

*In the center, a young woman addresses her people. Late 20s, red-haired, wearing practical leather armor and a wolf-pelt cloak. She speaks with authority but also compassion:*

*"Food stores are low. We'll hit another caravan tomorrow, but remember the rules: No killing. Take only from consortium wagons. Let the drivers go unharmed. We're not murderers. We're survivors."*

*Someone calls out: "What if they resist?"*

*She pauses. "Then we run. We're not strong enough to fight mercenaries head-on. Not yet. Our strength is speed, surprise, and the fact that we're fighting for our homes. They're fighting for gold. Remember that difference."*

*Then she sees you. Her hand goes to her sword.*
}}

**NPC: Elara Thornwood / "RED WOLF"** ::

**DM Note:** Not the Elara Thornhill of Quest 1.2: two women share the name. Call this one "Red Wolf" or "Lady Thornwood" at the table to keep them apart. ::

![Elara Thornwood - The Red Wolf](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-elara-thornwood-red-wolf.jpg){width:200px,float:right,margin-left:10px}

*Medium humanoid (human), chaotic good*

**Appearance:** Late 20s, red hair, wolf-pelt cloak, practical leather armor, noble bearing despite rough living, determined eyes ::

**Personality:** ::
- Noble training but hardened by loss
- Tactical and intelligent (former cavalry officer)
- Cares deeply for her people (former peasants)
- Wants justice, not revenge (though line is blurry)
- Will fight to protect her followers, but withdraws rather than die
- Would prefer peaceful solution but expects violence

**Secret:** Elara doesn't just command a band of loyal peasants. She leads the **Thornwood Syndicate**, the largest of the criminal networks under the Shadow Syndicate that still keeps its own name. It grew from the followers she gathered when she first took up arms, and it is her power base for reclaiming what was stolen. She has eyes and ears in every major city, access to smugglers, forgers, and information brokers across both continents. The "bandit" operation is merely the visible tip of a vast organization. ::

**Stats:** Use the **Elara "Red Wolf" Thornwood** block in Appendix A (CR 7): a forest archer with the Red Wolf's Longbow and the Cloak of the Thornwood (Appendix B). ::

**Initial Confrontation:** ::

##### Read Aloud:
{{description,note
*Red Wolf steps forward, hand on sword but not drawing yet. Her voice is clear, authoritative:*

*"You're not merchants. You're too well-armed. The consortium sent you, didn't they? How much are they paying you to kill me? 500 gold? 1,000?"*

*She looks at her people, families, children, elders. Then back at you.*

*"These are my people. Farmers. Craftsmen. Children. Do they look like dangerous bandits to you? We take food and supplies from the consortium because they stole our LAND. Our HOMES. Our LIVES.*

*I am Lady Elara Thornwood. My family owned these lands for six generations. The consortium murdered my father, forged debts, bribed judges, and stole everything. I came back to reclaim what's mine, not through lawyers who can be bought, but through action.*

*So. You have a choice. You can complete your contract: attack a camp full of families and kill a woman fighting for her birthright. Or you can walk away and let us continue our fight against the real criminals.*

*Choose carefully. Because if you attack, I'll defend my people. And some of you will die for the consortium's gold. Is that really worth it?"*
}}
{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**The Choice - Combat or Talk:** ::

**Option 1: Attack Immediately** ::
- Elara and her people fight
- See Combat Encounter below
- Most "bandits" are non-combatants (flee)
- Only 4 trained fighters resist

**Option 2: Talk First** ::
- Elara will explain full story
- Shows evidence (forgery analysis, witness statements)
- Offers alternative solutions
- See negotiation paths below

**Option 3: Ambush at Night** ::
- Attack sleeping camp
- Easy victory but brutal
- Kill civilians or just fighters?
- Massive moral weight

**Option 4: Challenge Elara to Duel** ::
- One-on-one combat
- She accepts (to spare her people)
- Win = contract complete, people scatter
- Lose = you're captured or killed

### **Negotiation Paths**

**If PCs choose to talk:** ::

**Path A1: Switch Sides** ::

*"Help us instead. We can't pay 500 gold, but we can offer you something more valuable: justice. Help us expose the consortium. Present our evidence to the kingdom courts. Be heroes, not hired killers."*

**What she offers:** ::
- 300gp (all she has)
- Evidence of consortium fraud
- Testimony from villagers
- Magistrate's confession (if you got it)
- Political power (exposing corruption)
- Clear conscience

**What she asks:** ::
- Help gather more evidence
- Protect her while she presents case to kingdom courts
- Fight consortium's hired thugs
- Risk your reputation with wealthy clients

**Path A2: Negotiate Truce** ::

*"We'll stop attacking caravans if the consortium agrees to renegotiate land rights. You mediate. Both sides meet, neutral ground, you ensure fair dealing."*

**Persuasion DC 16 with Elara:** She agrees to temporary ceasefire   ::
**Persuasion DC 18 with Consortium:** They agree to meeting (planning ambush) ::

If meeting happens:
- Consortium sends assassins to kill Elara at "negotiation"
- PCs must decide: warn her or let it happen
- If warned, combat against assassins
- If not warned, Elara dies, you get paid but blood on hands

**Path A3: Fake Her Death** ::

*"Help me disappear. Give the consortium a body, someone already dead, burned beyond recognition. I'll take my people to Aethoria, start new life. They think I'm dead, they stop hunting me."*

**What's needed:** ::
- Find a body of similar build (grim but practical)
- Burn it with Elara's signature wolf pelt
- Present it as her corpse
- Convince consortium (Deception DC 16)

**Success:** 500gp, Elara escapes, everyone lives   ::
**Failure:** Consortium discovers ruse, sends assassins, Elara hunted forever ::

**Path A4: Trial by Combat (for the land)** ::

*"The old laws allow trial by combat for land disputes. Challenge the consortium's claim. I'll fight their champion. If I win, my claim is legitimate by law. Will you help me arrange this?"*

**Persuasion DC 18 with kingdom authorities:** They agree (rare but legal)   ::
**Consortium must provide champion:** They hire powerful mercenary (CR 6) ::

This becomes a legal, public duel:
- Win = Elara regains lands legally
- Lose = She dies, claim dismissed
- PCs can help her train, provide equipment, or even fight as her champion

### **Combat Encounter** (If Attacked)

**Defenders:** ::

**Difficulty:** Deadly for four 3rd-level characters (threshold 1,600 XP). Elara withdraws once bloodied, so count half her XP: 1,450 + four Guards 100 = 1,550; five creatures, x1 = 1,550. Fought to the end she is 3,000 adjusted, nearly twice Deadly. ::

**1x Lady Elara Thornwood** (Appendix A block, CR 7) ::
- Opens with a parley (see Initial Confrontation); fights only if attacked
- Withdraws when bloodied (56 HP or fewer): Smoke Bomb, Hide, gone into the forest
- Her bow can drop a 3rd-level character in one turn; she shoots to wound and drive off, not to kill

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**4x Thornwood Fighters** (old soldiers of her father's guard) ::
- Use **Guard** stats (CR 1/8 each)
- Loyal to death
- Protect non-combatants first

**20x Non-Combatants** (Commoners, CR 0) ::
- Families, children, elderly
- Will flee if able
- Some will beg for mercy
- Killing them is optional (and monstrous)

**Tactics:** ::

**Elara's Strategy:** ::
- Fights defensively, buying time for non-combatants to flee
- Uses terrain (trees, cover)
- Calls for her people to run
- Focuses on strongest PC (perceived leader)
- Withdraws when bloodied once the non-combatants are clear; surrenders if cornered
- Stays to cover her people while innocents are threatened, but never fights to the death

**If PCs Kill Non-Combatants:** ::
- Elara goes berserk (rage: advantage on attacks, resistance to damage)
- Fighters fight to death, no surrender
- Villagers hear about it (reputation -5, you're baby killers)
- Even consortium is disgusted (you're monsters)

**If PCs Spare Non-Combatants:** ::
- Elara respects that (might surrender if beaten)
- Fighters might surrender if she orders it
- Villagers grateful (reputation +1, you have standards)

**If Elara is Defeated (caught before she can withdraw):** ::

{{description,note
*She falls to her knees, bleeding, sword dropped. She looks up at you:*

*"Do it. Kill me. Take your blood money. But know this, you didn't kill a bandit today. You killed the last hope these people had. The consortium wins. Corruption wins. And you helped it happen.*

*I hope your gold keeps you warm at night. I hope it fills the void where your honor used to be."*

}}

**The Final Choice:** ::
- Kill her (complete contract, 500gp, weight of murder)
- Spare her (break contract, lose money, gain unlikely ally)
- Capture her (breaks the "not taken alive" fine print: partial payment at best; she'll be executed legally)
\column
### **Path B: Refuse Contract (Walk Away)**

**If PCs refuse to take the contract:** ::

Castor is furious:

{{description,note
*"Fine! We'll find mercenaries with actual spines! Plenty of sellswords in Crossroads happy to earn 500 gold. You're missing out on the easiest money you'll ever see!"*
}}

**What happens:** ::

**1 week later, PCs hear:** ::
- Another mercenary company took the contract
- They attacked the camp
- Red Wolf and 12 of her people are dead
- Survivors scattered into the forest
- Consortium is "pleased"
- The other mercenaries are drinking at the tavern, celebrating

**PCs can:** ::
- Do nothing (story ends, they live with knowing they could have helped)
- Confront the mercenaries (social encounter, possible fight)
- Hunt down survivors (try to help too late)
- Investigate and posthumously clear Thornwood name

**Consequence:** You walked away. Sometimes that's the right choice. Sometimes it isn't. ::

### **Path C: Expose The Consortium**

**If PCs gather evidence and present it:** ::

**Requirements:** ::
- Testimony from magistrate (confession)
- Forgery analysis (proof debts were fake)
- Witness statements (villagers)
- Elara's evidence (documents she's gathered)

**Where to present:** ::
- Kingdom courts in capital
- Public forum (risky, consortium has power)
- Regional governor (might be bribed too)

**Persuasion DC 16 to be heard:** ::
**Evidence presented convincingly:**   ::

**Outcome: PUBLIC TRIAL** ::

{{description,note
*The hearing lasts three days. Consortium lawyers argue. Elara presents evidence. You testify. The magistrate confesses (reluctantly). Villagers speak. The forgeries are examined.*

*The judge deliberates. Finally:*

*"This court finds that House Thornwood was defrauded. The debts were forged. The lands were stolen. Lady Elara Thornwood is the legitimate heir. The Merchant Consortium is ordered to return all Thornwood properties and pay restitution."*
}}

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Result:** ::
- Elara regains her lands
- Consortium is fined 10,000gp
- Magistrate is stripped of office
- Castor Goldweave arrested for fraud

**Payment:** ::
- Consortium pays you nothing (you betrayed them)
- Elara pays you 300gp (all she has)
- Kingdom pays 200gp reward for exposing corruption
- **Total: 500gp** (same as contract, but with honor)

**Reputation:** ::
- +3 with common folk ("Heroes!")
- +2 with honest merchants
- -5 with Merchant Consortium
- -1 with corrupt officials
- Known as "Just" or "Corruption Fighters"

### **Path D: Complete Contract (Deliver Her Head)**

**If PCs kill Elara and deliver proof:** ::

##### Read Aloud:
{{description,note
*You return to Crossroads. Castor Goldweave meets you at the guild hall, smiling when he sees the wolf pelt: stained with blood.*

*"Excellent work! The Red Wolf is dead! Here, 250 gold, as promised, and the 100 bonus for finishing within the week. With the 250 you had up front, 600 gold total!"*

*He's practically giddy.*

*"You've done the entire region a service! Trade will flow freely again! Profits will soar! This calls for celebration!"*

*Behind him, Varak watches you silently. His expression is unreadable. He knows what you did. He knows what it cost.*


}}

**Payment:** ::
- 600gp total (500 if not done within the week)
- Consortium is thrilled

**Reputation:** ::
- +3 with Merchant Consortium (you're reliable killers)
- +1 with wealthy clients (proven track record)
- -3 with common folk (you killed their hero)
- -2 with honest authorities (you killed legitimate heir)
- Known as "Ruthless" or "Corporate Thugs"

**Lingering Consequences:** ::

**Villagers remember:** ::
- Thornwood families hate you
- Will not help you in future
- Some might hire assassins (desperate revenge)

**The Truth Spreads:** ::
- Within weeks, evidence of forgery surfaces
- Kingdom launches investigation (too late for Elara)
\column
- Consortium members arrested
- You helped them get away with murder just long enough

**Moral Weight:** ::
- You killed a woman fighting for her family's justice
- You protected corrupt merchants
- You chose gold over righteousness
- That's the job. That's what mercenaries do.

**Varak's Comment (Private):** ::

{{description,note
*"You completed the contract. Legally, perfectly, exactly as hired. That's professionalism.*

*But let me ask you something: How much is your soul worth? Because you just sold a piece of it for 600 gold. That's 600 gold per piece. You have many pieces left?*

*I'm not judging. I've made the same trade. Many times. Just... know what you're trading, and for how much. Because one day you'll look in the mirror and not recognize the person looking back.*

*Contract complete. Next job?"*
}}

## Aftermath & Rewards

### **Quest Completion Summary**

**Path A1 (Switch Sides):** 300gp (500 if the case goes to court, Path C), clear conscience, justice served  
**Path B (Walked Away):** 0gp, clean hands, others did dirty work  
**Path C (Exposed Corruption):** 500gp, hero status, made powerful enemies  
**Path D (Completed Contract):** 500gp (600 if done within the week), mercenary reputation, moral stain  
**Path A3 (Faked Death):** 500gp, everyone lives, risky deception  

### **Experience & Level Up**

PCs should reach **Level 4** after completing Quest 1.3.

### **Reputation Tracking**

**If Helped Elara:** ::
- Common Folk: +3
- Nobles (honest): +1
- Merchant Consortium: -5

**If Killed Elara:** ::
- Merchant Consortium: +3
- Common Folk: -3
- Nobles (corrupt): +1

### **NPC Outcomes**

**If Elara Lives:** ::
- Regains lands (if exposed consortium)
- Flees to Aethoria (if faked death)
- Remains fugitive (if truce failed)
- Can be ally in Act II

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**If Elara Dies:** ::
- Thornwood people scattered
- Lands stay with consortium
- Justice denied
- Her death haunts the region

### **Long-Term Consequences (Act II)**

**If Helped Elara:** ::
- She provides safe house
- Vouches for you to resistance movements
- Can call in her aid later
- You're known as "champions of the downtrodden"

**If Killed Elara:** ::
- Consortium trusts you with dirty work
- Common folk distrust you
- Survivors might seek revenge
- You're known as "corporate enforcers"

## DM Guidance: Quest 1.3

### **Key Themes**

1. **Moral Relativism:** Who's the criminal, the "bandit" or the "legitimate businessmen"?
2. **Justice vs Law:** Legal doesn't mean right, illegal doesn't mean wrong
3. **Class Warfare:** Rich vs poor, power vs principle
4. **The Cost of Principles:** Righteousness doesn't pay as well as ruthlessness

### **Running the Investigation**

**Don't Rush It:** ::
- Let players investigate thoroughly
- Reward creative information gathering
- Make the truth gradually clear
- Don't force a choice, let them discover

**Present Both Sides Fairly:** ::
- Consortium is legally right (owns deeds)
- Elara is morally right (was defrauded)
- Neither side is entirely innocent (people have died)
- Let players decide what matters more

### **The Moral Dilemma**

**This works because:** ::
- Elara is ACTUALLY being oppressed (not paranoid)
- Consortium ACTUALLY committed fraud (not misunderstood)
- But Elara IS breaking the law (regardless of reason)
- And people HAVE died (violence has consequences)
- There's no "clean" solution

**What players might debate:** ::
- "Is revenge justice?"
- "Do bad laws deserve to be followed?"
- "Is property theft okay if the property was stolen first?"
- "Are we mercenaries or moral arbiters?"

### **Combat Adjustments**

**If Party Struggles:** ::
- Reduce Thornwood fighters to 2
- Elara withdraws sooner (at 75 HP)
- Fighters surrender sooner

**If Party Dominates:** ::
- Add 2 more Thornwood fighters (Guards)
- Elara holds on until 30 HP before withdrawing
- She has magic item (Ring of Protection)

### **Non-Combat Resolution**

**Heavily reward players who find non-violent solutions:** ::
- Faking death is clever (give inspiration)
- Exposing corruption is heroic (reputation bonus)
- Trial by combat is dramatic (fun side quest)

### **The Weight of Choice**

**However players resolve this:** ::
- Show consequences (NPCs react)
- Track reputation changes
- Let them feel the weight
- Don't punish, just show impact

**If they killed Elara:** ::
- Don't shame them
- Show aftermath (refugees scattered, hope lost)
- Let them sit with that choice
- That's the campaign

**If they saved Elara:** ::
- Don't make it easy
- Consortium is angry
- You've made powerful enemies
- That's the campaign too

**NPCs to Add to Compendium:** ::
- Castor Goldweave (Merchant Lord, Noble stats)
- Captain Willem Hartstone (Veteran, has conscience)
- Elara Thornwood / Red Wolf (Appendix A block, CR 7)
- Magistrate Aldric Reeve (Corrupt official)
- Old Mira (Villager, information source)
- Thornwood Fighters (Guards, loyal retainers)

**Items to Track:** ::
- Red Wolf's Longbow (Appendix B; if looted from her corpse)
- Evidence of Consortium fraud (plot item)
- Wolf pelt cloak (signature item)


{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

## DM Guidance: Quest 1.3 (continued)

### **Design Philosophy**

This quest is about **moral complexity in systems**:

**The Dilemma:** ::
- Elara is legitimately wronged (fraud victim)
- But she's also committed crimes (robbery, assault)
- Consortium legally owns the land (corrupt process, but legal)
- But their ownership is based on fraud
- **Who's right? Who's wrong? Both? Neither?**

**The Test:** ::
- Will PCs follow contracts blindly?
- Will they break contracts for "righteousness"?
- Can they find middle ground?
- Are they mercenaries or heroes?

### **Key DMing Points**

**1. Present Both Sides Fairly** ::

Don't make Consortium cartoonishly evil or Elara saintly:
- Consortium genuinely believes business is business
- Elara has killed when cornered (three caravan guards)
- Both have blood on their hands
- Both have valid arguments

**2. Respect All Choices** ::

Every option in this quest is valid:
- Killing Elara for profit? Valid (mercenary thinking)
- Helping Elara? Valid (justice thinking)
- Staying neutral? Valid (self-preservation)
- Getting creative? Valid (problem-solving)

**3. Consequences Matter** ::

Whatever PCs choose has lasting effects:
- Break contract? Varak docks your standing (no suspension)
- Kill Elara? Villagers remember
- Help Elara? Merchants remember
- Play both sides? Everyone remembers

**4. No Correct Answer** ::

This quest has no "right" choice, only consequences:
- Players should debate this
- Characters should have different opinions
- Party might split on decision
- That's the point

### **Difficulty Adjustments**

**If Party Struggling:** ::
- Reduce Elara's fighters (2 instead of 4)
- Give more obvious clues about the fraud
- Make Consortium more obviously evil
- Offer easier Persuasion DCs

**If Party Dominating:** ::
- Add more followers to Elara's force
- Make Consortium more sympathetic (they didn't know about fraud)
- Add time pressure (Consortium sends second mercenary team)
- Make consequences more severe

### **Roleplaying Elara**

Elara should be **complex, not simple**:

**She's not a victim:** ::
- She chose this path
- She's killed when cornered
- She's a rebel, not a martyr

**She's not a villain:** ::
- She's fighting for justice
- She protects her people
- She's willing to talk before fighting

**She's human:** ::
- Tired of running
- Wants her home back
- Knows she might lose
- Appreciates honesty

**Key Dialogue Beats:** ::

*"I'm not asking you to be heroes. I'm asking you to not be murderers."*
:
*"You think I wanted this? I had a castle. A title. A future. The Consortium took that. So I took it back, one caravan at a time."*
:
*"Kill me if you want. But know what you're doing. You're helping rich men stay rich by killing the people they stole from."*

### **Common Player Questions**

**"Is there a legal solution?"** ::
Yes, but very difficult (DC 18+ checks, weeks of time, corrupt officials)

**"Can we blackmail the Consortium with evidence?"** ::
Absolutely! Creative solution rewarded.

**"What if we just take the evidence and sell it to highest bidder?"** ::
Chaotic Neutral option, both sides might pay to suppress it.

**"Can we take over the territory ourselves?"** ::
Technically yes, but requires army/resources PCs don't have at level 3.
{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

### **This Quest Tests:**

- **Contract vs. Conscience** - What wins?
- **Profit vs. Principles** - Which matters more?
- **System vs. Justice** - Can legal be wrong?
- **Pragmatism vs. Idealism** - Where's the line?

**NPCs to Add:** ::
- Elara Thornwood / Red Wolf (Appendix A block, CR 7)
- Castor Goldweave (Noble)
- Old Mira (Commoner)
- Thornwood Fighters (4x Guard)
- Non-combatants (20x Commoner)

**Items:** ::
- Elara's Family Evidence (plot item)
- Red Wolf's Longbow (if killed)
- Thornwood Signet Ring (if allied)


## Quest 1.4: The Black Ledger

### Blood & Coin Campaign - Act I


**Level:** 4   ::
**Duration:** 2-3 sessions   ::
**Objective:** Infiltrate Lord Pembroke's estate and steal evidence of Consortium corruption   ::
**Key NPCs:** Lord Pembroke, Master Thief "Whisper"   ::
**Rewards:** 750gp (guild payment) + The Black Ledger (critical evidence)   ::
**Theme:** "In the shadows, truth is currency" ::

---

### Quest Setup

After Quest 1.3, the Iron Guild has noticed the Merchant Consortium's activities. Varak summons the party with an unusual proposition.

##### Read Aloud:
{{description,note
*Varak's office is darker than usual. He's closed the shutters. When you enter, he doesn't stand.*

*"Close the door. What I'm about to tell you doesn't leave this room."*

*He slides a leather folder across the desk.*

*"The Consortium's been busy. Land seizures, fraudulent contracts, people disappearing. We've looked the other way because they pay on time. But they've gotten greedy. Started targeting guild members. Three of our people lost property last month to their 'legal' maneuvers."*

*He taps the folder.*

*"There's a ledger. The Black Ledger. Every bribe, every forged deed, every magistrate they own. Lord Pembroke keeps it in his estate vault. We need it. With that evidence, we break their hold over the region."*

*"Payment is 750 gold. But more importantly: you do this, you're not just guild members. You're family."*
}}

![The Black Ledger Discovery](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-black-ledger.png){width:100%,mix-blend-mode:multiply}

### Lord Pembroke's Estate

**Location:** Three days from Crossroads, in the Heartlands  ::
**Description:** A fortified manor house with extensive grounds, private guard force, and several layers of security ::

**External Defenses:** ::
- Stone wall (15 feet high, DC 18 Athletics to climb)
- Patrol route (8 guards, rotation every 2 hours)
- Guard dogs (4 trained mastiffs)
- Magical alarm on main gates

**Internal Layout:** ::

**Ground Floor:** ::
- Great Hall (entertaining, often has guests)
- Kitchens (servant access, back entrance)
- Guard Barracks (12 guards rotate here)
- Servant Quarters

**Upper Floor:** ::
- Lord's Chambers
- Guest Rooms
- Study (decoy documents)
{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Vault Level (Basement):** ::
- Wine Cellar (secret entrance behind wine rack - DC 18 Investigation)
- Treasury (gold, gems - heavily trapped)
- Archives (Black Ledger location)

### Infiltration Options

**Option 1: Social Engineering** ::
- Obtain invitations to Pembroke's upcoming gala (Persuasion DC 16)
- Pose as merchants, entertainers, or servants
- Requires appropriate disguises and cover stories
- Advantage: Access to ground floor legally
- Disadvantage: Limited time, heavy scrutiny

**Option 2: Stealth Entry** ::
- Scale walls, avoid patrols, enter through servant entrance or windows
- Requires multiple Stealth checks (DC 14-18)
- Advantage: Flexibility, no time limit
- Disadvantage: High risk of combat if detected

**Option 3: Inside Help** ::
- Contact disgruntled servant Mira (hates Pembroke for firing her sister)
- Persuasion DC 12 to convince her; DC 16 for full cooperation
- Provides: Guard schedules, vault location, secret entrance
- Advantage: Reliable intelligence
- Disadvantage: Creates witness

**Option 4: The Direct Approach** ::
- Create distraction (fire, fight, false emergency)
- Storm estate during chaos
- Advantage: Simplicity
- Disadvantage: Massive consequences, likely deaths

### The Complication: Whisper


**Master Thief "Whisper"** ::
Another party is after the same prize. Whisper is a legendary halfling thief hired by a rival noble house. The party will encounter her during the heist.


**Encounter Trigger:** When party reaches the vault level, they find: ::
- Fresh lockpicks in the wine cellar door
- A guard unconscious (not dead, Whisper doesn't kill)
- A small calling card: a silver feather

\column

**When They Meet Whisper:** ::

{{description,note
*The vault door is already open. Inside, a small figure in dark leather is copying documents with some kind of magical device. She freezes when she sees you, then relaxes.*

*"Ah. The mercenaries. I wondered when you'd show up."*

*She doesn't reach for her weapons.*

*"We have a problem. There's one ledger and two groups who want it. We can fight (I'll probably win, but you might get lucky) or we can negotiate. Your call."*
}}

**Whisper's Proposal:** ::
- She needs the financial records (different section)
- PCs need the bribery/corruption evidence
- Ledger can be split: each gets what they need
- She'll share guard intel and help them escape

**If Combat:** Use Master Thief "Whisper" stat block (CR 5) ::
- Will flee if reduced to half HP
- Won't kill unconscious PCs (professional courtesy)
- If she escapes, becomes recurring rival/ally

**If Negotiation:** Alliance of convenience ::
- Both parties get evidence
- Whisper provides escape route through servants' tunnel
- May become contact for future jobs

### The Black Ledger

**Lock:** magical; DC 18 thieves' tools or *knock*; the wrong hand sets it off (DC 15 Dex save, 4d6 fire); Lord Pembroke's signet ring opens it cleanly. ::

**Contents Include:** ::
- Bribery records for 7 magistrates
- Forged land deeds (including Thornwood seizure)
- List of "disappeared" witnesses
- Payments to assassin guild
- Connection to Crown officials (minor)
- Tax fraud documentation

**If PCs Read It:** ::
- Insight DC 14: This implicates powerful people
- History DC 16: One name is a Thandris cousin
- Investigation DC 18: There's a code, more secrets buried

### Escape and Consequences

**If Alarm Raised:** ::
- 4 rounds until full guard response (20 guards)
- Lord Pembroke retreats to safe room, calls for Crown intervention
- 10 rounds until magical reinforcements (2 war mages)
{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Clean Escape Rewards:** ::
- 750gp guild payment
- Black Ledger (plot item)
- Guild reputation: "Professionals"
- Whisper as potential contact (ally or rival)

**Messy Escape Consequences:** ::
- Pembroke knows who did it (or suspects)
- Bounty on party's heads (500gp each)
- Crown attention (minor)
- Guild disappointed but pays

**If Party Killed Guards:** ::
- Families demand blood price
- Crown actively hunting them
- Guild distances itself temporarily
- Payment reduced to 300gp

### Quest Resolution

**Return to Varak:** ::

{{description,note
*Varak takes the ledger, flips through it. His face goes pale, then angry, then calculating.*

*"This... this is everything. Names, dates, amounts. The Consortium is finished. And some of these Crown officials..." He trails off.*

*"You've done something important here. More important than you know. There's going to be fallout, arrests, trials, maybe executions. The nobles won't take this lying down."*

*He locks the ledger in his private safe.*

*"Congratulations. You've made powerful enemies. But you've also made powerful friends. The Iron Guild won't forget this."*


}}

**Aftermath Seeds:** ::
- Marcus Blackwood, a refugee leader, is arrested (Quest 1.5 hook)
- Pembroke's allies begin moving against the guild
- One magistrate commits suicide rather than face trial
- Consortium leaders flee or go underground

**Level Up:** PCs should reach Level 5 after Quest 1.4. ::



## Quest 1.5: The Trial

### Blood & Coin Campaign - Act I Finale

**Level:** 5 ::
**Duration:** 2-3 sessions   ::
**Objective:** Navigate Marcus Blackwood's trial, choose justice, corruption, or chaos   ::
**Key NPCs:** Marcus Blackwood, Magistrate Helena Ravens, Lord Pembroke   ::
**Rewards:** 500gp from Varak, plus 1,500gp on acquittal, + Act II positioning   ::
**Theme:** "Justice is what the powerful say it is. Unless someone fights back" ::

![The Trial](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-trial.png){width:91%,mix-blend-mode:multiply}

### Quest Setup

Two weeks after the Pembroke heist. The Black Ledger has caused chaos: arrests, accusations, counter-accusations. And now Marcus Blackwood, a refugee leader near Crossroads whom the party hasn't met, has been arrested on trumped-up charges. The Crown, the court and the public know him only as Marcus, the refugee leader; his family name is his secret (see below).

**The Summons:** ::

{{description,note
*You receive a formal letter sealed with the Iron Guild's mark:*

*"The trial of Marcus, the refugee leader, begins in three days. Your presence is requested, as witnesses, not defendants. What you say may determine whether a good man lives or dies. Choose your words carefully. - Varak"*

*A handwritten note is tucked inside:*

*"The Consortium wants him dead. They've bought the prosecutor. Maybe the judge. We need someone who can't be bought. That's you."*
}}

### Marcus Blackwood's Situation

{{note
**Secret Connection:** Marcus Blackwood is Corvus Blackwood's younger brother, the "Lost Heir" hidden as an infant when their family was destroyed 43 years ago. Marcus was raised on the frontier near Crossroads (where Crown authority is weak) under an assumed identity, going by Marcus alone; the Crown, the court and the public never hear the name Blackwood. He may not know his full heritage or his brother's activities as "Lord Shadows." This connection is explored in the Shattered Oaths campaign. DMs running both should decide if/when this revelation occurs.
}}

**The Charges:** ::
- Murder (two Consortium guards during refugee defense)
- Theft (stealing food for starving refugees)
- Sedition (speaking against the Crown's refugee policies)
- Conspiracy (organizing refugee resistance)

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**The Truth:** ::
- Murder: Self-defense, but witnesses "disappeared"
- Theft: Technically true, but from abandoned Consortium warehouse
- Sedition: He criticized policies, never advocated violence
- Conspiracy: He organized mutual aid, not rebellion

**The Real Reason:** ::
Marcus holds the refugees' deeds for the camp, and they link the Consortium to the land fraud that displaced his people. He's too dangerous to let live. The trial is a formality. They intend to execute him.

### The Three Days Before Trial

**Day 1: Investigation** ::

PCs can gather evidence, find witnesses, or dig into the charges.

**Evidence Opportunities:** ::
- Consortium Warehouse Records (proving food was abandoned) - DC 14 Investigation
- Guard Captain's Personal Notes (showing self-defense context) - DC 16 Stealth or Persuasion
- Witness Survivors (refugees who saw the fight) - DC 12 Persuasion, but witnesses are terrified
- Prosecutor's Bribery (following money trail) - DC 18 Investigation

**Day 2: Alliances** ::

PCs can approach various factions for support.

**Potential Allies:** ::
| Faction | Approach | DC | Benefit |
|---------|----------|----|---------| 
| Iron Guild | Request formal support | 12 | Character witnesses, legal advisor |
| Temple of Sera | Appeal to mercy | 14 | Healing testimony, public sympathy |
| Disgraced Noble | Offer mutual benefit | 16 | Insider court knowledge, procedural tricks |
| Rumor Mill (Mira Copperstone, the Copper Dragon) | Leak story | 15 | Public pressure, harder to bury verdict |
| Whisper | If previous ally | 10 | Dirt on prosecutor |

**Potential Enemies:** ::
- Consortium lawyers (will target PCs if they testify)
- Lord Pembroke (if survived heist, seeking revenge)
- Crown officials named in ledger (want this quiet)

**Day 3: Preparation** ::

Final preparations and possible last-minute discoveries.

**DM Choice - Add Complication:** ::
1. Marcus's family is threatened, testify and they die
2. Prosecutor has forged evidence against a PC
3. Whisper offers to "remove" the prosecutor (creates moral dilemma)
4. A sympathetic guard offers to help Marcus escape (but he refuses)

### The Trial

**Location:** Crossroads Courthouse (unusual, should be in Kaer Thandros, but emergency jurisdiction claimed by the Crown, through officials named in the Black Ledger) ::

**Key NPCs Present:** ::

**Magistrate Helena Ravens** ::
- *Alignment:* Lawful Neutral (truly)
- *Demeanor:* Cold, professional, incorruptible
- *Secret:* Respects rule of law absolutely, if evidence proves innocence, she'll rule fairly regardless of pressure
- *Key Trait:* Hates corruption more than she fears consequences

**Prosecutor Aldric Stone** ::
- *Alignment:* Lawful Evil
- *Demeanor:* Polished, confident, condescending
- *Secret:* Paid 5,000 gold by Consortium; will lie, manipulate, suppress evidence
- *Vulnerability:* Arrogant. Can be goaded into mistakes (DC 18 Insight to spot)

**Marcus Blackwood** (defendant) ::
- *Demeanor:* Resigned but dignified
- *Secret:* Would rather die honorably than escape and prove them right
- *If PCs visit:* "Don't risk yourselves for me. But if you must: find the camp's deeds, the originals I kept for my people. They prove the Consortium's first lie."

### Trial Mechanics

The trial unfolds over multiple rounds. PCs can take actions to influence the outcome.

**Court Disposition Track:** ::
Starting at 0 (neutral). Ranges from -10 (guilty) to +10 (innocent).

**PC Actions Per Round:** ::
- **Present Evidence:** Appropriate check + quality of evidence (+1 to +3 per success)
- **Discredit Witness:** Insight/Investigation to spot lies, then Persuasion to expose (+1 to the track)
- **Testify:** Persuasion check; DC depends on claims (+1 to +2)
- **Object:** If prosecutor breaks procedure, Insight DC 16 to notice, then argument to force correction
- **Disrupt:** Intimidation or Deception for short-term gains but risks contempt charges

{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

**Prosecution Strategy:** ::
- Round 1: Present murder charges with paid witnesses
- Round 2: Introduce "stolen" documents (forged)
- Round 3: Character assassination (Marcus's past)
- Round 4: Closing argument emphasizing "danger to society"

**Defense Opportunities:** ::
- Counter witness testimony with refugee witnesses
- Expose forged documents (if found evidence)
- Present self-defense context
- Reveal Consortium's real motives (Black Ledger content)

### Verdict and Consequences

**If Court Score ≥ +5: ACQUITTAL** ::
- Marcus freed, charges dismissed
- Consortium publicly humiliated
- Prosecutor disbarred (if bribery exposed)
- PCs gain: 1,500gp (grateful allies), Marcus as contact, reputation as "incorruptible"
- Consequence: Consortium doubles down on revenge

**If Court Score -4 to +4: NO RULING (ADJOURNED)** ::
- Trial delayed, Marcus imprisoned pending retrial
- Neither side wins, tension mounts
- PCs can attempt prison rescue or wait for retrial
- Consequence: Uncertainty continues into Act II

**If Court Score ≤ -5: CONVICTION** ::
- Marcus sentenced to death (execution in 1 week)
- PCs can accept result or attempt rescue
- If accepted: Guild respects "pragmatism," Consortium pleased
- Consequence: Refugees lose hope, become desperate

### Alternative Paths

**The Escape** ::
If PCs choose to break Marcus out instead of trial:
- Courthouse security: 12 guards, 1 mage
- Prison security: 8 guards, 2 veterans
- Success requires: Stealth (DC 16), or combat, or inside help
- Consequence: Bounty on Marcus AND party, but he lives

**The Assassination** ::
If PCs choose to kill the prosecutor:
- Whisper can arrange (5,000gp or future favor)
- Removes prosecution, trial collapses
- Consequence: Murder investigation, PCs suspected, moral weight
\column
**The Bribe** ::
If PCs try to buy the judge:
- Helena Ravens is incorruptible: attempt auto-fails and offends her
- Can bribe prosecutor to throw case (10,000gp)
- Can bribe witnesses to recant (500gp each, need 3)

**The Truth** ::
If PCs reveal everything: Black Ledger, Consortium crimes, all of it:
- Trial becomes spectacle
- Other defendants emerge
- Crown attention increases dramatically
- Marcus freed but situation explodes

### Quest Resolution

**Post-Trial Scene (any outcome):** ::

{{description,note
*Varak meets you outside the courthouse. His face is unreadable.*

*"Whatever happened in there... it's done. But this isn't over. The Consortium's wounded, not dead. They'll regroup. And when they do, they'll remember who hurt them."*

*He hands you a pouch of coin.*

*"Take some time. Six months, maybe longer. When the heat dies down, there'll be bigger players who want to meet you. People who shape nations, not just cities. When that happens... well. That's a choice for another day."*

*He walks away, then pauses.*

*"You did good work. Messy, maybe. Complicated, definitely. But good. See you when the world changes."*
}}

**Varak's pouch:** 500gp, whatever the verdict. ::

**ACT I COMPLETE** ::

**Level:** PCs end Act I at Level 5 and reach Level 6 during the time skip (Quest 2.1 is Level 6)   ::
**Time Skip:** Six months pass before Act II   ::
**Transition:** Quest 2.1 opens with faction recruiters approaching ::

**Act I Summary:** ::
- PCs established themselves as competent, morally flexible professionals
- Made allies and enemies among Crossroads power structures
- Uncovered (or ignored) Consortium corruption
- Shaped the fate of several NPCs (Elara, Marcus, etc.)
- Their choices echo into Act II's political landscape

**Key Decisions That Carry Forward:** ::
- Did they kill or spare Elara (Quest 1.3)?
- Did they ally with or fight Whisper (Quest 1.4)?
- Did they save or abandon Marcus (Quest 1.5)?
- How did they handle the Black Ledger evidence?
- What's their reputation: mercenaries, heroes, or something in between?
{{pageNumber,auto}}
{{footnote Act I: Blood for Coin}}
\page

# Blood & Coin: Act II - Power Plays

## Quest 2.1: The Recruiters


## Blood & Coin Campaign - Act II Opening

**Level:** 6 :: 
**Duration:** 2-3 sessions   ::
**Objective:** Meet three faction recruiters, investigate them, choose allegiance   ::
**Key NPCs:** Commander Dawnblade, Envoy Valen, Corvus Blackwood   ::
**Rewards:** 1,000-2,500gp upfront + faction access   ::
**Theme:** "The Interview" ::


## Quest Setup

**Time:** Six months after Quest 1.5 (Act I finale) ::
**Level Up:** PCs reach Level 6 during the six months ::


**What's Changed:** ::
- Your reputation has spread across both kingdoms
- Regional tensions escalating toward war
- Naval skirmishes increasing
- Trade routes disrupted
- Everyone choosing sides

##### Read Aloud:
{{description,note
*Six months have passed since [reference their Act I ending]. Life in Crossroads continued, contracts, gold, survival. But the world beyond hasn't been idle.*

*Rumors of war spread like wildfire. The Crown and the frontier territories (in tension for decades) are now at each other's throats. Trade conflicts. Assassinations. Embargo threats. Everyone sees it coming.*

*And everyone wants mercenaries.*

*This morning, three separate messages arrived for you. Three different factions. Three offers. All arriving the same day.*

*That can't be coincidence.*
}}


## The Three Messages

**PCs receive three sealed letters:**

### **Message 1: Royal Seal**

*Ornate envelope, wax seal bearing crown of Thaldros*

{{description,note
**"To the Mercenaries of [their group name/reputation]:**


Your services are requested by Knight-Commander Helena Dawnblade of the Order of the Dawn. A matter of national importance and significant compensation.
Present yourselves at the Wayward Inn, private room, today at noon.
Discretion is expected. Professionalism will be rewarded.

**- Commander H. Dawnblade, Knight-Commander, Order of the Dawn"**
}}

![The Recruiters' Meeting](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/scenes/tirvandor-scene-recruiters-meeting.png){width:90%,mix-blend-mode:multiply}

### **Message 2: Republican Paper**

*Simple paper, no seal, republican symbol stamped*

{{description,note
**"Friends:**


The Aethorian Harmony needs capable individuals who understand that freedom is worth fighting for. Envoy Marcus Valen wishes to discuss an opportunity that serves both your interests and the cause of our alliance.
Wayward Inn, private room, today at 2pm.
Come if you believe people deserve to choose their own destiny.

**- Envoy M. Valen, Aethorian Harmony"**
}}

**DM Context:** Envoy Valen is an Aethorian diplomat and military advisor embedded with Thaldrosian separatist forces. He represents Aethorian interests and ideology, but the soldiers fighting under republican banners are Thaldrosian rebels, not an Aethorian army. Aethoria supports the rebellion from across the Sundering Sea with gold, weapons, training, and advisors, but this is a proxy war, not a direct invasion.

---

### **Message 3: Blank Envelope**

*No seal, no signature, just an address and time*

{{description,note
**"The old world is dying. A new one will be born.**


Those with vision are needed. Those with courage are welcome.
Wayward Inn, private room, today at 4pm.
Come if you're tired of choosing between tyrants and mobs.

**- A Friend"**
}}


## The Wayward Inn

### **Location**

A well-known neutral ground in Crossroads. No guild affiliations. No political loyalties. Perfect for clandestine meetings.
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

##### Read Aloud:
{{description,note
*The Wayward Inn sits on the border between Iron Guild and Black Chains territory: neutral ground by necessity. It's where deals get made when both sides need to pretend they're not cooperating.*

*The innkeeper, an old man, is famous for two things: excellent whiskey and aggressive neutrality. He'll throw out anyone who starts trouble, regardless of guild, rank, or gold.*
}}
:
{{description,note
*Three private rooms have been reserved today. All paid in advance. All requesting the same mercenaries.*

*Someone's been coordinating.*
}}

{{monster,frame
## Commander Helena Dawnblade
*Medium humanoid (human), lawful neutral*
___
**Armor Class** :: 18 (plate armor)
**Hit Points** :: 143 (22d8 + 44)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|18 (+4)|12 (+1)|14 (+2)|14 (+2)|16 (+3)|17 (+3)|
___
**Saving Throws** :: Wis +7, Cha +7
**Skills** :: Athletics +8, Insight +7, Intimidation +7, Persuasion +7, Religion +6
**Senses** :: Passive Perception 13
**Languages** :: Common, Celestial, Dwarvish
**Challenge** :: 10 (5,900 XP)
___
***Divine Sense (4/Day).*** Can detect celestials, fiends, and undead within 60 feet.

***Lay on Hands (65 HP/Day).*** Can heal as an action.

***Aura of Protection.*** Allies within 10 feet gain +3 to saving throws.

***Improved Divine Smite.*** Melee attacks deal extra 1d8 radiant damage.
### Actions
***Multiattack.*** Three longsword attacks.

***Dawnblade (+2 Longsword).*** *Melee Weapon Attack:* +10 to hit, reach 5 ft., one target. *Hit:* 10 (1d8 + 6) slashing damage, or 11 (1d10 + 6) if used with two hands, plus 4 (1d8) radiant damage.

***Divine Smite (Spell Slot).*** When she hits with melee attack, can expend spell slot to deal extra 2d8 (1st level) to 5d8 (4th level) radiant damage, plus 1d8 radiant from the Dawnblade's Smite Enhancement (Appendix B).
### Spellcasting
**Spellcasting Ability:** Charisma (spell save DC 15, +7 to hit)

**Spells Prepared:**
- 1st level (4 slots): *bless, cure wounds, divine favor, shield of faith*
- 2nd level (3 slots): *aid, lesser restoration, zone of truth*
- 3rd level (3 slots): *crusader's mantle, dispel magic, revivify*
- 4th level (1 slot): *banishment, death ward*
}}

## Meeting 1: Commander Helena Dawnblade (Noon)

### **The Setting**

##### Read Aloud:
{{description,note
*The first private room is tastefully appointed. A fire crackles. Wine and cheese set out. Military precision in every detail.*

*Commander Helena Dawnblade stands by the window, backlit by noon sun. She's imposing, six feet tall, silver armor polished to mirror sheen, holy symbol of Thandros the Lawbringer prominent on her chest. In her sixties, steel-gray hair in tight braid, face bearing scars from decades of service.*

*She turns as you enter. Her eyes assess you with military efficiency.*

*"Sit," she says. Not a request. "We have much to discuss and little time for pleasantries."*
}}


#### Personality & Motivation

**Age:** 64  ::
**Appearance:** Imposing, armored, gray hair, battle-scarred, stern but not cruel ::

**Personality:** ::
- Career soldier who believes in order
- Lawful neutral (not good. Follows orders)
- Uncomfortable with politics but loyal to crown
- Respects competence, despises incompetence
- Knows Thaldros is flawed but believes it's better than chaos
- Will do terrible things for "greater good"

**Background:** ::
- Fifty years of service to Thaldros
- Became Knight-Commander at eighteen when the Dawnblade lit for her
- Took her paladin oath with the office
- Has done questionable things for crown
- Believes strong government prevents anarchy
- Sees war as necessary to preserve civilization

**Motivation:**
- Genuinely believes Thaldros must win
- Fears Aethoria's democracy will spread chaos
- Willing to hire morally flexible mercenaries
- Respects PCs' proven capabilities
- Needs operatives who "get things done"
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### **Dawnblade's Pitch**

##### Read Aloud:
{{description,note
*She pours wine, expensive vintage, and slides a glass toward you.*

*"I'll be direct. War is coming. Aethoria's 'democracy' threatens regional stability. Mob rule dressed as freedom. If they win, chaos spreads. Trade collapses. Bandits rule. Society crumbles.*

*Thaldros is order. Civilization. Law. We've maintained peace for six centuries through strength and structure. We intend to continue.*

*I'm assembling a team of... specialists. Professionals who understand that sometimes order requires difficult choices. Your reputation suggests you're such professionals.*

*Work for the crown. Significant compensation. Legal protection. Political connections. And when we win, not if, WHEN, you'll be on the winning side."*
}}

**She slides a contract across the table:** ::

**The Offer:** ::
- **Upfront Payment:** 2,500 gold pieces (deposited today)
- **Per Mission:** 1,000-2,000gp depending on difficulty
- **Authority:** Deputized as crown agents (can act with royal authority)
- **Protection:** Legal immunity for actions taken under orders
- **Post-War Rewards:** Lands, titles, or additional gold (10,000gp minimum)

**The Expectations:** ::
- Intelligence gathering on Aethoria military
- Sabotage of enemy supply lines
- "Neutralization" of key targets (assassination)
- Publicly: "Defending the kingdom"
- Privately: "Whatever's necessary to win"

### **Questions & Answers**

**If PCs ask questions:**

**"Why us specifically?"** ::
{{description,note
*"Your work speaks for itself. [Reference Act I achievements]. You're competent. More importantly, you understand gray areas. Perfect soldiers follow orders without question. Perfect mercenaries complete contracts despite complications. I need the latter."*
}}
**"What if we refuse?"** ::

{{description,note
*"Then you refuse. I'm not the Aethoria mob, I don't force allegiance. But this war will touch everyone. Neutrality becomes harder every day. Choose a side, or have one chosen for you."*
}}
**"Is Thaldros really the 'good guys'?"** ::
{{description,note
*(If PCs reference Quest 1.5 and Marcus's trial)*
*"Good? No. Better? Yes. Thaldros has problems. I won't deny it. Corruption exists. Justice isn't always just. But compare us to Aethoria's chaos. We're stable. Functional. That matters."*
}}

**"What about civilian casualties?"** ::
{{description,note
*"War has costs. I'll give you missions with... clear objectives. How you achieve them is your discretion. I need results, not reports on methods. Does that answer your question?"*
}}

**Insight DC 15:** ::
- Dawnblade is sincere but knows she's hiring for morally gray work
- She's uncomfortable with some orders from above
- Respects PCs enough to be honest about what's expected
- Will follow orders even if they're war crimes

**Persuasion DC 18 (to get her to reveal doubts):** ::
{{description,note
*(Privately, checking no one listening)*
*"Off the record? I've served Thaldros fifty years. I've seen it do great things and terrible things. But I've also seen what happens when government collapses. Famine. Warlords. Suffering.*

*Order is worth defending, even when order is imperfect. That's my oath. If you can't accept that, walk away now. No judgment."*
}}


### **Dawnblade's Secret Agenda**

**What she's NOT telling PCs:**

1. **Scapegoat Plan:** Crown intends to frame mercenaries for war crimes post-war
2. **Marcus Blackwood:** If PCs helped him (Quest 1.5), crown remembers: sees them as potential troublemakers
3. **Her Doubts:** She suspects some missions will be atrocities but will follow orders anyway
4. **The War:** High command knows war is partly manufactured for political reasons

**This information revealed later in Quest 2.3 (The Double Cross)**

## Meeting 2: Envoy Marcus Valen (2pm)

### **The Setting**

##### Read Aloud:
{{description,note
*Same inn, different room. This one is simpler, wooden table, local wine, no extravagance. A statement.*

*Envoy Marcus Valen stands as you enter. He's in his 50s, wearing republican robes (no finery), gray beard, warm eyes, genuine smile. He looks tired but hopeful.*
}}
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

{{description,note
*"Welcome, friends." His voice is warm, practiced. "Thank you for coming. Please, sit. I know Commander Dawnblade made her pitch this morning. Now hear ours."*
}}

#### Personality & Motivation

**Age:** 54  ::
**Appearance:** Republican robes (simple), gray beard, warm eyes, tired but determined, genuine smile ::

**Personality:** ::
- True believer in democracy
- Charismatic and inspiring
- Idealistic but not naive (knows corruption exists)
- Genuinely cares about common people
- Willing to compromise principles to win
- "The ends justify the means" (sometimes)

**Background:** ::
- Former merchant who entered politics
- Rose through the Harmony's councils via popular support
- Lost family to Thaldros royal decree (land seizure)
- Believes democracy is humanity's future
- Understands Aethoria is flawed but fixable
- Willing to hire morally gray mercenaries

**Motivation:**
- Save democracy from monarchy
- Prove people can govern themselves
- Prevent Thaldros expansion
- Win war for republic's survival
- Knows Aethoria will make mistakes but believes in the system

### **Valen's Pitch**

##### Read Aloud:
{{description,note
*He doesn't pour wine. He opens a bottle of local beer. Cheap, common, statement of solidarity.*

*"Commander Dawnblade offered you gold and glory serving a king. I offer you a chance to serve something greater: freedom.*

*Thaldros is a relic. Monarchy is a failed system where one family decides the fate of millions. The Aethorian Harmony is humanity's future, government by the people, for the people.*

*Yes, we're messy. Democracy is loud, chaotic, inefficient. But it's OURS. We choose our leaders. We write our laws. We own our destiny.*

*I won't lie. We're outmatched militarily. Thaldros has more soldiers, more gold, more resources. But we have something they don't: we're fighting for something we believe in.*
}}
:
{{description,note

*Help us. Not for gold, though we'll pay what we can. Not for power, though you'll be heroes of the revolution. Do it because tyranny must be opposed. Because people deserve to be free."*
}}

\column

**The contract he offers is handwritten, simple:** ::
**The Offer:** ::
- **Upfront Payment:** 1,500 gold pieces (less than Thaldros)
- **Per Mission:** 800-1,500gp depending on success
- **Authority:** Republican commission (less legal weight than crown)
- **Protection:** Popular support (common folk shelter you)
- **Post-War Rewards:** Citizenship, gratitude, historical recognition (not gold or lands)

**The Expectations:** ::
- Intelligence gathering on Thaldros nobility
- Smuggling weapons to resistance cells
- Protecting democratic leaders from assassination
- Publicly: "Fighting for freedom"
- Privately: "Winning at any cost"

{{monster,frame
## Envoy Marcus Valen
*Medium humanoid (human), chaotic good*
___
**Armor Class** :: 12 (15 with *mage armor*)
**Hit Points** :: 78 (12d8 + 24)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|14 (+2)|14 (+2)|16 (+3)|15 (+2)|18 (+4)|
___
**Saving Throws** :: Int +6, Wis +5, Cha +7
**Skills** :: Deception +7, History +6, Insight +5, Persuasion +10
**Senses** :: Passive Perception 12
**Languages** :: Common, Elvish, Dwarvish, Sylvan
**Challenge** :: 6 (2,300 XP)
___
***Inspiring Leader.*** Can spend 10 minutes inspiring up to 6 creatures, granting them 10 temporary hit points.

***Silver Tongue.*** Advantage on Persuasion checks when arguing for democratic ideals.

***Political Network.*** Has contacts throughout Aethoria and can call in favors.
### Actions
***Dagger.*** *Melee or Ranged Weapon Attack:* +5 to hit, reach 5 ft. or range 20/60 ft., one target. *Hit:* 4 (1d4 + 2) piercing damage.

***Inspiring Speech (Recharge 5-6).*** As an action, can grant allies within 30 feet advantage on their next attack roll or saving throw.
### Spellcasting
**Spellcasting Ability:** Charisma (spell save DC 15, +7 to hit)

**Cantrips:** *friends, mage hand, minor illusion, prestidigitation*

**Spells Known:**
- 1st level (4 slots): *charm person, disguise self, mage armor, sleep*
- 2nd level (3 slots): *detect thoughts, suggestion, zone of truth*
- 3rd level (3 slots): *counterspell, sending, tongues*
- 4th level (2 slots): *compulsion, greater invisibility*
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### **Questions & Answers**

**If PCs ask questions:**

**"Why should we believe democracy works?"**  ::
{{description,note
*"Because it's already working. Look at Aethoria: we have problems, but we solve them through debate, not decree. When our leaders fail, we replace them. When Thaldros's king fails, people suffer for generations. Which system sounds better to you?"*
}}
**"You're paying less than Thaldros."**
{{description,note
*"We're a republic, not a monarchy. We don't have royal vaults. But what we offer is worth more than gold: you'll be on the right side of history. Your children will sing songs of how you fought tyranny. Can Dawnblade offer you that?"*
}}
**"What if democracy fails?"**
{{description,note
*"Then we'll have tried something noble and failed nobly. But I don't believe we'll fail. The people WANT freedom. They WANT choice. Thaldros rules through fear and tradition. We inspire through hope. Hope is stronger."*
}}

**"Will you ask us to do terrible things?"**
{{description,note
*(Pauses, uncomfortable)*
*"War is terrible. Revolution is messy. Will I ask you to kill Thaldros soldiers? Yes. Sabotage supply lines? Yes. These are necessary evils to defeat a greater evil. I won't lie and say our hands stay clean. But we fight for a just cause. That matters."*
}}

**Insight DC 14:**
- Valen is genuine but naive about some realities
- He believes in his cause deeply
- He knows Aethoria leadership has corruption too
- He's willing to compromise principles to win
- He sees PCs as tools for necessary evil

**Persuasion DC 16 (to get him to reveal doubts):** ::
{{description,note
*"You want the truth? Aethoria isn't perfect. Some councillors are corrupt. Some officials abuse power. Democracy doesn't eliminate human nature.*

*But here's the difference: in Thaldros, when the king is corrupt, you're stuck with him for life. In Aethoria, we can vote him out. The system has safeguards. It's not perfect, but it's better. That's all I can promise, better, not perfect."*
}}

### **Valen's Secret Agenda**

**What he's NOT telling PCs:**

1. **Corruption:** Aethoria's councils are more corrupt than he admits
2. **Post-War:** Some leaders plan to establish "temporary dictatorship" after victory
3. **Defector:** They're protecting a war criminal (General Thorne) for his intelligence
4. **The War:** Republic knows it's outmatched but hoping for guerrilla victory

**This information revealed later in Quest 2.3 (The Double Cross)**

**DM Note: "Godsfall" Terminology** ::

Corvus Blackwood and The Unbound call the ancient cataclysm "the Godsfall" and treat the Components as fragments of divine power. The World Guide is clear that this is the cults' theory: the Godsfall, if it happened, was an Age of Myth war of the gods thousands of years before the Worldrend (the official historical name for the cataclysm of Year 0 CR, 1,247 years ago), and most scholars hold that the World-Splitter was forged by Primordials and broken in the Worldrend.

When Corvus says "Godsfall" he means the Worldrend: he blurs the two on purpose, because it supports his narrative about divine artifacts. NPCs from academic or governmental backgrounds will typically say "Worldrend."

## Meeting 3: Corvus Blackwood (4pm)

### **The Setting**

##### Read Aloud:
{{description,note
*The third room is different. No fire. Candles instead. Bookshelves lining walls. Maps of ancient ruins scattered on table. Occult symbols, not evil, just... old.*

*A man stands with his back to you, studying a map. He's in his 50s, wearing scholar's robes, gray hair tied back. When he turns, his eyes are intense, not mad, but focused with frightening clarity.*

*"You came." His voice is measured, educated. "Good. That means you're thinking. Dawnblade offered order through oppression. Valen offered chaos through democracy. I offer a third option: burn it all down and build something better."*

*He gestures to chairs.*

*"My name is Corvus Blackwood. And I'm going to save the world."*
}}

#### Personality & Motivation

**Age:** 55  ::
**Appearance:** Scholar's robes, gray hair, intense eyes, surrounded by books and maps, focused, intelligent ::

**Personality:** ::
- Brilliant scholar and historian
- True believer in his cause
- Well-intentioned extremist
- Sees himself as humanity's savior
- Willing to sacrifice millions for "greater good"
- Not evil, just convinced he's right

**Background:** ::
- Last known heir of House Blackwood (his infant brother was hidden; see Quest 1.5), destroyed by the Crown 43 years ago
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

- Escaped at age 12, watched his family burn while soldiers called them traitors
- Spent decades researching the Worldrend, discovered the truth: his family were *guardians* of the First Component, not villains
- Believes he can "remake" reality to eliminate war, poverty, suffering, and vindicate his family's name
- Gathered followers (The Unbound) from those wronged by the kingdoms
- Presents himself as a scholarly visionary to potential recruits, hiding the assassin beneath

**DM Note:** Corvus is also known as "Lord Shadows" in underground circles. His full history and true combat capabilities are detailed in the Shattered Oaths campaign. Here, he presents his "recruiter persona", the brilliant scholar offering a better world.

**Motivation:** ::
- End suffering through restructuring reality
- Use World-Splitter Components to create "perfect" world
- Destroy old systems (monarchies AND democracies)
- Establish benevolent centralized control
- Sees himself as architect of utopia
- Blind to what he might destroy in the process

**Persona Note:** This stat block represents Corvus in his "scholar recruiter" mode: emphasizing his magical knowledge and persuasive abilities. When cornered or when his mask drops, his true capabilities emerge: a CR 14 Rogue/Fighter with assassin training, detailed in the Shattered Oaths campaign. Consider this his "soft power" stat block versus his "hard power" reality.

{{monster,frame,wide
## Corvus Blackwood
*Medium humanoid (human), lawful neutral (trending chaotic)*
___
**Armor Class** :: 13 (16 with *mage armor*)
**Hit Points** :: 99 (18d8 + 18)
**Speed** :: 30 ft. ![Corvus Blackwood](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-corvus-blackwood.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|16 (+3)|12 (+1)|20 (+5)|14 (+2)|16 (+3)|
___
**Saving Throws** :: Int +9, Wis +6
**Skills** :: Arcana +13, History +13, Insight +6, Investigation +9, Persuasion +7, Religion +9
**Damage Resistances** :: psychic
**Senses** :: Passive Perception 12
**Languages** :: Common, Draconic, Elvish, Abyssal, Celestial, Primordial
**Challenge** :: 9 (5,000 XP)
___
***Arcane Recovery (1/Day).*** Can recover spell slots during short rest (up to 9 levels total).

***Portent (3/Day).*** Roll 3d20 at dawn. Can replace any roll (his or others) with portent die.

***Spell Mastery.*** Can cast *detect magic* and *mage armor* at will without spell slots.

***Scholar of the Worldrend.*** Expert on World-Splitter Components and ancient magic.
### Actions
***Quarterstaff.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 3 (1d6) bludgeoning damage, or 4 (1d8) if used with two hands.

***Ancient Artifact.*** Carries World-Splitter Component #1 (see items). Can activate it as an action (devastating effects).
### Spellcasting
**Spellcasting Ability:** Intelligence (spell save DC 17, +9 to hit)

**Cantrips (at will):** *fire bolt, mage hand, message, prestidigitation, shocking grasp*

**Spells Prepared:**
- 1st level (4 slots): *detect magic*, *mage armor*, *shield*, *identify*
- 2nd level (3 slots): *detect thoughts*, *misty step*, *see invisibility*
- 3rd level (3 slots): *counterspell*, *dispel magic*, *fly*
- 4th level (3 slots): *arcane eye*, *banishment*, *dimension door*
- 5th level (3 slots): *cone of cold*, *scrying*, *teleportation circle*
- 6th level (1 slot): *disintegrate*, *true seeing*
- 7th level (1 slot): *forcecage*, *teleport*
- 8th level (1 slot): *dominate monster*, *mind blank*
- 9th level (1 slot): *wish* (he plans to use this with Components)
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### **Corvus's Pitch**

##### Read Aloud:
{{description,note
*He spreads a map, not of current Tirvandor, but of something else. Ancient. Before the Worldrend.*

*"Both kingdoms are corrupt. Dawnblade serves a tyranny that oppresses millions. Valen serves a democracy that's descending into mob rule. They're not opposites: they're different flavors of failure.*

*But there's a third option. During the Godsfall, when gods fought and shattered reality, they left something behind. Fragments of divine power, the World-Splitter Components.*
*I've spent 30 years researching them. I've found one. Four more remain. With all five, I can use them to... restructure reality. End war. End poverty. End the suffering caused by flawed governments.*
}}
:
{{description,note
*Imagine a world without kings OR mobs. A world of true order, not Thaldros's oppressive order, but rational, benevolent coordination. Resources distributed fairly. Conflicts resolved peacefully. Everyone fed, housed, safe.*

*That's what I'm building. Join me. Help me find the remaining Components. Help me save humanity from itself."*
}}

**The "contract" he offers is more like a manifesto:** ::

**The Offer:** ::
- **Upfront Payment:** 1,000 gold pieces (least of three)
- **Per Mission:** 500-1,000gp + share of recovered artifacts
- **Authority:** None (you're outside the law)
- **Protection:** The Unbound network (underground cells)
- **Post-"War" Rewards:** Position as Wardens in New Order (govern regions)

**The Expectations:** ::
- Locate and retrieve World-Splitter Components
- Sabotage BOTH kingdoms (neither can win)
- Recruit powerful allies to the cause
- Publicly: "Fighting for freedom from both tyrannies"
- Privately: "Enabling reality restructuring"

### **Questions & Answers**

**If PCs ask questions:** ::

**"You're insane."**
{{description,note
*"Am I? Look at history. Monarchies oppress. Democracies collapse. Theocracies control. Every system fails because humans are flawed. But what if we could... optimize? Remove the flaws? That's not insanity: that's vision."*
}}
**"What do these Components actually do?"**
{{description,note
*"They were used by gods during the Godsfall to... alter fundamental reality. Think of reality as a tapestry. The Components allow you to reweave specific threads. With all five, coordinated properly, we can restructure society at a foundational level.*

*No more war: conflict becomes neurologically impossible. No more poverty: resources redistribute automatically. No more tyranny, power structures optimize for collective good."*
}}
**"That sounds like you're removing free will."**
{{description,note
*(Pauses, considering)*
*"That's... a philosophical question. Is 'free will' to starve, wage war, and oppress each other truly freedom? Or is it a luxury we can't afford? I'm offering freedom FROM suffering. That's real freedom."*
}}
**"What if you're wrong?"**
{{description,note
*"Then millions continue suffering under failed systems. At least I'm TRYING to fix it. Dawnblade maintains oppression. Valen enables chaos. I offer actual change. Which is most moral?"*
}}

**Insight DC 16:** ::
- Corvus is absolutely sincere
- He's brilliant but potentially delusional
- He genuinely believes he's saving the world
- He's aware using Components might kill millions
- He considers it acceptable cost for "perfect" future
- He's charismatic cult leader who believes own rhetoric

**Persuasion DC 18 (to get him to reveal the cost):** ::
{{description,note
*"You want to know the truth? Using all five Components will... disrupt reality temporarily. The restructuring process might kill... 10-20% of population. Maybe 30%.*

*That's millions dead. I'm aware. I've done the calculations. I've spent three years agonizing over this decision.*

*But if we DON'T act? Wars kill millions over decades. Poverty kills millions over centuries. I'm offering to save billions at the cost of millions. That's... that's utilitarian calculus.*

*I don't LIKE it. But I'll do it. Because someone has to make hard choices."*
}}

### **Corvus's Secret Agenda**

**What he's NOT telling PCs:** ::

1. **The Cost:** Actually 30-40% fatality rate (he's minimizing)
2. **Free Will:** Components WILL remove free will in restructured reality
3. **Permanence:** Effect is permanent: no going back
4. **His Instability:** Proximity to Component #1 is affecting his sanity
5. **The Unbound:** Some followers are extremists who want chaos, not utopia

**This information revealed later in Quest 2.3 (The Double Cross)** ::
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

## The Investigation Phase

**After meeting all three:** ::

##### Read Aloud:
{{description,note
*Three offers. Three visions. Three futures.*

*Dawnblade offers gold and order through tyranny. Valen offers ideals and chaos through democracy. Corvus offers transformation through apocalypse.*

*You have three days to decide. All three recruiters made that clear, this opportunity won't wait forever. War is coming. Choose a side. Or try to play them all.*
}}

### **Gathering Information**

**PCs can investigate all three factions before committing.** ::

**Suggested Activities:** ::

1. **Talk to NPCs from Act I**
   - Varak or Kael (guild leader): What do they think?
   - Mira (info broker): What rumors has she heard?
   - NPCs from previous quests: Which side did they choose?

2. **Research the Factions**
   - History checks about Thaldros
   - Investigation checks about Aethoria
   - Arcana checks about World-Splitter Components

3. **Observe Faction Actions**
   - Follow Dawnblade's soldiers
   - Watch Valen meet with contacts
   - Investigate Unbound hideout

### **Information Gathering Results**

**About Thaldros (History DC 15):** ::
- Kingdom has ruled over 600 years
- Stable but oppressive
- Efficient bureaucracy
- Common folk have little freedom but relative safety
- Recent decades: increasing corruption
- Marcus's case (if PCs know about it) is example of injustice

**About Aethoria (History DC 14):** ::
- The Aethorian Harmony: a confederation of councils across the Sundering Sea, self-governing for over twelve centuries
- Democratic but unstable
- Mob rule common
- Amazing cultural output (art, science)
- Recent years: increasing corruption and faction fighting
- Many councillors as corrupt as monarchs

\column

**About the Unbound (Arcana DC 16):** ::
- Corvus has gathered followers for over 40 years; the organized "Unbound" faction with formal cells emerged roughly seventeen years ago
- Led by Corvus Blackwood (last known heir of destroyed House Blackwood, also known as "Lord Shadows")
- Obsessed with Godsfall artifacts
- Growing membership (hundreds of operatives)
- Some members genuinely idealistic
- Others are apocalyptic extremists
- World-Splitter Components are REAL and DANGEROUS


### **Talking to Act I NPCs**

**If PCs ask Varak (or Kael):** ::

**Varak (Iron Guild):**
{{description,note
*"Thaldros. Always Thaldros. Order beats chaos every time. Aethoria's democracy is mob rule. And The Unbound? Cult nonsense. Take Dawnblade's gold and help maintain civilization."*
}}
**Kael (Black Chains):**
{{description,note
*"Play all three if you can. Get paid by everyone. When the war ends, whoever wins will need mercenaries. Loyalty is for soldiers. We're businessmen."*
}}
**Mira (Info Broker):**
{{description,note
*"Here's what I know: Dawnblade is honorable but following dishonorable orders. Valen is genuine but naive. Corvus is brilliant but insane. Pick your poison."*
}}

**PCs from Quest 1.5 (if relevant):** ::

**If helped Marcus Blackwood:**
{{description,note
*(Letter from Marcus, now in exile)*
*"If you're reading this, war has begun. I urge you: side with Aethoria. Thaldros proved its injustice when it tried to silence me. Democracy is flawed, but it's our only hope against tyranny."*
}}
**If delivered Marcus to trial:**
{{description,note
*(Crown officials remember you favorably)*
*"The crown appreciates your service. Commander Dawnblade has been instructed to offer you premium compensation."*
}}
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

## The Choice

**After investigation, PCs must choose (or try to delay):** ::

### **Option 1: JOIN THALDROS**

**What You Get:** ::
- 2,500gp upfront (deposited immediately)
- Royal authority (legal backing)
- Political connections
- Highest pay per mission
- Post-war lands/titles

**What It Means:** ::
- Fighting for oppressive monarchy
- Some missions are war crimes
- You're tools of tyranny
- Common folk will hate you
- But you're on strongest side

**Immediate Effect:** ::
- Commander Dawnblade pleased
- Envoy Valen disappointed
- Corvus marks you as enemy
- Quest 2.2-T begins (Thaldros mission)


### **Option 2: JOIN AETHORIA**

**What You Get:** ::
- 1,500gp upfront (less than Thaldros)
- Popular support (common folk help)
- Moral high ground (fighting tyranny)
- Moderate pay per mission
- Post-war gratitude and recognition

**What It Means:** ::
- Fighting for unstable democracy
- Some missions require compromise
- You're revolutionaries
- Crown will hunt you
- But you're fighting for ideals

**Immediate Effect:** ::
- Envoy Valen grateful
- Commander Dawnblade disappointed but respectful
- Corvus sees potential allies
- Quest 2.2-A begins (Aethoria mission)

### **Option 3: Join The Unbound**

**What You Get:** ::
- 1,000gp upfront (least gold)
- Ancient artifacts access
- Underground network
- Low pay but artifact shares
- Post-"restructuring" positions as Wardens

**What It Means:** ::
- Fighting for apocalyptic cult
- Missions involve reality-warping artifacts
- You're terrorists to both kingdoms
- Everyone will hunt you
- But you're trying to "save" the world

**Immediate Effect:** ::
- Corvus thrilled
- Both Dawnblade AND Valen mark you as enemies
- Hunted by law
- Quest 2.2-U begins (Unbound mission)


### **Option 4: PLAY MULTIPLE SIDES (Double/Triple Agent)**

**Persuasion DC 16 with each faction to accept you while claiming loyalty** ::

**What You Get:** ::
- Multiple upfront payments (if successful)
- Access to all networks
- Maximum information
- Can switch sides as needed
- Highest potential profit

**What It Means:** ::
- Living a lie to everyone
- Constant Deception checks
- Will be discovered eventually (Quest 2.3)
- When exposed, ALL factions become enemies
- High risk, high reward

**Immediate Effect:** ::
- All factions think you're loyal
- You receive missions from multiple sources
- Must juggle commitments
- Consequences delayed until Quest 2.3

### **Option 5: REFUSE ALL**

**What You Get:** ::
- Independence
- Freedom to take contracts from anyone
- No faction commitments
- Can work for any as freelancer
- Maintain neutrality

**What It Means:** ::
- Lower pay (no upfront bonuses)
- No faction backing
- Fewer opportunities
- Must navigate war as independent
- Harder but freer path

**Immediate Effect:** ::
- All three recruiters disappointed
- Can still be hired on per-mission basis
- Quest 2.2 has different structure (freelance)
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

## Rewards

**Based on choice:** ::

**If THALDROS:** 2,500gp upfront   ::
**If AETHORIA:** 1,500gp upfront   ::
**If UNBOUND:** 1,000gp upfront   ::
**If MULTIPLE:** Variable (2,000-5,000gp if all deceived)   ::
**If REFUSE:** 0gp (but freedom) ::

**Plus:** ::
- Faction access
- First mission assignment
- Reputation with chosen side
- Enemies with other sides

**Level Up:** PCs reach Level 7 at the end of Quest 2.1 ::

## DM Guidance

### **Running the Three Meetings**

**Pacing:** ::
- Each meeting should take 30-45 minutes
- Let players ask questions
- Don't rush the decision
- This choice affects entire Act II

**Presenting Fairly:** ::
- Make all three appealing in different ways
- Don't telegraph "correct" choice
- All have valid arguments
- All have hidden flaws

**Player Agency:** ::
- Some players will choose quickly
- Some will agonize
- Both are valid
- Don't force a choice until they're ready

### **If Players Try to Delay**

**All three recruiters give 3-day deadline:** ::

{{description,note
*"War waits for no one. Three days. Then we find other mercenaries."*
}}

**After 3 days:** ::
- Offers expire (can still work freelance but no bonuses)
- Other mercenary groups are hired
- War begins without them

### **If Players Can't Agree**

**Party may split:** ::
- Some join Thaldros
- Some join Aethoria
- Some go independent
- This is VALID and creates interesting dynamics
- Campaign continues with divided party (harder but doable)

### **The "Right" Choice**

**There isn't one.** ::

- Thaldros offers stability through oppression
- Aethoria offers freedom through chaos
- Unbound offers transformation through apocalypse
- All are morally gray
- Let players decide what matters to them

## Transition to Quest 2.2

**Based on choice, next quest is:** ::

- **Quest 2.2-T:** The Convoy (Thaldros mission)
- **Quest 2.2-A:** The Defector (Aethoria mission)
- **Quest 2.2-U:** The Component (Unbound mission)
- **Quest 2.2-M:** Mixed (if playing multiple sides)
- **Quest 2.2-F:** Freelance (if refused all)


## Quest 2.2: The First Mission

## Blood & Coin Campaign - Act II

**Level:** 7 ::
**Duration:** 2-3 sessions   ::
**Objective:** Complete first major mission for chosen faction   ::
**Key NPCs:** Commander Dawnblade, Envoy Valen, Corvus Blackwood (one per branch)   ::
**Rewards:** 750-2,500gp + faction trust   ::
**Theme:** "Prove your loyalty" ::

## Quest Structure

**This quest BRANCHES into three parallel missions based on Quest 2.1 choice:** ::

- **Quest 2.2-T:** The Convoy (if joined Thaldros)
- **Quest 2.2-A:** The Defector (if joined Aethoria)
- **Quest 2.2-U:** The Component (if joined Unbound)

**DM runs the mission matching PC faction choice.** ::

If PCs are playing multiple sides, see "Multiple Factions" section at end.


## Quest 2.2-T: The Convoy
## Thaldros Mission

**Level:** 7  ::
**Duration:** 2-3 sessions  ::
**Theme:** "How far for gold?" ::

### Mission Briefing

Two days after swearing allegiance to Thaldros, Commander Helena Dawnblade summons the party to the Crown's field headquarters near Crossroads.
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

##### Read Aloud:
{{description,note
*The war room is sparse and functional, maps covering every wall, markers showing troop positions across the Contested Lands. Commander Dawnblade stands at the central table, her plate armor gleaming in the lamplight. She doesn't waste time with pleasantries.*

*"Your first mission. Simple on paper, complicated in reality." She taps a point on the map. "Aethoria is running supply convoys through the Greymarch Valley, food, medicine, weapons. We've been ordered to intercept and destroy one of these convoys before it reaches the Republican garrison at Fort Castellan."*

*She slides a leather folder across the table. "Intel says the convoy leaves Millbrook tomorrow at dawn. Twelve wagons, light guard. Your job: destroy the supplies. Leave no usable materiel for the enemy."*
}}

**If PCs ask questions:** ::
:
**"What kind of supplies?":** *"Military supplies. Food for soldiers, medicine for their wounded, weapons for their militia. Standard wartime logistics."*
:
**"How many guards?":** *"Intelligence suggests 15-20 militia. Farmers with spears, mostly. A few veterans. Nothing you can't handle."*
:
**"What about the wagon drivers?":** Dawnblade pauses. *"Civilian contractors. Non-combatants. Ideally, they surrender and walk away. If they don't..." She meets your eyes. "This is war. Collateral damage happens."*
:
**"Can we just steal the supplies instead?":** *"Negative. We don't have the logistics to transport captured goods. Destroy and deny: that's the mission. Burn it all."*
:
**Insight DC 14:** Dawnblade is uncomfortable with something about this mission. She's following orders she doesn't entirely agree with.
:
**Insight DC 18:** She deliberately avoided specifying what KIND of supplies. She knows something she's not telling you.

### The Payment

{{description,note
*"Compensation: 2,000 gold upon confirmation of convoy destruction. Bonus of 500 gold if you eliminate all guards: no witnesses to report troop movements. Questions?"*

*She hands you a sealed scroll. "Authorization papers. Show these to any Thaldros patrol: they'll let you pass. You're operating under Crown authority now."*

*"One more thing." Her voice hardens. "I don't care how you do it. I care that it gets done. Don't come back with excuses. Dismissed."*
}}

**Reward Breakdown:**
- Base Payment: 2,000gp (confirmed destruction)
- Bonus: 500gp (no surviving guards)
- Failure: 0gp and reputation damage

### Travel to Greymarch Valley

**Distance:** 40 miles | **Travel Time:** 2 days on foot, 1 day mounted

##### Read Aloud:
{{description,note
*The Greymarch Valley lives up to its name, gray skies, gray stone, gray mood. The road winds between steep hills, perfect ambush territory. You pass burnt farmsteads, abandoned villages. War has already touched this land.*

*On the second day, you spot the convoy in the distance: a line of covered wagons moving slowly along the valley road. Even from here, something seems... wrong. The wagons are too heavy. Moving too slowly. And there are people walking alongside them. Many people.*
}}

**Perception DC 13:** The people walking aren't soldiers. They're families. Women, children, elderly. ::

**Perception DC 16:** You can make out a banner on the lead wagon. It's not a military standard: it's the symbol of Sera, goddess of mercy. A humanitarian convoy.

**Stealth Approach (DC 14 group check):** PCs can get within 200 feet without being spotted if they succeed. ::

### The Truth

##### Read Aloud:
{{description,note
*As you get closer, the reality becomes undeniable. This isn't a military supply convoy. The wagons are filled with refugees. Families fleeing the war, their meager possessions piled beside sacks of grain and crates of medicine. Children peer out from wagon covers. An elderly man struggles to keep pace, supported by a young woman.*

*At the head of the convoy walks a woman in white robes bearing Sera's holy symbol, a priestess leading her flock to safety. Her voice carries on the wind, offering prayers of protection.*

*The "guards" are volunteer militia, farmers and shopkeepers with rusty swords, protecting their families. Not soldiers. Refugees.*
}}

**The Convoy Composition:** ::
- **12 wagons** (8 of supplies: food, medicine, blankets, seeds; 4 of personal belongings), with 80+ refugees riding and walking (mostly women, children, elderly)
- **18 volunteer militia** (use Guard stats, CR 1/8)
- **2 veteran soldiers** (use Veteran stats, CR 3)
- **1 priestess** - Sara Whitehaven (see stat block)

**Investigation DC 12:** The "weapons" are farming tools. Scythes, pitchforks, axes. Not military equipment. ::

**Medicine DC 14:** The medical supplies are civilian, bandages, herbs, basic medicines. Nothing military-grade. ::

**Insight DC 13:** These people are terrified. They've already lost their homes to the war. This convoy is their last hope. ::
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

{{monster,frame
## Sara Whitehaven
*Medium humanoid (human), lawful good*
___
**Armor Class** :: 11
**Hit Points** :: 27 (5d8 + 5)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|12 (+1)|12 (+1)|13 (+1)|16 (+3)|14 (+2)|
___
**Skills** :: Medicine +5, Persuasion +4, Religion +3
**Senses** :: Passive Perception 13
**Languages** :: Common, Celestial
**Challenge** :: 2 (450 XP)
___
***Spellcasting (4th-level Cleric).*** Spell save DC 13, +5 to hit.
- Cantrips: *guidance, light, spare the dying*
- 1st level (4 slots): *bless, cure wounds, sanctuary*
- 2nd level (3 slots): *aid, lesser restoration, prayer of healing*

***Protective Aura.*** Allies within 10 ft. have advantage on saves vs. fear.
### Actions
***Staff.*** *Melee Weapon Attack:* +2 to hit, reach 5 ft., one target. *Hit:* 3 (1d6) bludgeoning damage.
}}

### Confrontation

If PCs approach openly, Sara Whitehaven steps forward:

##### Read Aloud:
{{description,note
*The priestess raises her hand, halting the convoy. Her eyes take in your weapons, your bearing, the Thaldros authorization papers visible at your belt. Understanding dawns on her face, not fear, but profound sadness.*

*"I know why you're here," she says quietly. "The Crown sent you to destroy our supplies. To leave these people with nothing." She gestures at the refugees huddled behind her. "Eighty-three souls. Thirty-one children. Fleeing a war they didn't start, seeking safety they may never find."*

*"I won't fight you. Neither will they: they're too tired, too hungry, too broken. If you're going to burn our food and medicine, you'll do it while we watch. While the children watch. I want you to see exactly what you're destroying."*
}}

**Sara's Plea (if PCs hesitate):**

{{description,note
*"You're mercenaries, yes? You do what you're paid to do. I understand. But look at them." She points to a young mother clutching an infant. An old man with a crutch. Two children holding hands, staring at you with hollow eyes.*

*"Whatever Thaldros is paying you: is it worth this? Is any amount of gold worth the memory of what you'll do here today?"*
}}

**Insight DC 12:** Sara is genuinely prepared to die rather than abandon her people. She's not bluffing. ::

**Insight DC 16:** She's also stalling. Hoping someone might come, though she knows rescue is unlikely. ::

### The Moral Choice

**PCs must decide:**

#### Option 1: COMPLETE THE MISSION (Destroy Supplies)

**Actions:** ::
- Burn wagons, destroy food and medicine
- Leave refugees with nothing
- Kill anyone who resists

**Mechanics:** ::
- Militia will try to protect wagons (18 Guards, 2 Veterans)
- Sara casts *sanctuary* on herself, uses healing on wounded
- Most refugees flee; some die in crossfire
- Takes 1-2 hours to fully destroy convoy

**Consequences:** ::
- Full payment: 2,000gp (+ 500gp if no guard survives)
- Reputation: +3 with Thaldros military
- Reputation: -5 with common folk (word spreads)
- Aethoria marks you as war criminals
- Haunted by screams (Wisdom save DC 12 each long rest for 1 week or no benefit from rest)

**Dawnblade's Reaction:** ::
{{description,note
*She reads your report in silence. Her jaw tightens. She counts out your gold without meeting your eyes.*

*"Mission accomplished. The Crown thanks you for your service." Her voice is flat. Professional. But when she finally looks at you, something has changed. Respect? Disgust? Hard to tell.*

*"More missions will follow. Similar... complexity. I trust you'll be equally efficient."*
}}

#### Option 2: REFUSE THE MISSION

**Actions:** ::
- Tell Sara you won't attack
- Let convoy pass
- Return to Dawnblade empty-handed

**Consequences:** ::
- No payment (mission failed)
- Reputation: -3 with Thaldros military
- Dawnblade questions your loyalty
- May be reassigned to less important missions
- Refugees survive (Sara grateful, future ally?)

**Dawnblade's Reaction:** ::
{{description,note
*"You REFUSED?" Dawnblade's voice is ice. "A direct military order? You were sent to destroy enemy supplies and you walked away because there were CHILDREN present?"*
}}
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

{{description,note
*She paces, fury barely contained. "War is ugly. It requires ugly decisions. I didn't ask if you LIKED the mission. I asked if you could COMPLETE it."*

*"You're not getting paid. And your next mission will determine whether you have a future with Thaldros, or as a corpse in a ditch."*
}}

#### Option 3: PARTIAL DESTRUCTION (Compromise)

**Actions:** ::
- Destroy weapons and military-adjacent supplies
- Leave food, medicine, personal belongings
- Report convoy was "smaller than expected"

**Mechanics:** ::
- Deception DC 16 to convince Dawnblade
- Must actually identify and destroy some supplies
- Sara cooperates (points out items Thaldros would consider "military")

**What Gets Destroyed:** ::
- Blacksmith tools (could make weapons)
- Preserved rations (could feed soldiers)
- Sturdy boots (military issue)
- Approximately 30% of supplies

**Consequences:** ::
- Partial payment: 1,000gp (mission "completed")
- Reputation: Neutral with Thaldros (didn't excel, didn't fail)
- Refugees survive with reduced supplies
- Sara suspicious but grateful
- Risk of discovery later (Quest 2.3 complication)

**Dawnblade's Reaction:** ::
{{description,note
*"Smaller convoy than reported? Intelligence failure, then." She frowns at your report. "Thirty percent destruction is... acceptable. Not impressive, but acceptable."*

*She pays you half rate. "Next time, I expect complete results. The Crown doesn't pay for partial victories."*
}}

#### Option 4: FAKE THE DESTRUCTION

**Actions:** ::
- Help convoy reach safety via alternate route
- Burn empty wagons as "evidence"
- Fabricate detailed report

**Mechanics:** ::
- Deception DC 18 to convince Dawnblade
- Survival DC 14 to find alternate route for convoy
- Must procure or create "evidence" of destruction

**Consequences:** ::
- Full payment: 2,000gp (based on lie)
- Reputation: Appears +3 with Thaldros (actually 0)
- Refugees survive completely
- Sara deeply grateful (major future ally)
- HIGH risk of discovery (Quest 2.3)
- If caught: Execution for treason

**Dawnblade's Reaction (if believed):** ::
{{description,note
*"Excellent work. Clean. Professional. This is what I expect from Crown operatives." She smiles for the first time. "You're exactly what Thaldros needs in this war."*

*She hands you full payment plus a medal of commendation. "Wear it proudly. You've earned the Crown's trust."*

*(The medal feels heavier than it should.)*
}}

#### Option 5: DEFECT TO AETHORIA

**Actions:** ::
- Escort convoy to Fort Castellan
- Request asylum from Aethoria
- Provide intelligence on Thaldros operations

**Mechanics:** ::
- No Deception needed: you're openly switching sides
- Convoy travel takes 3 additional days
- May face Thaldros patrols (2 encounters, CR 5-6 each)

**Consequences:** ::
- Payment: 1,500gp from Aethoria (hero's welcome)
- Reputation: +5 with Aethoria
- Reputation: -10 with Thaldros (HUNTED)
- Bounty placed on your heads (500gp each)
- Sara vouches for you (powerful ally)
- Quest 2.2 effectively becomes Aethoria path

**Aethoria Reception:** ::
{{description,note
*The Republican commander at Fort Castellan reads your report with growing amazement. "You gave up Thaldros gold to save refugees? And you're willing to share intelligence?"*

*She clasps your hand. "The Republic welcomes you. Not as mercenaries, as heroes. More importantly, you'll sleep without screaming."*
}}

### Aftermath

**If Convoy Destroyed:**

##### Read Aloud:
{{description,note
*A week later, you hear the stories. Eighty-three refugees, scattered across the Contested Lands without food or medicine. The elderly didn't make it. Some children died of exposure. Sara Whitehaven survived: she's organizing what's left, caring for survivors in a burned-out temple.*

*People whisper about the mercenaries who destroyed a refugee convoy. Some praise you. Patriots doing hard work for the Crown. Others look at you with horror. Monsters who burned food while children starved.*

*You've made your choice. Now you live with it.*
}}

**Mechanical Effect:** ::
- Disadvantage on Persuasion checks with common folk in Contested Lands

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

- Advantage on Intimidation checks (you're feared)
- Sara Whitehaven becomes an optional recurring NPC (antagonist or reluctant contact)

**If Convoy Saved (any method):** ::

##### Read Aloud:
{{description,note
*Word reaches you weeks later. The convoy made it. Eighty-three refugees arrived at Fort Castellan: hungry, exhausted, but alive. Sara Whitehaven established a refugee settlement. The children are learning to read. The elderly are teaching the young.*

*If you let them live, they remember. If you helped them, they're grateful. If you risked everything to save them, you're heroes.*

*"Tell the mercenaries," Sara wrote in a letter that somehow found you, "that Sera sees what they did. And so do I. If they ever need sanctuary, they have it."*
}}


**Mechanical Effect:** ::
- Sara Whitehaven becomes major ally (optional recurring NPC)
- Access to refugee network (information, safe houses)
- Aethoria views you favorably even if you're Thaldros-aligned
- Potential complications with Thaldros if deception discovered

## Quest 2.2-A: The Defector
## Aethoria Mission

**Level:** 7 ::
**Duration:** 2-3 sessions ::
**Theme:** "Does the end justify the means?" ::

### Mission Briefing

Three days after swearing allegiance to Aethoria, Envoy Marcus Valen summons you to Republican Intelligence headquarters, a nondescript building in a merchant district.

##### Read Aloud:
{{description,note
*The intelligence office is deliberately unimpressive: cluttered desks, tired clerks, the smell of old coffee. Envoy Valen leads you past the public areas to a secure room in the basement. Maps cover the walls. Dossiers litter the table.*

*"We have an opportunity," Valen says, sliding a portrait across the table. A stern-faced man in Thaldros military uniform stares back. "General Marcus Thorne. Forty years of service to the Crown. Commanded the Ironclad Legion. Two weeks ago, he contacted us secretly. He wants to defect."*

*He taps the portrait. "Thorne has information. Troop movements, supply lines, Crown battle plans. Intelligence that could save thousands of Republican lives. We need you to extract him from Thaldros territory and bring him to safety."*
}}

**If PCs ask questions:** ::

**"Why is he defecting?":** *"He says he's disillusioned. The Crown ordered something he couldn't stomach. He wants out." Valen shrugs. "His motives don't matter. His intelligence does."*
:
**"What did the Crown order?":** Valen hesitates. *"He didn't specify. Something about 'actions unbecoming of a soldier.' Whatever it was, it broke his loyalty."*
:
**"How do we extract him?":** *"He's being held in Thornfield Manor, not arrested, but 'encouraged' to remain for 'health reasons.' House arrest, essentially. The Crown suspects his loyalty. You'll need to get in, get him out, and reach the border crossing at Millbrook."*
:
**"What's the resistance?":** *"Light security. A dozen guards, maybe. Thorne's been cooperative so far, they don't expect him to run. Getting in should be easy. Getting out... depends on how quiet you are."*

**Insight DC 14:** Valen knows more than he's saying about why Thorne is defecting. ::

**Insight DC 18:** There's a file on the table he deliberately kept closed. The name "Riverside" is visible on the tab. ::

**If PCs press about "Riverside":** ::

{{description,note
*Valen sighs. "You'll hear about it eventually. Riverside was a village. Emphasis on 'was.' During the early border skirmishes, General Thorne... made a tactical decision. Thaldros claims it was military necessity. Our intelligence suggests it was a massacre."*

*"Two hundred civilians. Women and children. Thorne commanded the operation personally."*

*"He's a war criminal. And we need his intelligence anyway. Welcome to the morally gray world of espionage."*
}}

### The Payment

{{description,note
*"Compensation: 1,500 gold upon successful delivery of General Thorne to Republican territory. Alive. Unharmed. His value is in his brain, not his corpse."*

*He hands you forged documents. "These identify you as Thaldros merchants. Should get you past checkpoints. The extraction point is the old mill at Millbrook: our agents will meet you there."*

*"One more thing: Thorne doesn't know about the Riverside file. He thinks he's defecting as a hero of conscience. If he finds out we know about the massacre... he might do something stupid. Keep him calm. Keep him moving. Get him to us."*
}}

**DM Note:** Millbrook is in separatist hands: the convoy in Quest 2.2-T leaves from it, and it is the extraction point here. ::

**Reward Breakdown:**
- Base Payment: 1,500gp (successful extraction)
- Bonus: 500gp (Valen's discretion, for a clean delivery)
- Failure: 0gp and blown intelligence operation

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### Travel to Thornfield Manor

**Distance:** 60 miles from Crossroads | **Travel Time:** 3 days

##### Read Aloud:
{{description,note
*Thaldros territory feels different. More ordered. More watched. Crown banners fly from every village. Soldiers patrol the roads. Your forged papers get you through two checkpoints without incident, but the guards' eyes linger.*

*Thornfield Manor sits on a hill overlooking rich farmland: a nobleman's estate requisitioned by the military. The grounds are maintained. Guards walk the perimeter. From outside, it looks peaceful. Comfortable, even.*

*General Thorne is a prisoner in a gilded cage.*
}}

**Reconnaissance Options:** ::

**Perception DC 14:** Two guards at main gate, two patrolling grounds, at least four more inside ::

**Investigation DC 15:** Servant entrance on east side, less guarded. Deliveries happen at dawn. ::

**Stealth DC 16:** You can observe Thorne through a window, an older man pacing his study, clearly agitated ::

**Persuasion DC 14 (with guards):** Claiming to be Thorne's relatives from the capital gets suspicion but not immediate rejection ::

### Thornfield Manor

**Layout:** ::
- **Main Gate:** 2 guards (Veterans, CR 3)
- **Grounds Patrol:** 2 guards (Guards, CR 1/8)
- **Servant Entrance:** 1 guard (Guard, CR 1/8)
- **Interior:** 4 guards (2 Guards, 2 Veterans)
- **Thorne's Study:** 2nd floor, east wing

**Entry Options:** ::

**A. Main Gate (Deception)** ::
- Bluff as visitors, officials, or family
- Deception DC 16
- Gets you inside but watched closely

**B. Servant Entrance (Stealth)** ::
- Sneak in during delivery (dawn)
- Stealth DC 14
- Undetected but limited time

**C. Over the Wall (Athletics)** ::
- Climb wall, cross grounds at night
- Athletics DC 13, Stealth DC 15
- Highest risk, most control

**D. Forge Orders (Forgery)** ::
- Create transfer orders for Thorne
- Forgery kit + INT check DC 17
- Walk him out openly if successful

### Meeting General Thorne

##### Read Aloud:
{{description,note
*General Marcus Thorne is not what you expected. In his sixties, still military-straight, but something is broken behind his eyes. He's pacing when you enter. Stops, hand going to a sword that isn't there.*

*"You're from the Republic?" His voice is hoarse. Hopeful. "You're here to get me out?"*

*When you confirm, he almost sags with relief. "Thank the gods. I thought... I thought they'd abandoned me. Left me to rot here until the Crown decides I'm more useful dead."*

*He moves to gather documents from his desk. "I have everything. Troop positions. Supply routes. Crown battle plans for the spring offensive. This will save thousands of lives. Republican lives. Lives I..."*

*He trails off. Doesn't finish the thought.*
}}

**Insight DC 12:** Thorne is genuinely terrified. He expects the Crown to kill him. ::

**Insight DC 16:** His relief isn't just about escape: it's about redemption. He's running from guilt, not just danger. ::

**Insight DC 18:** When he said "Lives I..." he was about to say "lives I owe" or "lives I took." The Riverside massacre haunts him.

### General Marcus Thorne

*See NPC Compendium for full stat block (CR 7)*

**Role:** Defector with critical intelligence   ::
**Complication:** War criminal (Riverside massacre) ::
**Alignment:** Lawful evil (GM Guide); he is trying to redeem himself ::

### The Escape

**Regardless of entry method, exfiltration is complicated:** ::

##### Read Aloud:
{{description,note
*You're halfway across the grounds when you hear it: hoofbeats. Torches. Shouting. A rider gallops up the main road, Crown banner streaming.*

*"ALERT! The general is compromised! Lock down the manor! No one leaves!"*

*Someone talked. Or someone suspected. Either way, your quiet extraction just became a fighting retreat.*
}}

**Escape Encounter:** ::

**Wave 1 (Immediate):** ::
- 4 Guards (CR 1/8 each)
- 2 Veterans (CR 3 each)

**Wave 2 (3 rounds later):** ::
- 6 Guards (CR 1/8 each)
- 1 Knight (CR 3) - Lieutenant Cade, loyal to Thorne (hesitates)

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**Environmental Factors:** ::
- Horses in stable (can be used for faster escape)
- Oil lanterns (can create fire distraction)
- Thorne knows secret passage to wine cellar (Insight DC 14 to notice his hesitation)

**Lieutenant Cade Complication:** ::

{{description,note
*A young officer blocks your path, sword drawn: then freezes when he sees Thorne.*

*"General? Sir? What's happening? Why are you with..." His eyes widen. "You're... defecting? To THEM?"*

*Thorne's voice breaks. "Cade, you don't understand. The Crown ordered me to... I couldn't..."*

*"Riverside," Cade whispers. "I was THERE, sir. I followed your orders. I killed those people because YOU told me to. And now you're running?"*

*The young man's sword shakes in his hand. Rage. Betrayal. Grief.*
}}

**Resolution Options:** ::
- Fight Cade (Knight, CR 3) - He fights to the death
- Persuasion DC 18 - Convince him to let you go
- Thorne orders Cade to stand down - Works, but Cade is broken
- Knock unconscious - Athletics DC 15, non-lethal

### The Riverside Survivors

**After escaping the manor, you have 2 days of travel to reach Millbrook.** ::

**DM Note:** The survivors later rebuild Riverside downriver; it is the ferry village on today's maps. ::

##### Read Aloud:
{{description,note
*The second night, you camp in an abandoned barn. Thorne is restless, barely sleeping. He keeps muttering about "making it right" and "the Republic will understand."*

*At dawn, you're awakened by voices outside. Dozens of voices. Angry voices.*

*Through the barn slats, you see them: forty, maybe fifty people. Farmers, laborers, villagers. They carry torches, pitchforks, makeshift weapons. And at their head stands a woman with a burned face and dead eyes.*

*"THORNE!" she screams. "I know you're in there! I know what you did! My children were in that village, you MONSTER!"*
}}

**The Mob:** ::
- 40 commoners (CR 0) - Not a combat threat individually
- Calira (Mob Leader) - Survivor of Riverside
- Armed with farm tools, overwhelming numbers
- Will not negotiate, will not retreat
- Want Thorne dead
\column
**Calira's Declaration:** ::
{{description,note
*"Two hundred people! My husband! My daughters! You burned them alive and called it 'tactical necessity!' The Crown protected you, decorated you, gave you a comfortable prison while we buried what was left of our families!"*

*She points a shaking finger. "The Republic might want your intelligence. We want JUSTICE. Hand him over. Let us give him what the Crown wouldn't: a trial by the people he murdered."*

*Thorne is pale, shaking. "I... I was following orders. The Crown said... there were insurgents hiding..." His voice breaks. "I'm sorry. Gods help me, I'm sorry."*

*"Sorry doesn't bring my children back," Calira snarls.*
}}

### The Moral Choice

**PCs must decide:** ::

#### Option 1: PROTECT THORNE (Complete Mission)

**Actions:** ::
- Fight off or disperse the mob
- Continue extraction to Millbrook
- Deliver Thorne to Republic intelligence

**Mechanics:** ::
- Mob is not a combat threat but numbers are overwhelming
- Intimidation DC 16 to scatter them
- Non-lethal tactics possible but difficult
- Lethal force turns public opinion against you

**Consequences:** ::
- Full payment: 1,500gp
- Reputation: +3 with Republic intelligence
- Reputation: -3 with common folk (protected a war criminal)
- Survivors remember you as Thorne's accomplices
- Thorne provides intelligence (thousands of lives saved)
- Justice denied to Riverside victims

**Valen's Reaction:** ::
{{description,note
*"Excellent work. The intelligence Thorne provided will save countless Republican soldiers." He counts out your gold. "The mob situation was... unfortunate. But you made the pragmatic choice."*

*He slides you a bonus purse. "500 extra. For the difficult work. Welcome to intelligence operations, where the right choice and the good choice are rarely the same."*
}}

#### Option 2: SURRENDER THORNE TO THE MOB

**Actions:** ::
- Hand Thorne over to survivors
- Allow mob justice
- Walk away

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**Mechanics:** ::
- No combat required
- Thorne will beg, offer more intelligence, promise anything
- The mob will execute him (not instant. They want him to suffer)

**Consequences:** ::
- No payment (mission failed)
- Reputation: -5 with Republic intelligence (you're unreliable)
- Reputation: +3 with common folk (justice delivered)
- Valen furious (intelligence lost)
- Riverside survivors grateful
- Thousands of soldiers may die (intelligence never delivered)

**Thorne's Final Plea:** ::
{{description,note
*"Please! I know things! I can save lives! Republican lives! Isn't that worth more than revenge? I'm SORRY for what I did: I'll spend my life making amends! Don't let them..."*

*The mob closes in. Thorne screams. You walk away.*

*Was it justice? Revenge? Does the distinction matter?*
}}

#### Option 3: DEMAND A FAIR TRIAL

**Actions:** ::
- Negotiate with mob
- Promise Thorne will face Republican justice
- Escort both Thorne AND survivors to Millbrook

**Mechanics:** ::
- Persuasion DC 18 to convince Calira
- Must genuinely promise trial (Valen won't like this)
- Survivors join convoy (complications)
- Thorne provides intelligence BUT also confesses

**Consequences:** ::
- Partial payment: 1,000gp (complicated extraction)
- Thorne tried publicly in Republic
- Intelligence gathered (most of it, before trial)
- War crimes exposed (embarrassing for Republic: they're protecting him)
- Calira satisfied (justice through law)
- Sets precedent: war criminals will be tried

**Calira's Response:** ::
{{description,note
*She stares at you for a long moment. The torches flicker. The mob mutters.*

*"A trial. A REAL trial. Not a Crown cover-up. He confesses publicly. He admits what he did." She looks at Thorne with pure hatred. "And then he hangs."*

*"I accept. But if your Republic buries this, if they protect him like the Crown did, I'll come for him myself. And I'll come for you."*
}}
\column
#### Option 4: LET THORNE CHOOSE

**Actions:** ::
- Present Thorne with options
- Let him decide his own fate
- Execute his choice

**Mechanics:** ::
- Thorne gets to make the decision
- Insight DC 14 to gauge his true wishes
- May choose surrender (guilt-ridden)
- May choose to fight (survival instinct)
- May choose trial (seeking redemption)

**Thorne's Choice (roll d6 or DM decides):** ::
|d6|Choice|
|:-:|:----:|
|1-2| Fights (refuses to die like this) |
|3-4| Surrenders (accepts punishment) |
|5-6| Requests trial (wants to confess publicly) |

**Consequences:** ::
- Varies based on Thorne's choice
- PCs can't be blamed for the outcome
- Neither credit nor responsibility
- Philosophically interesting, practically complicated

#### Option 5: KILL THORNE YOURSELF

**Actions:** ::
- Execute Thorne personally
- Deny him to both mob and Republic
- Take his intelligence documents

**Mechanics:** ::
- Single attack (Thorne won't fight back)
- Mob satisfied (justice delivered cleanly)
- Intelligence preserved (documents, not interrogation)

**Consequences:** ::
- Partial payment: 750gp (delivered intelligence, not prisoner)
- Reputation: Mixed (just? Merciful? Pragmatic?)
- Survivors grateful (clean death, not torture)
- Valen disappointed but understanding
- Documents valuable but incomplete
- Thorne dies... relieved?

**Thorne's Reaction:** ::
{{description,note
*Thorne looks at your drawn weapon. Slowly, he nods.*

*"It's better this way. Cleaner. I don't deserve the Republic's protection, not after Riverside." He closes his eyes. "Tell them... tell them I'm sorry. Tell them I knew it was wrong. Tell them I did it anyway."*

*He kneels. "Make it quick. Please."*
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### Aftermath

**If Thorne Delivered:** ::

##### Read Aloud:
{{description,note
*General Thorne's intelligence proves valuable. Troop movements. Supply lines. Crown strategies. The Republic uses it to win three engagements, saving an estimated 2,000 soldiers.*

*Thorne lives in comfortable custody, debriefed endlessly, protected from justice. The Riverside survivors protest outside his holding facility every day. The Republic ignores them.*

*You made the pragmatic choice. The lives-saved arithmetic works in your favor. But sometimes you wonder about those fifty people with their torches and their grief, and whether "pragmatic" is just another word for "convenient."*
}}

**If Thorne Died (Any Method):** ::

##### Read Aloud:
{{description,note
*Word of Thorne's death spreads. The survivors of Riverside hold a memorial, not for him, but for their dead. They thank you, in their way. Justice was served.*

*The Republic scrambles to recover what intelligence they can from his documents. Some of it's useful. Most of it requires context only Thorne could provide. Battles are fought blind. Soldiers die who might have lived.*

*Did you make the right choice? The survivors say yes. The widows of Republic soldiers might disagree. There's no calculus for this. No formula that makes the math work out.*

*You made a choice. You live with it.*
}}

## Quest 2.2-U: The Component
## Unbound Mission

**Level:** 7 ::
**Duration:** 2-3 sessions ::
**Theme:** "Should some knowledge be forbidden?" ::

### Mission Briefing

One week after joining the Unbound, you receive a coded message directing you to a candlelit chamber beneath an abandoned temple. Corvus Blackwood awaits, his eyes gleaming with feverish intensity.

##### Read Aloud:
{{description,note
*The underground chamber smells of old books and ozone, the scent of magic pushed too far. Corvus stands before a wall covered in maps, diagrams, and connecting threads like a spider's web of conspiracy.*

*"You've proven your commitment to the cause. Now it's time for real work." He taps a location on the map: deep in the Contested Lands, far from any settlement. "The Vault of Whispers. Ancient. Pre-Worldrend. Sealed for twelve centuries."*

*His voice drops to a reverent whisper. "Inside is a Component. A piece of the World-Splitter, the weapon that ended the God War. The artifact that BROKE REALITY and created the world as we know it."*
}}
:
{{description,note

*He turns to face you, and there's something frightening in his certainty. "I already have one Component. With a second, we're closer to our goal. To ending this broken world and rebuilding something better."*
}}

**If PCs ask questions:** ::
:
**"What exactly IS the World-Splitter?":** *"An artifact of divine power. The gods created it to end their war, and it worked too well. Split the continent. Killed millions. Changed reality itself. The Components are fragments of that power, scattered across the world."*
:
**"What happens if you gather all five?":** *"We gain the power to reshape reality. To end the corrupt kingdoms. To build a world without tyranny, without war, without the cycles of suffering that define mortal existence. A better world."*
:
**"Isn't that... dangerous?":** Corvus laughs. *"Dangerous? It's APOCALYPTIC. That's rather the point. You can't fix a broken world with bandages. Sometimes you have to tear it down and start over."*
:
**"What's guarding the vault?":** *"Ancient wards. Constructs. Possibly traps. Nothing impossible, the vault was meant to be accessed eventually. The builders wanted the Components found when the time was right."*

**Insight DC 16:** Corvus genuinely believes he's saving the world. He's not lying. He's also not entirely sane. ::

**Insight DC 18:** When he mentioned "reshaping reality," his hands trembled slightly. Part of him is afraid of what he's seeking. He's doing it anyway. ::

### The Payment

{{description,note
*"Compensation: 1,000 gold pieces. Additionally, I'll share one of the lesser artifacts in my collection: genuine Pre-Worldrend craftsmanship. Power beyond anything the kingdoms could offer."*

*He hands you a map marked with the vault location. "You have two weeks. The equinox creates a resonance that temporarily weakens the wards. Miss the window, wait another six months."*

*"Oh, and one more thing." His smile is unsettling. "Don't touch the Component directly. Not without these." He hands you a pair of warded gloves. "Unshielded contact tends to... change people. Usually for the worse."*
}}

**Reward Breakdown:** ::
- Base Payment: 1,000gp
- Bonus: Pre-Worldrend artifact (a rare magic item of the DM's choice, such as a *ring of protection*)
- Failure: 0gp and Corvus's "disappointment" (which is dangerous)

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### Travel to the Vault of Whispers

**Distance:** 80 miles through Contested Lands ::
**Travel Time:** 4 days ::

##### Read Aloud:
{{description,note
*The journey takes you through war-scarred territory. Burned villages. Abandoned camps. The detritus of conflict between a Crown and a frontier too proud to stop fighting.*

*On the third day, the land changes. Grass grows gray instead of green. Trees twist in unnatural spirals. The air tastes of copper and lightning. You're entering a Scar, a place where the Worldrend's reality distortion still lingers, twelve centuries later.*

*"The Vault is inside the Scar," your map notes say. "The distortion hides it from conventional searching. Navigate by the compass anomalies."*
}}

**Scar Effects (environmental):** ::
- Long rests only provide half benefit (reality distortion interferes with healing)
- Divination magic fails automatically
- Compasses spin randomly (Survival DC 15 to navigate by landmarks)
- Strange sounds at night (whispers, music, voices in unknown languages)

**Random Encounters (roll d6 once per day):** ::
|  d6 | Encounter |
|:---:|:---------:|
|1-2|Reality Fragment (roll on the Tirvandor Wild Magic Effects table (GM Guide, Wild Magic); affects a random PC)|
|3-4|Twisted Beasts (2d4 wolves with strange mutations, use Dire Wolf stats)|
|5  |Lost Soldiers (3 veterans from the war, confused, hostile)|
|6  |Nothing (but the whispers are louder)|

### The Vault of Whispers

##### Read Aloud:
{{description,note
*The Vault emerges from the twisted landscape like a wound in reality. Black stone, carved with symbols that hurt to look at. The entrance is a perfect circle. Too perfect, mathematically precise in a way that natural formations never achieve.*

*Above the entrance, words shimmer in a language older than any you know. Corvus's translation notes read: "HERE LIES THE ECHO OF THE END. ENTER WITH PURPOSE OR NOT AT ALL."*

*The air hums. Your teeth ache. Something inside the Vault is... waiting.*
}}

**Vault Exterior:** ::
- **Perception DC 14:** No guards visible, but the ground around the entrance is disturbed, something large moved recently
- **Investigation DC 16:** Footprints. Recent. Multiple people. Another group is inside, or was.
- **Arcana DC 15:** The wards are weakened (equinox effect) but not gone. Unauthorized entry triggers... something
\column
### Vault Entry

**The Warding Circle:** ::

##### Read Aloud:
{{description,note
*A circle of symbols surrounds the entrance, glowing faintly silver. As you approach, the glow intensifies. A voice echoes from nowhere:*

*"State your purpose, seekers. Speak truth or speak not at all."*
}}

**The Ward Tests:** ::

**Test 1 - Purpose:** ::
- Must state genuine intention
- Deception fails automatically (ward detects lies)
- Acceptable purposes: "To retrieve the Component," "To claim what was hidden," "To complete our mission"
- Unacceptable: Pure greed, destruction, "just looking"

**Test 2 - Sacrifice:** ::
- Ward demands something of value
- Options: Blood (1d6 damage per PC), magical item, genuine secret shared aloud
- Each PC must sacrifice something

**Test 3 - Unity:** ::
- Party must enter together, holding hands
- No hostility between members during entry
- If any PC secretly plans to betray the others, Ward detects it

**If Tests Passed:** ::
{{description,note
*The symbols flare bright, then fade. The voice speaks once more: "You may enter. May you find what you seek, or what seeks you."*

*The entrance opens into absolute darkness.*
}}

### Vault Interior - The Halls of Whispers

##### Read Aloud:
{{description,note
*The darkness doesn't respond to torchlight. Your flames illuminate only a few feet, as if the shadows are physical, pressing back against the light. But you can hear: whispers, constantly, from everywhere and nowhere.*

*Names. Dates. Secrets. The walls remember every person who ever entered, and they're eager to share.*
}}

**The Whispers Effect:** ::
- Every PC makes Wisdom save DC 13 upon entry
- Failure: Whispers reveal a secret about the PC (player chooses which)
- Secrets spoken aloud; other PCs hear
- Creates tension without mechanical penalty

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**Chamber 1 - The Gallery of Seekers:** ::

##### Read Aloud:
{{description,note
*Statues line the walls, dozens of them, carved with impossible detail. Men, women, elves, dwarves, creatures you don't recognize. Each frozen in a moment of emotion: terror, awe, ecstasy, despair.*

*Plaques beneath each statue bear names and dates. The most recent reads: "Lyra Shadowmend, 1247 CR. Claimed by Purpose."*

*1247 CR. This year. Someone was here recently, and didn't leave.*
}}

**Investigation DC 14:** The statues aren't carved. They're petrified people. Former seekers who failed some test. ::

**Arcana DC 16:** The petrification is tied to the Component. Those who touched it without proper protection... became these. ::

**Perception DC 15:** One statue is different, newer, the stone still warm. Lyra Shadowmend was petrified days ago. ::

**Chamber 2 - The Bridge of Truth:** ::

##### Read Aloud:
{{description,note
*A chasm opens before you, bottomless darkness below. A bridge spans it, narrow, with no railings. The whispers grow louder here, forming words:*

*"Walk with truth in your heart. Each lie, each deception, weakens the path. Fall, and fall forever."*
}}

**The Bridge Mechanic:** ::
- Bridge is 60 feet long, 3 feet wide
- No Dexterity checks required if walking honestly
- If PC is currently deceiving party (hidden agenda), DC 15 Dexterity save each 10 feet
- Failure: Fall, caught by magical force, deposited at entrance (take 2d6 psychic damage)
- Three failures: Petrified (join the Gallery)

**Alternative - Confess:** ::
- PC can confess their deception to the party
- Whispers verify truth
- Bridge becomes stable for them
- But now party knows their secret

**Chamber 3 - The Guardian:** ::

##### Read Aloud:
{{description,note
*The chamber beyond the bridge is vast, a cathedral of black stone. At its center, on a raised dais, a crystal shard floats in a column of pale light. The Component. Even from here, you can feel its power, a thrumming in your bones, a pressure behind your eyes.*

*Between you and the Component stands a construct of ancient metal and gemstone. Twelve feet tall. Four arms. Eyes that glow with cold intelligence.*
}}
:
{{description,note
*"You have passed the tests," it says, voice like grinding stone. "One final trial remains. Prove your worth, not through answers, but through action."*
}}

### The Vault Guardian

*See NPC Compendium for full stat block (CR 10)*

**Combat Notes:** ::
- Guardian fights to test, not to kill
- Reduces to 0 HP but doesn't destroy
- If party surrenders honorably, Guardian stops
- If party cheats (poison, mind control), Guardian fights to kill

**Guardian's Judgment (After Combat):** ::

{{description,note
*The Guardian kneels, damaged but not destroyed. Its eyes flicker as it assesses you.*

*"You have proven... adequate. The Component recognizes strength. But strength alone is not wisdom."*

*It gestures to the floating crystal. "Take what you came for. But know this: the World-Splitter was unmade for a reason. Those who seek to reunite it seek the end of all things. Is that truly what you desire?"*

*The question hangs in the air. The Guardian waits. The Component pulses with power.*
}}

**Vault treasures:** The seekers' belongings lie at the statues' feet in the Gallery of Seekers; see Ancient Vault Artifacts (New Items for Compendium) for what the party can take. ::

### The Component

##### Read Aloud:
{{description,note
*The crystal is beautiful, and wrong. Colors that shouldn't exist shimmer across its surface. Looking at it directly gives you a headache that feels like someone else's thoughts pushing into your mind.*

*Without the warded gloves Corvus gave you, touching it would be catastrophic. With them... you can feel the power humming against your palms. The urge to remove the gloves, to touch it directly, is almost overwhelming.*

*You have the Component. Now you have to decide what to do with it.*
}}

**Component Effects (if touched without gloves):** ::
- Wisdom save DC 18
- Failure: Petrified (join the Gallery)
- Success: 4d10 psychic damage, one indefinite madness (SRD 5.1, Madness)

**Component Effects (with gloves):** ::
- Safe to carry
- Faint whispers at edge of hearing
- Dreams become strange (visions of the Worldrend)
- Wisdom save DC 14 each long rest or become obsessed with keeping it

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**The Guardian's Warning:** ::
{{description,note
*"You are not the first to claim a Component. You will not be the last. But consider: every seeker before you believed they could control this power. Their statues line my gallery. Think carefully before you join them."*
}}


### **The Moral Choice**

**PCs must decide:** ::

#### **Option 1: DELIVER TO CORVUS (Complete Mission)**

**Actions:** ::
- Take Component back to Corvus
- Help his apocalyptic plan progress
- Enable "reshaping" of reality

**Consequences:** ::
- Full payment: 1,000gp + 1 ancient artifact
- Reputation: +5 with Unbound
- Component now in Corvus's hands (2 of 5 collected)
- Apocalypse one step closer
- You've enabled potential mass death

**Corvus's reaction:** ::
{{description,note
*"Perfect! This is brilliant work. Two Components secured. Three remain. Together, we'll save the world. Whether it wants to be saved or not."*
}}

#### **Option 2: DESTROY COMPONENT**

**Actions:** ::
- Attempt to destroy the artifact
- Use magic, smashing, etc.

**Reality:** ::
- Component is nearly indestructible
- Requires *disintegrate* spell or similar high-level magic
- DC 18 Intelligence (Arcana) to figure out how

**If destroyed:** ::
- No payment (mission failed)
- Reputation: -10 with Unbound (hunted)
- Component eliminated (apocalypse harder to achieve)
- World slightly safer
- Corvus becomes enemy

**Corvus's reaction:** ::
{{description,note
*"You DESTROYED it? Centuries of research! The hope of humanity! You've doomed millions to continued suffering. I'll never forgive this."*
}}

#### **Option 3: KEEP COMPONENT**

**Actions:** ::
- Take artifact for yourself
- Don't return to Corvus
- Power in your hands (corrupting?)

**Consequences:** ::
- No payment (stole from employer)
- Reputation: -10 with Unbound (hunted)
- Component's influence on you (corruption)
- Both kingdoms hunt you (want Component)
- Future plot: What do YOU do with it?

**Every long rest: Wisdom save DC 14 or Component influences your decisions** ::

#### **Option 4: GIVE TO OPPOSING FACTION**

**Actions:** ::
- Deliver Component to Thaldros or Aethoria
- Betray Corvus
- Let kingdom study/use it

**Consequences:** ::
- Payment: 3,000gp from kingdom (major prize)
- Reputation: -10 with Unbound (hunted)
- Reputation: +10 with kingdom
- Kingdom now has Component (also dangerous)
- They'll study it for military advantage
- Different apocalypse risk

**Kingdom reaction:** ::
{{description,note
*"Extraordinary! Our scholars will study this. Its power could win the war. You've served [kingdom name] well. You're a hero."*
}}

#### **Option 5: HIDE COMPONENT**

**Deception DC 17:** ::

**Plan:** ::
- Claim Component was destroyed in trap
- Hide it somewhere secret
- Keep its location known only to you

**If successful:** ::
- Half payment: 500gp (failed mission)
- Component hidden (future plot point)
- Neither Corvus nor kingdoms have it
- World safer for now
- You know where ultimate power is buried

### **Aftermath**

**If Component delivered:** ::

**Two Weeks Later:** ::

##### Read Aloud:
{{description,note
*You hear rumors. The Unbound are becoming more active. More aggressive. Corvus is gathering followers, hundreds joining. He's promising salvation. A better world. An end to war.*

*But there's something in his eyes now: a fervor that wasn't there before. Proximity to two Components is affecting him. He's more convinced than ever that his path is right.*

*You helped him get closer to that goal. For better or worse.*
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**If Component destroyed/stolen:** ::

**Two Weeks Later:** ::

##### Read Aloud:
{{description,note
*The Unbound are furious. Corvus put a bounty on your heads: 2,000 gold, dead or alive. You're hunted by cultists who believe you destroyed their salvation.*

*But others, scholars, clergy, common folk, thank you quietly. "You may have saved us," one priest says. "Those Components are too dangerous for anyone."*

*Whether you did right or wrong, you made a powerful enemy.*
}}

## Multiple Factions Option

**If PCs are working for multiple factions simultaneously:** ::

### **The Juggling Act**

**They receive multiple missions:** ::

**Thaldros wants:** Convoy destroyed   ::
**Aethoria wants:** Thorne extracted   ::
**Unbound wants:** Component retrieved ::

**PCs must:** ::
1. Complete all three (nearly impossible timing)
2. Prioritize one, fail others
3. Try creative solutions

**Example Creative Solution:** ::
- Complete Unbound mission first (about 9 days)
- Then split party: half does convoy, half does extraction
- High risk, high reward

**Consequences:** ::
- If succeed all: Maximum gold (4,500-5,500gp)
- If fail any: That faction becomes suspicious
- Eventually discovered (Quest 2.3)
- All factions turn on you when revealed

## Quest Completion

### **Experience & Rewards**

**Based on choices:** ::

**Quest 2.2-T (Convoy):** ::
- If completed or faked: 2,000gp (+500 bonus) + Thaldros trust
- If partial: 1,000gp
- If refused: 0gp + Thaldros suspicion
- If exposed: Possible arrest

**Quest 2.2-A (Defector):** ::
- If delivered: 1,500gp + Aethoria trust
- If turned over: 0gp + moral clarity
- If public trial: 1,000gp + forced transparency
- If killed: 750gp

**Quest 2.2-U (Component):** ::
- If delivered: 1,000gp + artifact + Unbound trust
- If destroyed: 0gp + world safer
- If sold: 3,000gp + kingdom trust
- If hidden: 500gp
- If kept: 0gp

**Level Up:** ::
- All PCs should reach **Level 8** after Quest 2.2
- New class features
- Increased spell power
- Ready for Act II escalation

## DM Guidance

### **Running Parallel Missions**

**Each mission tests different moral boundaries:** ::

**Thaldros (Convoy):** ::
- Tests: Willingness to harm innocents
- Theme: Collateral damage
- Question: "How far for gold?"

**Aethoria (Defector):** ::
- Tests: Justice vs pragmatism
- Theme: Moral compromise
- Question: "Does the end justify the means?"

**Unbound (Component):** ::
- Tests: Power vs safety
- Theme: Playing with fire
- Question: "Should some knowledge be forbidden?"

### **No Right Answers**

**All three missions are morally gray:** ::
- Completing helps your faction but has moral cost
- Refusing weakens faction but preserves conscience
- Creative solutions are possible but risky

**Don't judge players:** ::
- Present situation fairly
- Show consequences
- Let them decide
- All choices are valid

### **Consequences Matter**

**These choices echo through Act II:** ::

**If killed refugees (Convoy):** ::
- Civilian NPCs distrust you
- Aethoria sees you as monsters
- Thaldros gives more "difficult" missions

**If protected war criminal (Defector):** ::
- Justice subverted
- Survivors remember
- But Aethoria wins intelligence advantage

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**If delivered Component:** ::
- Apocalypse closer
- Corvus more powerful
- World more dangerous

**Track all consequences for later quests** ::

## Transition to Quest 2.3

**Regardless of mission outcome:** ::

After 1-2 weeks, **Quest 2.3: The Double Cross** begins.

**Setup:** ::
- Your faction has been lying to you
- Evidence emerges of betrayal
- Must decide how to respond

**Preview:** ::

##### Read Aloud (End Of Session):
{{description,note
*You completed your first major mission. Gold in hand. Reputation building. Everything seems fine.*

*Then, late one night, you receive an anonymous letter. No signature. Just evidence. Documents, testimonies, proof.*

*Your faction has been lying to you. About everything.*
}}

## New Items For Compendium

### **World-Splitter Component #2**
*Artifact (World-Splitter fragment), legendary*

*A crystalline shard glowing with impossible colors. Fragment of the World-Splitter, broken in the Worldrend. Dangerous to touch. Catastrophic if misused.*

**Properties:** ::
- **Reality Sense:** Holder can sense distortions in reality within 1 mile
- **Divine Fragment:** Counts as holy symbol for all deities (living or dead)
- **Corrupting Influence:** Wisdom save DC 14 each long rest or become obsessed with its power
- **Indestructible:** Can only be destroyed by *disintegrate* or *wish*

**If Used (Do Not Do This):** ::
- Can cast *reality break* once (custom 9th level spell)
- Tears hole in reality, devastating 1-mile radius
- 10d10 force damage to all creatures (no save)
- Reality distorted permanently in area
- User must succeed DC 18 Con save or die

**Campaign Role:** ::
- Central to Unbound plot
- Corvus needs 5 to "reshape" reality
- Both kingdoms want them
- Incredibly dangerous
\column
**Acquisition:** ::
- Quest 2.2-U (the Vault of Whispers)

### **Ancient Vault Artifacts**

**Found in the Vault of Whispers (if searched):** ::

1. **Ring of Mind Shielding** (Uncommon)
2. **Cloak of Protection** (Uncommon)
3. **Wand of Web** (Uncommon, 7 charges)
4. **Dusty spellbooks** (3d4 wizard spells, random)

**PCs can take 1-2 items depending on time and carrying capacity** ::

## Quest 2.3: The Double Cross


## Blood & Coin Campaign - Act II

**Level:** 8 ::
**Duration:** 3-4 sessions   ::
**Objective:** Discover your faction is betraying you: survive and decide response   ::
**Key NPCs:** Varies by faction   ::
**Rewards:** Survival (gold secondary)   ::
**Theme:** "Trust no one" ::

## Quest Setup

**Time:** Two weeks after Quest 2.2 ::

**What's Happened:** ::
- You completed your first mission and a few smaller jobs for your chosen faction
- Built reputation and trust
- Earned significant gold
- Everything seems fine

**Then the truth emerges.** ::

## The Revelation

**Session begins normally. Then:** ::

##### Read Aloud:
{{description,note
*You're returning to your lodgings after another successful mission. Gold in hand, reputation solid. You're becoming important players in this war.*

*Then you find it: an envelope slipped under your door. No seal. No signature. Just a note:*

*"They're lying to you. They've been lying from the start. Meet me at the old mill outside town, midnight. Come alone. I have proof." (signed) A Friend*

*Attached: a single document. It looks official. And damning.*
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**The document varies by faction...** ::

## If Working For Thaldros

## The Document

**Royal Military Memo (appears authentic):** ::
{{description,note
**FROM:** Royal Command   ::
**TO:** Commander Dawnblade   ::
**RE:** Mercenary Operations, Asset Disposal   ::

*Approved contractors [your group name] have performed adequately. Continue utilizing for sensitive operations through war's end.*

*Post-conflict: Initiate Protocol Scapegoat. Frame contractors for documented atrocities (Greymarch Convoy, civilian casualties, etc.). Public trial. Execution.*

*Rationale: Crown maintains clean image. Mercenaries bear responsibility for necessary wartime actions. Loose ends eliminated.*

*Authorization: Royal High Command*
}}

**Investigation DC 14:** Document appears genuine (royal watermarks, proper formatting, real signatures) ::

## The Meeting

**An old mill outside town, midnight** ::

**If PCs attend:** ::

##### Read Aloud:
{{description,note
*The old mill is abandoned, dark, perfect for clandestine meetings. You arrive carefully, weapons ready.*

*A figure emerges from shadows, cloaked, face hidden. Female voice, low and urgent:*

*"You came. Good. You're smarter than most." She tosses you a leather folder. "More proof. Orders. Correspondence. They're planning to execute you. Make you martyrs. Pin everything on 'rogue mercenaries' while the crown stays pure."*
}}

**The folder contains:** ::
- 12 more documents (authentic)
- Execution orders pre-signed
- Lists of "mercenary crimes" to publicize
- Timeline: arrest you 3 days after war ends
- Commander Dawnblade's signature on several

**Appearance:** 30s, royal military uniform under cloak, blonde hair, haunted eyes, guilty expression ::

**Who She Is:** ::
- Captain in Thaldros military
- Works under Dawnblade
- Has conscience (unlike most)
- Disgusted by Scapegoat Protocol
- Risking execution to warn you

{{monster,frame
## The Informant (Captain Sarah Vale)
*Medium humanoid (human), neutral good*
___
**Armor Class** :: 16 (breastplate)
**Hit Points** :: 58 (9d8 + 18)
**Speed** :: 30 ft.![Captain Sarah Vale](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/kt-captain-sarah-vale.jpg){width:300px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|15 (+2)|14 (+2)|14 (+2)|12 (+1)|13 (+1)|14 (+2)|
___
**Saving Throws** :: Str +4, Con +4
**Skills** :: Athletics +4, Insight +3, Perception +3, Persuasion +4
**Senses** :: Passive Perception 13
**Languages** :: Common
**Challenge** :: 3 (700 XP)
___
***Combat Veteran.*** Advantage on saves vs fear.

***Second Wind (Recharge 5-6).*** Heal 1d10 + 9 as bonus action.
### Actions
***Multiattack.*** Two longsword attacks.

***Longsword.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 6 (1d8 + 2) slashing damage.

***Heavy Crossbow.*** *Ranged Weapon Attack:* +4 to hit, range 100/400 ft., one target. *Hit:* 7 (1d10 + 2) piercing damage.
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

#### Personality & Motivation

**Motivation:** ::
- Can't stomach executing honorable mercenaries
- Seen too much corruption in crown
- This was final straw
- Willing to defect if you'll have her

**What She Knows:** ::
- Scapegoat Protocol is real
- Dawnblade is conflicted but will follow orders
- Crown has done this before (you're not first)
- War's end is 2-3 months away (timeline urgent)

**What She Wants:** ::
- Warn you
- Maybe defect with you
- Prevent injustice
- Doesn't expect to survive this

### **Confrontation With Dawnblade**

**If PCs confront her with evidence:** ::

##### Read Aloud:
{{description,note
*You storm into Dawnblade's office, documents in hand. She looks up, sees what you're holding, and her face falls.*

*"Ah." She stands slowly. "Sarah. I should have watched her more closely."*

*She doesn't deny it. Doesn't even try.*

*"Yes. It's real. Scapegoat Protocol. Orders from high command. When the war ends, you'll be arrested. Tried for war crimes. Executed. The crown needs someone to blame, and mercenaries are perfect."*

}}

**Insight DC 12:** She's deeply uncomfortable but resigned to following orders ::

**If PCs get angry:** ::

{{description,note
*"You think I LIKE this? I'm a soldier. I follow orders. Even orders I hate. That's the oath I took. That's the burden I bear."*

*(Her voice cracks slightly)*

*"For what it's worth... you're good people. You did the dirty work no one else would do. And yes, you'll die for it. That's the price of serving power. I'm sorry."*
}}
**If PCs threaten her:** ::
{{description,note
*"Kill me if you want. Won't change anything. Scapegoat Protocol is official. My replacement will execute it. You can't fight the entire kingdom."*
}}

### **The CHOICE (Thaldros Path)**

**PCs must decide:** ::

#### **Option 1: FLEE THALDROS**

**Actions:** ::
- Abandon faction immediately
- Become fugitives
- Find new employer or go independent

**Consequences:** ::
- Wanted by entire Thaldros military
- Bounty: 5,000gp (dead or alive)
- Lose all Thaldros connections
- Can't return to kingdom-controlled areas
- Sarah defects with you (if you let her)
- Survive but hunted

#### **Option 2: SWITCH TO AETHORIA**

**Actions:** ::
- Contact Envoy Valen
- Offer to defect with intelligence
- Join Aethoria cause

**Envoy Valen's Response:** ::
{{description,note
*"Thaldros betrayed you? I'm not surprised. They devour their own. Join us. We'll protect you. Plus, your intelligence on Thaldros operations is invaluable. Welcome to the Republic."*
}}

**Consequences:** ::
- Aethoria pays 2,000gp for defection + intelligence
- Reputation: +10 with Aethoria
- Reputation: -20 with Thaldros (traitors)
- Now working for opposite side
- War continues, you've switched teams

#### **Option 3: BLACKMAIL THALDROS**

**Intimidation DC 18 to make Dawnblade back down:** ::

**If successful:**
{{description,note
*"You want to negotiate? Fine. I'll report Scapegoat Protocol 'failed' due to security leak. You'll be marked as liabilities instead of assets. They won't actively hunt you, but they won't protect you either. You'll be on your own. Deal?"*
}}

**Consequences:** ::
- Thaldros backs off (you're too risky to arrest)
- No payment, no support, no protection
- Technically independent
- Can work for anyone now
- Thaldros watches you but doesn't attack
- Uneasy truce

#### **Option 4: ACCEPT FATE**

**Decide to stay loyal despite betrayal:** ::

**Why PCs might choose this:** ::
- Believe in Thaldros cause despite corruption
- Pragmatic acceptance of mercenary risks
- Too invested to quit
- Think they can survive trial somehow

**Consequences:** ::
- Continue working for Thaldros
- Know you'll be arrested when war ends
- Try to gather evidence to exonerate selves
- Or plan escape for later
- Living on borrowed time

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

#### **Option 5: Go Rogue**

**Kill Dawnblade, expose Scapegoat Protocol publicly:** ::

**If you kill her:** ::
- Immediate alarm
- 20 **Thaldros Guards** respond (CR 1/8 each)
- Must fight way out or die

**If you expose protocol:** ::
- Publish documents to press/public
- Major scandal for crown
- Some nobles support you, others hunt you
- Public opinion divided
- Crown furious but can't openly retaliate

**Consequences:** ::
- Massive political fallout
- Thaldros government embarrassed
- You're heroes to some, traitors to others
- Can't work in Thaldros territory
- Crown sends assassins privately

## If Working For Aethoria

## The Document

**Harmony Internal Memo (appears authentic):** ::

{{description,note
**FROM:** Harmony Council Leadership   ::
**TO:** Envoy Valen   ::
**RE:** Post-War Governance Structure   ::

*Once victory secured, initiate Phase Two: Democratic Consolidation.*

*Translation: Suspend elections "temporarily." Establish emergency council of councillors (us). Grant ourselves extraordinary powers "until stability restored."*

*We fought for democracy. We'll rule through democracy. Just... guided democracy. The people aren't ready for full self-governance. They need strong leaders.*

*Valen: Your mercenaries have served well. After victory, they know too much. Offer them command positions in remote territories. Keep them busy. If they refuse, frame as Thaldros collaborators. Trial. Exile.*

*The revolution must be protected. Even from those who fought for it.*

}}

**Investigation DC 15:** Document appears genuine (Harmony seals, authentic signatures) ::

## The Meeting

**An old mill outside town, midnight** ::

**The Informant:** **Marcus Thorne** (the defector from Quest 2.2, if he survived) ::

**If Thorne died in Quest 2.2, use different informant:** ::

**Alternative: JULIA REDWIND** (Aethoria intelligence officer, similar stats to Sarah Vale) ::
\column
**Thorne's Revelation:** ::

##### Read Aloud:
{{description,note
*General Marcus Thorne stands in the shadows. He looks even more haunted than before.*

*"I defected from Thaldros because I saw what tyranny does. Now I'm watching Aethoria become the same thing. Different name. Same poison.*

*(He hands you documents)*

*"The Harmony's leadership, not all, but enough: they're planning a coup. Democracy was always a tool. Once they win the war, they'll suspend elections. Rule as oligarchs. Everything we fought for... a lie.*

*And you? You're too dangerous. You know too much. They'll either exile you or frame you as traitors. I've seen this pattern before. I helped Thaldros do it."*
}}

### **Confrontation With Valen**

**If PCs confront him:** ::

##### Read Aloud:
{{description,note
*Valen looks at the documents. His face falls. He sits heavily.*

*"It's true." His voice is quiet, defeated. "Not me. I genuinely believe in democracy. But the Harmony's leadership... yes. They plan to consolidate power after the war.*

*(He looks at you, eyes pleading)*

*"But don't you see? We're fighting Thaldros tyranny. If we don't have strong leadership during the transition, everything falls apart. Maybe... maybe temporary emergency powers are necessary. Just until stability..."*

*(He stops, hearing himself)*

*"Gods. I sound like them. I'm making excuses for tyranny."*

}}

**Insight DC 13:** Valen is genuinely conflicted. He really believes in democracy but has rationalized compromise ::

**If PCs press him:** ::

{{description,note
*"You want the truth? I KNEW. I knew some councillors had this plan. I told myself it wouldn't happen. That we'd stop it after victory. That democracy would prevail.*

*But I also knew that if I opposed them openly, I'd be removed. Replaced with someone worse. So I... cooperated. Kept my head down. Told myself I was being pragmatic.*

*(Ashamed)*

*I'm a hypocrite. I fought for democracy while enabling its betrayal. You deserved better."*
}}

### **The CHOICE (Aethoria Path)**

**PCs must decide:** ::

#### **Option 1: FLEE AETHORIA**

**Actions:** ::
- Leave rebel territory immediately
- Become independent
- Avoid both sides

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**Consequences:** ::
- Wanted by the rebel leadership and its Aethorian backers
- Bounty: 3,000gp
- Lost faith in democracy (it failed)
- Can work as independents
- Cynical but free

#### **Option 2: SWITCH TO THALDROS**

**Actions:** ::
- Contact Commander Dawnblade
- Offer intelligence on Aethoria
- Join monarchy

**Dawnblade's Response:** ::
{{description,note
*"Aethoria betrayed you? Democracy always fails. Welcome to the side of order. We'll pay well for your intelligence. 3,000 gold. Plus, when we win, you'll be rewarded properly."*
}}

**Consequences:** ::
- Thaldros pays 3,000gp for defection
- Reputation: +10 with Thaldros
- Reputation: -20 with Aethoria (traitors)
- Irony: fought for freedom, joined tyranny
- But at least tyranny is honest about being tyranny

#### **Option 3: SAVE DEMOCRACY**

**Work with Valen to expose corrupt councillors:** ::

**Persuasion DC 16 to convince Valen to help:** ::

**If successful:** ::
{{description,note
*"You're right. If democracy is worth fighting for, it's worth fighting for HONESTLY. Help me. We'll expose the corrupt councillors. Force public trials. Restore true democracy. It's risky, they'll try to kill us, but it's RIGHT."*
}}

**The Campaign:** ::
- Gather more evidence (3 skill challenges)
- Build coalition of honest councillors (social encounters)
- Public reveal at Harmony council session (dramatic scene)
- Face political assassination attempts (2 combat encounters)

**If successful:** ::
- Corrupt councillors removed
- Democracy preserved
- You're heroes of the TRUE revolution
- Aethoria remains flawed but honest
- Rare good ending for this path

**Consequences:** ::
- Partial payment: 1,000gp (from grateful honest councillors)
- Reputation: +15 with common people
- Reputation: +5 with honest councillors
- Reputation: -20 with corrupt politicians (now enemies)
- Democracy survives but wounded

#### **Option 4: ACCEPT OLIGARCHY**

**Decide a corrupt Harmony is better than Thaldros:** ::

**Rationalization:** ::
- "Guided democracy" is still better than monarchy
- Pragmatic acceptance
- Lesser evil
- At least they'll rule competently

**Consequences:** ::
- Continue working for Aethoria
- Know democracy is dying
- Help establish oligarchy
- Payment continues but conscience damaged
- Become tools of hypocrisy

#### **Option 5: ANARCHIST REVOLUTION**

**Burn it all down: expose both sides:** ::

**Actions:** ::
- Leak corruption evidence publicly
- Reveal Thaldros Scapegoat Protocol too
- Undermine both sides' leaders
- Create power vacuum

**Consequences:** ::
- Both sides destabilized
- Chaos spreads
- You're wanted by EVERYONE
- Common folk divided (some support, some blame you)
- Unbound (Corvus) sees opportunity
- You've started regional collapse

## If Working For The Unbound

## The Document

**Corvus's Private Journal (stolen pages):** ::

{{description,note
**Journal Entry, Month 7**

*The Components' power is intoxicating. Two secured. Three remain. Soon.*

*Initial calculations: restructuring will cause 30-40% population casualties. Acceptable cost for perfect world. Mercenaries don't need to know exact numbers. Tell them "some" will die. They're mercenaries, pragmatic.*

**Month 9**

*Proximity to Components affecting my judgment? No. I'm thinking more clearly than ever. The old world MUST burn. All of it.*

*If mercenaries refuse final phase, eliminate them. Too dangerous to leave alive. They know too much about Components' locations.*
}}
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

{{description,note
**Month 11**

*Final restructuring will remove free will. Only way to ensure perfection. Humans make wrong choices. We'll make choices FOR them. They'll thank us eventually. Or... they won't be capable of dissent anymore.*

*Is this evil? No. It's necessity. I'm saving humanity by making them something better. Something controlled.*

}}

**Investigation DC 14:** Handwriting matches Corvus's other documents (authentic) ::

**DM Note:** Corvus once held the culling as a threat he feared being driven to. Desperation, and the Components' pull, have carried him past that line; the Month 9 entry is the hint.

## The Meeting

**An old mill outside town, midnight**

**The Informant:** **Elara Corvus** (Corvus's daughter, estranged)

**DM Note:** Corvus has never acknowledged her, and she has lived hidden all her life. To the world he is still the last Blackwood, and that stays the public story.

{{monster,frame
## Elara Corvus
*Medium humanoid (human), chaotic good*
___
**Armor Class** :: 12 (15 with *mage armor*)
**Hit Points** :: 45 (10d8)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|8 (-1)|14 (+2)|10 (+0)|16 (+3)|14 (+2)|13 (+1)|
___
**Skills** :: Arcana +6, History +6, Investigation +6, Perception +5
**Senses** :: Passive Perception 15
**Languages** :: Common, Draconic, Elvish
**Challenge** :: 6 (2,300 XP)
___
### Spellcasting
**Spellcasting Ability:** Intelligence (spell save DC 14, +6 to hit)

**Cantrips:** *fire bolt, mage hand, minor illusion, prestidigitation*

**Spells Prepared:**
- 1st level (4 slots): *detect magic, mage armor, shield, thunderwave*
- 2nd level (3 slots): *invisibility, misty step, shatter*
- 3rd level (3 slots): *counterspell, fireball, fly*
- 4th level (2 slots): *dimension door, greater invisibility*
- 5th level (1 slot): *cone of cold*
### Actions
***Dagger.*** *Melee or Ranged Weapon Attack:* +5 to hit, reach 5 ft. or range 20/60 ft., one target. *Hit:* 4 (1d4 + 2) piercing damage.
}}

**Appearance:** 20s, resembles Corvus, scholar's clothing, desperate eyes, frightened but determined ::
\column
**Who She Is:** ::
- Corvus's daughter (uses "Corvus" as surname rather than "Blackwood" to avoid the dangerous association with her father's outlawed house)
- Former Unbound believer
- Realized father is insane
- Stole journal pages
- Trying to stop him

#### Personality & Motivation

**Motivation:** ::
- Stop her father from apocalypse
- Loved him but recognizes madness
- Willing to die to prevent catastrophe
- Needs help: can't stop him alone

**What She Knows:** ::
- Components are corrupting Corvus
- He'll kill 30-40% of world population
- Final restructuring removes free will
- He has two Components (needs three more)
- Plans to use mercenaries until last moment, then eliminate them

**What She Wants:** ::
- Destroy the Components
- Stop Corvus (even if it means killing him)
- Save humanity from "salvation"

### **Confrontation With Corvus**

**If PCs confront him:** ::

##### Read Aloud:
{{description,note
*Corvus looks at the journal pages. His expression shifts, not shame, but annoyance.*

*"Elara. Always too sentimental." He looks at you calmly. "Yes. It's all true. 30-40% casualties. Free will removal. Necessary steps for perfect world.*

*(He's not apologetic. He's EXPLAINING.)*

*"You're mercenaries. You understand hard choices. Sometimes you must kill to save. This is that, scaled up. Kill a third of the world to save the rest.*

*The old world is BROKEN. War. Poverty. Oppression. I can FIX it. Make humanity perfect. Isn't that worth the cost?"*

}}

**Insight DC 15:** He's completely serious and genuinely believes this is right ::

**If PCs call him insane:** ::

{{description,note
*"Insane? I'm the ONLY sane one. Look at the world! Thaldros murders refugees. Aethoria betrays its own ideals. Endless cycles of suffering. I'm offering to END that.*

*Yes, the price is high. Yes, you'll lose free will. But you'll also lose suffering. Pain. War. Isn't that worth it?"*
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**If PCs threaten to stop him:** ::

{{description,note
*(Sadly)*
*"I hoped you'd understand. But if you oppose me, you're choosing suffering over salvation. I can't allow that.*

*(He raises hand, Components glowing)*

*I'm sorry. You were good mercenaries. But the new world has no place for doubters."*
}}

**If PCs threaten him, the boss fight begins (Option 1).** ::

### **The CHOICE (Unbound Path)**

**PCs must decide:** ::

#### **Option 1: Fight Corvus Now**

**Actions:** ::
- Kill Corvus before he completes plan
- Destroy/secure Components
- End Unbound threat

**Boss Fight:** ::

**If defeated:** ::
- Corvus dies
- Components can be secured/destroyed
- Unbound collapses without leader
- World saved from restructuring
- You're heroes (to some)

**If you lose:** ::
- Corvus captures you
- Imprisoned until restructuring
- Bad ending (experience new world firsthand)

**Consequences of victory:** ::
- No payment (killed employer)
- Reputation: -20 with remaining Unbound
- Reputation: +10 with both sides (removed mutual threat)
- Components in your possession (very dangerous)
- What do you do with them?

**Difficulty:** Corvus (7,200 XP) and three Cult Fanatics (1,350 XP) = 8,550 XP, Deadly for four 8th-level characters (8,400 XP).

{{monster,frame,wide
## Corvus Blackwood (Powered by Two Components)
*Medium humanoid (human), chaotic neutral*
___
**Armor Class** :: 18 (enhanced by Components)
**Hit Points** :: 150 (20d8 + 60)
**Speed** :: 30 ft., fly 30 ft. (Components grant flight)
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|16 (+3)|16 (+3)|20 (+5)|15 (+2)|17 (+3)|
___
**Saving Throws** :: Int +9, Wis +6, Con +7
**Skills** :: Arcana +13, History +13, Insight +6, Investigation +9, Persuasion +7
**Damage Resistances** :: psychic; bludgeoning, piercing, and slashing from nonmagical attacks
**Condition Immunities** :: frightened
**Senses** :: truesight 60 ft., Passive Perception 12
**Languages** :: Common, Draconic, Elvish, Abyssal, Celestial, Primordial
**Challenge** :: 11 (7,200 XP)
___
***Arcane Recovery (1/Day).*** Can recover spell slots during short rest (up to 9 levels total).

***Portent (3/Day).*** Roll 3d20 at dawn. Can replace any roll (his or others) with portent die.

***Component Bond.*** While attuned to 2 Components, gains resistance to nonmagical damage and truesight 60 ft.

***Scholar of the Godsfall.*** Expert on World-Splitter Components and ancient magic. Advantage on Intelligence checks related to the Worldrend.
### Actions
***Multiattack.*** Two *eldritch blast* attacks or one spell and one *quarterstaff* attack.

***Quarterstaff.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 3 (1d6) bludgeoning damage, or 4 (1d8) if used with two hands.

***Eldritch Blast (Enhanced).*** *Ranged Spell Attack:* +9 to hit, range 120 ft., one target. *Hit:* 14 (4d6) force damage.

***Reality Distortion (Recharge 5-6).*** Corvus releases Component energy in a 30-ft. radius. All creatures in the area must make a DC 17 Wisdom saving throw, taking 28 (8d6) psychic damage and becoming stunned until the end of Corvus's next turn on a failed save, or half damage and no stun on a success.

***Summon Unbound Fanatics (1/Day).*** Corvus summons 3 **Cult Fanatics** that appear in unoccupied spaces within 30 feet. They act on his initiative and fight until destroyed.
### Bonus Actions
***Phase Shift (3/Day).*** Corvus becomes incorporeal until the start of his next turn. While incorporeal, he can move through creatures and objects as difficult terrain, has resistance to all damage, and cannot be grappled or restrained.

***Misty Step (3/Day).*** Corvus teleports up to 30 feet to an unoccupied space he can see.
### Spellcasting
**Spellcasting Ability:** Intelligence (spell save DC 17, +9 to hit)

**At Will:** *detect magic*, *mage armor*, *mage hand*, *message*

**Spells Prepared:**
- 1st level (4 slots): *shield*, *magic missile*, *identify*
- 2nd level (3 slots): *detect thoughts*, *misty step*, *see invisibility*
- 3rd level (3 slots): *counterspell*, *dispel magic*, *fly*
- 4th level (3 slots): *banishment*, *dimension door*, *greater invisibility*
- 5th level (2 slots): *cone of cold*, *scrying*, *wall of force*
- 6th level (1 slot): *disintegrate*, *true seeing*
- 7th level (1 slot): *forcecage*, *teleport*
### Reactions
***Shield.*** When hit by an attack, Corvus casts *shield*, gaining +5 AC until the start of his next turn.

***Counterspell.*** When a creature within 60 feet casts a spell, Corvus can attempt to counter it.
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

#### **Option 2: JOIN CORVUS**

**Accept his vision:** ::

**Rationalization:** ::
- Maybe he's right about world being broken
- 30% dead vs centuries of war casualties
- Perfect world worth the price
- Free will causes suffering



**Consequences:** ::
- Continue working for Unbound
- Help collect remaining Components
- Enable apocalypse
- Become architects of "perfect" tyranny
- Quest 2.5 involves completing restructuring
- Path C ending: you rule the new world (dystopian); the campaign closes with its epilogue at the Act II ending

#### **Option 3: Flee The Unbound**

**Actions:** ::
- Abandon Corvus
- Don't fight him but don't help
- Go independent

**Consequences:** ::
- Unbound hunts you
- Both sides hunt you (you're known Unbound members)
- Wanted by everyone
- Must survive as outlaws
- Can try to warn both sides about Corvus

**If you warn both sides:** ::
- They might believe you
- Might ally against Unbound threat
- Quest 2.5 becomes alliance mission


#### **Option 4: STEAL COMPONENTS**

**Actions:** ::
- Betray Corvus
- Steal both Components from him
- Prevent apocalypse but keep power

**Stealth/Deception DC 18 to steal them:** ::

**If successful:** ::
- You have 2 of 5 Components
- Corvus hunts you obsessively
- Both sides want them
- Ultimate power in your hands
- What will YOU do with god-tier artifacts?

**Consequences:** ::
- Corruption (Wisdom saves every long rest)
- Everyone hunts you
- Temptation to use them yourself
- Can you resist Components' influence?
\column
#### **Option 5: Sabotage From Within**

**Pretend to stay loyal, sabotage secretly:** ::

**Deception DC 17 to maintain cover:** ::

**Plan:** ::
- Act loyal to Corvus
- Secretly work against him
- Feed intelligence to both sides
- Destroy Components when opportunity arises

**If successful:** ::
- Continue Unbound missions outwardly
- Secretly undermine operations
- Lead to final confrontation in Quest 2.5
- Dramatic betrayal at crucial moment

## Universal Elements (All Paths)

### **Regardless of faction, this quest includes:**

**The Betrayal:** ::
- Every faction was lying
- Trust broken
- Must reassess allegiances

**The Informant:** ::
- Someone inside helps you
- Risk their life to warn you
- Represents conscience in corrupt system

**The Confrontation:** ::
- Face your faction leader with evidence
- They don't deny it (refreshingly honest)
- Gives their justification

**The Choice:** ::
- Stay loyal despite betrayal
- Switch sides
- Go independent
- Expose corruption
- Take violent action

**The Consequences:** ::
- This decision determines your path through remaining Act II
- No "right" answer
- All choices have costs

## Aftermath

**Two weeks later (regardless of choice):** ::

##### Read Aloud:
{{description,note
*The world shifted. You learned the truth. You made your choice. Now you live with it.*
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

{{description,note
*War continues. Factions maneuver. But you're no longer naive. You know what you're fighting for, or against. You know the costs.*

*And in two months, everything will come to a head. The final battle. The last choice. But that's Act II's end.*

*For now, you have one more job. One last mission before the endgame.*

*The Royal Vault of Kaer Thandros. Everyone wants in. Everyone's planning heists.*

*This is where the truth dies or spreads.*
}}


## Level Up

**PCs reach Level 9** after Quest 2.3. ::

**New capabilities:** ::
- 5th level spells (casters)
- More powerful class features
- Higher stakes combat
- Ready for Act II finale buildup

## New NPCs For Compendium

**Add these:** ::

1. **Captain Sarah Vale** (Thaldros Informant, CR 3)
2. **General Marcus Thorne** (if survived Quest 2.2, now informant)
3. **Julia Redwind** (Aethoria Informant, CR 3)
4. **Elara Corvus** (Corvus's Daughter, Wizard, CR 6)
5. **Corvus Blackwood (Component-Enhanced)** (CR 11 boss form)

## DM Guidance

### **Running The Betrayal**

**Make it hurt:** ::
- PCs trusted their faction
- Faction genuinely betrayed them
- Not "misunderstanding": real treachery
- Forces difficult decision

**But make it understandable:** ::
- Factions have logical reasons
- Not "evil for evil's sake"
- Pragmatic but wrong
- Gray, not black

### **The Confrontation Scene**

**Let faction leaders defend themselves:** ::
- They have reasons
- They're not apologizing
- They believe they're right
- Might even respect PCs for discovering truth

**Don't make them cartoonishly evil:** ::
- Dawnblade follows orders (lawful neutral)
- Valen compromised principles (conflicted good)
- Corvus believes own rhetoric (chaotic neutral)

### **Player Agency**

**All choices are valid:** ::
- Stay loyal = pragmatic
- Switch sides = adaptive
- Go independent = principled
- Expose corruption = heroic
- Violence = emotional

**Don't judge:** ::
- Present options
- Show consequences
- Let them decide
- Respect their choice

### **Consequences**

**This choice matters ENORMOUSLY:** ::
- Determines Quest 2.4-2.5 structure
- Decides the Act II ending, and whether Act III follows (Path D)
- Creates permanent allegiances/enemies
- Shapes campaign endgame

**Track carefully:** ::
- Who they joined
- Who they betrayed
- Who they exposed
- Who died

## Transition to QUEST 2.4

**Regardless of current allegiance:** ::

Everyone wants into the Royal Vault.

**Setup:** ::

{{description,note
*"There's one target everyone wants: The Royal Vault of Kaer Thandros. It contains:*

- *Military plans for both sides*
- *A shard of World-Splitter Component #4*
- *Historical documents proving conspiracies*
- *Enough gold to fund armies*

*Multiple teams are planning heists. Yours is just one.*

*This is the big score. This is where everything changes.*

*Welcome to The Heist."*
}}

## Quest 2.4: The Heist


## Blood & Coin Campaign - Act II

**Level:** 9   ::
**Duration:** 3-4 sessions   ::
**Objective:** Infiltrate Royal Vault, steal critical intelligence/artifact/gold   ::
**Key NPCs:** Rival heist teams, Vault Guardian, faction contacts   ::

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**Rewards:** 3,000-10,000gp + vault contents   ::
**Theme:** "Heist meets political conspiracy" ::

## Quest Setup

**Time:** Two weeks after Quest 2.3

##### Read Aloud:
{{description,note
*The war is reaching critical mass. Both sides marshaling forces. The Unbound growing bolder. Everyone positioning for the final push.*

*Then word spreads through the underworld: someone's planning to hit the Royal Vault of Kaer Thandros. The most secure location in the kingdom. Impossible to crack. Legendary security.*

*And suddenly, everyone wants in.*

*Your employer (whoever that is now) contacts you with an offer you can't refuse: "The vault contains what we need to win the war. Get it for us. Payment: enough gold to retire. Plus, you keep whatever else you find."*

*This is it. The big score. The heist of the century.*

*Question is: who else is planning the same thing?*
}}

## The Royal Vault

### **Location**

**Kaer Thandros Capital City: Royal District**

**Description:** ::

The Royal Vault is built beneath the treasury building, five levels underground. It's been accumulating national treasures for 500 years.

**What's Inside:** ::

1. **Military Intelligence**
   - Complete battle plans (both sides)
   - Troop movements
   - Supply routes
   - Diplomatic secrets

2. **A shard of World-Splitter Component #4**
   - Broken off the Stone Crown, the fourth of five artifacts
   - Both Corvus and the warring sides want it
   - Worth more than gold

3. **Historical Documents**
   - Proof of Marcus Blackwood's innocence (from Quest 1.5)
   - Evidence of various royal crimes
   - Conspiracy records

4. **Critical: The War Conspiracy**
   - Letters between Thaldros and Aethoria high command
   - Proof war is partially manufactured
   - Both sides coordinated conflict for political gain
   - Real casualties, fake justification

5. **Gold and Treasures**
   - 100,000+ gold pieces
   - Crown jewels
   - Magical artifacts
   - Priceless art

**DM Note:** The vault holds only a shard broken off the Stone Crown (Component #4). The Crown itself is set in King Aldric IV's ceremonial helm, which he wears into battle in Quest 2.5 without knowing what it is.

## The Mission Briefing

**Your employer (varies) gives orders:**

### **If Working For Thaldros:**

**Commander Dawnblade (if still employed):**
{{description,note
*"Aethoria intelligence suggests they're targeting the vault. We need you to get there first. Recover our military plans before they do. Also, there's a... component we need. Magical artifact. Retrieve it. Payment: 5,000 gold."*
}}

### **If Working For Aethoria:**

**Envoy Valen (if still employed):**
{{description,note
*"Thaldros keeps evidence of their crimes in the vault, including proof of manufactured atrocities. We need those documents to turn public opinion. Also, military intelligence. Payment: 3,000 gold plus whatever you find."*
}}

### **If Working For Unbound:**

**Corvus Blackwood (if still employed):**
{{description,note
*"A shard of Component #4 is in the royal vault. I NEED it. Get it for me. I don't care what else you take. Just bring me the shard. Payment: 2,000 gold plus ancient artifacts."*
}}

### **IF INDEPENDENT:**

**Multiple buyers:**
- Thaldros: 5,000gp for the shard + intelligence
- Aethoria: 3,000gp for documents + intelligence
- Unbound: 2,000gp for the shard only
- Black Market: 10,000gp for everything (no questions)

**You can choose buyer AFTER the heist**

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

## Phase 1: Intelligence Gathering

**One week to prepare. PCs must gather intel:**

### **Research Checks**

**History DC 14 (Vault Background):**
{{description,note
*Royal Vault built 500 years ago by dwarf architects. Five levels deep. Never successfully robbed. Three attempted heists, all thieves executed.*
}}

**Investigation DC 16 (Security Systems):** ::
*Five layers of security:*
1. *Outer perimeter (guards, patrols)*
2. *Magical wards (detect intruders)*
3. *Mechanical traps (lethal)*
4. *Puzzle locks (ancient dwarven)*
5. *Guardian (construct, never seen, only legends)*

**Persuasion DC 15 (Insider Information):** ::

**If PCs find former guard:** ::
{{description,note
*"I worked vault security for five years. Shifts change at midnight. East entrance has blind spot. Wards can be temporarily dispelled if you have the right magic. But the Guardian... that's your real problem. No one knows what it is. Some say dragon. Some say demon. I say: don't find out."*
}}

### **Casing The Vault**

**PCs can scout the location:**

**Stealth DC 16 to observe without detection:** ::

**What they see:** ::
- Royal Treasury building (above ground)
- 20 **Guards** patrolling (CR 1/8 each)
- 4 **Knights** at main entrance (CR 3 each)
- No obvious entrance to vault (underground)
- Magical shimmer around building (wards)

**Arcana DC 15:** ::
{{description,note
*The wards are... impressive. Seventh-level magic. Detect intruders, prevent teleportation, sound alarm if bypassed incorrectly. But they pulse on a cycle: every 10 minutes, there's a 30-second window where they're weakest.*
}}

### **Gathering Specialists**

**PCs can recruit specialists for the heist:**

**Available for hire:** ::

1. **"Fingers" McGee** (Master Thief)
   - Cost: 500gp
   - Skills: Thieves' tools +12, Stealth +10
   - Specialty: Locks and traps

2. **Archmage Elise Ravencroft** (Dispel Expert)
   - Cost: 1,000gp
   - Skills: Arcana +10, can cast *dispel magic* at 7th level
   - Specialty: Magical wards

3. **Professor Aldrich** (Puzzle Scholar)
   - Cost: 300gp
   - Skills: History +12, Intelligence +5
   - Specialty: Dwarven puzzles

4. **"Tank" Ironhide** (Muscle)
   - Cost: 400gp
   - Stats: Veteran, CR 3
   - Specialty: Combat backup

**PCs can hire 0-4 specialists (costs add up)** ::

## The Rival Teams

**Critical: PCs are NOT the only ones planning this heist.**

**Three other teams targeting vault simultaneously:** ::

### **Team 1: The Shadows (Professional Thieves)**

**Leader:** **Razor** (Master Thief, CR 8) ::

**Members:** ::
- Razor (leader, stealth specialist)
- The crew's mage (ward expert)
- Lockjaw (locksmith)
- Ghost (scout, invisible)

**Their Plan:** ::
- Hit vault at midnight
- Use magical invisibility
- Bypass guards via east entrance
- Target: Gold and jewels

**Threat Level:** HIGH (very skilled) ::

### **Team 2: The Fanatics (Unbound Cultists)**

**Leader:** **Brother Ash** (Unbound Priest, CR 7) ::

**Members:** ::
- Brother Ash (leader, fanatic)
- 6 Unbound Cultists (CR 1/8 each)

**Their Plan:** ::
- Hit vault at midnight (same as everyone)
- Suicidal frontal assault
- Don't care about stealth
- Target: Component #4 only

**Threat Level:** MEDIUM (reckless but dangerous) ::

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### **Team 3: The Betrayers (Your Former Faction)**

**If PCs switched sides in Quest 2.3, their OLD faction sends team:** ::

**Leader:** Varies by former faction: ::
- **A Thaldros captain** (if betrayed Thaldros, CR 3)
- **Republican Commandos** (if betrayed Aethoria, CR 6 team)
- **2 Unbound Assassins** (if betrayed Corvus, CR 8 each)

**Their Plan:** ::
- Hit vault at midnight
- Specifically targeting YOU for revenge
- Want to ruin your heist
- Target: Whatever you're after

**Threat Level:** HIGH (personal vendetta) ::

## Phase 2: The Plan

**PCs must create heist plan:**

### **Four Approaches**

**Approach 1: Stealth** ::

**Requirements:** ::
- High Stealth skills
- Dispel magic capability
- Lock-picking expertise

**Plan:** ::
- Wait for ward cycle (30-second window)
- Sneak past guards
- Pick locks silently
- Reach vault before alarm

**Advantages:** Avoids combat, stealthy   ::
**Disadvantages:** One mistake = alarm ::

**Approach 2: Social Engineering** ::

**Requirements:** ::
- Disguises
- Forgery skills
- High Deception/Persuasion

**Plan:** ::
- Forge guard orders
- Disguise as treasury officials
- Talk way inside
- Blend until opportunity

**Advantages:** Guards don't suspect   ::
**Disadvantages:** Requires multiple successful checks ::

**Approach 3: Distraction** ::

**Requirements:** ::
- Create major diversion elsewhere
- Fast entry while guards respond

**Plan:** ::
- Set fire/explosion in noble district
- Guards respond to emergency
- Vault momentarily undermanned
- Rush in during chaos

**Advantages:** Fewer guards to deal with   ::
**Disadvantages:** High noise, attracts attention, rival teams might use same window ::

**Approach 4: Magical** ::

**Requirements:** ::
- High-level spells
- Teleportation or dimension door
- Dispel magic at 7th+ level

**Plan:** ::
- Bypass wards magically
- Teleport directly into vault
- Grab and go

**Advantages:** Skips most security   ::
**Disadvantages:** Wards resist (DC 17 check unless dispelled at 7th level), might trigger Guardian ::

**PCs choose approach and execute.** ::

## Phase 3: The Infiltration

### **Getting Inside**

**Based on approach, series of skill challenges:** ::

**Stealth Approach:** ::

**Challenge 1: Timing the Ward Cycle** ::
- Arcana DC 16 to identify exact window
- Stealth DC 17 (group check) to approach during window

**Challenge 2: The East Entrance** ::
- Thieves' tools DC 18 to pick lock
- Stealth DC 16 to avoid patrolling guard

**Challenge 3: Internal Security** ::
- Perception DC 15 to spot pressure plate trap
- Acrobatics DC 14 to navigate without triggering

**Social Approach:** ::

**Challenge 1: Forged Documents** ::
- Forgery kit DC 17 to create convincing orders
- Investigation DC 15 to match official format

**Challenge 2: Talking Past Guards** ::
- Deception DC 16: "Official inspection, by order of Commander [name]"
- Persuasion DC 18 if they're suspicious

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**Challenge 3: Maintaining Cover** ::
- Performance DC 14 to act like you belong
- Insight DC 13 to read guard suspicion

**Distraction Approach:** ::

**Challenge 1: Creating Diversion** ::
- Choose: Fire (Arson), Explosion (Demolition), or Riot (Social)
- Stealth DC 14 to set up undetected

**Challenge 2: Timing Entry** ::
- 3-round window when guards redeploy
- Must reach vault in 3 rounds or alarm triggers

**Challenge 3: Speed Entry** ::
- Thieves' tools DC 16 but you have disadvantage (rushing)
- Strength DC 15 as alternative (break it)

**Magical Approach:** ::

**Challenge 1: Dispelling Wards** ::
- *Dispel magic* with a 7th-level slot ends one ward layer automatically; a lower slot needs a DC 17 spellcasting ability check
- Arcana DC 17 to target correct ward layer

**Challenge 2: Teleportation** ::
- Must know exact vault location (Investigation DC 16)
- Risk: Wrong location = appear in solid stone (instant death)

**Challenge 3: Alarm Suppression** ::
- Wards sound alarm when teleportation detected
- 2 rounds to suppress or guards arrive

## Phase 4: The Vault

### **Level 1-4: Upper Levels**

**Each level has:** ::
- 1 mechanical trap (Perception DC 15-18)
- 1 magical ward (Arcana DC 14-17)
- 1 puzzle lock (Investigation DC 14-18)

**Summarize descent with 4 skill challenges (one per level)** ::

### **Level 5: The Inner Vault**

##### Read Aloud:
{{description,note
*You reach the bottom. The Inner Vault.*

*It's cathedral-sized. Shelves of gold. Display cases of artifacts. Document archives. At the far end: a pedestal with a crystalline shard glowing with unnatural light, a piece of Component #4.*

*It's beautiful. Overwhelming. This is the kingdom's heart. 500 years of accumulated wealth and power.*

*And you're not alone.*
}}

## The Three-Way Encounter

**All three rival teams arrive simultaneously:** ::

##### Read Aloud:
{{description,note
*From the east entrance: The Shadows emerge from invisibility. Four professional thieves, eyes on the gold.*

*From the west stairs: The Fanatics storm in. Six Unbound cultists, chanting Corvus's name, eyes on the Component.*

*(If the party switched sides in Quest 2.3:) From the south passage: [Team 3, your former faction's revenge squad], weapons drawn, eyes on YOU.*

*And standing between everyone and the treasure: something moves in the shadows. The GUARDIAN.*

*This just became very complicated.*
}}

## Multi-Faction Combat

**Initiative for Five groups:** ::

1. **PCs**
2. **The Shadows** (Razor + 3 thieves)
3. **The Fanatics** (Brother Ash + 6 cultists)
4. **The Revenge Squad** (varies by PC history)
5. **The Guardian** (CR 10 construct)

### **Enemy: The Shadows**

**Razor** (CR 8; full block in the appendix)   ::
**AC:** 16 | **HP:** 78 | **Speed:** 40 ft. ::
**Sneak Attack:** +4d6 damage when has advantage ::
**Assassinate:** Surprise attacks are automatic crits ::
**Evasion:** No damage on successful Dex save (half on fail) ::
**Actions:** ::
- Multiattack (2 shortsword attacks)
- Shortsword +8 to hit, 1d6+5 + 4d6 sneak attack

**3 Shadow Thieves** (Spy stats, CR 1) ::
**Their Goal:** Steal gold, avoid fighting if possible ::


### **Enemy: The Fanatics**

**Brother Ash** (CR 7; full block in the appendix)   ::
**AC:** 15 | **HP:** 67 | **Speed:** 30 ft. ::

**Divine Eminence:** +3 damage to all cleric spells ::

**Spellcasting (Wis, DC 14):** ::
- Cantrips: *sacred flame, thaumaturgy*
- 1st: *cure wounds, guiding bolt, shield of faith*
- 2nd: *hold person, spiritual weapon*
- 3rd: *dispel magic, spirit guardians*
- 4th: *guardian of faith*

**6 Unbound Cultists** (Unbound Cultists, Appendix C, CR 1/8) ::
**Their Goal:** Get Component #4, kill anyone who interferes ::

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### **Enemy: The Revenge Squad**

**Composition varies by PC's Quest 2.3 choice:** ::

**If betrayed Thaldros:** ::
- **A Thaldros captain** (Knight, CR 3) + 4 Thaldros Guards

**If betrayed Aethoria:** ::
- **4 Republican Commandos** (Veterans, CR 3 each)

**If betrayed Unbound:** ::
- **2 Unbound Assassins** (Assassin stats, CR 8 each)

**Their Goal:** Kill PCs, ruin heist ::

### **Enemy: The Vault Guardian**

#### Tactics

- **Priority:** Defend vault contents
- **First action:** Sound alarm (guards incoming)
- **Second action:** Lockdown vault (trap everyone)
- **Then:** Methodically eliminate intruders
- **Ignores:** Rival teams fighting each other (let them thin themselves)

## The Heist Chaos

**This is NOT a traditional combat.** ::

**Multiple factions, multiple goals, multiple opportunities:**

### **Possible Actions**

**Combat:** ::
- Fight any/all factions
- Guardian attacks everyone indiscriminately

**Negotiation:** ::
- Ally with Shadows against Fanatics
- Ally with Fanatics against Shadows
- Ally with anyone against Guardian

**Stealth:** ::
- Let others fight Guardian
- Sneak to targets while distracted
- Grab and run

**Distraction:** ::
- Set off false alarms
- Trigger traps on others
- Create chaos, escape in confusion

**Speed:** ::
- Ignore fighting
- Rush to targets
- Grab what you came for
- Flee immediately

{{monster,frame
## Vault Guardian
*Huge construct, unaligned*
___
**Armor Class** :: 19 (natural armor)
**Hit Points** :: 210 (20d12 + 80)
**Speed** :: 30 ft.
![vault_guardian](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/vault-guardian-golem.jpg){width:260px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|24 (+7)|10 (+0)|18 (+4)|6 (-2)|12 (+1)|1 (-5)|
___
**Damage Immunities** :: poison, psychic; bludgeoning, piercing, slashing from nonmagical attacks
**Condition Immunities** :: charmed, exhaustion, frightened, paralyzed, petrified, poisoned
**Senses** :: darkvision 120 ft., tremorsense 60 ft., passive Perception 11
**Languages** :: understands Common but doesn't speak
**Challenge** :: 10 (5,900 XP)
___
***Immutable Form.*** Immune to form-altering effects.

***Magic Resistance.*** Advantage on saves vs spells.

***Magic Weapons.*** Attacks are magical.

***Antimagic Vulnerability.*** *Dispel magic* (DC 19) shuts it down for 1 minute.
### Actions
***Multiattack.*** Two slam attacks OR one slam + force beam.

***Slam.*** *Melee Weapon Attack:* +11 to hit, reach 10 ft., one target. *Hit:* 25 (4d8 + 7) bludgeoning damage.

***Force Beam.*** *Ranged Spell Attack:* +11 to hit, range 120 ft., one target. *Hit:* 27 (6d8) force damage, and the target must succeed on a DC 19 Strength save or be pushed 20 feet.

***Alarm (Recharge 5-6).*** Sounds vault-wide alarm. 20 more guards arrive in 5 rounds.

***Vault Lockdown (1/Day).*** Seals all exits for 10 minutes. No teleportation in or out.
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

## The Targets

**What PCs can steal (limited carrying capacity):** ::

### **Primary Targets**

**Shard of Component #4:** ::
- Size of a fist
- 2 lb
- Glows, obvious
- Worth millions
- Multiple factions want it

**Military Intelligence:** ::
- 20 lb of documents
- Rolled scrolls, leather satchels
- Contains battle plans
- Your employer wants this

**Historical Documents:** ::
- 30 lb of archives
- Includes Blackwood evidence
- Various political scandals
- High value to right buyers

**THE WAR CONSPIRACY:** ::
- Single folder, 2 lb
- Letters between the two sides' leaders
- Proof war is manufactured
- EXPLOSIVE if revealed

### **Secondary Targets**

**Gold:** ::
- Literally tons
- Can carry ~100 lb = 5,000gp
- Heavy but valuable

**Crown Jewels:** ::
- Display case, 20 lb total
- Worth 10,000gp
- Symbolic theft

**Magic Items:** ::
- Various (see list below)
- Can take 2-3 items
- Powerful but limited space

### **Magic Items Available**

**In display cases (choose wisely):** ::

1. **Defender Longsword** (+3 weapon, Legendary)
2. **Staff of Power** (Very Rare)
3. **Ring of Spell Storing** (Rare)
4. **Cloak of Invisibility** (Legendary)
5. **Amulet of Health** (Rare, Con = 19)
6. **Belt of Giant Strength (Frost)** (Very Rare, Str = 23)

**Can only take 2-3 items due to carrying capacity + everything else** ::

## The Discovery

**If PCs examine documents carefully:** ::

**Investigation DC 14 (while in vault):** ::

##### Read Aloud:
{{description,note
*Among the military intelligence, you find something... unexpected. Letters. Correspondence between Thaldros high command and Aethoria military leadership.*

*You read with growing horror:*

*"Agreed. Naval skirmishes will justify military buildup. Casualties acceptable. Public opinion will demand action."*

*"Confirmed. Assassination attempt staged. Blame enemy. This should suffice for war declaration."*

*"War serves both our interests. Thaldros consolidates power through emergency measures. The Harmony suspends elections. We both win."*

*(Date: Three years ago, before war started)*

*The war was manufactured. Coordinated. Both sides' leaders working together to create conflict for political gain.*

*The casualties are real. The justification is fake.*
}}
**This is the BIG reveal.** ::

## The Choice

**PCs must decide what to take:** ::

**Carrying Capacity:** ::
- Average PC: ~100 lb capacity
- 4-person party: ~400 lb total
- Must prioritize

**What to Take:** ::

**Option 1: Shard of Component #4** (2 lb) ::
- Fulfill mission for Corvus
- Or sell to highest bidder
- Or destroy (prevent apocalypse)

**Option 2: Military Intelligence** (20 lb) ::
- Fulfill mission for kingdom
- Or sell to enemy
- Win the war

**Option 3: War Conspiracy Docs** (2 lb) ::
- Expose the truth
- Reveal both sides' lies
- End war OR cause chaos

**Option 4: Gold** (~100 lb = 5,000gp in all) ::
- Immediate wealth
- No political consequences
- Pure mercenary choice

**Option 5: Magic Items** (2-3 items) ::
- Personal power
- Very valuable
- Legendary gear

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**Option 6: Everything (Impossible)** ::
- Can't carry all
- Must choose priorities
- Reveals what you value

**Most parties take: War Conspiracy (2 lb) + the shard OR Intelligence (2-20 lb) + some gold (remaining capacity)** ::

## The Escape

**Once targets acquired:**

### **Getting Out**

**Guardian tries to stop everyone:** ::
- Lockdown activated (exits sealed)
- Must defeat OR bypass Guardian
- 20 guards incoming (ETA: 5 rounds)

**Escape Options:** ::

**Option 1: Fight Through** ::
- Defeat Guardian (CR 10, tough)
- Fight guards (20+ CR 1/8)
- Bloody but straightforward

**Option 2: Dispel Lockdown** ::
- Arcana DC 19 to counter lockdown
- Then flee before guards arrive

**Option 3: Teleportation** ::
- *Dimension door*, *teleport*, etc.
- Only after the lockdown is dispelled (Option 2)
- Must know safe exit point

**Option 4: Hostage** ::
- Grab noble/official
- Use as leverage
- Negotiate safe passage

**Option 5: Blame Someone Else** ::
- Frame rival team
- Plant evidence
- Escape in confusion

## Aftermath

**Once escaped:**

### **The DECISION**

**What do you do with what you stole?** ::

**The War Conspiracy Documents:** ::

**Option A: Expose Everything** ::
- Go public with documents
- Reveal war is manufactured
- Major political scandal

**Consequences:** ::
- Both sides embarrassed
- War might end (50% chance)
- Or both sides double down (50%)
- You're heroes to common folk
- Hunted by both sides
- Massive political upheaval

**Option B: Sell to Highest Bidder** ::
- Blackmail both sides
- Demand payment for silence
- Keep war going but profit

**Consequences:** ::
- 20,000gp from BOTH sides (40k total)
- You're complicit in conspiracy
- War continues
- Gold-rich but morally bankrupt

**Option C: Destroy Documents** ::
- Burn evidence
- Maintain status quo
- "Some truths are too dangerous"

**Consequences:** ::
- War continues as planned
- Nothing changes
- You could have stopped it but didn't
- Guilt or pragmatism (player choice)

**Option D: Give to One Kingdom** ::
- Strengthen one side
- Help them win war
- Keep conspiracy secret

**Consequences:** ::
- 10,000gp from chosen kingdom
- That kingdom wins war
- Conspiracy stays hidden
- You've picked the winning side

**The shard of Component #4:** ::

**Similar choices:**
- Give to Corvus (enable apocalypse)
- Give to kingdom (weaponize it)
- Keep it (corruption risk)
- Destroy it (world safer)

## Rewards

**Based on choices:**

**If sold everything to employers:** ::
- 5,000-10,000gp
- Faction reputation +10
- Mission complete

**If kept loot:** ::
- 5,000gp in gold
- 2-3 magic items
- War Conspiracy docs (priceless)
- The shard of Component #4 (dangerous)

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**If exposed conspiracy:** ::
- 0gp (no buyers)
- Reputation: +20 with common folk
- Reputation: -20 with both sides
- Hunted but heroic

## Level Up

**PCs reach Level 10** after Quest 2.4. ::

**Major milestone:** ::
- Last level of Tier 2
- 10th-level class and subclass features
- Powerful class abilities
- Ready for Act II finale

## Transition to QUEST 2.5

**Two months later:**

##### Read Aloud:
{{description,note
*The heist changed everything. What you did with what you stole set forces in motion.*

*Now, two months later, the war reaches its climax. Both armies at the border. Final battle imminent.*

*Your choices across Act II, who you joined, who you betrayed, what you revealed, all converge here.*

*This is the endgame.*

*The decisive battle comes tomorrow. Choose your side. Or end it.*
}}

## Quest 2.5: The Breaking Point


## Blood & Coin Campaign - Act II Finale

**Level:** 10   ::
**Duration:** 3-4 sessions   ::
**Objective:** The decisive battle is fought, or prevented (PCs decide outcome)   ::
**Key NPCs:** All major faction leaders, armies, your allies   ::
**Rewards:** 2,000-5,000gp + faction rewards + Act III setup   ::
**Theme:** "Blood or peace?" ::


## Quest Setup

**Time:** Two months after Quest 2.4 ::

**What's Happened:** ::
- The heist sent shockwaves through both sides
- Your Quest 2.4 choices had consequences
- War preparations accelerated
- Both armies now at the border
- Zero hour: Tomorrow at dawn

\column

##### Read Aloud:
{{description,note
*Two months since the heist. Two months of escalation.*

*Every choice you made across Act II led here: The Judgment Border, where Crown loyalists and Aethoria-backed rebels face each other across one mile of no-man's-land.*

*Thaldros Crown Forces: 10,000 soldiers, siege weapons, royal banner flying. Order through strength.*

*Republican Rebels: 8,000 fighters, Thaldrosian separatists armed with Aethorian gold, trained by Aethorian advisors, flying republican flags. Freedom through blood.*

*The Unbound: Hidden cells throughout, waiting for chaos. Salvation through apocalypse.*

*And you: mercenaries who've seen behind the curtain. You know the truth. You know the lies. You know what hangs in the balance.*

*Battle begins at dawn. Unless you stop it. Or unless you decide one side must win.*

*This is the breaking point. The choice that defines Act III.*

*What will you do?*
}}

## The Five Possible Outcomes

**Based on PC actions in this quest:** ::

1. **Thaldros Victory** - Monarchy wins, tyranny spreads
2. **Aethoria Victory** - The Aethorian-backed rebels win, democracy prevails
3. **Unbound Apocalypse** - Corvus succeeds, reality reshaped
4. **Peace Achieved** - War ended, fragile coexistence
5. **Total War** - Stalemate, endless conflict

**PCs' choices THIS QUEST determine which occurs.** ::

**This book writes Act III for outcome 4 only (Path D, Fragile Peace).** The other four close the campaign with an epilogue at the Act II ending.

## Opening Scene: The Summons

**All three factions contact PCs simultaneously:** ::

### **Message From Thaldros**

**Commander Dawnblade (if still alive/employed):** ::

##### Read Aloud:
{{description,note
*A royal courier arrives with sealed letter:*

*"Final battle tomorrow. Victory is certain, but costly. We need you. Join Thaldros forces. Lead vanguard. Break the rebel line. Payment: 5,000 gold plus lands and titles. This is your chance to be on the winning side. Refuse, and you're enemies of the crown." (signed) Commander Dawnblade*
}}
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### **Message From Aethoria**

**Envoy Valen (if still alive/employed):** ::

##### Read Aloud:
{{description,note
*A republican messenger brings folded note:*

*"Tomorrow, freedom fights tyranny. We're outmatched. We need every sword. Join Republican forces. Defend democracy. Payment: 3,000 gold plus eternal gratitude of free people. Stand with us. Stand for what's right." (signed) Envoy Valen*
}}

### **Message From The Unbound**

**Corvus Blackwood:** ::

##### Read Aloud:
{{description,note
*A cultist hands you sealed scroll:*

*"Tomorrow, while they slaughter each other, we act. I hold three Components. The fourth and fifth will be on the battlefield tomorrow, worn and carried by commanders who don't understand what they possess: the Stone Crown on the King's own helm, the Storm Eye with the rebel general. While armies clash, we take them. Complete the set. Reshape reality. Save the world. Join me." (signed) Corvus*
}}

## The Choice Point

**PCs must decide (can take 1-2 sessions to deliberate):** ::

## Path 1: Thaldros Victory

**If PCs choose to fight for Thaldros:** ::

## The Battle

### **Deployment**

##### Read Aloud:
{{description,note
*Dawn breaks. You stand with Thaldros vanguard, 500 elite soldiers. Commander Dawnblade briefs you:*

*"The rebels' left flank is weak. Volunteers, poor training. Break through there. Collapse their line. Victory is ours. You lead the charge. For the kingdom!"*

*Behind you: 10,000 Thaldros soldiers.*  
*Across the field: 8,000 Republican defenders.*  
*Above: Carrion birds, waiting.*
}}

### **Phase 1: The CHARGE**

**PCs lead 500 soldiers against the rebel left flank:** ::

**Encounter:** ::
- 300 **Rebel Militia** (Aethorian Militia, Field Guide block, CR 1/4, poorly trained)
- 50 **Republican Regulars** (Guard stats, CR 1/8)
- 1 **Republican Commander** (Knight stats, CR 3)

**This is a massacre.** ::

\column

**PCs can:** ::
- **Fight honorably:** Kill only soldiers, spare surrendering
- **Fight ruthlessly:** Kill everyone, break morale faster
- **Show mercy:** Try to minimize casualties (harder)

**Combat Summary (not every soldier):** ::
- Militia breaks after 50% casualties
- Regulars fight to last man
- Commander demands single combat (PC can accept)

**If PCs win:** ::
- Left flank collapses
- Thaldros floods through breach
- The rebel line crumbles

### **Phase 2: The PURSUIT**

**Rebel forces retreat:** ::

##### Read Aloud:
{{description,note
*They're running. Rebel soldiers fleeing in disarray. Dawnblade orders: "Pursue! No quarter! End this!"*

*You see them: terrified young soldiers, farmers with spears, people who believed in democracy. Running for their lives.*

*Orders are orders. But...*
}}

**The Choice:** ::

**Option A: Follow Orders** ::

- Pursue and kill retreating soldiers
- War crime but effective
- Rebels routed completely
- Thaldros victory assured

**Option B: Show Mercy** ::
- Let them retreat
- Disobey orders
- Dawnblade furious but battle won anyway

### **Phase 3: The Final Stand**

**The rebels make a last stand at the command tent:** ::

**Boss Fight:** ::

**Envoy Valen (if alive) + Republican Champions:** ::

**Envoy Valen** (CR 6, as previous stats)   ::
**4 Republican Champions** (Veteran stats, CR 3 each) ::

##### Read Aloud:
{{description,note
*Valen stands defiant, bloody, defeated but not broken:*

*"So. You chose tyranny. I hope it's everything you dreamed. When the king turns on you, and he will, remember this moment. Remember you had a choice."*
}}

**PCs can:** ::
- **Kill them:** Complete victory, no mercy
- **Capture them:** Take prisoners, war trials later
- **Let them flee:** Final mercy (Dawnblade will be angry)
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

### **Outcome: Thaldros Victory**

**If Thaldros wins:**

##### Read Aloud:
{{description,note
*The rebellion breaks. The republican cause dies on this field.*

*Thaldros banners fly over captured territory. Valen executed (if captured). Survivors flee to distant lands.*

*You're heroes of the kingdom. Commander Dawnblade promotes you. King grants titles, lands, gold.*

*But walking through the battlefield afterward, you see: 3,000 dead. Mostly rebel militia: farmers, shopkeepers, people who believed freedom was worth fighting for.*

*You helped create this. You helped tyranny win.*

*Was it worth it?*
}}

**Rewards:** ::
- 5,000gp
- Lands and titles (become landed nobility)
- Reputation: +20 with Thaldros
- Reputation: -30 with Aethoria survivors
- **Ending A: THALDROS VICTORY** (closing epilogue at the Act II ending)

## Path 2: Aethoria Victory

**If PCs choose to fight for Aethoria:** ::

## The Defense

### **Deployment**

##### Read Aloud:
{{description,note
*You stand with the rebel defenders: outnumbered, outmatched, but not outspirited. Envoy Valen addresses troops:*

*"They have more soldiers. Better armor. Royal gold. We have something they don't: we're fighting for our freedom. Today, we prove democracy is worth dying for. For the Republic!"*

*Behind you: 8,000 Republicans.*  
*Across the field: 10,000 Thaldros soldiers.*  
*You're outnumbered. But not outmaneuvered.*
}}


### **Phase 1: The DEFENSE**

**Thaldros charges:** ::

**Encounter:** ::
- 200 **Thaldros Heavy Infantry** (Thaldros Heavy Infantry, Appendix C, CR 1/2)
- 20 **Thaldros Knights** (Knight stats, CR 3)
- 1 **Commander** (Veteran, CR 3)

**PCs lead defensive position:** ::

**Tactics:** ::
- Use terrain (trenches, barriers)
- Focus fire on knights
- Hold the line

**This is desperate defense.** ::
\column
**If PCs hold 5 rounds:** ::
- Thaldros assault breaks
- First wave repelled
- Morale boost for the rebels

### **Phase 2: The COUNTER-ATTACK**

**Valen orders guerrilla strike:** ::

##### Read Aloud:
{{description,note
*"While they regroup, we strike their supply lines. Their siege weapons. Their command tent. Guerrilla warfare. This is how we win, not by matching their strength, but by attacking their weaknesses."*
}}

**PCs lead strike team:** ::

**Mission Options (choose 2 of 3):** ::
1. **Destroy Siege Weapons**
   - Stealth mission to Thaldros rear
   - Sabotage 6 trebuchets
   - Prevents bombardment

2. **Assassinate Commander**
   - Infiltrate command tent
   - Kill/capture Dawnblade
   - Decapitate leadership

3. **Free Prisoners**
   - Liberate captured Republicans
   - Boost morale
   - Gain reinforcements

**Each mission: 2-3 skill challenges + 1 combat encounter** ::

**If succeed both:** ::
- Thaldros momentum broken
- The rebels gain initiative

### **Phase 3: The ROUT**

**Thaldros morale collapses:** ::

**Boss Fight:** ::

**Commander Dawnblade (if alive) + Honor Guard:** ::

**Commander Helena Dawnblade** (CR 10, as previous stats)   ::
**6 Royal Knights** (Knight stats, CR 3 each) ::

**Difficulty:** (5,900 + 4,200) x1.5 = 15,150 XP, Deadly for four 10th-level characters (11,200 XP).

##### Read Aloud:
{{description,note
*Dawnblade makes final stand, surrounded but unbroken:*

*"So. You chose chaos over order. When democracy fails, and it will, remember I offered you stability. You chose mob rule."*

*(She raises her sword)*

*"But I'm still a soldier. I'll die like one."*
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**PCs can:** ::
- **Kill her:** Symbolic victory, no mercy
- **Force surrender:** Take prisoner, use as leverage
- **Let her retreat:** Honorable combat

### **Outcome: Aethoria Victory**

**If the rebels win:** ::

##### Read Aloud:
{{description,note
*Thaldros breaks. Royal army retreats. Kingdom loses the war.*

*Republican flags fly. Democracy survives. Freedom preserved.*

*You're heroes of the revolution. Valen promotes you to generals. The Harmony grants citizenship, honors, gold.*

*But walking through the battlefield afterward, you see: 2,500 dead. Mostly young Republicans: believers, idealists, people who died for a cause.*

*And the kingdom? Fragmenting. Warlords claiming territory. Chaos spreading.*

*You helped create this. You helped chaos win.*

*Was it worth it?*


}}

**Rewards:** ::
- 3,000gp
- Military ranks (Republican Generals)
- Citizenship and honors
- Reputation: +20 with Aethoria
- Reputation: -30 with Thaldros survivors
- **Ending B: AETHORIA VICTORY** (closing epilogue at the Act II ending)

## Path 3: Unbound Apocalypse

**If PCs choose to help Corvus:** ::

## The Heist During Battle

### **The Plan**

**Corvus explains:** ::

##### Read Aloud:
{{description,note
*"While they slaughter each other, we steal what matters. King Aldric IV wears Component #4, the Stone Crown, set in his ceremonial helm. The rebel general carries Component #5, the Storm Eye, which the rebels took from the Aethorian Guardians. They don't know what they carry.*

*You infiltrate both sides during battle chaos. Steal both Components. Bring them to me. I'll perform the ritual.*

*Tomorrow, we remake the world. No more war. No more suffering. Perfection.*

*(His eyes are wild, intense)*

*This is what we've worked for. This is salvation."*
}}
\column
### **Phase 1: STEAL COMPONENT #4 (Thaldros King)**

**Infiltrate Thaldros royal command:** ::

**Challenges:** ::
- Disguise as Thaldros soldiers (Deception DC 16)
- Reach royal pavilion during battle (Stealth DC 17)
- Bypass King's Honor Guard (6 Knights, CR 3)
- Take the Crown from the King's helm (Sleight of Hand DC 20 or combat)

**Encounter:** ::

**King Aldric IV** (CR 15; use his GM Guide stat block, "King Aldric IV Thandris") ::

**If fought:** his Honor Guard is drawn into the battle, so the King fights alone: 13,000 XP, Deadly for four 10th-level characters (11,200 XP). With his six Knights it would be (13,000 + 4,200) x1.5 = 25,800 XP, far past Deadly; steer the party toward theft or deception.

**PCs can:** ::
- **Stealth steal:** Prise the Crown loose during battle chaos
- **Combat:** Fight King and guards
- **Deception:** Trick him into giving it up

### **Phase 2: STEAL COMPONENT #5 (Rebel General)**

**Infiltrate rebel command:** ::

**Challenges:** ::
- Navigate battle (Survival DC 15)
- Reach the rebel command tent (Stealth DC 16)
- Bypass Republican Guards (8 Veterans, CR 3)
- Take the Storm Eye from the general (Sleight of Hand DC 19 or combat)

**Encounter:** ::

**The rebel general** (CR 7; use General Marcus Thorne's stat block in the appendix) ::

**If fought with the guards:** (2,900 + 5,600) x1.5 = 12,750 XP, Deadly for four 10th-level characters (11,200 XP).

**PCs can:** ::
- **Stealth steal:** While General commands troops
- **Combat:** Assassinate General, take Component
- **Persuasion:** Convince him to give it up (nearly impossible)

### **Phase 3: The RITUAL**

**Deliver Components to Corvus:**

##### Read Aloud:
{{description,note
*You return to Corvus with both Components. He now has all five. His hands shake with anticipation.*
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

{{description,note
*"Perfect. PERFECT! Now, the ritual. Reality will bend. The world will change. Humanity will be saved."*

*(He begins arranging Components in circle: intricate pattern, glowing with power)*

*"When I activate this, 30-40% of population will die. Necessary sacrifice. The rest will enter new world order. No free will, but no suffering. Perfect peace. Perfect control."*

*(He looks at you)*

*"Are you with me? Or do you lack the courage to save humanity?"*
}}

### **The Final Choice**

**PCs must decide:** ::

**Option A: LET RITUAL COMPLETE** ::

**Corvus succeeds:** ::

##### Read Aloud:
{{description,note
*Corvus chants. Components pulse with power. Reality TEARS.*

*Across the battlefield, soldiers stop fighting. They CHANGE. Eyes glaze. Expressions flatten. Free will... gone.*
}}
\column
{{description,note
*Cities across the world: Same effect. Thousands upon thousands simply... stop. Then fall. Dead. Necessary casualties.*

*You feel it: pull on your mind. But Components protect you. You're exempt. Wardens of New Order.*

*The old world dies. The new world is born.*
}}

**Outcome: UNBOUND APOCALYPSE** ::

**Consequences:** ::
- 35% of world population dies (instant)
- Remaining 65% lose free will
- Corvus rules as Archon
- You're Wardens (governors of regions)
- Perfect order, zero freedom
- **Ending C: UNBOUND APOCALYPSE** (closing epilogue at the Act II ending)

**Rewards:**
- 2,000gp (symbolic, money is meaningless now)
- Position as Warden
- Power over thousands
- Haunted by what you've done

{{monster,frame,wide
## Corvus Blackwood (Ascended)
*Medium humanoid (human), chaotic neutral*
___
**Armor Class** :: 20 (enhanced by all 5 Components)
**Hit Points** :: 180 (24d8 + 72)
**Speed** :: 30 ft., fly 60 ft. (Components grant flight)
![corvus_ascended](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-corvus-blackwood-enhanced.jpg){width:290px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|18 (+4)|16 (+3)|22 (+6)|16 (+3)|18 (+4)|
___
**Saving Throws** :: Int +11, Wis +8, Cha +9
**Skills** :: Arcana +16, History +16
**Damage Resistances** :: all damage from spells
**Condition Immunities** :: charmed, frightened
**Senses** :: truesight 120 ft., passive Perception 13
**Languages** :: All
**Challenge** :: 13 (10,000 XP)
___
***Component-Enhanced.*** Can cast any spell 7th level or lower without spell slots.

***Reality Anchor.*** Cannot be moved, banished, or teleported against will.

***Legendary Resistance (3/Day).*** Can choose to succeed on failed save.
### Actions
***Multiattack.*** Three *reality beam* attacks.

***Reality Beam.*** *Ranged Spell Attack:* +11 to hit, range 120 ft., one target. *Hit:* 28 (8d6) force damage, and the target must succeed on a DC 19 Wis save or be stunned until end of Corvus's next turn.

***Reshape Reality (Recharge 5-6).*** 60-ft. radius. All creatures make DC 19 Charisma save or take 55 (10d10) psychic damage and be transported to harmless demiplane for 1 minute.

***Component Blast (1/Day).*** Releases stored energy. 120-ft. cone. DC 19 Dex save, 70 (20d6) force damage (half on success). The Components shatter.
### Legendary Actions
Corvus takes 3 legendary actions:

***Teleport.*** Teleports up to 60 feet.

***Cast Spell (Costs 2).*** Casts spell 5th level or lower.

***Reality Warp (Costs 3).*** Changes battlefield terrain dramatically.
}}

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**Option B: STOP THE RITUAL**

**Fight Corvus:**

**Final Boss Fight:**

#### Tactics

- **First Round:** *forcecage* on the strongest PC, position Components
- **Second Round:** Begin ritual (takes 3 rounds total)
- **While Casting:** Uses legendary actions to defend
- **If Interrupted:** Goes all-out offensive
- **Desperate:** Uses Component Blast (destroys Components but might win)

**IF PCs defeat Corvus:** ::

##### Read Aloud:
{{description,note
*Corvus falls. Components shatter. Reality snaps back like a released bowstring.*

*The ritual fails. The world remains unchanged. Free will intact. Suffering continues.*

*(Corvus, dying)*

*"You... you doomed them. Humanity could have been perfect. Now... now they'll suffer forever. You... chose..."*

*(He dies)*

*Outside, the war continues. Nothing changed. Except you stopped an apocalypse. Maybe that's enough.*


}}

**DM Note:** The collapsing ritual, not the blow that fells Corvus, is what breaks the Components; nothing short of *disintegrate* or *wish* harms one otherwise.

**Outcome: PREVENTED APOCALYPSE** ::

**Consequences:** ::
- Corvus dead
- Components destroyed
- Unbound collapses
- War continues (returns to Path 1, 2, 4 or 5)
- World saved from "salvation"
- No payment (killed employer)

**But:** Prevents the Unbound ending. The war's outcome is then decided as in Path 1, 2, 4 or 5. ::

## Path 4: Peace Achieved

**If PCs try to stop the final battle and end the war:** ::

## The Diplomatic Mission

### **The CHALLENGE**

**Ending the war requires:** ::

1. Expose war conspiracy (from Quest 2.4 documents)
2. Convince both sides to stand down
3. Broker peace treaty
4. Survive assassination attempts from warmongers

**This is the HARDEST path.** ::
\column
### **Phase 1: Expose The Conspiracy**

**PCs must reveal truth publicly:** ::

**Options:** ::

**Option A: Public Speech** ::
- Speak to both armies simultaneously
- Show war conspiracy documents
- Persuasion DC 20 (difficult)

**Option B: Command Infiltration** ::
- Give documents to both commanders privately
- Let them see truth
- Persuasion DC 18 per commander

**Option C: Mass Distribution** ::
- Copy documents, spread everywhere
- Public can't ignore truth
- Printing/distribution 1 day + 500gp

### **Phase 2: Negotiation**

**If conspiracy exposed, both sides shocked:** ::

**Meeting of Leaders:** ::

**Attendees:** ::
- Commander Dawnblade (Thaldros)
- Envoy Valen (Aethoria)
- PCs (mediators)
- Witnesses

##### Read Aloud:
{{description,note
*Neutral tent. Two enemies sit across from each other. Documents between them, proof of conspiracy.*

*Dawnblade: "This... this is real? High command manufactured this war?"*

*Valen: "Our councillors too. We've been played. Both of us."*

*(They look at each other, first time seeing shared victimhood)*

*Dawnblade: "So what now? Do we fight knowing it's a lie?"*

*You have a chance. Broker peace.*
}}

### **Negotiation Rounds**

**Four rounds of Persuasion checks:** ::

**Round 1: Ceasefire** ::
- DC 16: Convince both to stop fighting TODAY
- Success: Temporary ceasefire
- Failure: Negotiations collapse, return to war

**Round 2: Terms** ::
- DC 17: Define peace treaty terms
- Success: Border status quo, trade agreement
- Failure: Can't agree on territory

**Round 3: Justice** ::
- DC 18: What happens to conspirators?
- Success: Joint tribunal, public trials
- Failure: Each side protects own criminals

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

**Round 4: Future** ::
- DC 19: Long-term coexistence plan
- Success: Permanent peace treaty, alliance
- Failure: Temporary truce only

**Required: All 4 rounds successful for lasting peace** ::

**If Round 1 fails: war (Path 5). If Round 1 passes but not all four: temporary truce (eventually fails).**

### **Phase 3: Assassination Attempts**

**Warmongers from both sides try to kill you:** ::

**Encounters:** ::

**Attempt 1: Thaldros Hardliners** ::
- 4 Royal Assassins (Assassin stats, CR 8)
- Want war to continue
- Attack during negotiations
- Difficulty: 15,600 XP, Deadly for four 10th-level characters (11,200 XP)

**Attempt 2: Republican Radicals** ::
- 6 Republican Extremists (Veteran stats, CR 3)
- Believe compromise is betrayal
- Attack at treaty signing

**Attempt 3: Unbound Saboteurs** ::
- Corvus's agents (if he's alive)
- War serves his chaos goals
- Bomb attempt (DC 18 Investigation to find, DC 20 Thieves' tools to disarm)

**Must survive all three to complete peace** ::

### **Outcome: Peace Achieved**

**If all negotiations successful AND survived assassinations:** ::

##### Read Aloud:
{{description,note
*Two months later. Treaty of Judgment Border signed. War ends. Ceasefire holds.*

*It's fragile. Hardliners on both sides grumble. Tensions remain. But no one's dying today.*

*You brokered peace. Ended a war. Saved thousands of lives.*

*Statues erected in your honor. Songs sung. "The Peacemakers," they call you.*

*But you know the truth: Peace requires constant maintenance. One wrong move and it shatters. You'll spend Act III defending what you built.*

*Was it worth it? Ask the people who didn't die.*
}}

**Outcome: PEACE ACHIEVED** ::

**Rewards:** ::
- 3,000gp (from grateful citizens' fund)
- Reputation: +30 with common folk
- Reputation: +10 with moderate leaders
- Reputation: -20 with hardliners (both sides)
- Title: "Peacemaker"
- **ACT III Path D: FRAGILE PEACE** (Act III is written for this path)

**This is the "best" ending, but hardest to achieve and maintain.** ::

## Path 5: Total War

**If PCs do nothing or fail to tip balance:** ::

## The Stalemate

**The battle begins. PCs stay neutral or choose no side:** ::

##### Read Aloud:
{{description,note
*Battle begins at dawn. You watch from hillside as armies clash.*

*Thaldros cavalry charges. Rebel pikes hold. Siege weapons fire. Magic flares. Thousands die.*

*By sunset: Stalemate. Neither side wins. Both sides bloodied.*

*This repeats. Day after day. Week after week. Month after month.*

*You're mercenaries. You survive. But the war? It never ends.*
}}

### **Phase 1-3: Endless Battle**

**PCs can fight for either side as freelancers:** ::

**Per battle engagement:** ::
- 1-2 combat encounters
- 500-1,000gp payment
- XP and exhaustion

**But no resolution. No victory. Just grinding attrition.** ::

### **Outcome: Total War**

**If neither side wins:** ::

##### Read Aloud:
{{description,note
*Six months later. War continues. Casualty count: 15,000+ dead. No end in sight.*

*Both sides bleeding resources. Neither willing to surrender. Pride and sunk costs keep it going.*

*Mercenary work is plentiful. Tragic but profitable. You're wealthy but exhausted. And the war? It'll outlive you.*

*This is the worst timeline. No winner. Only losers. And you didn't stop it.*

}}

**Outcome: TOTAL WAR** ::

**Rewards:** ::
- 2,000gp (mercenary payments)
- Reputation: Neutral with both (neither trusts you)
- Title: "The Survivor"
- **Ending E: TOTAL WAR** (closing epilogue at the Act II ending)

**This is the "bad" ending, but it's what happens when heroes don't act.** ::

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

## Act II Ending

**Regardless of outcome:** ::

##### Read Aloud:
{{description,note
*Power Plays are over. You made your choices. The war is decided, one way or another.*

*A year has passed. The consequences of your decisions have reshaped Tirvandor. For better or worse.*

*(Pause for effect)*

*What kind of world did you create?*
}}

**Act III follows Path D (Fragile Peace) only.** If Act II ended on Path A, B, C or E, read that path's closing epilogue (next page) after this box: the campaign ends there.

## Level Up & Transition

**PCs reach Level 11** at end of Quest 2.5 ::

**Tier 3 fully unlocked:** ::
- 6th level spells
- Powerful class features
- Regional influence
- Ready for Act III

## Closing Epilogues: Paths A, B, C and E

This book writes Act III for Path D (Fragile Peace). A table that ended Act II on any other path closes the campaign with that path's epilogue: read it after the Act II Ending box, award level 11, and the story ends there.

### Path A: Thaldros Victory

##### Read Aloud:
{{description,note
*A year has passed since the Judgment Border. Crown banners fly over the frontier; the rebellion is broken, and its survivors have fled to distant lands. You hold lands and titles from the King's hand, and Commander Dawnblade's promotions besides. Some nights you walk that field again in your sleep: three thousand dead, most of them farmers and shopkeepers who believed freedom was worth fighting for. Valen's last words follow you: when the king turns on you, remember you had a choice. So far, he hasn't.*
}}

- If Valen was captured, he was executed; if the party let him flee, he went with the other survivors.
- If the party stayed loyal after learning of the Scapegoat Protocol (Quest 2.3, Option 4), no one ever cancelled it. Whether the Crown moves on it is the DM's call.
\column
### Path B: Aethoria Victory

##### Read Aloud:
{{description,note
*A year has passed since the Judgment Border. Republican flags fly over the frontier; the royal army retreated, and the Crown lost its war. You are generals of the Republic, with citizenship, honors and gold from the Harmony. Beyond the frontier the kingdom is fragmenting, and warlords claim the territory the Crown let fall. Two and a half thousand young Republicans died to win this: believers, idealists, people who died for a cause. Freedom survived. Whether it stays free is no longer in your hands.*
}}

- Unless the party exposed the corrupt councillors in Quest 2.3 (Option 3, Save Democracy), the Harmony leadership's "Phase Two" goes ahead: elections suspended "temporarily", an emergency council of councillors in charge.
- If Dawnblade surrendered, she is the Republic's prisoner; if she retreated, she went with the royal army.

### Path C: Unbound Apocalypse

##### Read Aloud:
{{description,note
*A year has passed since the ritual. More than a third of the world's people died in a single instant; the rest wake, work and sleep without a word of dissent. Corvus rules as Archon. You govern your regions as his Wardens, the only free minds left, shielded by the Components. There is no war now, and no suffering anyone will speak of. Gold means nothing. Your word reaches thousands, and every one of them obeys.*
}}

- There is no Act III on this path: no one is left free to oppose the Archon except the Wardens themselves. The campaign ends here.

### Path E: Total War

##### Read Aloud:
{{description,note
*A year has passed since the Judgment Border, and the war goes on. Fifteen thousand dead and more, and no one counts carefully any longer. Neither the Crown nor the rebels will yield; pride and sunk costs keep both bleeding. Mercenary work is plentiful and the pay is good. You are wealthy, exhausted, and trusted by neither side. They call you the Survivors. The war will outlive you.*
}}

- The campaign ends with the party as freelancers in a war without end. The Unbound's threads stay where Act II left them.
{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

## Act II Complete Summary

### **What PCs Accomplished:**

**Quest 2.1:** Chose faction  
**Quest 2.2:** Proved loyalty  
**Quest 2.3:** Discovered betrayal  
**Quest 2.4:** Heisted Royal Vault  
**Quest 2.5:** Determined war outcome  

### **Total Possible Gold (Act II):**

**Conservative:** 8,000-15,000gp  
**Optimal:** 20,000-40,000gp  
**Maximum (if exploited all sides):** 50,000+ gp

### **Reputation Earned:**

Varies wildly by choices:
- Hero to some, villain to others
- Respected or hunted
- Legend or cautionary tale

### **Act III Setup:**

**Five possible campaign states:**
1. Thaldros Victory (tyranny)
2. Aethoria Victory (democracy)
3. Unbound Apocalypse (new world)
4. Fragile Peace (coexistence)
5. Total War (stalemate)

**Path D leads into Act III as written; Paths A, B, C and E close with their epilogues** ::

## DM Guidance

### **Running the Finale**

**Make it EPIC:** ::
- This is Act II climax
- Armies, magic, politics
- Everything players did matters
- High stakes, high drama

**But keep it personal:** ::
- Focus on PCs' actions
- Don't get lost in armies (abstract large battles)
- Individual choices matter
- Their story, not generals' story

\column

### **The Five Outcomes**

**Present all as equally valid:** ::
- No "correct" ending
- Each has costs and benefits
- PCs choose based on values
- Path D leads into Act III; the other four close with an epilogue

**Track everything:** ::
- Which outcome occurred
- Who lived/died
- What was revealed
- What remains hidden
- This decides whether the campaign goes on to Act III (Path D) or closes with an epilogue

### **Player Agency**

**Ultimate test:** ::
- Can PCs broker peace? (Path 4)
- Or do they choose a side? (Paths 1-2)
- Or enable apocalypse? (Path 3)
- Or do nothing? (Path 5)

**All are valid choices.** ::

**Respect their decision and show consequences honestly.** ::

## Transition to Act III

**One year passes.** ::

**Opening of Act III (Path D):** ::

{{description,note
*"One year since the Breaking Point. The war's outcome has reshaped everything. You live now in the world you created.*

*Living with consequences. Defending, or regretting, your choices.*

*Was it worth it?"*
}}

**[Act III begins: Path D, Fragile Peace. Tables that ended on another path closed with its epilogue above.]**

{{pageNumber,auto}}
{{footnote Act II: Power Plays}}
\page

# Blood & Coin: Act III - Empire of Ashes
:
**DM Note:** Act III follows Path D, the Fragile Peace. Tables whose Act II ended on another path close the campaign with that path's epilogue at the end of Act II. In Act III, "both sides" are the Crown and the frontier territories the Treaty of Judgment Border settled; Aethoria backs the frontier from across the Sundering Sea, and Envoy Valen still speaks for it.

## Quest 3.1: The Peacekeepers

## Blood & Coin Campaign - Act III (Peace Path)

**Level:** 11  ::
**Duration:** 2-3 sessions   ::
**Objective:** Mediate three disputes threatening the peace treaty   ::
**Key NPCs:** Dawnblade, Valen, border officials, extremists   ::
**Rewards:** 2,000gp + reputation as Peacekeepers   ::
**Theme:** "Peace requires constant vigilance" ::

## Act III Opening

**Time:** One year after Act II finale ::

**The State of the World:** ::

You achieved the impossible in Act II. You stopped the war. You exposed the conspiracy, forced both sides to the negotiating table, and brokered the Treaty of Judgment Border.
:
But peace is fragile. Daily.

##### Read Aloud:
{{description,note
*One year has passed since you prevented the war. The Treaty of Judgment Border holds, barely.*

*The frontier territories exist in uneasy peace with the Crown. Trade resumed. Prisoners exchanged. Diplomatic relations established. From the outside, it looks like peace.*

*From the inside? You know better. You're the official Peacekeepers: neutral mediators appointed by both sides. Every week brings new crises. Border disputes. Trade disagreements. Assassination attempts. Diplomatic incidents.*

*You prevent them. One crisis at a time. One day at a time. It's exhausting.*

*But today is worse than usual. Three separate incidents. Same day. All threatening to reignite the war.*

*This is your life now. Welcome to Level 11. Welcome to Act III.*
}}
\column
## The Three Crises

**All three occur simultaneously. PCs must prioritize:** ::

## Crisis 1: The Border Incident

**Location:** Judgment Border Checkpoint ::

**What Happened:** ::

Thaldros guards killed a frontier merchant they claim was smuggling weapons. The frontier says he was unarmed, carrying legal trade goods. Both sides mobilizing troops.

### **Arrival**

##### Read Aloud:
{{description,note
*You arrive at the border checkpoint to find 50 Thaldros soldiers on one side, 40 frontier militia on the other. The dead merchant's body lies in no-man's-land. No one will retrieve it: crossing the line might spark violence.*

*Thaldros Captain: "He was smuggling swords! We have every right to enforce border security!"*

*Frontier Lieutenant: "You murdered an unarmed civilian! This is an act of war!"*

*Weapons drawn. Fingers on triggers. One wrong word and this explodes.*
}}

### **Investigation**

**PCs can investigate the scene:** ::

**Perception DC 16 (examining body from distance):** ::
{{description,note
*The merchant has no visible weapons. His cart contains... textiles? Cloth bolts. No swords visible.*
}}
**Medicine DC 14:** ::
{{description,note
*Crossbow bolt to the back. He was fleeing, not attacking.*
}}

**Investigation DC 17 (examining cart closely):** ::
{{description,note
*Hidden compartment. Empty. But residue suggests swords WERE here recently. Someone removed them.*
}}
**Insight DC 15 (reading soldiers):** ::
{{description,note
*Thaldros captain looks nervous. He's hiding something. The frontier lieutenant is genuinely enraged, believes merchant was innocent.*
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

### **The TRUTH**

**If PCs investigate thoroughly:** ::

**Perception DC 18 (searching area):** ::
{{description,note
*Fresh wagon tracks leading away from checkpoint. Someone else was here. Recently.*
}}
**Survival DC 16 (tracking):** ::
{{description,note
*Tracks lead to nearby woods. You find: abandoned cart with 20 swords. Thaldros military issue.*
}}

**The Truth:** ::
- Merchant was NOT smuggling (the frontier is right)
- BUT Thaldros guards PLANTED the swords (framed him)
- Then killed him when he discovered the frame job
- Third party (unknown) then took the swords away, so the killing would look like plain murder

**Someone wanted this incident to spark war.** ::

### **The RESOLUTION**

**PCs must decide:** ::

**Option 1: Expose Thaldros Frame Job** ::
- Confront Thaldros captain with evidence
- Public admission of murder
- Thaldros embarrassed but truth revealed
- **Persuasion DC 18** to get captain to confess

**If successful:** ::
- Thaldros apologizes formally
- Captain arrested
- The frontier is satisfied
- Peace holds
- **Reward:** Reputation +5 with the frontier, +2 with Thaldros (transparency)

**If failed:** ::
- Thaldros denies everything
- Both sides stay angry
- Tension remains high

**Option 2: Blame Third Party** ::
- Present evidence of unknown wagon
- Suggest someone framed BOTH sides
- Shift anger toward mutual enemy
- **Persuasion DC 16** (easier, shared enemy unites)

**If successful:** ::
- Both sides agree to joint investigation
- Cooperation instead of confrontation
- Peace holds
- But truth remains hidden
- **Reward:** Reputation +3 with both sides
\column
**Option 3: Peaceful Lie** ::
- Claim merchant was innocent, hide evidence
- Demand Thaldros compensate family
- Political solution, not truth
- **Deception DC 18**

**If successful:** ::
- Thaldros pays blood money
- The frontier is satisfied
- Peace holds
- But Thaldros resentful
- **Reward:** Reputation +5 frontier, -2 Thaldros

**Option 4: Escalate** ::
- Refuse to mediate
- Let them fight it out
- **This breaks the peace**
- Fail quest, war resumes (close the campaign with the Total War epilogue, Path E, at the end of Act II)

## Crisis 2: The Trade Dispute

**Location:** Port Myrthen (neutral ground) ::

**What Happened:** ::

A frontier merchant ship was seized at sea by the Thaldros navy for "illegal goods" and brought into neutral Port Myrthen for arbitration. The frontier demands release. Thaldros refuses. Both threaten embargo.

### **The SITUATION**

##### Read Aloud:
{{description,note
*Port Myrthen. The merchant ship "Liberty's Call" sits at anchor, awaiting the port's arbitration, Thaldros marines guarding it. Frontier diplomats argue with Thaldros admirals on the neutral docks. Merchants on both sides watching nervously: if trade stops, everyone loses money.*

*Thaldros Admiral: "The ship carries Unbound propaganda. Books. Pamphlets. Cult materials. We can't allow that poison into our kingdom."*

*Frontier Diplomat: "Freedom of speech! We don't censor! Release the ship or we close ALL trade!"*

*Merchant guilds are panicking. If trade stops, both economies suffer. But neither side will back down.*
}}

### **Investigation**

**Persuasion DC 15 to board the ship:** ::

**What PCs find:** ::
- 200 crates of legitimate trade goods
- 5 crates of books (Unbound philosophy)
- Books are: Critical of monarchy AND democracy
- Call for "new order" (Corvus-style rhetoric)
- NOT illegal on the frontier (free speech)
- VERY illegal in Thaldros (sedition)

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**Investigation DC 16:** ::
{{description,note
*The books were loaded by someone named "Brother Ash": Unbound member. He's listed as passenger, not crew.*
}}
**Insight DC 14:** ::
{{description,note
*This isn't about the books. Thaldros wants excuse to flex power. The frontier wants excuse to resist. Both testing the treaty.*
}}

### **The TRUTH**

**If PCs dig deeper:** ::

**Investigation DC 18 (ship manifest):** ::
{{description,note
*Brother Ash paid 500gp to load books. Ship captain didn't know contents. He's innocent. Books were smuggled aboard.*
}}

**Unbound are testing the peace.** If the two sides fight over books, war resumes. Unbound wins. ::

### **The RESOLUTION**

**Option 1: Confiscate Books, Release Ship** ::
- Compromise: Remove illegal cargo, release ship
- Neither side wins completely
- **Persuasion DC 16** to get both to agree

**If successful:** ::
- Trade continues
- Thaldros gets security
- The frontier maintains trade
- Peace holds
- **Reward:** Reputation +3 both sides

**Option 2: Defend Free Speech** ::
- Argue the ship was seized outside Thaldros waters, where the books are legal
- Force Thaldros to release ship
- **Persuasion DC 18** (harder, challenges Thaldros authority)

**If successful:** ::
- Ship released with books
- The frontier celebrates victory
- Thaldros resentful
- Peace holds but strained
- **Reward:** Reputation +5 frontier, -3 Thaldros

**Option 3: Support Seizure** ::
- Agree books are dangerous
- Ship stays seized
- **Persuasion DC 17** (need to convince the frontier)

**If successful:** ::
- Thaldros keeps ship
- The frontier backs down
- Peace holds but strained
- **Reward:** Reputation +5 Thaldros, -3 frontier

**Option 4: Expose Unbound Plot** ::
- Reveal Brother Ash smuggled books
- Frame as Unbound sabotage
- Unite both sides against shared enemy
- **Investigation DC 17 to find Brother Ash**

**If successful:** ::
- Both sides cooperate
- Hunt Unbound together
- Peace strengthened
- **Reward:** Reputation +5 both sides
- **Bonus:** Lead to Brother Ash (can arrest/question)

## Crisis 3: The Assassination Attempt

**Location:** Diplomatic Summit (neutral ground) ::

**What Happened:** ::

Someone tried to assassinate Envoy Valen during peace summit. The frontier blames Thaldros. Thaldros denies it. Summit collapsing.

### **The SCENE**

##### Read Aloud:
{{description,note
*You arrive at the summit building to chaos. Envoy Valen is alive, barely. Crossbow bolt missed his heart by an inch. He's conscious, bleeding, furious.*

*Valen: "Thaldros tried to kill me! So much for peace!"*

*Commander Dawnblade: "We did NO such thing! This is a frame job!"*

*Security found the assassin's position: rooftop across street. Bolt is Thaldros military issue. Valen's guards want blood. Dawnblade's honor guards are defensive. Violence is imminent unless you stop it.*
}}

### **Investigation**

**Perception DC 15 (examining bolt):** ::
{{description,note
*Thaldros military crossbow bolt. Standard issue. Available to thousands of soldiers.*
}}
**Investigation DC 17 (examining rooftop):** ::
{{description,note
*Sniper position well-chosen. Professional. But... something's off. The angle is wrong. Bolt should have killed Valen easily. This shooter either missed badly or missed on purpose.*
}}

**Medicine DC 16 (examining Valen's wound):** ::
{{description,note
*Bolt trajectory suggests deliberate near-miss. One inch right and Valen dies. This wasn't incompetence: it was precision missing.*
}}
**Investigation DC 18 (rooftop evidence):** ::
{{description,note
*Boot prints. Military boots, large. Also: black fabric thread caught on roof tile. Not Thaldros colors: that's Unbound black.*
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

### **The TRUTH**

**The assassin was Unbound, not Thaldros.** ::

They used Thaldros equipment to frame them. Deliberately missed Valen (wanted to wound, not kill. Dead martyr less useful than angry victim). Goal: Reignite war.

**If PCs find Brother Ash from Crisis 2:** He knows about assassin. Can be interrogated. ::

### **The RESOLUTION**

**Option 1: Blame Thaldros** ::
- Present bolt as evidence
- Demand Thaldros accountability
- **Persuasion DC 16** (Valen wants this)

**If successful:** ::
- Thaldros apologizes (even though innocent)
- Pays reparations
- Peace holds but resentment grows
- **Reward:** Reputation +5 frontier, -5 Thaldros
- **Long-term:** Thaldros eventually discovers truth, furious at injustice

**Option 2: Prove Frame Job** ::
- Present evidence of Unbound involvement
- Show deliberate near-miss
- **Investigation DC 18 to convince both sides**

**If successful:** ::
- Both sides realize they're being manipulated
- Joint task force against Unbound
- Peace strengthened
- **Reward:** Reputation +5 both sides
- **Bonus:** Hunt for Unbound begins (Quest 3.2 setup)

**Option 3: Cover-Up** ::
- Claim assassin died escaping
- No one to blame
- Move past incident
- **Deception DC 19** (very hard, Valen suspicious)

**If successful:** ::
- No blame assigned
- Summit continues
- Peace holds
- But mystery remains
- **Reward:** Reputation +2 both (neither fully satisfied)

**Option 4: Independent Investigation** ::
- Demand time to investigate properly
- Delay judgment
- **Persuasion DC 17** to get both sides to wait
\column
**If successful:** ::
- 1 day to investigate
- Can find more evidence
- Better resolution possible
- But risky (tempers high)

## The Pattern

**If PCs investigate all three crises thoroughly:** ::

**Insight DC 17:** ::
{{description,note
*These aren't coincidences. Same day. All designed to provoke war. Someone's coordinating this.*
}}
**Investigation DC 18 (connecting evidence):** ::
{{description,note
*Brother Ash connected to two incidents. Unbound black fabric at assassination. The hidden cart from border incident had Unbound symbols scratched inside.*
}}

:
**The Revelation:**  The Unbound are sabotaging the peace.
:
Corvus (if alive) or Unbound remnants are deliberately creating incidents to restart war. Why? Chaos serves their goals.

**This sets up Quest 3.2: The Underground** ::

## Aftermath

**End of session:** Adjust the read-aloud to how each crisis ended (victory, compromise or failure). ::

##### Read Aloud:
{{description,note
*You handled three crises in one day. Three potential wars prevented. Three diplomatic victories.*

*But as you return to your quarters, exhausted, you realize: This is your life now. Every day. Every week. The peace doesn't maintain itself. It requires constant, thankless, exhausting work.*

*And someone's actively trying to break it.*

*(A messenger arrives with three more urgent dispatches)*

*"More incidents. Northern border. Western trade route. Southern diplomatic mission. All need Peacekeeper intervention."*

*Welcome to Act III. This is what you earned in Act II. The privilege of defending what you built.*
}}

## Rewards

**Based on resolutions:** ::

**If All Three crises resolved successfully:** ::
- 2,000gp from grateful leaders on both sides
- Reputation: +8 with both (or uneven depending on choices)
- Title confirmed: "Official Peacekeepers"
- Rooms at diplomatic quarter (free lodging)

**If 2 of 3 resolved:** ::
- 1,200gp
- Reputation: +5 average
- Peace holds but strained

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**If only 1 resolved:** ::
- 500gp
- Reputation: +2
- Peace very fragile
- Might not survive Act III

**If none resolved:** ::
- 0gp
- Peace breaks
- War resumes
- Failed Act III (bad ending: close with the Total War epilogue, Path E, at the end of Act II)

## Level Up

**PCs reach Level 12** after this quest. ::

This quest establishes Act III pattern: constant crisis management.

## DM Guidance

### **Running Multiple Crises**

**Don't make PCs solve all simultaneously:** ::
- They prioritize (which matters most?)
- Delegate (can send allies to handle one)
- Accept imperfect solutions

**Time Pressure:** ::
- Each crisis has deadline
- Can't perfectly solve all
- Forces hard choices

### **The Investigation Layer**

**Reward thorough investigation:** ::
- Pattern emerges if they look
- Unbound connection is findable
- Sets up Act III villain

**But don't require it:** ::
- Can resolve crises without seeing pattern
- Just makes Quest 3.2 harder

### **Peace is Hard**

**This quest establishes theme:** ::
- Peace requires constant work
- Both sides need maintenance
- No victory, just daily survival
- This is the "good" ending they earned
- But "good" doesn't mean "easy"
\column
## Transition to Quest 3.2

**After resolving crises:** ::

##### Read Aloud:
{{description,note
*You've bought peace another day. Maybe another week. But the incidents continue. And now you know: The Unbound are behind them.*

*Corvus may be dead (or imprisoned, or in hiding). But his followers remain. Cells on both sides of the border. True believers who think war serves their goals.*

*Quest 3.2: Hunt the Unbound. Root out the saboteurs. Before they succeed in breaking what you built.*
}}

## Quest 3.2: The Underground

## Blood & Coin Campaign - Act III (Peace Path)

**Level:** 12   ::
**Duration:** 3-4 sessions  ::
**Objective:** Hunt down Unbound cells sabotaging the peace   ::
**Key NPCs:** Brother Ash, Elara Corvus, Unbound leadership   ::
**Rewards:** 3,000gp + Unbound artifacts   ::
**Theme:** "Root out the cancer before it spreads" ::

## Quest Setup

**Two weeks after Quest 3.1** ::

##### Read Aloud:
{{description,note
*The incidents haven't stopped. Every week: Another border clash. Another diplomatic incident. Another assassination attempt. All orchestrated. All Unbound.*

*Both sides agree: The Unbound must be eliminated. They've tasked you (the Peacekeepers) with hunting them down.*

*Intelligence suggests three major Unbound cells operating:*

- *Cell Alpha: Thaldros capital (urban terrorists)*
- *Cell Beta: Border region (guerrilla fighters)*  
- *Cell Gamma: Unknown location (leadership)*

*Destroy all three. Before they destroy the peace you built.*
}}

## The Hunt Structure

**Three phases:** ::

1. **Cell Alpha** - Urban Infiltration
2. **Cell Beta** - Border Strike
3. **Cell Gamma** - Final Confrontation

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

## Phase 1: Cell Alpha (Urban Terrorists)

**Location:** Thaldros Capital, Underground Network ::

### **Intelligence Gathering**

**PCs must locate the cell:** ::

**Investigation Options:** ::

**Option 1: Interrogate Brother Ash** (if captured in Quest 3.1) ::
- **Intimidation DC 18** or **Persuasion DC 20**
- He's fanatic, resistant
- Success: Reveals Cell Alpha location

**Option 2: Follow the Money** ::
- Track Unbound financial networks
- **Investigation DC 17** (3 days)
- Success: Find safehouse funding source

**Option 3: Informant Network** ::
- Use street contacts, criminals, beggars
- **Persuasion DC 16** + 200gp bribes
- Success: Rumors lead to cell location

### **The SAFEHOUSE**

**Once located:** ::

##### Read Aloud:
{{description,note
*The safehouse is in the warehouse district: abandoned textile factory. During day: Looks empty. At night: Figures come and go. Coded knocks. Secret meetings.*

*Intel suggests 12-15 Unbound members. Mix of true believers and desperate recruits. Armed. Dangerous. Planning next attack.*

*You can raid now. Or infiltrate first.*
}}

### **Approach Options**

**Option A: FRONTAL RAID** ::

**Assault the safehouse directly:** ::

**Encounter:** ::

**12 Unbound Cultists** (Unbound Cultists, Appendix C, CR 1/8)   ::
**2 Unbound Fanatics** (Unbound Fanatics, Appendix C, CR 2)   ::
**1 Cell Leader** (Priest stats, CR 2) ::

**Tactics:** ::
- Cultists fight desperately (zealots)
- Fanatics use AOE spells
- Leader tries to destroy evidence if losing
- Some surrender if leader killed

**If PCs win:** ::
- Cell eliminated
- Documents recovered (intelligence)
- 3-5 prisoners for interrogation
- Loud, attracts guards (must explain)

**Option B: INFILTRATION** ::

**Go undercover as recruits:** ::

**Requirements:** ::
- Deception DC 17 (pretend to be disillusioned)
- Performance DC 16 (act like true believers)
- Must pass initiation test

**Initiation Test:** ::
{{description,note
*"Prove your loyalty. Kill this prisoner." (They have someone tied up, actually a homeless person they kidnapped, not a cultist)*
}}

**PCs must:** ::
- Actually kill (evil, but maintains cover)
- Fake kill (Sleight of Hand DC 18)
- Refuse (blow cover, immediate combat)

**If maintain cover:** ::
- Learn Cell Alpha's next target
- Find Cell Beta location
- Can sabotage from inside OR
- Call in guards to arrest everyone

**Option C: TURN INFORMANT** ::

**Flip a member:** ::

**Find vulnerable cultist:** ::
- **Insight DC 15** to identify doubter
- **Persuasion DC 17** to flip them

**If successful:** ::
- Informant provides intel
- Gives layout, member count
- Reveals next attack plan
- Can help from inside during raid

### **The Intelligence**

**Documents recovered from safehouse:** ::

**Investigation DC 14:**
{{description,note
*Letters between cells. Cell Beta located at "the old Thornwood camp" (where Red Wolf operated, Quest 1.3 callback!). Cell Gamma location still unknown but references "The Prophet's Sanctum."*
}}
**Investigation DC 16:**
{{description,note
*Next planned attack: Assassinate both Dawnblade AND Valen simultaneously at next diplomatic summit (3 days away). Two-pronged attack to decapitate moderate leadership.*
}}
**Investigation DC 18:**
{{description,note
*Financial records. Unbound cells being funded by... someone external. Wealthy patron. Identity unclear. Code name: "The Architect."*
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

### **The CHOICE**

**PCs learn of assassination plot:** ::

**Option 1: Warn Both Leaders** ::
- Prevent assassination
- Diplomatic summit canceled/secured
- Peace maintained
- BUT lose chance to capture assassins

**Option 2: Set Trap** ::
- Let summit proceed
- Position ambush
- Capture assassins (gain more intel)
- RISKY: if trap fails, leaders die

**Option 3: Only Warn One** ::
- Choose to save Dawnblade OR Valen
- Other leader dies
- Major political upheaval
- Shifts power balance

---

## Phase 2: Cell Beta (Border Guerrillas)

**Location:** Red Wolf's old camp, Thornwood Forest (Quest 1.3 callback) ::

### **The Journey**

**Three-day travel to border region:** ::

**Random Encounter (optional):** ::

**Unbound Scout Party:** ::
- 6 **Unbound Scouts** (Unbound Scouts, Appendix C, CR 1/2)
- Scouting for Cell Beta
- Can be captured for intel OR killed

### **The Old Thornwood Camp**

##### Read Aloud:
{{description,note
*You return to Thornwood Forest, where you hunted Red Wolf in Act I. The clearing where Red Wolf's people camped is still there. But now: Unbound banners. Fortifications. Armed patrols.*

*Cell Beta has transformed Red Wolf's base into guerrilla headquarters. Poetic. The freedom fighter's sanctuary now houses terrorists.*

*Intel suggests 20-30 members. Mix of fighters and cultists. Led by someone called "The Reaper."*
}}

### **Reconnaissance**

**Survey the camp:** ::

**Stealth DC 16 (group check):** ::

**What PCs see:** ::
- 25 Unbound members
- Fortified position (earthworks, stakes)
- Armory (stolen weapons)
- Central tent (leader's quarters)
- Prisoners (3 captured border guards)

{{monster,frame,wide
## Elise Thornwood (The Reaper)
*Medium humanoid (human), chaotic evil (was neutral good)*
___
**Armor Class** :: 17 (studded leather)
**Hit Points** :: 135 (18d8 + 54)
**Speed** :: 40 ft.
![Elise Thornwood](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/bc-elise-thornwood-reaper.jpg){width:200px,mix-blend-mode:multiply}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|20 (+5)|16 (+3)|14 (+2)|15 (+2)|12 (+1)|
___
**Saving Throws** :: Dex +9, Wis +6
**Skills** :: Acrobatics +9, Insight +6, Perception +10, Stealth +13, Survival +6
**Senses** :: Passive Perception 20
**Languages** :: Common, Thieves' Cant
**Challenge** :: 9 (5,000 XP)
___
***Assassinate.*** Advantage on attacks vs creatures that haven't acted yet. Hits are auto-crits.

***Evasion.*** No damage on successful Dex save, half on failure.

***Sneak Attack (5d6).*** Once per turn when has advantage.

***Action Surge (Recharges after Short Rest).*** Extra action on turn.
### Actions
***Multiattack.*** Three attacks with scimitar or longbow.

***Scimitar +2.*** *Melee Weapon Attack:* +11 to hit, reach 5 ft., one target. *Hit:* 10 (1d6 + 7) slashing damage + 17 (5d6) sneak attack if conditions met.

***Longbow +1.*** *Ranged Weapon Attack:* +10 to hit, range 150/600 ft., one target. *Hit:* 10 (1d8 + 6) piercing damage + 17 (5d6) sneak attack if conditions met.

***Shadow Step (Recharge 5-6).*** Bonus action, teleport up to 60 feet to unoccupied space in dim light/darkness.
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**Perception DC 17:**
{{description,note
*The Reaper is a woman. Mid-40s. One-eyed. Scarred. Her fighters call her by name as she passes: Elise Thornwood. Red Wolf's SISTER.*
}}

**Background:** ::
- Red Wolf's younger sister
- If PCs killed Red Wolf: Seeks revenge
- If PCs helped Red Wolf: Red Wolf lives in exile; Elise thinks the party bought her sister's silence
- Joined Unbound after losing everything
- Radicalized by grief and rage
- Now leads Cell Beta

#### Personality & Motivation

**Motivation:** ::
- Revenge (if you killed Red Wolf)
- Or nihilism (if you helped: her sister lives, exiled and silent)
- Believes peace is lie
- War is natural state
- Unbound offers purpose

**What She Wants:** ::
- Destroy the peace
- Punish you specifically (if past conflict)
- Die fighting (death wish)

**Weakness:** ::
- Mention Red Wolf (disadvantage on Wisdom saves for 1 round)
- Show mercy (confuses her)

### **Approach Options**

**Option A: NEGOTIATION** ::

**If PCs helped Red Wolf in Quest 1.3:** ::

**Persuasion DC 20** to reach her: ::

**Arguments:** ::
- "Your sister wanted peace, not more war"
- "The Unbound are using you"
- "Your sister wanted justice, not chaos"

**If successful:** ::
- Elise stands down
- Cell Beta surrenders
- Prisoners released
- Major intelligence gained
- **Best outcome**

**If failed:** ::
- "My sister bled for NOTHING. Peace is a lie. Now you die too."
- Combat initiated
\column
**If PCs killed Red Wolf:** ::

**Persuasion DC 25** (nearly impossible): ::

**She wants revenge. Words won't work unless:** ::
- Offer yourself for trial (justice for Red Wolf)
- Prove consortium was punished (justice served)
- Resurrect Red Wolf (only through a hired high priest: *resurrection*, 1,000 gp diamond)

**Option B: ASSAULT** ::

**Full military assault:** ::

**Encounter:** ::

**Elise "The Reaper" Thornwood** (CR 9)   ::
**20 Unbound Fighters** (Bandit stats, CR 1/8)   ::
**4 Unbound Veterans** (Veteran stats, CR 3) ::

**Wave Combat:** ::
- Wave 1: 10 fighters rush PCs
- Wave 2: 4 veterans + 10 fighters coordinated
- Wave 3: Elise + remaining forces

**Tactics:** ::
- Elise snipes from cover (guerrilla warfare)
- Uses Shadow Step to reposition
- Targets weakest PC with Assassinate
- If reduced to 30 HP, tries to flee (can be pursued)

**If PCs win:** ::
- Cell Beta destroyed
- Prisoners rescued
- Camp intelligence recovered
- Elise captured or killed

**Option C: RESCUE PRISONERS FIRST** ::

**Stealth mission:** ::

**Goals:** ::
- Sneak in (Stealth DC 17)
- Free 3 prisoners
- Escape without alerting camp
- Return with forces to assault

**If successful:** ::
- Prisoners provide intel
- Map of camp
- Elise's patrol schedule
- Advantage on assault

### **The INTELLIGENCE**

**Documents from Cell Beta:** ::

**Investigation DC 15:**
{{description,note
*Supply manifests. Cell Gamma sending funds and weapons. Location mentioned: the Vault of Whispers (Quest 2.2-U callback!). The vault you infiltrated, if your party ran 2.2-U. They've taken it as headquarters.*
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**Investigation DC 17:**
{{description,note
*Communications with "The Prophet." Not Corvus. New leader. Code name or title. References "completing the Master's work."*
}}
**Investigation DC 19:**
{{description,note
*Detailed plans for "Operation Collapse": Simultaneous attacks on 10 diplomatic sites on both sides of the border. Timed to coincide with "The Awakening" (unclear what that means). Date: 2 weeks from now.*
}}

## Phase 3: Cell Gamma (Leadership)

**Location:** The Vault of Whispers, Contested Lands ::

### **The DESCENT**

**Return to the Vault of Whispers:** ::

##### Read Aloud:
{{description,note
*You return to the Vault of Whispers: the vault where you found Component #2 in Act II. The Scar. The black stone. The perfect circle of the entrance.*

*But now: Unbound presence. Torches light the approach. Cultists patrol. Magic wards erected. They've fortified the vault as headquarters.*

*And deeper down, in the sanctum where you fought the Guardian: The Prophet awaits.*
}}

**DM:** If your party didn't run Quest 2.2-U, they haven't been here: a scout describes the vault, and they arrive rather than return. ::

### **Infiltration Options**

**Option A: Stealth Approach** ::
- Sneak past patrols (Stealth DC 18, 3 checks)
- Reach vault undetected
- Face leadership only

**Option B: Open Assault** ::
- Fight through cultists
- 30 **Unbound Cultists** (waves of 10)
- 6 **Unbound Priests** (CR 2)
- Exhausting but direct

**Option C: Parley** ::
- Request meeting with Prophet
- Deception DC 17 (claim to defect)
- Get face-to-face audience
- Can attack during meeting or actually talk

\column

### **The PROPHET**

**In the vault sanctum:** ::

##### Read Aloud:
{{description,note
*The vault has been transformed. Eldritch symbols painted everywhere. Altar erected where Component pedestal stood. Dozens of cultists chanting.*

*At the center: A figure in black robes. They turn as you enter. The hood falls back.*

*(Reveal depends on who survived Act II)*

*It's [ELARA CORVUS if she survived] OR [NEW PROPHET if Elara died]*
}}

**If Elara survived Act II and PCs killed/stopped Corvus:** ::

She took up her father's mantle. Believes in his vision. Completed Component training. Blames PCs for his death.

**DM Note:** Her turn is grief at her father's death, nudged by the Component shard she carries; in Act II she wanted him stopped, not dead. If the party never met her (she appears only on the Unbound path of Quest 2.3), she is a stranger and her monologue tells them who she is. If Corvus is still alive and free at your table, he stays in hiding and the Prophet acts in his name; she blames the party for his ruin, not his death. If Elara died, the new Prophet uses the same stat block.

### **The CONFRONTATION**

**Elara's Monologue:** ::

##### Read Aloud:
{{description,note
*"You. You killed my father. You stopped his vision. You condemned humanity to continue suffering.*

*(She gestures around)*

*"But his work continues. I've gathered the faithful. Recovered Component fragments. And in two weeks: We'll complete what he started.*

*"Operation Collapse. Simultaneous attacks worldwide. Not to kill, no. To create chaos. And in chaos, people BEG for order. They'll accept restructuring. They'll BEG for it.*

*"My father tried to force salvation. I'll make them want it. Make them choose it.*

*(She raises hand, Component glowing)*

*"You can join us. Or die opposing us. Choose."*
}}

### **The Final Choice**

**PCs can:** ::

**Option 1: FIGHT** ::

**Boss Fight:** ::

**The Prophet (Elara)** (CR 12)   ::
**6 Unbound High Priests** (Priest stats, CR 2)   ::
**20 Unbound Cultists** (CR 1/8, reinforcements) ::

**Difficulty:** Hard for four 12th-level characters at the start (Elara and six priests: 16,650 adjusted XP; Deadly is 18,000), Deadly once the cultists arrive. ::

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**Phases:** ::
- Phase 1: Elara + 6 priests
- Phase 2 (at 75 HP): Cultists arrive, Elara uses Component Pulse
- Phase 3 (at 30 HP): Elara goes all-out, attempts plane shift to escape

**Tactics:** ::
- Priests buff Elara, debuff PCs
- Elara uses terrain control
- Focuses fire on one PC at a time
- If clearly losing, tries to escape

**If PCs win:** ::
- Cell Gamma destroyed
- Elara captured/killed
- Component fragment recovered
- Operation Collapse documents found

{{monster,frame,wide
## The Prophet (Elara Corvus - Ascended)
*Medium humanoid (human), chaotic neutral*
___
**Armor Class** :: 16 (*mage armor*; 13 without)
**Hit Points** :: 157 (21d8 + 63)
**Speed** :: 30 ft., fly 30 ft. (Components)![Prophet Elara](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-prophet-elara-ascended.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|16 (+3)|16 (+3)|20 (+5)|16 (+3)|18 (+4)|
___
**Saving Throws** :: Int +9, Wis +7, Cha +8
**Skills** :: Arcana +13, History +13, Insight +7, Persuasion +8
**Damage Resistances** :: psychic
**Senses** :: truesight 60 ft., passive Perception 13
**Languages** :: All
**Challenge** :: 12 (8,400 XP)
___
***Component Fragment.*** Possesses piece of Component #4 (not full power but significant).

***Reality Sense.*** Detects magical deception within 120 ft.

***Legendary Resistance (2/Day).*** Choose to succeed on failed save.
____
### Actions
***Multiattack.*** Three reality beam attacks OR cast spell + beam.

***Reality Beam.*** *Ranged Spell Attack:* +9 to hit, range 120 ft., one target. *Hit:* 22 (5d8) force damage. Target makes DC 17 Wis save or stunned until end of Elara's next turn.

***Reshape Minor Reality (Recharge 5-6).*** 30-ft. cube. Terrain transforms as she wishes. Can create walls, pits, difficult terrain. Lasts 1 minute.

***Component Pulse (1/Day).*** 60-ft. radius. All creatures make DC 17 Con save or take 8d8 psychic damage and be paralyzed for 1 minute. Save ends paralysis at end of each turn.
### Spellcasting
**Spellcasting Ability:** Intelligence (spell save DC 17, +9 to hit)

**At will:** *detect magic, mage hand, prestidigitation, shocking grasp*

**3/day each:** *counterspell, dispel magic, fireball, fly, greater invisibility*

**1/day each:** *chain lightning, disintegrate, forcecage, plane shift*
### Legendary Actions
Elara can take 2 legendary actions, choosing from the options below. Only one legendary action can be used at a time, and only at the end of another creature's turn. She regains spent legendary actions at the start of her turn.

***Teleport.*** Teleports up to 60 feet.

***Cast Cantrip.*** Casts cantrip.

***Reality Warp (Costs 2).*** Uses Reshape Minor Reality if available.
}}


**Option 2: REDEEM** ::

**If PCs stopped Corvus but showed mercy before:** ::

**Persuasion DC 22** to reach Elara: ::

**Arguments:** ::
- "Your father was wrong, but he loved you"
- "This isn't salvation, it's tyranny"
- "Honor his memory by being better than him"
- "You can still choose differently"

**If successful (very hard):** ::
- Elara breaks down
- Admits she's scared, lost, angry
- Doesn't know if father was right
- Agrees to disband Unbound
- **Best ending**

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**If failed:** ::
- "You don't understand. You never will. My father understood EVERYTHING."
- Combat initiated

**Option 3: JOIN HER** ::

**Accept Elara's offer:** ::

**This is evil.** ::

PCs become Unbound leadership. Help execute Operation Collapse. Enable tyranny. Bad ending.

**Don't offer this lightly.** ::

## Operation Collapse

**If Elara defeated/stopped:** ::

**Documents reveal full plan:** ::

**Investigation DC 14:** ::
{{description,note
*10 coordinated attacks:*

- *Thaldros Royal Palace*
- *Frontier council hall*  
- *5 major trade hubs*
- *3 military installations*

*Timed for same hour. Maximum chaos. Goal: Make people desperate for "strong leader" to restore order.*
}}

**All attacks prevented** if Cell Gamma destroyed. ::

**If Cell Gamma escapes:** Attacks proceed: run them as 3.1-style crises before Quest 3.3 ::

## Aftermath

**If all three cells destroyed:** ::

##### Read Aloud:
{{description,note
*The Unbound are broken. Cells Alpha, Beta, and Gamma eliminated. Leadership killed or captured. Remaining members scatter, leaderless.*

*Both sides celebrate. Joint victory. Cooperation against shared enemy. The peace is stronger than ever, not perfect, but real.*

*You did it. You saved the peace. Again.*

*(But you're exhausted. How much longer can you keep this up?)*
}}


## Rewards

**Based on cells destroyed:** ::

**All 3 cells:** 3,000gp + honors from both sides   ::
**2 cells:** 2,000gp + moderate thanks   ::
**1 cell:** 800gp + concern about remaining threats   ::

**Plus:** ::
- Component Fragment (if recovered from Elara)
- Unbound artifacts (various minor magic items)
- Reputation: +10 with both sides
- Reputation: -30 with remaining Unbound (hunted)
\column
## Level Up

**PCs reach Level 13** after Quest 3.2. ::

**New capabilities:** ::
- 7th level spells
- Powerful class features
- Tier 3 fully realized

## Transition to QUEST 3.3

**One month later:** ::

##### Read Aloud:
{{description,note
*Peace holds. One month without major incidents. Trade flows. Diplomacy continues. People dare to hope.*

*Then you're summoned to an emergency session. Both Dawnblade and Valen are present, their faces grim.*

*"We have a problem. A threat bigger than the Unbound. Something that could destroy both sides.*

*"It's not about us anymore. It's about survival."*
}}

## Quest 3.3: The Alliance

## Blood & Coin Campaign - Act III (Peace Path)

**Level:** 13   ::
**Duration:** 3-4 sessions   ::
**Objective:** Unite the Crown and the frontier against external threat   ::
**Key NPCs:** Dawnblade, Valen, external enemy, your allies   ::
**Rewards:** 4,000gp + legendary cooperation   ::
**Theme:** "Old enemies, new allies" ::

## Quest Setup

**One month after Quest 3.2** ::

##### Read Aloud:
{{description,note
*Emergency session. Neutral diplomatic hall. You're summoned urgently.*

*Commander Dawnblade and Envoy Valen sit at same table, first time they've cooperated willingly since the treaty. Both look shaken.*

*Dawnblade speaks first: "We have reports. Northern border. Unknown force. Not Thaldros. Not the frontier. Not Unbound."*

*Valen continues: "Three villages destroyed. Completely. No survivors. No demands. No explanation. Just... annihilation."*

*(They slide reconnaissance reports across table)*

*"Whatever this is, it's coming south. Toward both our peoples. We estimate... two weeks until it reaches our borders.*

*"For the first time, the Crown and the frontier must fight together. Or die separately."*
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

## The External Threat

**What's attacking:** ::

### **The DREADHOST**

**Origin:** Northern Wastes beyond known borders ::

**Composition:** ::
- **Undead Legion** (10,000+ reanimated soldiers)
- **Necromancer Lords** (6 powerful casters)
- **The Dread King** (CR 18 necromancer lich)
- **Purpose:** Conquest and conversion (turn living into undead)

**Background:** ::

Over a thousand years ago, during the chaos following the Worldrend, an ambitious king in the far north tried to achieve immortality using forbidden necromancy. He succeeded: becoming a lich. His kingdom fell, all citizens converted to undead servants. For centuries, he's been isolated in the frozen wastes, building his forces.

Now: Moving south. Need fresh corpses. Plan to convert both sides.

**This is existential threat requiring unity.** ::

## The Intelligence

**Reconnaissance reports:**

##### Read Aloud (From Reports):
{{description,note
*"Village of Northholm: Population 200. Found every citizen dead, reanimated within hours. Witnesses from nearby, before they fled, describe: 'Dead army. Thousands. Led by corpse-wizards in black robes. And at the rear... something ancient. Wearing crown of bone. The Dread King.'*

*"Villages of Frostmere and Ironwood: Same fate. Total conversion. Undead population now estimated 10,600 and growing with each conquest.*

*"Rate of advance: 30 miles per week. ETA to our borders: 14 days. ETA to capitals: 30-40 days."*
}}

**Route:** The Dreadhost comes down the western frontier, around the Ironspine, so it reaches the frontier and the Judgment Border first. ::

**Military assessment:**
{{description,note
*"Thaldros military: 8,000 soldiers. Frontier forces (with their Aethorian advisors): 6,000. Combined: 14,000.*

*"Enemy forces: 10,600 undead (growing daily). Plus necromantic magic. Plus lich leadership.*

*"Assessment: We're outnumbered. And our dead become their reinforcements. Without cooperation, we lose. Even with cooperation... uncertain."*
}}
\column
## Phase 1: Forge The Alliance

**PCs must unite the two sides:** ::

### **The Political Challenge**

**Problem:** Both sides technically cooperating, but: ::
- Commanders don't trust each other
- Soldiers refuse to fight alongside "enemy"
- Logistics nightmare (different supply chains)
- Cultural differences (monarchy vs democracy)
- Old hatreds die hard

**PCs' Role:** Make it actually work ::

### **Challenge 1: Unified Command**

**Who commands combined army?** ::

**The Debate:** ::

**Thaldros Position (Dawnblade):**
{{description,note
*"Unified command requires clear hierarchy. Thaldros has more experienced generals, better logistics, established chain of command. I should lead."*
}}
**Frontier Position (Valen):**
{{description,note
*"Democracy means equal partnership. Joint command or no deal. We won't submit to monarchy's authority just because there's a crisis."*
}}

**Both have valid points. Both refuse to budge.** ::

**PCs must mediate:** ::

**Option 1: Support Thaldros Command** ::
- **Persuasion DC 18** to convince the frontier
- Argument: "Experience matters. Now's not time for democracy."
- If successful: Unified command under Dawnblade
- Consequence: The frontier is resentful but complies

**Option 2: Support Joint Command** ::
- **Persuasion DC 16** (easier, fair compromise)
- Argument: "Both contribute equally, both command equally."
- If successful: War council system
- Consequence: Slower decisions but better morale

**Option 3: Suggest Third-Party Command** ::
- **Persuasion DC 20** (bold)
- Argument: "Neither side leads. We, the Peacekeepers, command."
- If successful: PCs become Supreme Commanders
- Consequence: Ultimate responsibility falls on you

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**Option 4: Split Forces** ::
- Let each side fight independently
- Coordinate loosely
- Easier politically
- **Terrible strategically** (lich will defeat them separately)

### **Challenge 2: Troop Integration**

**How to make enemies fight together?** ::

**The Problem:** ::

##### Read Aloud:
{{description,note
*The war camp is divided. Thaldros soldiers on west side. Frontier militia on east. They avoid each other. Refuse to share supplies. Three fights broke out yesterday over who gets better tents.*

*Officers report: Morale low. Soldiers don't want to die for "the enemy." Some considering desertion.*
}}

**PCs must build unity:** ::

**Option 1: Joint Training Exercise** ::
- Force soldiers to drill together
- **Performance DC 16** (lead by example)
- Success: Grudging respect forms
- Time: 3 days

**Option 2: Shared Threat Reminder** ::
- Show them what they're fighting (bring undead prisoner OR testimonies from survivors)
- **Persuasion DC 15**
- Success: Fear overrides hatred
- Time: 1 day

**Option 3: Cultural Exchange** ::
- Organize joint meals, songs, storytelling
- **Persuasion DC 17**
- Success: Humanize each other
- Time: 5 days

**Option 4: Nothing** ::
- Let them stay divided
- They'll cooperate under fire (maybe)
- Risk: They might not

### **Challenge 3: Resource Allocation**

**Who gets limited resources?** ::

**The Scarcity:** ::
- Only 500 healing potions (need 1,000+)
- Only 100 magic weapons (undead resistant to normal)
- Only 50 clerics (Turn Undead is critical)

**Both sides want priority. PCs decide:** ::

**Option 1: Equal Split** ::
- Fair but insufficient for both
- Neither side satisfied but can't complain
- **Persuasion DC 14**

**Option 2: Merit-Based** ::
- Best units get priority
- Actually strategic
- Angers weaker units
- **Persuasion DC 17**

**Option 3: Front-Line Priority** ::
- Those facing worst danger get resources
- Makes sense tactically
- Morale boost for those chosen
- **Persuasion DC 15**

## Phase 2: The First Battle

**Two weeks later. The Dreadhost arrives.** ::

### **The BATTLEFIELD**

**Location:** The Judgment Border (where war almost happened) ::

**Irony:** The place where you prevented war... now hosts battle to save both sides. ::

##### Read Aloud:
{{description,note
*Dawn. The Judgment Border. Your combined army: 14,000 living soldiers. Arrayed in defensive formation. Trenches. Stakes. Prepared positions.*

*Then you see them. Cresting the northern hills. The Dreadhost.*

*Row after row of undead. Thousands. Silent except for bone-rattle and armor-clank. No battle cries. No fear. No hesitation.*

*At the rear: Six figures in black robes radiating necrotic energy. The Necromancer Lords.*

*And beyond them: A palanquin carried by zombie ogres. On it sits: The Dread King. Ancient. Skeletal. Crown of bone. Lich.*

*This is it. The battle for survival.*
}}

### **The Battle Structure**

**This is large-scale battle. Don't run every soldier.** ::

**Abstract using three phases:** ::

**Battle Phase 1: The First Wave** ::

**Dreadhost sends forward 2,000 zombies:** ::

**PCs' Role:** Hold the center line ::

**Encounter:** ::

**40 Zombies** (CR 1/4, abstracted, PCs fight 40, represent larger battle)   ::
**4 Wights** (CR 3, squad leaders)   ::
**1 Wight Captain** (Wight stats, CR 3, wave commander) ::

**Tactics:** ::
- Zombies mindlessly charge
- Wights command them
- Wight captain hangs back, eliminates strong defenders

**Allied Forces:** Handle rest of wave (abstracted) ::

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**If PCs hold line:** First wave repelled, 200 allied casualties   ::
**If PCs fail:** Line breaks, 500 casualties, bad morale ::

**Battle Phase 2: Necromantic Assault** ::

**Necromancer Lords begin raising fallen:** ::

**The Horror:** ::

##### Read Aloud:
{{description,note
*Your dead begin rising. Allied soldiers, killed minutes ago, stand up. Eyes vacant. They attack their former comrades.*

*Morale plummets. Soldiers panic: "We're losing even when we win! Every death makes them stronger!"*

*Someone needs to stop the necromancers.*
}}

**PCs' Role:** Counter-battery mission ::

**Options:** ::

**Option A: Direct Assault** ::
- Charge necromancer lines
- Fight through undead to reach casters
- Very dangerous
- 2 encounters (undead screen + necromancers)

**Option B: Aerial Approach** ::
- Fly over battle (if PCs have flight)
- Bypass undead
- Surprise necromancers
- 1 encounter (necromancers only)

**Option C: Clerical Strike** ::
- Lead 50 clerics in Turn Undead wave
- Clear path to necromancers
- Religion DC 16 to coordinate
- Success: Path cleared, 1 encounter (necromancers)

**Encounter:** ::

**2 Necromancer Lords** (CR 12 each: the two raising this flank; the other four hold the rear) ::

**Use Lich stats but weaker:** ::

**AC:** 17 | **HP:** 150 each | **Speed:** 30 ft. ::

**Spellcasting (DC 17, +9 to hit):** ::

**At will:** *ray of frost, chill touch*   ::
**3/day:** *animate dead, blight, dimension door*   ::
**2/day:** *circle of death, cloudkill*   ::
**1/day:** *finger of death, power word pain* ::

**Legendary Actions (2 per lord):** ::
- Cast cantrip
- Animate dead (raises 1d4 zombies nearby)
- Necrotic Burst (20-ft radius, 3d8 necrotic, DC 17 Con save half)

**If both killed:** Allied dead stop rising. Major morale boost. ::


**Battle Phase 3: The Dread King Attacks**

**Lich enters battle personally:**

##### Read Aloud:
{{description,note
*The palanquin lowers. The Dread King stands there, ancient robes blowing in the raging winds of battle. A bone crown adorns his head, his eyes glowing with centuries of hatred.*

*He raises a skeletal hand. Speaks one word in a dead language.*

*TERROR.*

*Panic tears across the battlefield. Your combined army is routing.*

*Only you, heroes of legend, resist. You and maybe a dozen other veterans.*

*The Dread King points at you, recognizing a threat and advances in your direction.*
}}

**DM:** Every soldier on the battlefield makes a DC 18 Wisdom save or flees in panic. ::

**Boss Fight Preview:** ::

**Don't fight him yet.** Not here: on the open field his army and the Necromancer Lords stand with him, and the PCs will lose. (The decapitation strike later lets them face him with up to four allies and the Lords cut off.) ::

**Instead:** ::

**PCs must:** ::
- Rally troops (Persuasion/Performance DC 18)
- Hold the line (survive 3 rounds against Dread King's attacks)
- Buy time for commanders to organize retreat

**The Dread King attacks from range:** ::
- **Finger of Death** (7d8 + 30 necrotic, DC 20 Con save half)
- **Animate Army** (all fallen soldiers rise as zombies)

**PCs must survive 3 rounds. Then:** ::

**Dawnblade + Valen arrive with elite guards:** ::

{{description,note
*"FALL BACK! Organized retreat! We can't win here!"*
}}

**Allied army retreats. Loses 2,000 soldiers but survives.** ::

**Dread King doesn't pursue. He's patient. Converts fallen to undead. Now has about 12,000 troops.** ::

## Phase 3: The Counter-Strategy

**War council, that night:** ::

### **The Strategic Situation**

**Grim facts:** ::
- Lost first battle
- Enemy stronger (gained 2,000 undead)
- Morale shattered
- Can't win conventional war

**Dawnblade:** "We need a new strategy."   ::
**Valen:** "Agreed. But what?" ::

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**PCs can suggest strategies:** ::

**Strategy A: Decapitation Strike** ::
- Kill the Dread King, horde collapses
- High-risk, high-reward
- Requires small team (PCs) infiltrating enemy
- A slim chance of success vs guaranteed slow loss

**Strategy B: Scorched Earth** ::
- Retreat, burn everything, deny corpses
- Slow enemy advance
- Buys time but costs civilian lives
- Eventually run out of land

**Strategy C: Divine Intervention** ::
- Seek help from temples, gods, powerful beings
- Time-consuming (1 week to gather)
- Uncertain (will gods help?)
- But potentially game-changing

**Strategy D: Alliance with Third Party** ::
- Seek help from: Dwarven kingdoms? Elven forests? Others?
- Diplomatic mission
- Takes time
- Might work

**Strategy E: Magical Solution** ::
- Research anti-undead weapon/spell
- Scholars, wizards, libraries
- Takes 1 week
- Might find something

**DM Guidance:** Strategy A (Decapitation) is meant to be chosen. It leads to climax. ::

## Chosen Strategy: Decapitation Strike

**If PCs choose to kill the Dread King:** ::

### **The Plan**

**Dawnblade:** "Small team. Infiltrate enemy camp. Kill the lich. Without him, the horde loses cohesion." ::

**Valen:** "It's a suicide mission." ::

**PCs:** "We'll do it." ::

**Preparation:** ::

**PCs can recruit up to 4 NPC allies from:** ::
- Dawnblade herself (if she trusts them)
- Valen himself (if he's brave enough)
- Iron Guild mercenaries (Varak if alive)
- Black Chains fighters (Kael if alive)
- Marcus Blackwood (if alive from Quest 1.5)
- Red Wolf (if alive from Quest 1.3)
- Any other major ally from previous quests

**Each ally provides unique benefit:** ::
- Dawnblade: Tank, paladin support
- Valen: Control magic, inspiration
- Varak: Tanking, dwarf resilience
- Kael: DPS, ruthless tactics
- Marcus: Intelligence, tactical advice
- Red Wolf: Stealth, guerrilla tactics

### **The Infiltration**

**Night. Behind enemy lines:** ::

**Three obstacles:** ::

**Obstacle 1: Undead Patrols** ::
- **Stealth DC 17** (group check) to avoid 100+ zombies
- Failure: Combat with 20 zombies + 2 wights
- Success: Bypass undetected

**Obstacle 2: Necromantic Wards** ::
- **Arcana DC 18** to dispel alarm wards
- Failure: Necromancer Lords alerted (harder boss fight)
- Success: Approach undetected

**Obstacle 3: Inner Sanctum** ::
- Dread King's tent/throne room
- 6 **Skeleton Champions** guard (CR 3 each)
- Must fight (can't stealth past these)

## Final Boss: The Dread King

**In his sanctum:** ::

##### Read Aloud:
{{description,note
*The Dread King sits on throne of skulls. Ancient lich. Crown of bone. Staff of dark crystal. Eyes that have seen centuries.*

*He doesn't rise. Doesn't seem surprised.*

*"Ah. Heroes. Come to slay the monster. How... predictable."*

*(His voice is dry, ancient, amused)*

*"I conquered death itself. You think you can kill me? Amusing. Very well. Entertain me before you join my legion."*
}}

### **Battle Phases**

**Phase 1: Testing (Rounds 1-3)** ::

Dread King assesses threat:
- Uses cantrips and low-level spells
- Casts *mirror image* and defensive buffs
- Summons undead minions
- Tests PCs' capabilities

**Phase 2: Serious (Rounds 4-6, below 200 HP)** ::

Realizes PCs are genuine threat:
- *Globe of invulnerability* (immune to spells 5th level or lower)
- *Finger of death* targeting weakest PC
- *Disintegrate* on tank
- More undead summons

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**Phase 3: Desperate (Below 100 HP)** ::

Fights for unlife:
- *Time stop* (1d4 + 1 turns alone)
- *Power word kill* on injured PC
- *Plane shift* to escape if clearly losing

**Phase 4: Defeated** ::

**If reduced to 0 HP:** ::

##### Read Aloud:
{{description,note
*The Dread King crumbles. Bones clatter to floor. The crown flares black and is gone, back to the north. Staff cracks. Ancient robes collapse into dust.*

*(But you hear his voice, fading)*

*"Well played... heroes. But I am deathless. My phylactery endures. Within ten days... I return. This... is not... over..."*

*(Silence. He's gone. For now.)*

}}

**Outside:** The entire undead horde collapses. About 12,000 corpses fall lifeless. Threat ended.

**For now.** ::

{{monster,frame,wide
## The Dread King (CR 18 Lich)
*Medium undead, neutral evil*
___
**Armor Class** :: 20 (natural armor + magic)
**Hit Points** :: 285 (30d8 + 150)
**Speed** :: 30 ft.![The Dread King](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-dread-king-undead-throne.jpg){width:270px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|11 (+0)|16 (+3)|20 (+5)|22 (+6)|18 (+4)|18 (+4)|
___
**Saving Throws** :: Con +11, Int +12, Wis +10
**Skills** :: Arcana +18, History +12, Insight +10, Perception +10
**Damage Resistances** :: cold, lightning, necrotic
**Damage Immunities** :: poison; bludgeoning, piercing, slashing from nonmagical attacks
**Condition Immunities** :: charmed, exhaustion, frightened, paralyzed, poisoned
**Senses** :: truesight 120 ft., passive Perception 20
**Languages** :: All
**Challenge** :: 18 (20,000 XP)
___
***Legendary Resistance (3/Day).*** Can choose to succeed on failed save.

***Rejuvenation.*** If destroyed, reforms in phylactery after 1d10 days unless phylactery destroyed.

***Turn Resistance.*** Advantage on saves against Turn Undead.

***Phylactery.*** His crown; see Quest 3.4. If it is not destroyed, he re-forms around it in 1d10 days.
### Spellcasting
**Spellcasting Ability:** Intelligence (spell save DC 20, +12 to hit)

- **Cantrips (at will):** *mage hand, prestidigitation, ray of frost, chill touch*
- **1st level (at will):** *detect magic, magic missile, shield*
- **2nd level (at will):** *detect thoughts, mirror image, misty step*
- **3rd level (3 slots):** *animate dead, counterspell, dispel magic, fireball*
- **4th level (3 slots):** *blight, dimension door*
- **5th level (3 slots):** *cloudkill, scrying*
- **6th level (2 slots):** *circle of death, disintegrate, globe of invulnerability*
- **7th level (2 slots):** *finger of death, plane shift, teleport*
- **8th level (1 slot):** *dominate monster, power word stun*
- **9th level (1 slot):** *power word kill, time stop*
### Actions
***Paralyzing Touch.*** *Melee Spell Attack:* +12 to hit, reach 5 ft., one creature. *Hit:* 14 (3d6 + 4) cold damage, and the target must succeed on a DC 19 Con save or be paralyzed for 1 minute (save ends at end of each turn).

***Necrotic Bolt.*** *Ranged Spell Attack:* +12 to hit, range 120 ft., one target. *Hit:* 36 (8d8) necrotic damage.
### Legendary Actions
The Dread King can take 3 legendary actions, choosing from the options below. Only one legendary action can be used at a time, and only at the end of another creature's turn. He regains spent legendary actions at the start of his turn.

***Cantrip.*** Casts cantrip.

***Paralyzing Touch (Costs 2).*** Makes one Paralyzing Touch attack.

***Animate Dead (Costs 2).*** Raises 2d4 skeletons from nearby remains.

***Cast Spell (Costs 3).*** Casts spell using slot.
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

## Aftermath

**Victory, but...** ::

##### Read Aloud:
{{description,note
*You return to camp as dawn breaks. Carry news: The Dread King is defeated. His horde collapsed.*

*Both armies erupt in celebration. Thaldros and frontier soldiers embrace. Enemies becoming brothers through shared survival.*

*Dawnblade approaches, salutes: "You saved us. Both sides owe you everything."*

*Valen kneels: "Heroes of the realm. And of the frontier. True Peacekeepers."*

*But you know the truth: The phylactery remains. Within 10 days, the Dread King returns. This victory is temporary.*
}}

## The Choice

**PCs must decide:** ::

**Option 1: Hunt the Phylactery** ::
- Travel north to Dread King's original kingdom
- Find and destroy phylactery
- Permanent solution
- Very dangerous (unexplored frozen wastes)
- **This becomes Quest 3.4**

**Option 2: Fortify Defenses** ::
- Prepare for his return
- 10 days to build massive fortifications
- When he returns, defeat him again (and again, and again)
- Temporary solution
- Never ends

**Option 3: Seal the North** ::
- Use magic to create barrier
- Trap him in frozen north
- He's someone else's problem
- Pragmatic but cowardly

:
**Choosing Option 1 (hunt phylactery) sets up Quest 3.4.**

## Rewards

**After defeating Dread King:** ::

**Immediate:** ::
- 4,000gp (2,000gp from each side)
- Dread King's Staff (legendary item)
- His spellbook (contains rare spells)

**Political:** ::
- Reputation: +20 with both sides
- Title: "Saviors of the Realm"
- Offered lands, noble titles, etc.
- Can request almost anything
\column
**Most Importantly:** ::
- The Crown and the frontier are now true allies
- Forged in fire
- The peace is no longer fragile. It's strong

## Level Up

**PCs reach Level 14** after Quest 3.3. ::

**New capabilities:** ::
- Powerful class features
- Getting very powerful
- Ready for final challenges

## Transition to Quest 3.4

##### Read Aloud:
{{description,note
*Ten days at most until the Dread King returns. His phylactery lies somewhere in his frozen kingdom to the north. Uncharted territory. Legends say no one returns from there alive.*

*Both sides offer resources: Ships, supplies, soldiers. But this journey? It's yours. Only the most powerful heroes can survive what awaits.*

*Quest 3.4: The phylactery must be destroyed. Or he returns. Forever.*
}}

## Quest 3.4: The Unification


## Blood & Coin Campaign - Act III (Peace Path)

**Level:** 14   ::
**Duration:** 3-4 sessions   ::
**Objective:** Destroy the phylactery, propose permanent unification   ::
**Key NPCs:** Dread King (returned), Dawnblade, Valen, ancient guardians  :: 
**Rewards:** 5,000gp + permanent peace (or empire)   ::
**Theme:** "From peace treaty to lasting union" ::

## Quest Setup

**Two days after Quest 3.3** ::

##### Read Aloud:
{{description,note
*You stand at the docks. Frozen north before you. Ship prepared. Supplies loaded. Both sides contributed everything: Maps (unreliable), supplies (essential), soldiers (volunteers, most won't return).*

*Dawnblade and Valen see you off:*

*Dawnblade: "Eight days at most before he returns. Find the phylactery. Destroy it. Or we face him again. Forever."*

*Valen: "You've done the impossible before. Do it one more time. Come back heroes. Or don't come back at all."*

*(The ship launches. You're bound for the Frozen Kingdom. Legend. Nightmare. Tomb.)*
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

## The Voyage North

**Five days by ship through frozen seas:** ::

### **Day 1-2: Normal Sailing**

Uneventful. Crew nervous. Temperature dropping.

### **Day 3: The Ice Field**

##### Read Aloud:
{{description,note
*Ice. Everywhere. Sea frozen solid. Ship can't advance. Navigator: "We're 20 miles from the Frozen Kingdom. Rest of journey on foot.*

*You see it on horizon: Ancient city. Black stone. Towers of ice. Dead. Waiting.*
}}

**PCs must abandon ship. March across frozen wasteland.**

---

### **DAY 4-5: The MARCH**

**Survival challenges:** ::

**Challenge 1: Blizzard** ::
- Survival DC 16 or take 2d6 cold damage per hour
- Constitution DC 15 or gain exhaustion
- Risk of getting lost (no visibility)

**Challenge 2: Frozen Undead** ::
- Encounter with **4 Wights** and **8 Zombies**
- Frozen in ice, thaw when PCs approach
- Cold-enhanced (resistance to fire)

**Challenge 3: The Phantom Legion** ::
- Ghostly army from ancient battle
- **6 Wraiths** (CR 5 each)
- Don't attack unless provoked
- Can be negotiated with (they hate Dread King too)

## The Frozen Kingdom

**Arrival at dead city:** ::

##### Read Aloud:
{{description,note
*The Frozen Kingdom. A thousand years abandoned. Black stone towers coated in ice. Streets empty. No movement. No sound. Just wind and cold.*

*This was once capital of prosperous realm. 50,000 citizens. Now: Nothing. Just frozen monuments to dead ambition.*

*The phylactery is here. Somewhere. But where?*
}}

### **Investigation Phase**

**PCs must locate phylactery:** ::

**Option 1: Search Systematically** ::
- Investigation DC 18 (takes 2 days)
- Each day: 1d4 undead encounters
- Success: Find phylactery location
\column
**Option 2: Use Magic** ::
- *Locate object* (doesn't work: phylactery warded)
- *Legend lore* (reveals clue in riddle form)
- *Divination* (gods give cryptic answer)

**Option 3: Question the Dead** ::
- *Speak with dead* on ancient corpses
- They remember (barely)
- "Crown... worn even in death... the throne room... always on throne..."

**The Clue:** ::

Phylactery is in the Dread King's original crown. He wears it always. When his body falls, the crown returns to his throne and he re-forms around it. It's the phylactery itself.

**Revelation:** They've been fighting him wrong. The crown can be attacked at any time, but while he stands he guards it; once he falls, there are about 3 rounds before he re-forms. 

## The Throne Room

**Center of dead city. Massive palace:** ::

##### Read Aloud:
{{description,note
*The palace. Frozen. Grand hall leading to throne room. Ice sculptures of courtiers line the walls: these were real people once. Flash-frozen during the transformation.*

*You reach throne room. Empty throne. Stone. Cold. And on it: A crown. Bone and black metal. Pulsing with necrotic energy.*

*The phylactery. Unguarded. Just sitting there. As if daring you.*
}}

### **The Trap**

**It's too easy. It's a trap:** ::

**If PCs approach crown:** ::

##### Read Aloud:
{{description,note
*As you reach for the crown, the air FREEZES. The throne room doors slam shut. Ice spreads across floor. And from the crown itself: A voice.*

*"Did you truly think I'd leave it unguarded?"*

*(The Dread King materializes. Early. He reformed FASTER this time.)*

*"You've improved. So have I. Let's try this again."*
}}

## Final Boss: The Dread King (Empowered)

**He's learned from first defeat. Now CR 19.** ::

**Changes from first fight:** ::
- Anticipated your tactics
- Pre-cast buffs (*globe of invulnerability*)
- Summoned guardians before you arrived
- Using environment (ice, cold)
- Fighting smarter, not harder

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**Empowered Dread King (CR 19)** ::

**Same stats as before, but:** ::

**New Abilities:** ::

**Learned Tactics:** Advantage on saves against effects he's experienced before (your tactics from Quest 3.3). ::

**Frozen Domain:** Throne room is difficult terrain (ice). Each round, all creatures make DC 17 Con save or take 3d6 cold damage. ::

**Phylactery Link:** While within 60 ft. of his unbroken crown and below half his hit points, regains 20 HP at the start of each of his turns. ::

**Guardian Summons (1/Day):** Summons 2 **Ice Golems** (CR 10 each) from frozen courtiers. ::

**Difficulty:** Deadly for four 14th-level characters (the Dread King and both golems: 33,800 XP; Deadly is 22,800). ::

### **The Real Challenge**

**This fight is two-fold:** ::

1. **Kill the Dread King** (again)
2. **Destroy the phylactery/crown** (before he regenerates)

**Problem:** Crown is AC 20, 100 HP, resistance to all damage except radiant and force. While Dread King alive, he defends it. If he dies, you have ~3 rounds before he reforms. ::


### **Battle Strategy**

**PCs must:** ::

**Phase 1: Defeat Dread King** ::
- Same as before but harder
- He knows your tricks
- Uses terrain advantage
- Ice Golems tank

**Phase 2: Destroy Crown (3 rounds)** ::
- Usually after Dread King "dies" (the crown can be attacked at any time, but he guards it)
- Crown is now unguarded
- But clock is ticking
- And Ice Golems still fight

**Phase 3: Escape** ::
- Palace collapsing (phylactery was keystone)
- Must flee (Athletics/Acrobatics checks)
- Or get buried in ice

### **Alternative Approaches**

**Smart PCs might:** ::

**Option A: Split Party** ::
- Some fight Dread King
- Others focus-fire crown
- Risky but effective

**Option B: Distract and Destroy** ::
- One PC distracts Dread King (kiting)
- Others destroy crown immediately
- When crown breaks, he dies permanently
- Very risky for distractor

**Option C: Environmental Hazard** ::
- Collapse palace around him
- Bring down ceiling
- Crown gets buried but possibly destroyed
- Riskiest

## Crown Destruction Scene

**When crown finally breaks:**  ::

##### Read Aloud:
{{description,note
*The crown SHATTERS. Bone splinters. Black metal fragments.*

*The Dread King SCREAMS. Ancient voice filled with rage, terror, and disbelief.*

*"No. NO! I conquered DEATH! I cannot..."*

*(He disintegrates. Dust. Gone. Forever.)*

*The ice begins melting. The frozen courtiers crumble. The Frozen Kingdom... is finally dead. And free.*

*Outside, across the realm: Every undead he ever created collapses. Thousands of corpses finally rest.*

*It's over. Truly over.*
}}

## The Return

**Five days later. Return south:** ::

**Hero's Welcome:** ::

##### Read Aloud:
{{description,note
*You return to find both sides in celebration. News arrived ahead (via sending spells): The Dread King is DEAD. Permanently. The threat is ended.*

*Streets packed with Thaldros and frontier citizens, together. No longer enemies. Unified by shared victory.*

*Dawnblade and Valen meet you with full military honors. Banners of the Crown and the frontier side-by-side.*

*"You've saved us three times now," Valen says. "Prevented the war. United us against the undead. And ended the greatest threat we've ever faced."*

*Dawnblade nods. "Both sides owe you everything. Name your reward. Anything."*

*(They're serious. Anything.)*
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

## The Proposal

**PCs can now shape the future:** ::

### **Option 1: REQUEST GOLD**

**Simple:** ::
- 10,000gp (enormous wealth)
- Lands and titles
- Lifetime pensions
- Retire as legends

**Outcome:** ::
- Crown and frontier remain separate but allied
- Peace holds (strong alliance)
- You're wealthy heroes
- Act III ends with stable peace

### **Option 2: Propose Full Unification**

**Bold:** ::

**Persuasion DC 18** to seriously consider: ::

**Argument:** ::
*"You've proven you can work together. The peace is strong. Why maintain the division? Unify. One nation. Stronger together."*

**Dawnblade's Response:** ::
*"Reunite the Crown and the frontier? Monarchy and democracy? How would that even work?"*

**Valen's Response:** ::
*"Interesting. A federation? Constitutional monarchy? Some hybrid? It's... possible."*

**If DC met, they consider it:** ::

**The Debate:** ::

**Three models proposed:** ::

**Model A: Constitutional Monarchy** ::
- King/Queen as figurehead
- Elected parliament with real power
- Combines tradition with democracy
- Persuasion DC 16 to get both to accept

**Model B: Federal Republic** ::
- Two states, one nation
- Thaldros keeps monarchy locally
- The frontier keeps democracy locally
- Federal government above both
- Persuasion DC 17 (complex but fair)

**Model C: Complete Merger** ::
- Dissolve both governments
- Create entirely new system
- Emperor/Empress (elected? hereditary?)
- Persuasion DC 20 (radical change)

**If unification succeeds:** ::

##### Read Aloud:
{{description,note
*Three months of negotiations. Compromises. Debates. Constitutional conventions. But finally:*

*The Treaty of Unity. Thaldros and its frontier become: The United Realm of Thaldros.*

*[Chosen system] established. Borders dissolved. One flag flies. One nation stands.*

*Citizens celebrate. Merchants rejoice (unified markets). Generals approve (stronger military). Historians marvel.*

*You've done it. Not just peace. Not just alliance. But true unification. Two sides that went to war become one.*

*The world will never be the same.*
}}

### **Option 3: REJECT BOTH**

**Humble:** ::
- "We want no reward. We did what was right."
- Reputation: +30 with everyone (legendary humility)
- Both sides insist on giving SOMETHING
- Compromise: Statues erected, holidays named after you

### **Option 4: Make Specific Requests**

**PCs can request almost anything:** ::
- Pardon for past crimes
- Resurrect dead allies
- Hunt down specific enemies
- Change specific laws
- Free specific prisoners
- Literally almost anything reasonable

**Both sides will grant it** (within reason). ::

## Rewards

**Based on choice:** ::

**If requested gold:** 10,000gp + lands + titles   ::
**If proposed unification:** 5,000gp + titles + LEGACY (changed history)   ::
**If rejected rewards:** 0gp + legendary reputation + moral satisfaction   ::

**Plus (all):** ::
- Ice Golem Heart (from a defeated golem; the Staff and spellbook came in Quest 3.3)
- Reputation: +30 with both sides (or the United Realm)
- Title: "Unifiers" or "Saviors" or "The Humble Heroes"
- Can retire or continue adventuring

## Level Up

**PCs reach Level 15** after Quest 3.4. ::

**Maximum power:** ::
- 8th level spells
- Legendary class features
- Can challenge gods
- True heroes

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

## The Epilogue Preview

**One year later:** ::

##### Read Aloud:
{{description,note
*One year since unification (or alliance). Peace reigns. Trade flows. Prosperity grows.*

*But you receive message. From both/all leaders. Urgent. One final matter requires your attention.*

*Quest 3.5: The Mediator's Rest. Your final decision. Your legacy. Your ending.*
}}

## New Items For Compendium

### **The Dread King's Staff**
*Staff, legendary (requires attunement by spellcaster)*

**Properties:** ::
- +3 to spell attack rolls and save DC
- **Necrotic Mastery:** Necromancy spells deal extra 2d8 necrotic damage
- **Animate Legion (1/Day):** Cast *animate dead* at 9th level (13 undead)
- **Death's Touch:** Melee attack +10, 4d6 + 4 necrotic damage

**Curse:** Each use of Animate Legion requires DC 17 Wisdom save or gain 1 level of exhaustion (necrotic corruption). ::

### **The DREAD CROWN** (only if it survives Quest 3.4)
*Wondrous item, artifact (cursed)*

**Do Not Wear.** It's the phylactery. Wearing it begins transformation into lich (takes 1 year). ::

**Can be destroyed:** breaking it releases 10d10 radiant damage in a 30-foot radius. ::

**While it exists, he re-forms around it in 1d10 days.** ::

### **Ice Golem Heart**
*Wondrous item, rare*

**Properties:** ::
- Resistance to cold damage
- Immunity to exhaustion from cold environments
- 1/day: Cast *cone of cold* (DC 16)

**Harvested from defeated Ice Golem.** ::
\column
## DM Guidance

### **Running the Final Dread King Fight**

**Make it HARD:** ::
- He's learned
- Smarter tactics
- Environmental advantage
- Time pressure (destroy crown)

**But winnable:** ::
- PCs are Level 14
- They have experience from first fight
- Allies can help
- Creative solutions possible

### **The Unification Proposal**

**Present as serious option:** ::
- Players worked for peace 2 years (game time)
- Earned right to shape future
- Both sides trust them
- It's ambitious but possible

**Don't force it:** ::
- Some players prefer simple victory
- That's valid
- Either ending is satisfying

### **Legacy Considerations**

**This is penultimate quest:** ::
- Sets up final legacy
- Players define what they built
- Peace? Alliance? Empire?
- All valid choices

## Transition to Quest 3.5

##### Read Aloud:
{{description,note
*You've saved the world. Ended the war. United the realm. Defeated the lich. You're legends.*

*But one final question remains: What's your legacy? How do you want to be remembered? And what comes after?*

*Quest 3.5: The Mediator's Rest. Your final mission. Your ending. Your choice.*
}}

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

## Quest 3.5: The Mediator's Rest

## Blood & Coin Campaign - Act III Finale (Peace Path)

**Level:** 15   ::
**Duration:** 2-3 sessions   ::
**Objective:** Define your legacy and ending   ::
**Key NPCs:** Everyone from the entire campaign   ::
**Rewards:** YOUR ENDING (priceless)   ::
**Theme:** "What did it all mean?" ::

## Quest Setup

**One year after Quest 3.4** ::

##### Read Aloud:
{{description,note
*One year since you destroyed the Dread King. One year since the unification (or strong alliance). One year of peace. True peace.*

*You're legends now. Songs sung about you. Statues in every city. Children play "Peacekeepers vs. Dreadhost." You're immortalized.*
}}

{{description,note
*But legends can't rest. Not yet. One final summons arrives: "Emergency council. Your presence required. Immediately."*

*You arrive at the grand hall (Thaldros palace or new unified parliament, depending on Quest 3.4 outcome) to find: Every major NPC from the entire campaign. Everyone who survived. All gathered.*

*Something big is happening.*
}}

## The Gathering

**NPCs present (if alive):** ::

**From Government:** ::
- Commander Helena Dawnblade
- Envoy Marcus Valen
- King Aldric IV (if alive)
- Various nobles and politicians

**From Your Past:** ::
- Varak Ironfist (Iron Guild)
- Kael Shadowbane (Black Chains)
- Marcus Blackwood (if freed)
- Red Wolf (if alive/freed)
- Elara Corvus (if redeemed)
- Captain Sarah Vale (if alive)
- "Fingers" McGee (if hired)

**From Recent Adventures:** ::
- Survivors from all three acts
- People you helped
- People you fought alongside
- Even some former enemies

**Everyone you've touched across fifteen quests.** ::

## The Revelation

**Dawnblade speaks:**

##### Read Aloud:
{{description,note
*"We've gathered everyone because we must decide: What happens to the Peacekeepers?*

*"You've served beyond any reasonable expectation. Two years. Fifteen impossible tasks. You've earned rest. Retirement. Whatever you want.*

*"But the peace you built still needs maintenance. Disputes arise. Tensions flare. Having neutral arbiters, trusted by all, is vital.*

*"The question: Do the Peacekeepers continue? And if so... is it still you?"*
}}

**Valen continues:** ::

##### Read Aloud:
{{description,note
*"We propose three options:*

*"ONE: You continue as Peacekeepers. Forever (or until you die). The peace rests on your shoulders. Eternal duty.*

*"TWO: You train successors. Pass the mantle. Build an institution. Peacekeepers continue, but not necessarily YOU.*

*"THREE: You retire. The role of Peacekeeper ends with you. We'll figure something else out.*

*"But the choice is yours. You earned it. You decide how your story ends."*
}}

## The Final Choice

**This is it. The campaign-defining decision:** ::

### **Ending 1: Eternal Vigil**

**PCs choose to continue as Peacekeepers:** ::

##### Read Aloud:
{{description,note
*You accept. The peace needs guardians. You'll be those guardians. For as long as you live.*

*Years pass. Decades. You mediate disputes. Prevent wars. Train new generations. You become myths. Living legends who never stop.*

*Some of you marry. Have families. Grow old. But the duty never ends. Every generation has new conflicts. New threats. And you're there. Always.*

*Eventually, one by one, you fall. Age. Battle. Sacrifice. But each time, the survivors carry on. Until the last Peacekeeper dies, ancient and tired, having served for 50+ years.*

*Your legacy: You gave everything. Every year. Every day. The peace held because YOU held it.*

*Is that enough?*
}}

**Epilogue:** ::

**Each PC gets personal ending:** ::
- Marriages, families, achievements
- How they died (heroically or peacefully)
- What they're remembered for
- Statues, holidays, legends

{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

**World State:** ::
- Peace holds for 50+ years
- Minor conflicts but never war
- Prosperity, growth, progress
- Your sacrifice made it possible

**DM narrates individual player epilogues based on their choices throughout campaign.** ::

### **Ending 2: The Institution**

**PCs choose to train successors:** ::

##### Read Aloud:
{{description,note
*You accept the compromise. You'll create the Peacekeeper Academy. Train the next generation. Build an institution that outlives you.*

*Five years of work. You recruit, train, test hundreds of candidates. You select the best: Young, idealistic, skilled. You teach them everything you know.*

*Diplomacy. Combat. Investigation. Ethics. When to fight. When to talk. When to compromise. The gray wisdom you learned across 15 quests.*

*Eventually, the Academy is self-sustaining. 50 trained Peacekeepers. 200 in training. An institution. A legacy.*

*You finally retire. Different paths:*
}}

**Individual Retirements:** ::

**PCs can choose:** ::
- **Settle down:** Marry, family, peaceful life
- **Keep adventuring:** New quests, personal goals
- **Politics:** Join government, shape policy
- **Teaching:** Stay at Academy as instructors
- **Disappear:** Vanish into anonymity, mystery

**Epilogue:** ::

**Each PC gets personalized ending based on choice.** ::

**World State:** ::
- Peace holds (institutionally maintained)
- Peacekeeper Academy becomes legendary
- New generation takes over
- You watch from retirement, proud
\column
### **Ending 3: Retirement**

**PCs choose to end the role entirely:** ::

##### Read Aloud:
{{description,note
*You decline. "The peace should stand on its own. If it requires us forever, it's not real peace. It's dependency."*

*(Shocked silence)*

*Dawnblade: "But who will..."*

*You: "You will. All of you. You've relied on us for two years. Time to grow up. Make it work yourselves."*

*(It's harsh. But it's true.)*

*You walk away. The role of Peacekeeper ends with you. The two sides must learn to maintain peace themselves.*
}}

**What happens next?**

##### World Outcome Table

| d20 | Result | Description |
|:---:|:-------|:------------|
| 1-5 | **Peace Breaks** | Without you, the two sides revert to conflict. War resumes within 5 years. Your legacy: Temporary solution. Tragic ending. |
| 6-15 | **Peace Holds (Barely)** | Rough transition with several close calls. But both sides mature and learn to maintain peace independently. Your legacy: Taught them to fish. |
| 16-20 | **Peace Strengthens** | Without dependence on heroes, institutions improve. Systems replace individuals. Democracy works. Permanent peace emerges. Your legacy: You made yourselves unnecessary (highest achievement). |
:
*DM chooses or rolls based on how well PCs prepared both sides throughout campaign.*

**Individual Retirements:** ::

Same options as Ending 2 - each PC retires how they wish.
{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

## Personal Epilogues

**Regardless of ending chosen, each PC gets personalized conclusion:**

### **Epilogue Scene for Each PC**

**DM asks each player:**

1. "How does [PC name] spend their final years?"
2. "What's their greatest personal achievement post-campaign?"
3. "How are they remembered?"
4. "When/how do they die?" (if desired)

**Narrate based on their choices throughout campaign:**

**Example 1: Warrior PC who showed mercy**
{{description,note
*You settle in a small village. Open a training hall. Teach young people combat, but more importantly, when NOT to fight. You become legendary not for battles won, but for battles prevented. You die at 80, surrounded by grateful students, having never killed another person after the campaign ended.*
}}
**Example 2: Rogue PC who stayed pragmatic**
{{description,note
*You use your vast wealth to build trade empire. Smuggling networks become legitimate businesses. You create thousands of jobs. Die rich, respected, and slightly bored. Your fortune funds scholarships for thieves who want to go straight.*
}}
**Example 3: Cleric PC who struggled with faith**
{{description,note
*You write theological treatise: "The Gods in Gray." Becomes foundational text for new religious philosophy embracing moral complexity. Start new religious order. Die peacefully, faith intact, having reconciled belief with reality.*
}}

**Customize for each PC based on their journey.** ::

## The Reunion (20 Years Later)

**Optional final scene:**

##### Read Aloud:
{{description,note
*Twenty years later. You gather at memorial site (statue of yourselves, or Academy, or battleground). Most of you are alive. Some aren't. Some came as ghosts to see friends one more time.*

*(PCs who died can appear as spirits for this scene)*

*You look at each other. Older. Gray. Scarred. But alive. You survived.*

*Someone raises toast: "To the Peacekeepers. To the impossible. To blood, coin, and everything between."*

*You drink. You remember. You laugh about old fights. Cry about fallen friends. Wonder at what you built.*

*Then you look out at the world you created: Peace. Prosperity. Children playing where battles were fought. Enemies' grandchildren marrying each other.*

*Was it worth it? Every impossible choice. Every moral compromise. Every sleepless night.*
}}
:
{{description,note
*(You look at each other. And smile.)*

*Yeah. It was worth it.*
}}

## The Final Summary

**Campaign Statistics:** ::

**Quests Completed:** 15 (5 per act)   ::
**Years Elapsed (in-game):** ~5 years   ::
**Levels Gained:** 1-15   ::
**Gold Earned:** 50,000-100,000+ gp   ::
**Lives Saved:** Thousands (prevented wars)   ::
**Lives Taken:** Hundreds (necessary battles)   ::
**Moral Dilemmas Faced:** 100+   ::
**Old Enemies United:** 2   ::
**World Saved:** 3 times   ::

**Most Importantly:** ::
- Peace achieved
- Legacy defined
- Story complete

## Rewards (Final)

**Material:** ::
- 5,000gp (symbolic final payment)
- Legendary items (kept from adventures)
- Lands, titles (if accepted)
- Wealth beyond measure

**Immaterial:** ::
- Legacy (songs, statues, history)
- Friendships (bonds forged)
- Satisfaction (peace achieved)
- Story (legendary)

**Priceless:** ::
- You defined how your story ends
- You built something lasting
- You mattered

## The True Ending

##### Read Aloud (Final Words):
{{description,note
*Years from now, long after you're gone, people will ask: "Were the Peacekeepers real? Or legend?"*

*The answer is: Both. You were real people who became legends. Flawed individuals who achieved the impossible.*

*You stopped a war. You prevented an apocalypse. You defeated a lich. You united a divided realm. You brought peace to a world that had forgotten how.*

*Not because you were chosen. Not because you were pure. Not because you were perfect.*

*But because you chose to. Every day. Every impossible choice. You chose to try.*

*And in the end, in the gray world of blood and coin, of moral compromise and necessary evil, of pragmatic heroism and earned peace...*

*You chose RIGHT.*

*Welcome home, Peacekeepers. You've earned your rest.*
}}
{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

## Campaign Complete

**BLOOD & COIN: A Morally Gray Campaign**

**Acts I-III Complete**  
**15 Quests**  
**5 Years (in-game)**  
**Levels 1-15**  
**50-65 sessions**  
**150+ hours of gameplay**

**Thank You for Playing**

## Post-Campaign Options

**If players want more:**

### **Option A: Epilogue Adventures**

**Small quests set during retirement:**
- Help old friends
- Solve mysteries
- Train successors
- Personal side quests
- Low-stakes, high-RP

### **Option B: NEXT GENERATION**

**New campaign, 20 years later:**
- Play as your PCs' children/students
- Inherit legacy
- Face new threats
- Different era, same world

### **Option C: ALTERNATE TIMELINE**

**Replay campaign with different choices:**
- What if you joined Thaldros from start?
- What if you helped Corvus?
- What if war happened?
- Explore alternate endings

### **Option D: TRUE ENDING**

**One final epic quest (Level 16-20):** ::

**Years later, final threat emerges:** ::
- Bigger than anything before
- Requires you to come out of retirement
- "One last job"
- Ultimate challenge

**This could be:** ::
- Divine threat (gods return)
- Planar invasion (fiends/celestials)
- Ancient evil (elder being)
- Whatever DM wants

:
**But the main campaign is complete. This is optional bonus content.**

## DM Notes: Delivering The Ending

**Make it personal:** ::
- Every PC gets spotlight
- Individual epilogues matter
- Honor their journey

**Make it earned:** ::
- They worked 15 quests for this
- Choices mattered
- They shaped the world

**Make it satisfying:** ::
- Closure on major plots
- Answers to lingering questions
- Sense of completion

**Make it emotional:** ::
- This is goodbye to characters
- 50-65 sessions together
- Real bonds formed

**Make it memorable:** ::
- Final scene should resonate
- Quote-worthy moment
- Something they'll remember

## Final Advice For DMs

**You've run a 15-quest, 50-65 session, morally complex campaign. That's incredible.**

**Key things that made it work:** ::

1. **Player agency was paramount** - Choices truly mattered
2. **Moral complexity was consistent** - No easy answers
3. **Consequences were real** - Actions had lasting impact
4. **NPCs were memorable** - Recurring characters built investment
5. **Tone was maintained** - Gray throughout, never black/white

**If players loved it:** ::
- You succeeded in something rare
- You ran a campaign where ethics mattered
- You proved D&D can handle moral complexity
- You created memorable story

**If players struggled with it:** ::
- That's okay too
- Some players prefer clear heroes/villains
- Gray campaigns aren't for everyone
- At least you tried something bold

**Either way:** ::
- You completed a massive undertaking
{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

- You created 150+ hours of content
- You brought players on an epic journey
- You should be proud

## Thank You

**To the players who became Peacekeepers:**
:
You navigated impossible choices. You found paths through moral mazes. You proved that heroism exists even in gray worlds.
:
You weren't perfect heroes. You were REAL heroes. Flawed, struggling, compromising, but ultimately choosing right more often than wrong.
\column
Thank you for playing Blood & Coin.
:
**To the DM who ran this campaign:**
:
You guided players through 15 quests of moral complexity. You presented dilemmas without easy answers. You respected player agency. You maintained consistency across 50+ sessions.
:
That's masterful DMing.
:
Thank you for running Blood & Coin.
{{pageNumber,auto}}
{{footnote Act III: Empire of Ashes}}
\page

# Appendix A: Campaign NPCs

{{wide
## Blood & Coin Campaign - Complete NPC Compendium
## All Major NPCs by Act and Quest

## Act I NPCs

## Quest 1.1: The Consortium Job
}}

{{monster,frame,wide
## Elise Consortium
*Medium humanoid (human), neutral evil*
___
**Armor Class** :: 14 (glamoured leather)
**Hit Points** :: 58 (13d8)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|16 (+3)|11 (+0)|14 (+2)|13 (+1)|18 (+4)|
___
**Saving Throws** :: Dex +5, Cha +6
**Skills** :: Deception +8, Insight +5, Persuasion +8
**Senses** :: Passive Perception 11
**Languages** :: Common, Elvish
**Challenge** :: 3 (700 XP)
___
***Silver Tongue.*** Advantage on Deception and Persuasion checks.
### Actions
***Rapier.*** *Melee Weapon Attack:* +5 to hit, reach 5 ft., one target. *Hit:* 7 (1d8 + 3) piercing damage.

***Charm Person.*** DC 14 Wis save.

***Suggestion (1/Day).*** DC 14 Wis save.
}}

**Role:** Quest giver, antagonist  
**Location:** Kaer Thandros, The Broken Spear tavern


{{monster,frame,wide
## Marcus Blackwood
*Medium humanoid (human), lawful good*
___
**Armor Class** :: 18 (chain shirt, +2 shield)
**Hit Points** :: 58 (9d8 + 18)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|16 (+3)|13 (+1)|14 (+2)|10 (+0)|11 (+0)|14 (+2)|
___
**Saving Throws** :: Str +5, Con +4
**Skills** :: Athletics +5, Intimidation +4, Perception +2
**Senses** :: Passive Perception 12
**Languages** :: Common
**Challenge** :: 3 (700 XP)
___
### Actions
***Multiattack.*** Two longsword attacks.

***Longsword.*** *Melee Weapon Attack:* +5 to hit, reach 5 ft., one target. *Hit:* 7 (1d8 + 3) slashing damage.

***Heavy Crossbow.*** *Ranged Weapon Attack:* +3 to hit, range 100/400 ft., one target. *Hit:* 6 (1d10 + 1) piercing damage.
}}

**Role:** Refugee leader, potential ally  
**Location:** Warehouse District
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{monster,frame,wide
## Varak Ironfist
*Medium humanoid (dwarf), lawful neutral*
___
**Armor Class** :: 18 (plate armor)
**Hit Points** :: 112 (15d8 + 45)
**Speed** :: 25 ft.![Varak Ironfist](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-varak-ironfist.jpg){width:250px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|18 (+4)|12 (+1)|16 (+3)|14 (+2)|14 (+2)|13 (+1)|
___
**Saving Throws** :: Str +7, Con +6
**Skills** :: Athletics +7, History +5, Insight +5, Intimidation +4, Perception +5
**Damage Resistances** :: poison
**Senses** :: darkvision 60 ft., Passive Perception 15
**Languages** :: Common, Dwarvish, Orc
**Challenge** :: 5 (1,800 XP)
___
***Dwarven Resilience.*** Advantage on saves vs poison.

***Indomitable (1/Day).*** Reroll a failed save.

***Guild Commander.*** Allies within 30 ft. gain +2 to attack rolls while Varak is conscious and not incapacitated.

***Shield Wall.*** When adjacent to an ally with a shield, both gain +1 AC.
### Actions
***Multiattack.*** Three warhammer attacks.

***Warhammer +1.*** *Melee Weapon Attack:* +8 to hit, reach 5 ft., one target. *Hit:* 9 (1d8 + 5) bludgeoning damage, or 10 (1d10 + 5) if used with two hands.

***Heavy Crossbow.*** *Ranged Weapon Attack:* +4 to hit, range 100/400 ft., one target. *Hit:* 6 (1d10 + 1) piercing damage.
### Reactions
***Parry.*** Adds 3 to AC against one melee attack that would hit. Must see the attacker and be wielding a melee weapon.
}}


{{wide
**Role:** Iron Guild leader  
**Location:** Iron Guild Hall

## Quest 1.2: The Hunters
}}

{{monster,frame,wide
## Kael Shadowbane
*Medium humanoid (human), chaotic neutral*
___
**Armor Class** :: 16 (studded leather)
**Hit Points** :: 84 (13d8 + 26)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|18 (+4)|14 (+2)|13 (+1)|12 (+1)|16 (+3)|
___
**Saving Throws** :: Dex +7, Cha +6
**Skills** :: Acrobatics +7, Deception +6, Stealth +10
**Senses** :: Passive Perception 11
**Languages** :: Common, Thieves' Cant
**Challenge** :: 6 (2,300 XP)
___
***Sneak Attack.*** +4d6 damage when has advantage.

***Cunning Action.*** Bonus action Dash, Disengage, or Hide.

***Evasion.*** No damage on successful Dex save.
### Actions
***Multiattack.*** Two shortsword attacks.

***Shortsword.*** *Melee Weapon Attack:* +7 to hit, reach 5 ft., one target. *Hit:* 7 (1d6 + 4) piercing damage plus 14 (4d6) sneak attack if conditions met. If the blade is coated (Venom Reservoir, Appendix B), the target also makes a DC 15 Constitution save, taking 10 (3d6) poison damage on a failure or half as much on a success.

***Hand Crossbow.*** *Ranged Weapon Attack:* +7 to hit, range 30/120 ft., one target. *Hit:* 7 (1d6 + 4) piercing damage, and the target must succeed on a DC 14 Constitution save or take 9 (2d8) poison damage.
}}

**Role:** Black Chains leader  
**Location:** Black Chains Compound
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{monster,frame
## Lady Seraphine Vale
*Medium humanoid (human), neutral good*
___
**Armor Class** :: 12 (noble attire, ring of protection)
**Hit Points** :: 22 (5d8)
**Speed** :: 30 ft.![Lady Seraphine Vale](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/kt-lady-seraphine-vale-fortune.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|9 (-1)|12 (+1)|10 (+0)|16 (+3)|14 (+2)|17 (+3)|
___
**Saving Throws** :: Wis +4, Cha +5
**Skills** :: History +5, Insight +6, Persuasion +7
**Senses** :: Passive Perception 12
**Languages** :: Common, Elvish, Dwarvish
**Challenge** :: 2 (450 XP)
___
***Noble Influence.*** Can call upon guards, servants, and social connections.
### Actions
***Dagger.*** *Melee or Ranged Weapon Attack:* +3 to hit, reach 5 ft. or range 20/60 ft., one target. *Hit:* 3 (1d4 + 1) piercing damage.

***Command (3/Day).*** DC 13 Wis save.

***Zone of Truth (1/Day).*** DC 13 Cha save.
}}

**Role:** Noblewoman, patron  
**Location:** Vale Manor

## Quest 1.3: The Red Wolf

{{monster,frame
## Elara "Red Wolf" Thornwood
*Medium humanoid (human), chaotic good*
___
**Armor Class** :: 15 (leather armor)
**Hit Points** :: 112 (15d8 + 45)
**Speed** :: 40 ft. 
![Elara "Red Wolf" Thornwood](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/tirvandor-npc-elara-thornwood-red-wolf.jpg){width:230px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|19 (+4)|16 (+3)|13 (+1)|15 (+2)|16 (+3)|
___
**Saving Throws** :: Dex +7, Wis +5
**Skills** :: Athletics +5, Perception +8, Stealth +10, Survival +8
**Damage Resistances** :: poison (Cloak of the Thornwood)
**Senses** :: Passive Perception 18
**Languages** :: Common, Sylvan
**Challenge** :: 7 (2,900 XP)
___
***Legendary Guerrilla.*** Advantage on initiative, can't be surprised.

***Sneak Attack (1/Turn).*** Once per turn, +5d6 damage when she has advantage.

***Action Surge.*** Extra action 1/short rest.
### Actions
***Multiattack.*** Three attacks (longbow or shortsword).

***Longbow +2.*** *Ranged Weapon Attack:* +9 to hit, range 150/600 ft., one target. *Hit:* 10 (1d8 + 6) piercing damage plus 17 (5d6) sneak attack if conditions met.

***Shortsword +1.*** *Melee Weapon Attack:* +8 to hit, reach 5 ft., one target. *Hit:* 8 (1d6 + 5) piercing damage.

***Smoke Bomb (3/Day).*** 20-ft radius becomes heavily obscured for 1 minute.
### Legendary Actions
Red Wolf can take 3 legendary actions:

***Move.*** Move without provoking opportunity attacks.

***Attack.*** Make one weapon attack.

***Hide.*** Hide (even without cover).
}}

**Role:** Revolutionary leader, potential ally/enemy  
**Location:** Thornwood Forest  
**Kin:** Distant cousin of Captain Malthus Voidcaller (born Marcus Thornwood), the Unbound's military commander, from a minor borderland branch of House Thornwood (see Shattered Oaths). They have never met; whether either knows of the other is up to the GM.
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{monster,frame
## Captain Aldric Thorne
*Medium humanoid (human), lawful evil*
___
**Armor Class** :: 18 (plate armor)
**Hit Points** :: 84 (13d8 + 26)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|17 (+3)|11 (+0)|14 (+2)|11 (+0)|11 (+0)|15 (+2)|
___
**Saving Throws** :: Str +6, Con +5
**Skills** :: Athletics +6, Intimidation +5
**Senses** :: Passive Perception 10
**Languages** :: Common
**Challenge** :: 5 (1,800 XP)
___
### Actions
***Multiattack.*** Two longsword attacks or one longsword + gauntlet bash.

***Longsword.*** *Melee Weapon Attack:* +6 to hit, reach 5 ft., one target. *Hit:* 7 (1d8 + 3) slashing damage, or 8 (1d10 + 3) if used with two hands.

***Gauntlet Bash.*** *Melee Weapon Attack:* +6 to hit, reach 5 ft., one target. *Hit:* 5 (1d4 + 3) bludgeoning damage, and the target must succeed on a DC 14 Strength save or be knocked prone.

***Rallying Cry (1/Short Rest).*** Allies within 30 ft. gain 10 temporary HP.
}}

**Role:** Royal guard captain  
**Location:** Thornwood pursuit

## Quest 1.4: The Black Ledger

{{monster,frame
## Lord Pembroke
*Medium humanoid (human), lawful evil*
___
**Armor Class** :: 15 (glamoured chain shirt)
**Hit Points** :: 66 (12d8 + 12)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|12 (+1)|14 (+2)|13 (+1)|16 (+3)|12 (+1)|17 (+3)|
___
**Saving Throws** :: Int +5, Cha +5
**Skills** :: Deception +7, Insight +5, Persuasion +7
**Senses** :: Passive Perception 11
**Languages** :: Common, Elvish, Infernal
**Challenge** :: 4 (1,100 XP)
___
***Political Connections.*** Can call upon guards and allies.

***Blackmail.*** Knows secrets, can use as leverage.
### Actions
***Rapier.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 6 (1d8 + 2) piercing damage.

***Command (3/Day).*** DC 13 Wis save.

***Counterspell (2/Day).*** 3rd level.
}}

**Role:** Corrupt nobleman  
**Location:** Pembroke Estate

{{monster,frame,wide
## Master Thief "Whisper"
*Small humanoid (halfling), neutral*
___
**Armor Class** :: 16 (studded leather + Dex)
**Hit Points** :: 54 (12d6 + 12)
**Speed** :: 25 ft.
![Master Thief Whisper](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/master-thief-whisper.jpg){width:200px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|19 (+4)|13 (+1)|14 (+2)|12 (+1)|11 (+0)|
___
**Saving Throws** :: Dex +7, Int +5
**Skills** :: Acrobatics +7, Perception +4, Sleight of Hand +10, Stealth +10
**Senses** :: Passive Perception 14
**Languages** :: Common, Halfling, Thieves' Cant
**Challenge** :: 5 (1,800 XP)
___
***Sneak Attack.*** +4d6 damage when has advantage.

***Cunning Action.*** Bonus action Dash, Disengage, or Hide.

***Evasion.*** No damage on successful Dex save.

***Halfling Luck.*** Reroll 1s on attack rolls, ability checks, and saving throws.
### Actions
***Multiattack.*** Two shortsword attacks.

***Shortsword.*** *Melee Weapon Attack:* +7 to hit, reach 5 ft., one target. *Hit:* 7 (1d6 + 4) piercing damage plus 14 (4d6) sneak attack if conditions met.

***Hand Crossbow.*** *Ranged Weapon Attack:* +7 to hit, range 30/120 ft., one target. *Hit:* 7 (1d6 + 4) piercing damage, with poison option.

***Vanish (3/Day).*** Bonus action to hide even without cover.
}}

**Role:** Rival thief  
**Location:** Pembroke Estate (infiltration)
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

## Quest 1.5: The Trial

{{monster,frame
## Magistrate Helena Ravens
*Medium humanoid (human), lawful neutral*
___
**Armor Class** :: 14 (Magistrate's Robes of Office)
**Hit Points** :: 71 (13d8 + 13)
**Speed** :: 30 ft.![Magistrate Helena Ravens](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/kt-magistrate-helena-ravens.jpg){width:300px}

___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|12 (+1)|13 (+1)|18 (+4)|17 (+3)|15 (+2)|
___
**Saving Throws** :: Int +7, Wis +6
**Skills** :: History +10, Insight +9, Investigation +10, Persuasion +5
**Senses** :: Passive Perception 13
**Languages** :: Common, Dwarvish, Elvish, Draconic
**Challenge** :: 5 (1,800 XP)
___
***Legal Authority.*** Can imprison, fine, or execute within jurisdiction.
### Spellcasting (7th-level Wizard)
Spell save DC 15, +7 to hit with spell attacks.
- **Cantrips:** *mage hand, message, prestidigitation*
- **1st (4 slots):** *detect magic, identify, shield*
- **2nd (3 slots):** *detect thoughts, zone of truth*
- **3rd (3 slots):** *counterspell, dispel magic, tongues*
- **4th (1 slot):** *arcane eye*
}}


**Role:** Judge, arbiter  
**Location:** Courthouse


{{monster,frame
## Prosecutor Brand
*Medium humanoid (human), lawful evil*
___
**Armor Class** :: 11 (robes)
**Hit Points** :: 55 (10d8 + 10)
**Speed** :: 30 ft.![Prosecutor Brand](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/kt-prosecutor-brand.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|12 (+1)|13 (+1)|16 (+3)|14 (+2)|18 (+4)|
___
**Skills** :: Deception +6, Intimidation +6, Persuasion +8
**Senses** :: Passive Perception 12
**Languages** :: Common, various
**Challenge** :: 4 (1,100 XP)
___
***Silver Tongue.*** Advantage on Persuasion checks in court.

***Rhetorical Master.*** Can impose disadvantage on opponent's Persuasion checks.
### Actions
***Dagger.*** *Melee or Ranged Weapon Attack:* +3 to hit, reach 5 ft. or range 20/60 ft., one target. *Hit:* 3 (1d4 + 1) piercing damage.

***Suggestion (3/Day).*** DC 14 Wis save.

***Vicious Mockery.*** DC 14 Wis save, 5 (2d4) psychic damage, disadvantage on next attack.
}}

**Role:** Antagonist prosecutor  
**Location:** Courthouse
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

## Act II NPCs

## Quest 2.1: The Recruiters

{{wide
### Commander Helena Dawnblade
*Medium humanoid (human), lawful neutral*

**Challenge:** 10 (5,900 XP)   ::
**Stats:** Use her stat block in Quest 2.1 (before Meeting 1). Her sword is the Dawnblade (Appendix B). ::

**Role:** Thaldros military commander, faction leader  
**Location:** Royal Military HQ
}}


{{wide
### Envoy Marcus Valen
*Medium humanoid (human), chaotic good*

**Challenge:** 6 (2,300 XP)   ::
**Stats:** Use his stat block in Quest 2.1 (Meeting 2). ::

**Role:** Aethorian envoy to the frontier rebels, faction leader  
**Location:** Wayward Inn, Crossroads (Quest 2.1)
}}
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{monster,frame,wide
## Corvus Blackwood (Base Form)
*Medium humanoid (human), chaotic neutral*
___
**Armor Class** :: 13 (16 with *mage armor*)
**Hit Points** :: 99 (18d8 + 18)
**Speed** :: 30 ft.![Corvus Blackwood](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-corvus-blackwood.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|16 (+3)|12 (+1)|20 (+5)|14 (+2)|16 (+3)|
___
**Saving Throws** :: Int +9, Wis +6
**Skills** :: Arcana +13, History +13, Insight +6, Investigation +9, Persuasion +7
**Damage Resistances** :: psychic
**Senses** :: Passive Perception 12
**Languages** :: Common, Draconic, Elvish, Abyssal, Celestial, Primordial
**Challenge** :: 9 (5,000 XP)
___
***Arcane Recovery (1/Day).*** Recovers spell slots during short rest (up to 9 levels).

***Portent (3/Day).*** Replaces any roll with pre-rolled d20.

***Spell Mastery.*** Casts *detect magic* and *mage armor* at will.

***Ancient Artifact.*** Carries World-Splitter Component #1.
### Actions
***Quarterstaff.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 3 (1d6) bludgeoning damage, or 4 (1d8) if used with two hands.
### Spellcasting
Spell save DC 17, +9 to hit. Spells prepared as in his Quest 2.1 block.
}}

**Role:** Unbound leader, major antagonist  
**Location:** Hidden sanctum

**Component Variants:**
- **CR 9:** Base form (1 Component)
- **CR 11:** Powered by 2 Components (see Quest 2.3)
- **CR 13:** Ascended with all 5 Components (see Quest 2.5)
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

## Quest 2.2: The First Mission

{{monster,frame,wide
## General Marcus Thorne
*Medium humanoid (human), lawful evil*
___
**Armor Class** :: 19 (plate armor +1)
**Hit Points** :: 105 (14d8 + 42)
**Speed** :: 30 ft.![General Marcus Thorne](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/kt-general-marcus-thorne.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|18 (+4)|13 (+1)|16 (+3)|13 (+1)|14 (+2)|15 (+2)|
___
**Saving Throws** :: Str +7, Con +6
**Skills** :: Athletics +7, History +4, Insight +5, Intimidation +5, Perception +5
**Senses** :: Passive Perception 15
**Languages** :: Common, Dwarvish
**Challenge** :: 7 (2,900 XP)
___
***Battle Veteran.*** Advantage on saves vs fear.

***Action Surge.*** Extra action (1/short rest).

***Second Wind.*** Heal 1d10+14 (1/short rest).
### Actions
***Multiattack.*** Three longsword attacks or two attacks + tactical command.

***Longsword +1.*** *Melee Weapon Attack:* +8 to hit, reach 5 ft., one target. *Hit:* 9 (1d8 + 5) slashing damage, or 10 (1d10 + 5) if used with two hands.

***Heavy Crossbow.*** *Ranged Weapon Attack:* +4 to hit, range 100/400 ft., one target. *Hit:* 6 (1d10 + 1) piercing damage.

***Commander's Strike.*** Ally makes weapon attack as reaction.

***Rally.*** Ally gains 1d8+2 temp HP.
}}

**Role:** Thaldros defector, informant; a war criminal (Riverside) trying to redeem himself  
**Location:** Border region
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

## Quest 2.3: The Double Cross

{{monster,frame,wide
## Captain Sarah Vale
*Medium humanoid (human), neutral good*
___
**Armor Class** :: 16 (breastplate)
**Hit Points** :: 58 (9d8 + 18)
**Speed** :: 30 ft.![Captain Sarah Vale](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/kt-captain-sarah-vale.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|15 (+2)|14 (+2)|14 (+2)|12 (+1)|13 (+1)|14 (+2)|
___
**Saving Throws** :: Str +4, Con +4
**Skills** :: Athletics +4, Insight +3, Perception +3, Persuasion +4
**Senses** :: Passive Perception 13
**Languages** :: Common
**Challenge** :: 3 (700 XP)
___
***Combat Veteran.*** Advantage on saves vs fear.

***Second Wind (Recharge 5-6).*** Heal 1d10+9 as bonus action.
### Actions
***Multiattack.*** Two longsword attacks.

***Longsword.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 6 (1d8 + 2) slashing damage.

***Heavy Crossbow.*** *Ranged Weapon Attack:* +4 to hit, range 100/400 ft., one target. *Hit:* 7 (1d10 + 2) piercing damage.
}}

**Role:** Thaldros informant (if Thaldros path)  
**Location:** Thaldros military

{{monster,frame,wide
## Julia Redwind
*Medium humanoid (human), neutral good*
___
**Armor Class** :: 15 (studded leather)
**Hit Points** :: 52 (8d8 + 16)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|12 (+1)|16 (+3)|14 (+2)|14 (+2)|13 (+1)|15 (+2)|
___
**Saving Throws** :: Dex +5, Int +4
**Skills** :: Deception +6, Insight +5, Investigation +4, Perception +5, Stealth +7
**Senses** :: Passive Perception 15
**Languages** :: Common, Dwarvish, Elvish
**Challenge** :: 3 (700 XP)
___
***Cunning Action.*** Bonus action to Dash, Disengage, or Hide.

***Sneak Attack (1/Turn).*** +2d6 damage when advantaged.
### Actions
***Multiattack.*** Two shortsword attacks.

***Shortsword.*** *Melee Weapon Attack:* +5 to hit, reach 5 ft., one target. *Hit:* 6 (1d6 + 3) piercing damage.

***Hand Crossbow.*** *Ranged Weapon Attack:* +5 to hit, range 30/120 ft., one target. *Hit:* 6 (1d6 + 3) piercing damage.
}}

**Role:** Aethoria informant (if Aethoria path)  
**Location:** Republican intelligence
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{wide
### Elara Corvus
*Medium humanoid (human), chaotic good*

![Elara Corvus](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-elara-prophet.jpg){width:300px}

**Stats:** Use her stat block in Quest 2.3 (The Informant). ::

**Role:** Corvus's daughter, potential ally  
**Location:** Various

*NOTE: She has significantly more powerful versions in Act III*

## Quest 2.4: The Heist
}}
{{monster,frame,wide
## Razor (Master Thief)
*Medium humanoid (human), neutral*
___
**Armor Class** :: 16 (studded leather + Dex)
**Hit Points** :: 78 (12d8 + 24)
**Speed** :: 40 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|11 (+0)|18 (+4)|14 (+2)|13 (+1)|12 (+1)|10 (+0)|
___
**Saving Throws** :: Dex +7, Int +4
**Skills** :: Acrobatics +10, Perception +4, Sleight of Hand +10, Stealth +10
**Senses** :: Passive Perception 14
**Languages** :: Common, Thieves' Cant
**Challenge** :: 8 (3,900 XP)
___
***Sneak Attack.*** +4d6 damage when has advantage.

***Assassinate.*** Advantage on attacks vs creatures that haven't acted, surprise attacks are crits.

***Evasion.*** No damage on successful Dex save, half on failure.
### Actions
***Multiattack.*** Two shortsword attacks.

***Shortsword.*** *Melee Weapon Attack:* +7 to hit, reach 5 ft., one target. *Hit:* 7 (1d6 + 4) piercing damage plus 14 (4d6) sneak attack if conditions met.

***Hand Crossbow.*** *Ranged Weapon Attack:* +7 to hit, range 30/120 ft., one target. *Hit:* 7 (1d6 + 4) piercing damage, with poison option.
}}

**Role:** Rival heist team leader  
**Location:** Royal Vault
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{monster,frame,wide
## Brother Ash
*Medium humanoid (human), neutral evil*
___
**Armor Class** :: 14 (studded leather)
**Hit Points** :: 67 (9d8 + 27)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|14 (+2)|16 (+3)|11 (+0)|18 (+4)|13 (+1)|
___
**Saving Throws** :: Con +6, Wis +7
**Skills** :: Insight +7, Medicine +7, Religion +3
**Senses** :: Passive Perception 14
**Languages** :: Common
**Challenge** :: 7 (2,900 XP)
___
***Divine Eminence.*** +3 damage to cleric spells.
### Spellcasting (9th-level Cleric)
Spell save DC 15, +7 to hit with spell attacks.
- **Cantrips:** *sacred flame, thaumaturgy, toll the dead*
- **1st (4 slots):** *cure wounds, guiding bolt, shield of faith*
- **2nd (3 slots):** *hold person, spiritual weapon*
- **3rd (3 slots):** *dispel magic, spirit guardians*
- **4th (3 slots):** *banishment, guardian of faith*
- **5th (1 slot):** *flame strike*
### Actions
***Mace.*** *Melee Weapon Attack:* +5 to hit, reach 5 ft., one target. *Hit:* 5 (1d6 + 2) bludgeoning damage.

***Sacred Flame.*** DC 15 Dex save, 2d8 radiant damage on failed save.
}}


**Role:** Unbound priest  
**Location:** Royal Vault, later Act III

---

{{monster,frame,wide
## Vault Guardian
*Huge construct, unaligned*
___
**Armor Class** :: 19 (natural armor)
**Hit Points** :: 210 (20d12 + 80)
**Speed** :: 30 ft., fly 30 ft. (hover)![Vault Guardian](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/vault-guardian-golem.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|24 (+7)|10 (+0)|18 (+4)|6 (-2)|12 (+1)|1 (-5)|
___
**Damage Immunities** :: poison, psychic; bludgeoning, piercing, slashing from nonmagical attacks
**Condition Immunities** :: charmed, exhaustion, frightened, paralyzed, petrified, poisoned
**Senses** :: darkvision 120 ft., tremorsense 60 ft., passive Perception 11
**Languages** :: understands Common but doesn't speak
**Challenge** :: 10 (5,900 XP)
___
***Immutable Form.*** Immune to form-altering effects.

***Magic Resistance.*** Advantage on saves vs spells.

***Magic Weapons.*** Attacks are magical.

***Antimagic Vulnerability.*** *Dispel magic* (DC 19) shuts it down for 1 minute.
### Actions
***Multiattack.*** Two slams OR one slam + force beam.

***Slam.*** *Melee Weapon Attack:* +11 to hit, reach 10 ft., one target. *Hit:* 25 (4d8 + 7) bludgeoning damage.

***Force Beam.*** *Ranged Spell Attack:* +11 to hit, range 120 ft., one target. *Hit:* 27 (6d8) force damage, and the target must succeed on a DC 19 Strength save or be pushed 20 feet.

***Alarm (Recharge 5-6).*** Sounds vault-wide alarm, 20 guards arrive in 5 rounds.

***Vault Lockdown (1/Day).*** Seals all exits for 10 minutes, no teleportation within vault.
}}

**Role:** Royal Vault defender  
**Location:** Vault of Whispers (Quest 2.2-U); Royal Vault Level 5 (Quest 2.4)
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

## Quest 2.5: The Breaking Point

**Corvus Blackwood Variants:** ::
- **CR 11 (2 Components):** See Quest 2.3 for complete stat block
- **CR 13 (5 Components - Ascended):** See Quest 2.5 final battle for complete stat block

## Act III NPCs

## Quest 3.1: The Peacekeepers

### **Captain Marcus Stone**
*Medium humanoid (human), lawful neutral*

**Role:** Thaldros border captain  ::
**Challenge:** 3 (700 XP)   ::
**Location:** Judgment Border ::

**Stats:** Knight (SRD 5.1, Appendix: NPCs) with added: ::
- **Nervous Disposition:** Disadvantage on Deception to hide guilt
- **Border Authority:** Can command guards at checkpoint

### **Lieutenant Sara Brightwind**
*Medium humanoid (human), lawful good*

**Role:** Frontier border officer   ::
**Challenge:** 3 (700 XP)   ::
**Location:** Judgment Border ::

**Stats:** Veteran (SRD 5.1, Appendix: NPCs) with: ::
- **Righteous Fury:** Advantage on attacks when defending innocents
- **Republican Ideals:** Passionate about justice

### **Admiral Viktor Seaworth**
*Medium humanoid (human), lawful neutral*

**Role:** Thaldros naval commander   ::
**Challenge:** 3 (700 XP)   ::
**Location:** Port Myrthen ::

**Stats:** Knight (SRD 5.1, Appendix: NPCs) with naval command abilities ::

### **Diplomat Chen Aldermist**
*Medium humanoid (human), lawful neutral*

**Role:** Aethoria diplomat   ::
**Challenge:** 3 (700 XP)   ::
**Location:** Port Myrthen ::

**Stats:** Use his stat block in the GM Guide (Part IV: NPCs) ::

## Quest 3.2: The Underground

{{monster,frame
## Elise "The Reaper" Thornwood
*Medium humanoid (human), chaotic evil*
___
**Armor Class** :: 17 (studded leather + Dex)
**Hit Points** :: 135 (18d8 + 54)
**Speed** :: 40 ft.
![Elise Thornwood](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/bc-elise-thornwood-reaper.jpg){width:270px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|20 (+5)|16 (+3)|14 (+2)|15 (+2)|12 (+1)|
___
**Saving Throws** :: Dex +9, Wis +6
**Skills** :: Acrobatics +9, Insight +6, Perception +10, Stealth +13, Survival +6
**Senses** :: Passive Perception 20
**Languages** :: Common, Thieves' Cant
**Challenge** :: 9 (5,000 XP)
___
***Assassinate.*** Advantage on attacks vs creatures that haven't acted, surprise attacks are crits.

***Evasion.*** No damage on successful Dex save, half on failure.

***Sneak Attack.*** +5d6 damage when has advantage.

***Action Surge.*** Extra action (Recharge after short rest).
### Actions
***Multiattack.*** Three scimitar or longbow attacks.

***Scimitar +2.*** *Melee Weapon Attack:* +11 to hit, reach 5 ft., one target. *Hit:* 10 (1d6 + 7) slashing damage plus 17 (5d6) sneak attack if conditions met.

***Longbow +1.*** *Ranged Weapon Attack:* +10 to hit, range 150/600 ft., one target. *Hit:* 10 (1d8 + 6) piercing damage plus 17 (5d6) sneak attack if conditions met.

***Shadow Step (Recharge 5-6).*** Bonus action, teleport 60 ft. to dim light/darkness.
}}
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

**Role:** Red Wolf's sister, Cell Beta leader  
**Location:** Thornwood Ruins

**Personality:**
- Seeks revenge if PCs killed Red Wolf
- Nihilistic if PCs helped Red Wolf (sister still lost)
- Death wish, fights to the death
- Mention Red Wolf = disadvantage on Wis saves for 1 round

{{monster,frame,wide
## The Prophet (Elara Corvus Ascended)
*Medium humanoid (human), chaotic neutral*
___
**Armor Class** :: 16 (*mage armor*; 13 without)
**Hit Points** :: 157 (21d8 + 63)
**Speed** :: 30 ft., fly 30 ft. (Component fragment)![The Prophet](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-prophet-elara-ascended.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|16 (+3)|16 (+3)|20 (+5)|16 (+3)|18 (+4)|
___
**Saving Throws** :: Int +9, Wis +7, Cha +8
**Skills** :: Arcana +13, History +13, Insight +7, Persuasion +8
**Damage Resistances** :: psychic
**Senses** :: truesight 60 ft., passive Perception 13
**Languages** :: All
**Challenge** :: 12 (8,400 XP)
___
***Component Fragment.*** Possesses a shard of Component #4 (the Stone Crown).

***Reality Sense.*** Detects magical deception within 120 ft.

***Legendary Resistance (2/Day).*** Choose to succeed on failed save.
### Innate Spellcasting (Int, spell save DC 17, +9 to hit)
- **At will:** *detect magic, mage hand, prestidigitation, shocking grasp*
- **3/day each:** *counterspell, dispel magic, fireball, fly, greater invisibility*
- **1/day each:** *chain lightning, disintegrate, forcecage, plane shift*
### Actions
***Multiattack.*** Three reality beam attacks OR cast spell + beam.

***Reality Beam.*** *Ranged Spell Attack:* +9 to hit, range 120 ft., one target. *Hit:* 22 (5d8) force damage, and target must make DC 17 Wis save or be stunned until end of her next turn.

***Reshape Minor Reality (Recharge 5-6).*** 30-ft. cube, terrain transforms as desired, lasts 1 minute.

***Component Pulse (1/Day).*** 60-ft. radius, DC 17 Con save, 8d8 psychic damage + paralyzed 1 minute (save ends at end of each turn).
### Legendary Actions
The Prophet can take 2 legendary actions:

***Teleport.*** Teleport up to 60 feet.

***Cast Cantrip.*** Cast cantrip.

***Reality Warp (Costs 2).*** Use Reshape Minor Reality if available.
}}

**Role:** Cell Gamma leader, major boss  
**Location:** Vault of Whispers (Cell Gamma headquarters)
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

## Quest 3.3: The Alliance

{{monster,frame,wide
## The Dread King
*Medium undead, neutral evil*
___
**Armor Class** :: 20 (natural armor + magic)
**Hit Points** :: 285 (30d8 + 150)
**Speed** :: 30 ft.![The Dread King](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-dread-king-undead-throne.jpg){width:300px}
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|11 (+0)|16 (+3)|20 (+5)|22 (+6)|18 (+4)|18 (+4)|
___
**Saving Throws** :: Con +11, Int +12, Wis +10
**Skills** :: Arcana +18, History +12, Insight +10, Perception +10
**Damage Resistances** :: cold, lightning, necrotic
**Damage Immunities** :: poison; bludgeoning, piercing, slashing from nonmagical attacks
**Condition Immunities** :: charmed, exhaustion, frightened, paralyzed, poisoned
**Senses** :: truesight 120 ft., passive Perception 20
**Languages** :: All
**Challenge** :: 18 (20,000 XP)
___
***Legendary Resistance (3/Day).*** Choose to succeed on failed save.

***Rejuvenation.*** Reforms in phylactery after 1d10 days unless phylactery destroyed.

***Turn Resistance.*** Advantage on saves vs Turn Undead.

***Phylactery.*** His crown, which he wears (see Quest 3.4 and The Dread Crown, Appendix B).
### Spellcasting (20th-level Wizard)
- **Cantrips (at will):** *mage hand, prestidigitation, ray of frost, chill touch*
- **1st (at will):** *detect magic, magic missile, shield*
- **2nd (at will):** *detect thoughts, mirror image, misty step*
- **3rd (3 slots):** *animate dead, counterspell, dispel magic, fireball*
- **4th (3 slots):** *blight, dimension door*
- **5th (3 slots):** *cloudkill, scrying*
- **6th (2 slots):** *circle of death, disintegrate, globe of invulnerability*
- **7th (2 slots):** *finger of death, plane shift, teleport*
- **8th (1 slot):** *dominate monster, power word stun*
- **9th (1 slot):** *power word kill, time stop*
### Actions
***Paralyzing Touch.*** *Melee Spell Attack:* +12 to hit, reach 5 ft., one target. *Hit:* 14 (3d6 + 4) cold damage, and the target must succeed on a DC 19 Con save or be paralyzed for 1 minute (save ends at end of each turn).

***Necrotic Bolt.*** *Ranged Spell Attack:* +12 to hit, range 120 ft., one target. *Hit:* 36 (8d8) necrotic damage.
### Legendary Actions
The Dread King can take 3 legendary actions:

***Cast Cantrip.*** Cast a cantrip.

***Paralyzing Touch (Costs 2).*** Make a Paralyzing Touch attack.

***Animate Dead (Costs 2).*** Raise 2d4 skeletons from nearby corpses.

***Cast Spell (Costs 3).*** Cast a spell using a spell slot.
}}

**Role:** Main antagonist, lich  
**Location:** Northern campaign, later Frozen Kingdom
{{pageNumber,auto}}
{{footnote Appendix A: Campaign NPCs}}
\page

{{monster,frame
## Necromancer Lords (6 total)
*Medium undead, neutral evil*
___
**Armor Class** :: 15 (Necromancer Lord's robes)
**Hit Points** :: 150 (20d8 + 60) each
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|14 (+2)|16 (+3)|20 (+5)|15 (+2)|14 (+2)|
___
**Saving Throws** :: Int +9, Wis +6
**Skills** :: Arcana +13, History +9
**Damage Resistances** :: cold, necrotic
**Damage Immunities** :: poison
**Condition Immunities** :: charmed, exhaustion, frightened, poisoned
**Senses** :: darkvision 120 ft., passive Perception 12
**Languages** :: All
**Challenge** :: 12 (8,400 XP)
___
### Spellcasting (15th-level Wizard, Necromancy)
- **At will:** *ray of frost, chill touch*
- **3/day:** *animate dead, blight, dimension door*
- **2/day:** *circle of death, cloudkill*
- **1/day:** *finger of death, power word pain*
### Actions
***Necrotic Touch.*** *Melee Spell Attack:* +9 to hit, reach 5 ft., one target. *Hit:* 18 (4d8) necrotic damage.

***Ray of Frost.*** *Ranged Spell Attack:* +9 to hit, range 60 ft., one target. *Hit:* 13 (3d8) cold damage, and the target's speed is reduced by 10 feet until the start of the lord's next turn.
### Legendary Actions
Each Necromancer Lord can take 2 legendary actions:

***Cast Cantrip.*** Cast a cantrip.

***Animate Dead.*** Raise 1d4 zombies from nearby corpses.

***Necrotic Burst (Costs 2).*** 20-ft. radius, 3d8 necrotic damage, DC 17 Con save for half.
}}

**Role:** Dread King's lieutenants  
**Location:** Dreadhost army

## Quest 3.4: The Unification

**The Dread King (Empowered, CR 19)**, Same as Quest 3.3 but with: ::
- **Learned Tactics:** Advantage on saves vs effects he experienced before
- **Frozen Domain:** Throne room is difficult terrain, DC 17 Con save each round or 3d6 cold
- **Phylactery Link:** Regenerates 20 HP per turn while within 60 ft of crown
- **Guardian Summons (1/Day):** Summons 2 Ice Golems (CR 10 each)

**Ice Golems** (summoned by Dread King). Full block in Appendix C (a Stone Golem with):
- **Cold Aura:** 10-ft. radius, 2d6 cold to creatures that start turn there
- **Ice Slam:** +10 to hit, 3d8+6 bludgeoning + 2d6 cold
- **Cold Breath (Recharge 5-6):** 30-ft. cone, DC 17 Con save, 45 (10d8) cold (half on success)

**Crown (Phylactery):** AC 20, 100 HP, resistance to all damage except radiant and force. It can be attacked at any time, but is easiest to destroy while the Dread King is "dead." ::

## Quest 3.5: The Mediator's Rest

*No new stat blocks - epilogue quest with NPC reunions*

## Quick Reference BY CR

**CR 2:** Lady Seraphine Vale   ::
**CR 3:** Elise Consortium, Marcus Blackwood, Captain Sarah Vale, Julia Redwind, Lieutenant Sara Brightwind, Captain Marcus Stone, Admiral Viktor Seaworth, Diplomat Chen Aldermist   ::
**CR 4:** Lord Pembroke, Prosecutor Brand   ::
**CR 5:** Varak Ironfist, Captain Aldric Thorne, Master Thief Whisper, Magistrate Ravens   ::
**CR 6:** Kael Shadowbane, Envoy Marcus Valen, Elara Corvus (base)   ::
**CR 7:** Red Wolf, Brother Ash, General Marcus Thorne   ::
**CR 8:** Razor   ::
**CR 9:** Elise "The Reaper" Thornwood, Corvus Blackwood (base)   ::
**CR 10:** Commander Dawnblade, Vault Guardian, Ice Golems   ::
**CR 11:** Corvus (2 Components)   ::
**CR 12:** The Prophet (Elara ascended), Necromancer Lords   ::
**CR 13:** Corvus (5 Components)   ::
**CR 18:** The Dread King   ::
**CR 19:** The Dread King (Empowered)   ::

# Appendix B: Magic Items

## Act I Items

## Quest 1.1: The Consortium Job

### **Elise's Glamoured Leather**
*Armor (leather), uncommon*

**AC:** 11 + Dex modifier   ::
**Attunement:** No ::

**Properties:** ::
- Appears as expensive noble clothing
- Can change appearance (minor illusion level)
- Advantage on Charisma (Deception) checks to appear wealthy

**Lore:** Commissioned by Elise Consortium for covert work. Allows her to move between high society and criminal underworld seamlessly. ::

**Location:** Worn by Elise, can be looted if she's defeated ::

**Value:** 350gp ::
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

### **Marcus's Family Shield**
*Armor (shield), rare*

**AC:** +2   ::
**Attunement:** No ::

**Properties:** ::
- Standard +2 shield
- Bears Blackwood family crest
- Proof of Marcus's noble heritage

**Lore:** Heirloom from Marcus Blackwood's family. Proves Blackwood blood to anyone who knows the old arms, though showing it to the authorities would be dangerous for a Blackwood. ::

**Location:** Marcus carries it ::

**Value:** 400gp (more as evidence) ::

## Quest 1.2: The Hunters

### **Kael's Poisoned Blades**
*Weapon (shortswords, pair), rare (requires attunement)*

**Damage:** 1d6 + Dex piercing   ::
**Properties:** Finesse, light, special ::

**Venom Reservoir:** Blade has 3 charges. As bonus action, expend 1 charge to coat blade with poison (lasts 1 minute). Next hit: DC 15 Con save, 3d6 poison damage (half on success). Regains 1d3 charges at dawn. ::

**Lore:** Kael's signature weapons. Each blade has hollow core containing concentrated venom. ::

**Location:** Wielded by Kael Shadowbane ::

**Value:** 2,500gp ::

### **Ring of Shadows**
*Ring, uncommon (requires attunement)*

**Properties:** ::
- +2 to Stealth checks
- Once per day: Cast *pass without trace* (self only)
- Shadows seem slightly deeper around wearer

**Lore:** Black Chains standard issue for senior members. ::

**Location:** Found in Black Chains treasure ::

**Value:** 750gp ::

## Quest 1.3: The Red Wolf

### **Red Wolf's Longbow**
*Weapon (longbow), very rare (requires attunement)*

**Damage:** 1d8 + 2 piercing   ::
**Range:** 150/600 ft   ::
**Properties:** Ammunition, heavy, two-handed, +2 ::

**Forest's Friend:** In forest terrain, attacks have advantage. Arrows make no sound when fired. ::

**Swift Shot:** Can use bonus action to make additional longbow attack (3/day). ::

**Lore:** Elara "Red Wolf" Thornwood's signature weapon. Carved from ancient oak, blessed by forest spirits. ::

**Location:** Wielded by Red Wolf ::

**Value:** 8,000gp ::

### **Cloak of the Thornwood**
*Wondrous item, rare (requires attunement)*

**AC:** No change   ::
**Properties:** ::
- Advantage on Stealth checks in natural terrain
- Can cast *pass without trace* (1/day)
- Resistance to poison damage
- Can communicate with plants as per *speak with plants* (1/day)

**Lore:** Red Wolf's iconic cloak. Woven from thornvines, grants connection to forest. ::

**Location:** Worn by Red Wolf ::

**Value:** 3,500gp ::

## Quest 1.4: The Black Ledger

### **Lord Pembroke's Signet Ring**
*Ring, uncommon*

**Properties:** ::
- Acts as noble seal (authentication)
- +2 to Charisma (Persuasion) checks with nobility
- Can cast *detect magic* at will

**Curse:** Wearer becomes increasingly arrogant. Wisdom save DC 12 each day or gain flaw: "I am better than common folk." ::

**Lore:** Pembroke family heirloom. Contains minor enchantment and major ego. ::

**Location:** Worn by Lord Pembroke ::

**Value:** 1,200gp ::

### **The Black Ledger** (Quest Objective)
*Wondrous item, uncommon*

**Properties:** ::
- Contains records of illegal transactions
- Magical lock (DC 18 Thieves' tools or *knock* spell)
- Opens for whoever wears Lord Pembroke's signet ring
- Self-destructs if wrong person opens (DC 15 Dex save, 4d6 fire)
- Worth 5,000gp as blackmail material

**Lore:** Evidence of widespread corruption. Pembroke's insurance policy and his doom. ::
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

**Location:** Hidden in Pembroke Estate vault ::

**Value:** 500gp (object), 5,000gp (information) ::

## Quest 1.5: The Trial

### **Magistrate's Robes of Office**
*Wondrous item, rare*

**AC:** 14   ::
**Properties:** ::
- +2 to Intelligence (Investigation) and Wisdom (Insight)
- Advantage on saves vs charm
- Can cast *zone of truth* (DC 13, 1/day)
- Can cast *detect thoughts* (DC 13, 1/day)

**Lore:** Enchanted robes given to senior magistrates. Help discern truth from lies. ::

**Location:** Worn by Magistrate Ravens (not lootable unless earned) ::

**Value:** 4,000gp ::

### **Scales of Justice** (Court Artifact)
*Wondrous item, legendary (not obtainable)*

**Properties:** ::
- Detects lies within 60 ft
- Lies told before them take real effort (harder, not impossible)
- Cannot be deceived by magic

**Lore:** Ancient artifact in courthouse. Ensures fair trials. Cannot be taken. ::

**Value:** Priceless (not for sale) ::

## Act II Items

## Quest 2.1: The Recruiters

### **The Dawnblade**
*Weapon (longsword), legendary (requires attunement by paladin)*

**Damage:** 1d8 + 2 slashing (1d10 + 2 two-handed)   ::
**Properties:** Versatile, +2, special ::

**Dawn's Light:** Blade sheds bright light 20 ft, dim light 20 ft beyond. Can be toggled on/off. ::

**Smite Enhancement:** Divine smite deals additional 1d8 radiant damage. ::

**Command Presence:** While wielding, allies within 30 ft gain +1 to attack rolls. ::

**Lore:** Commander Dawnblade's signature weapon, its pommel set with a ruby. Forged for first Thaldros Knight-Commander 300 years ago. ::

**Location:** Wielded by Commander Dawnblade (not obtainable unless she dies or gifts it) ::

**Value:** 45,000gp ::

### **Valen's Pendant of Eloquence**
*Wondrous item, rare (requires attunement)*

**Properties:** ::
- +2 to Charisma (Persuasion) checks
- Advantage on Charisma (Performance) when making speeches
- Can cast *charm person* (DC 14, 3/day)
- Can cast *suggestion* (DC 14, 1/day)

**Lore:** Gift from Aethoria's founders. Worn by all Harmony council leaders. Symbol of democratic ideals. ::

**Location:** Worn by Envoy Valen ::

**Value:** 3,000gp ::

### **World-Splitter Component #1**
*Artifact (fragment), artifact*

**Properties:** ::
- Grants +2 to Intelligence
- Can cast *detect thoughts* at will
- User can sense other Components within 10 miles
- **Corruption:** Each day attuned, make DC 15 Wis save or gain madness

**Lore:** One of five fragments of reality-warping artifact. Extremely dangerous. Corvus seeks all five. ::

**Location:** Carried by Corvus Blackwood from the start of Act II ::

**Value:** Incalculable (world-threatening) ::

## Quest 2.2: The First Mission

### **World-Splitter Component #2** (Unbound Quest)
*Artifact (divine fragment), artifact*

**Properties:** See Quest 2.2-U (New Items for Compendium): senses reality distortions within 1 mile, counts as a holy symbol, DC 14 Wisdom save each long rest against obsession, destroyed only by *disintegrate* or *wish*. ::

**Lore:** Second Component, sealed in the Vault of Whispers for twelve centuries. ::

**Location:** Vault of Whispers, Contested Lands (Unbound quest path, Quest 2.2-U) ::

**Value:** Incalculable (world-threatening) ::

### **General Thorne's Plate Armor +1**
*Armor (plate), rare*

**AC:** 19   ::
**Attunement:** No ::

**Properties:** ::
- Standard +1 plate armor
- Bears Thaldros military insignia
- Weight: 65 lbs

**Lore:** Standard issue for Thaldros generals. Well-crafted but not magical beyond enhancement. ::

**Location:** Worn by General Marcus Thorne ::

**Value:** 2,500gp ::
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

## Quest 2.3: The Double Cross

### **Infiltrator's Cloak**
*Wondrous item, rare (requires attunement)*

**Properties:** ::
- Advantage on Dexterity (Stealth) checks
- Can cast *invisibility* (self only, 1/day)
- Can change color to match surroundings (takes 1 minute)

**Lore:** Used by spies and informants. Perfect for those who betray powerful people. ::

**Location:** Can be purchased or found after exposing betrayals ::

**Value:** 3,200gp ::

## Quest 2.4: The Heist

### **World-Splitter Component #3** (Off-Screen Acquisition)
*Artifact (fragment), artifact*

**Properties:** Same as Component #1 but: ::
- Grants +2 to Constitution
- Can cast *death ward* (1/day, self only)
- **Corruption:** DC 15 Wis save daily

**Lore:** Third Component. Hidden in the drowned Deepwater vault beneath the Sundering Sea. Corvus's Unbound agents recovered it during Quest 2.3-2.4 events while PCs were occupied elsewhere. ::

**Location:** In Corvus's possession (acquired off-screen) ::

**Value:** Incalculable ::

**DM Note:** Players don't retrieve this Component. Corvus's cult secured it independently, demonstrating that the Unbound are active and capable even without PC involvement. This maintains tension and shows Corvus progressing toward his goal.


### **World-Splitter Component #4** (the Stone Crown)
*Artifact (fragment), artifact*

**Properties:** Same as Component #1 but: :: 
- Grants +2 to Wisdom (rather than Intelligence)
- Can cast *scrying* (1/day)
- **Corruption:** DC 16 Wis save daily

**Lore:** Fourth Component, the Stone Crown. King Aldric IV wears the Crown itself, set in his ceremonial helm, into battle in Quest 2.5. A shard broken off the Crown lies in the Royal Vault; the shard alone works as the Component Fragment (Act III Items). Everyone wants it. ::

**Location:** The shard: Royal Vault, pedestal in inner sanctum (Quest 2.4). The Crown: King Aldric IV's ceremonial helm (Quest 2.5) ::

**Value:** Incalculable ::

\column

### **Crown Jewels of Thaldros**
*Wondrous item set, legendary*

**Set includes:** ::
- Crown (headwear)
- Scepter (rod)
- Orb (wondrous item)

**Combined Properties (if wearing all three):** ::
- Advantage on Charisma checks with nobility
- Can cast *command* at will
- +3 to AC
- Immunity to being charmed

**Individual Items:** Each has minor benefits ::

**Lore:** Symbols of royal authority. Extremely valuable, extremely recognizable. ::

**Location:** Royal Vault ::

**Value:** 50,000gp (set), but selling would be nearly impossible ::

### **Defender Longsword**
*Weapon (longsword), legendary (requires attunement)*

**Damage:** 1d8 + 3 slashing (1d10 + 3 two-handed)   ::
**Properties:** Versatile, +3 ::

**Defensive Stance:** As bonus action, transfer some/all attack bonus to AC bonus. Example: +1 to attacks, +2 to AC. ::

**Lore:** A well-known magic sword. In Royal Vault collection. ::

**Location:** Royal Vault, display case ::

**Value:** 24,000gp ::

### **Staff of Power**
*Staff, very rare (requires attunement by sorcerer, warlock, or wizard)*

**Properties:** ::
- +2 to spell attack rolls
- +2 to AC
- +2 to saving throws
- Contains 20 charges for spells
- Can break as retributive strike (up to 160 force damage; see SRD 5.1)

**Lore:** One of most powerful staves. In Royal Vault. ::

**Location:** Royal Vault, secured case ::

**Value:** 40,000gp ::
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

### **Ring of Spell Storing**
*Ring, rare (requires attunement)*

**Properties:** ::
- Stores up to 5 levels of spells
- Anyone can cast stored spells
- Recharge by casting into ring

**Lore:** Useful for non-casters or spell-sharing. Royal Vault collection. ::

**Location:** Royal Vault ::

**Value:** 6,000gp ::

### **Cloak of Invisibility**
*Wondrous item, legendary (requires attunement)*

**Properties:** ::
- Can cast *invisibility* (self only) at will
- No concentration required
- Lasts until attack or cast spell

**Lore:** One of rarest magical items. Royal Vault's prize. ::

**Location:** Royal Vault, heavily guarded case ::

**Value:** 75,000gp (incalculable in practice) ::

---

### **Amulet of Health**
*Wondrous item, rare (requires attunement)*

**Properties:** ::
- Constitution becomes 19 (if lower)
- Advantage on Constitution saves vs poison

**Lore:** Simple but powerful. Royal Vault. ::

**Location:** Royal Vault ::

**Value:** 8,000gp ::


### **Belt of Giant Strength (Frost)**
*Wondrous item, very rare (requires attunement)*

**Properties:** ::
- Strength becomes 23
- Can lift/carry as if Huge creature

**Lore:** Makes wearer incredibly strong. Royal Vault. ::

**Location:** Royal Vault ::

**Value:** 10,000gp ::

## Quest 2.5: The Breaking Point

### **World-Splitter Component #5**
*Artifact (fragment), artifact*

**Properties:** Same as Component #1 but: ::
- Grants +2 to Charisma
- Can cast *command* at will (DC 17)
- **Corruption:** DC 17 Wis save daily

**Lore:** Fifth and final Component, the Storm Eye. The rebels took it from the Aethorian Guardians; the rebel general carries it as a protective talisman and doesn't know its true nature. During the climactic battle, players may steal it for Corvus or claim it for themselves. ::

**Location:** Worn by the rebel general (commander of the frontier rebels) ::

**Value:** Incalculable ::

**DM Note:** Along with Component #4 (the Stone Crown, in King Aldric IV's ceremonial helm), this represents the final pieces Corvus needs. Players can obtain both during the battle chaos in Quest 2.5, or prevent Corvus from ever completing the set.

## Act III Items

## Quest 3.2: The Underground

### **Elise's Scimitars of Vengeance**
*Weapon (scimitar), rare (requires attunement), pair*

**Damage:** 1d6 + 2 slashing each   ::
**Properties:** Finesse, light, +2 ::

**Paired Fighting:** When dual-wielding these scimitars, gain +1 AC. ::

**Vengeance Strike:** Once per turn, if you hit same creature with both scimitars, deal additional 2d6 psychic damage (represents rage). ::

**Lore:** Elise Thornwood's weapons. Forged after Red Wolf's capture/death. Each strike channels her fury. ::

**Location:** Wielded by Elise "The Reaper" Thornwood ::

**Value:** 4,000gp (pair) ::

### **Component Fragment** (from Prophet's defeat)
*Artifact fragment, artifact*

**Properties:** ::
- Shard of Component #4 (the Stone Crown)
- Grants +1 to Intelligence or Wisdom (choice)
- Can cast *detect magic* at will
- **Corruption:** DC 13 Wis save daily or gain paranoia

**Lore:** Broken piece of Component. Less powerful than full Component but still dangerous. ::

**Location:** Recovered after defeating The Prophet ::

**Value:** 15,000gp (dangerous to possess) ::
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

## Quest 3.3: The Alliance

### **The Dread King's Staff**
*Staff, legendary (requires attunement by spellcaster)*

**Properties:** ::
- +3 to spell attack rolls and save DC
- **Necrotic Mastery:** Necromancy spells deal extra 2d8 necrotic damage
- **Animate Legion (1/Day):** Cast *animate dead* at 9th level (creates 13 undead)
- **Death's Touch:** Melee attack +10 to hit, 4d6 + 4 necrotic damage

**Curse:** Each use of Animate Legion requires DC 17 Wisdom save or gain 1 level of exhaustion (necrotic corruption). ::

**Lore:** The Dread King's personal staff. Carved from darkwood, capped with obsidian skull. Radiates necromantic power. ::

**Location:** Wielded by The Dread King, obtained after his first defeat ::

**Value:** 65,000gp (if anyone would buy cursed lich artifact) ::

### **Necromancer Lord's Robes**
*Wondrous item, rare (requires attunement by spellcaster)*

**AC:** 13 + Dex modifier   ::
**Properties:** ::
- +1 to spell attack rolls and save DC for necromancy spells
- Resistance to necrotic damage
- Can cast *speak with dead* (1/day)

**Lore:** Worn by Dread King's lieutenants. Each robe is stitched from burial shrouds. ::

**Location:** Looted from defeated Necromancer Lords ::

**Value:** 4,000gp each ::

## Quest 3.4: The Unification

### **The Dread Crown** (Phylactery)
*Artifact, artifact (cursed)*

**Do Not Wear** ::

**Properties:** ::
- +4 to Intelligence, Wisdom, and Charisma
- Can cast *detect thoughts* at will
- Can cast *dominate person* (DC 19, 3/day)
- **Immortality:** Wearer does not age

**Curse:** Wearing crown begins transformation into lich. Takes 1 year. Process is irreversible after 1 month. Wearer's alignment shifts to evil. ::

**Special:** This IS The Dread King's phylactery. While intact, he reforms after death. Must be destroyed to kill him permanently. ::

**Destruction:** Can only be destroyed by: ::
1. Dealing 100 damage (resist all but radiant/force)
2. Casting *disintegrate* successfully
3. Throwing into volcano or similar

**When it breaks:** It releases 10d10 radiant damage in a 30-foot radius. ::

**Lore:** The Dread King's crown IS his phylactery. He wears his own soul-prison, ensuring it's always with him. ::

**Location:** On The Dread King's head, even when "dead" ::

**Value:** Priceless but too dangerous to use ::

**DM Note:** If PCs wear this, it's a campaign-ending mistake. Warn them clearly. ::

### **Ice Golem Heart**
*Wondrous item, rare*

**Properties:** ::
- Resistance to cold damage
- Immunity to exhaustion from cold environments
- **Frost Blast (1/day):** Cast *cone of cold* (save DC 16)

**Lore:** Crystalline heart from Ice Golem. Radiates constant cold. ::

**Location:** Harvested from defeated Ice Golems ::

**Value:** 3,500gp ::

### **Frozen Kingdom Treasures** (various)

**Ancient Gold Coins** ::
- Value: 5,000gp total
- Historical artifacts, worth more to collectors

**Frost-Touched Longsword** ::
- Weapon (longsword), uncommon
- +1 weapon
- Deals additional 1d4 cold damage
- Value: 750gp

**Ring of Warmth** ::
- Ring, uncommon
- Immunity to cold weather
- Resistance to cold damage
- Value: 1,000gp

**Cloak of the Frozen Wastes** ::
- Wondrous item, rare
- Advantage on saves vs cold effects
- Can cast *ice storm* (1/day, DC 15)
- Value: 2,800gp
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

## Quest 3.5: The Mediator's Rest

### **Peacekeepers' Badges**
*Wondrous item, rare (non-transferable)*

**Properties:** ::
- Symbol of office
- Grants authority across the realm, Crown and frontier alike
- +2 to Charisma (Persuasion) with officials
- Can request aid from Crown or frontier forces

**Lore:** Given to PCs as official Peacekeepers. Recognized throughout the United Realm of Thaldros. ::

**Location:** Formalised at the end of the campaign ::

**Value:** Priceless (cannot be sold, personal honor) ::

### **Monument Coins**
*Wondrous item, uncommon*

**Properties:** ::
- Commemorative coins with PCs' faces
- Collectors' items
- Each worth 100gp

**Lore:** Minted to honor the Peacekeepers. Sold throughout kingdom. PCs are literally on currency. ::

**Location:** Given as gifts at campaign end ::

**Value:** 100gp each (but sentimental value higher) ::

## Quick Reference Tables

## By Rarity

**Common:** ::
- None (campaign features above-common items)

**Uncommon:** ::
- Elise's Glamoured Leather (350gp)
- Ring of Shadows (750gp)
- Lord Pembroke's Signet Ring (1,200gp)
- The Black Ledger (500gp object)
- Frost-Touched Longsword (750gp)
- Ring of Warmth (1,000gp)
- Monument Coins (100gp)

**Rare:** ::
- Marcus's Family Shield (400gp)
- Kael's Poisoned Blades (2,500gp)
- Cloak of the Thornwood (3,500gp)
- Magistrate's Robes of Office (4,000gp)
- Valen's Pendant (3,000gp)
- General Thorne's Plate +1 (2,500gp)
- Infiltrator's Cloak (3,200gp)
- Ring of Spell Storing (6,000gp)
- Amulet of Health (8,000gp)
- Elise's Scimitars (4,000gp pair)
- Necromancer Lord's Robes (4,000gp)
- Ice Golem Heart (3,500gp)
- Cloak of Frozen Wastes (2,800gp)
- Peacekeepers' Badges (priceless)

**Very Rare:** ::
- Red Wolf's Longbow (8,000gp)
- Staff of Power (40,000gp)
- Belt of Giant Strength (10,000gp)

**Legendary:** ::
- The Dawnblade (45,000gp)
- Defender Longsword (24,000gp)
- Scales of Justice (unobtainable)
- Crown Jewels Set (50,000gp)
- Cloak of Invisibility (75,000gp)
- The Dread King's Staff (65,000gp)

**Artifacts:** ::
- World-Splitter Components (incalculable)
- The Dread Crown (priceless, cursed)
- Component Fragment (15,000gp)

## Cursed Items

**Minor Curses:** ::
- Lord Pembroke's Signet Ring (arrogance)

**Major Curses:** ::
- The Dread Crown (lich transformation - LETHAL)
- World-Splitter Components (madness/corruption)
- Component Fragment (paranoia)
- Dread King's Staff (exhaustion)

## DM Notes

### **Item Balance:**

All items are within standard 5e power levels for their rarity. Nothing game-breaking except intentionally dangerous artifacts.

### **Artifact Warnings:**

- **World-Splitter Components:** Campaign plot items, extremely dangerous
- **The Dread Crown:** Will turn PC into lich, warn players clearly
- **Dread King's Staff:** Cursed, but usable with caution

### **Treasure Philosophy:**

Items support campaign themes:
- Act I: Survival tools
- Act II: Power symbols
- Act III: Legend-tier rewards
{{pageNumber,auto}}
{{footnote Appendix B: Magic Items}}
\page

# Appendix C: Monsters

## Standard Monsters Used

**These are from the SRD 5.1, used throughout campaign:**

**CR 0:** Commoner (refugees, civilians)  
**CR 1/8:** Bandit, Cultist, Giant Rat, Guard, Mastiff (Pembroke's guard dogs use the block below), Noble  
**CR 1/4:** Skeleton, Zombie  
**CR 1/2:** Thug  
**CR 1:** Dire Wolf, Spy  
**CR 2:** Cult Fanatic, Priest  
**CR 3:** Knight, Veteran, Wight  
**CR 5:** Wraith  
**CR 8:** Assassin  
**CR 10:** Stone Golem (base of the Ice Golems)  
**CR 21:** Lich (base of the Dread King)  

**Used as-is from SRD, no modifications needed**

**Field Guide creatures** (use the Field Guide's blocks): Aethorian Militia (CR 1/4), Thaldros Soldier (CR 1/2), Royal Guard Elite (CR 5).

## Custom/Modified Monsters

## Act I Creatures
**War Refugees** (Quest 1.1), Use Commoner. If attacked, most flee. A few (1d6) try to defend with improvised weapons (+2 to hit, 1d4 damage).

{{monster,frame
## Consortium Enforcers
*Medium humanoid (human), neutral evil*
___
**Armor Class** :: 14 (studded leather)
**Hit Points** :: 22 (4d8 + 4)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|14 (+2)|12 (+1)|10 (+0)|10 (+0)|10 (+0)|
___
**Skills** :: Intimidation +2
**Senses** :: Passive Perception 10
**Languages** :: Common
**Challenge** :: 1/2 (100 XP)
___
***Pack Tactics.*** Advantage on attacks vs creature if ally within 5 ft.
### Actions
***Shortsword.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 5 (1d6 + 2) piercing damage.

***Light Crossbow.*** *Ranged Weapon Attack:* +4 to hit, range 80/320 ft., one target. *Hit:* 6 (1d8 + 2) piercing damage.
}}

**Role:** Elise Consortium's muscle  
**Encountered:** Optional; no quest places them. For four 1st-level characters, 2 are Medium, 3 Hard, 4 Deadly

{{monster,frame
## Black Chains Assassins
*Medium humanoid (human), lawful evil*
___
**Armor Class** :: 15 (studded leather)
**Hit Points** :: 44 (8d8 + 8)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|11 (+0)|17 (+3)|13 (+1)|12 (+1)|11 (+0)|10 (+0)|
___
**Skills** :: Acrobatics +5, Perception +2, Stealth +7
**Senses** :: Passive Perception 12
**Languages** :: Common, Thieves' Cant
**Challenge** :: 3 (700 XP)
___
***Sneak Attack (1/Turn).*** +2d6 damage when has advantage.

***Cunning Action.*** Bonus action Dash, Disengage, or Hide.
### Actions
***Multiattack.*** Two shortsword attacks.

***Shortsword.*** *Melee Weapon Attack:* +5 to hit, reach 5 ft., one target. *Hit:* 6 (1d6 + 3) piercing damage plus 7 (2d6) sneak attack if conditions met.

***Hand Crossbow.*** *Ranged Weapon Attack:* +5 to hit, range 30/120 ft., one target. *Hit:* 6 (1d6 + 3) piercing damage, and the target must succeed on a DC 12 Con save or take 7 (2d6) poison damage.
}}

**Role:** Kael's elite killers  
**Encountered:** Optional; no quest places them. One is Hard for four 2nd-level characters; use 2-3 at levels 4-5

{{monster,frame
## Thornwood Rangers
*Medium humanoid (human), chaotic good*
___
**Armor Class** :: 15 (studded leather)
**Hit Points** :: 32 (5d8 + 10)
**Speed** :: 35 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|13 (+1)|16 (+3)|14 (+2)|11 (+0)|14 (+2)|11 (+0)|
___
**Skills** :: Nature +2, Perception +4, Stealth +5, Survival +4
**Senses** :: Passive Perception 14
**Languages** :: Common
**Challenge** :: 2 (450 XP)
___
***Forest Camouflage.*** Advantage on Stealth in forest terrain.

***Guerrilla Tactics.*** Can take Hide action as bonus action in natural terrain.
### Actions
***Multiattack.*** Two weapon attacks.

***Longbow.*** *Ranged Weapon Attack:* +5 to hit, range 150/600 ft., one target. *Hit:* 7 (1d8 + 3) piercing damage.

***Shortsword.*** *Melee Weapon Attack:* +5 to hit, reach 5 ft., one target. *Hit:* 6 (1d6 + 3) piercing damage.
}}

**Role:** Red Wolf's guerrilla fighters  
**Encountered:** Optional; no quest places them (Quest 1.3 sets the Red Wolf's own escort). For four 3rd-level characters, 2-3 are Hard, 4 Deadly
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

{{monster,frame
## Royal Guard Elite
*Medium humanoid (any race), lawful neutral*
___
**Armor Class** :: 18 (plate armor)
**Hit Points** :: 52 (8d8 + 16)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|16 (+3)|11 (+0)|14 (+2)|11 (+0)|11 (+0)|15 (+2)|
___
**Saving Throws** :: Con +4, Wis +2
**Skills** :: Athletics +5, Intimidation +4, Perception +2
**Senses** :: Passive Perception 12
**Languages** :: Common
**Challenge** :: 5 (1,800 XP)
___
***Brave.*** Advantage on saves against being frightened.

***Royal Authority.*** Allied creatures within 10 ft. have advantage on saves against being frightened.
### Actions
***Multiattack.*** Two greatsword attacks.

***Greatsword.*** *Melee Weapon Attack:* +5 to hit, reach 5 ft., one target. *Hit:* 10 (2d6 + 3) slashing damage.

***Heavy Crossbow.*** *Ranged Weapon Attack:* +2 to hit, range 100/400 ft., one target. *Hit:* 5 (1d10) piercing damage.

***Leadership (Recharges after a Short or Long Rest).*** For 1 minute, whenever a nonhostile creature within 30 ft. makes an attack roll or saving throw, it can add a d4 (one Leadership die at a time).
### Reactions
***Parry.*** +2 AC against one melee attack that would hit.
}}

**Role:** Kingdom's best soldiers (Field Guide block)  
**Encountered:** Optional; no quest places them. For four 5th-level characters, 2 are Hard, 3 Deadly

{{monster,frame
## Pembroke's Guard Dogs
*Medium beast, unaligned*
___
**Armor Class** :: 12
**Hit Points** :: 11 (2d8 + 2)
**Speed** :: 40 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|13 (+1)|14 (+2)|12 (+1)|3 (-4)|12 (+1)|6 (-2)|
___
**Skills** :: Perception +3
**Senses** :: Passive Perception 13
**Languages** :: —
**Challenge** :: 1/4 (50 XP)
___
***Keen Hearing and Smell.*** Advantage on Perception using hearing/smell.

***Pack Tactics.*** Advantage on attacks if ally within 5 ft.
### Actions
***Bite.*** *Melee Weapon Attack:* +3 to hit, reach 5 ft., one target. *Hit:* 4 (1d6 + 1) piercing damage, and the target must succeed on a DC 11 Strength save or be knocked prone.
}}

**Role:** Estate security  
**Encountered:** 4 (Quest 1.4)

\column

## Act II Creatures

{{monster,frame
## Unbound Cultists
*Medium humanoid (various), chaotic neutral/evil*
___
**Armor Class** :: 10 (robes)
**Hit Points** :: 9 (2d8)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|10 (+0)|10 (+0)|10 (+0)|10 (+0)|10 (+0)|10 (+0)|
___
**Skills** :: Deception +2, Religion +2
**Senses** :: Passive Perception 10
**Languages** :: Common
**Challenge** :: 1/8 (25 XP)
___
***Fanatic.*** Advantage on saves vs fear.
### Actions
***Scimitar.*** *Melee Weapon Attack:* +2 to hit, reach 5 ft., one target. *Hit:* 3 (1d6) slashing damage.
### Reactions
***Sacrificial Strike.*** If reduced to 0 HP, can make one final attack as reaction.
}}

**Role:** Corvus's followers  
**Encountered:** Groups of 10-30 (Quests 2.1-2.5, Act III); where a quest says "Cultist stats", use this block or the SRD Cultist

{{monster,frame
## Unbound Fanatics
*Medium humanoid (human), chaotic evil*
___
**Armor Class** :: 13 (leather armor)
**Hit Points** :: 33 (6d8 + 6)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|14 (+2)|14 (+2)|12 (+1)|10 (+0)|14 (+2)|13 (+1)|
___
**Skills** :: Insight +4, Persuasion +3, Religion +2
**Senses** :: Passive Perception 12
**Languages** :: Common
**Challenge** :: 2 (450 XP)
___
***Dark Devotion.*** Advantage on saves vs charm and fear.

***Fanatic Fervor.*** Critical hits on 19-20.
### Spellcasting (4th-level Cleric)
Spellcasting ability is Wisdom (spell save DC 12, +4 to hit with spell attacks).
- **Cantrips:** *sacred flame, thaumaturgy*
- **1st (4 slots):** *command, inflict wounds*
- **2nd (3 slots):** *hold person, spiritual weapon*
### Actions
***Multiattack.*** Two melee attacks.

***Mace.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 5 (1d6 + 2) bludgeoning damage.

***Sacred Flame.*** DC 12 Dex save, 4 (1d8) radiant damage on failed save.
}}

**Role:** Elite Unbound fighters  
**Encountered:** 2-6 with cultist groups (Quest 2.4, Act III); Brother Ash's "CR 2" cultists in Quest 2.4, Quest 3.2's "Unbound Fanatics" and Corvus's summoned fanatics (Quest 2.3) use this block
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

{{monster,frame
## Thaldros Heavy Infantry
*Medium humanoid (human), lawful neutral*
___
**Armor Class** :: 16 (chain mail)
**Hit Points** :: 26 (4d8 + 8)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|15 (+2)|10 (+0)|14 (+2)|10 (+0)|10 (+0)|10 (+0)|
___
**Skills** :: Athletics +4
**Senses** :: Passive Perception 10
**Languages** :: Common
**Challenge** :: 1/2 (100 XP)
___
***Formation Fighting.*** +1 AC when in formation (3+ adjacent allies).
### Actions
***Longsword.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 6 (1d8 + 2) slashing damage.

***Pike.*** *Melee Weapon Attack:* +4 to hit, reach 10 ft., one target. *Hit:* 7 (1d10 + 2) piercing damage.

***Heavy Crossbow.*** *Ranged Weapon Attack:* +2 to hit, range 100/400 ft., one target. *Hit:* 5 (1d10) piercing damage.
}}

**Role:** Kingdom's soldiers  
**Encountered:** Large groups (20-100) (Quest 2.5, Act III)

{{monster,frame
## Aethorian Militia
*Medium humanoid, any alignment*
___
**Armor Class** :: 12 (leather armor)
**Hit Points** :: 9 (2d8)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|11 (+0)|14 (+2)|10 (+0)|10 (+0)|12 (+1)|11 (+0)|
___
**Skills** :: Stealth +4, Survival +3
**Senses** :: Passive Perception 11
**Languages** :: Common
**Challenge** :: 1/4 (50 XP)
___
***Guerrilla Fighter.*** Advantage on attacks when hidden or unseen by target.
### Actions
***Spear.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 5 (1d6 + 2) piercing damage.

***Sling.*** *Ranged Weapon Attack:* +4 to hit, range 30/120 ft., one target. *Hit:* 4 (1d4 + 2) bludgeoning damage.
}}

**Role:** Frontier rebel militia (Field Guide block)  
**Encountered:** Large groups (30-150) (Quest 2.5, Act III)

**Republican Veterans** (Quest 2.5, Act III), Use Veteran. Believe strongly in democracy, will die for cause. **CR:** 3 (700 XP).

**Thaldros Knights** (Quest 2.5, Act III): Use Knight. Often mounted on warhorses in battle. **CR:** 3 (700 XP).


## Act III Creatures

{{monster,frame
## Unbound Scouts
*Medium humanoid (human), neutral evil*
___
**Armor Class** :: 14 (studded leather)
**Hit Points** :: 16 (3d8 + 3)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|11 (+0)|15 (+2)|12 (+1)|12 (+1)|14 (+2)|10 (+0)|
___
**Skills** :: Nature +3, Perception +4, Stealth +4, Survival +4
**Senses** :: Passive Perception 14
**Languages** :: Common
**Challenge** :: 1/2 (100 XP)
___
***Keen Sight.*** Advantage on Perception using sight.
### Actions
***Shortsword.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 5 (1d6 + 2) piercing damage.

***Longbow.*** *Ranged Weapon Attack:* +4 to hit, range 150/600 ft., one target. *Hit:* 6 (1d8 + 2) piercing damage.
}}

**Role:** Cell Beta reconnaissance  
**Encountered:** Patrols of 4-6 (Quest 3.2)

---

{{monster,frame
## Unbound Assassins
*Medium humanoid (various), neutral evil*
___
**Armor Class** :: 15 (studded leather)
**Hit Points** :: 78 (12d8 + 24)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|11 (+0)|17 (+3)|14 (+2)|13 (+1)|11 (+0)|10 (+0)|
___
**Saving Throws** :: Dex +6, Int +4
**Skills** :: Acrobatics +6, Deception +3, Perception +3, Stealth +9
**Senses** :: Passive Perception 13
**Languages** :: Common, Thieves' Cant
**Challenge** :: 5 (1,800 XP)
___
***Assassinate.*** Advantage on attacks vs creatures that haven't acted, surprise attacks auto-crit.

***Sneak Attack.*** +3d6 when has advantage.

***Evasion.*** No damage on successful Dex save.
### Actions
***Multiattack.*** Two shortsword attacks.

***Shortsword.*** *Melee Weapon Attack:* +6 to hit, reach 5 ft., one target. *Hit:* 6 (1d6 + 3) piercing damage plus 10 (3d6) sneak attack if conditions met.

***Light Crossbow.*** *Ranged Weapon Attack:* +6 to hit, range 80/320 ft., one target. *Hit:* 7 (1d8 + 3) piercing damage, and the target must succeed on a DC 14 Con save or take 10 (3d6) poison damage.
}}

**Role:** Elite killers  
**Encountered:** Optional. Quest 2.4 as written uses two SRD Assassins (CR 8); use these instead for a lighter, larger rival team (2-4)
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

{{monster,frame
## Unbound High Priests
*Medium humanoid (human), chaotic evil*
___
**Armor Class** :: 14 (robes of protection)
**Hit Points** :: 65 (10d8 + 20)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|12 (+1)|12 (+1)|14 (+2)|13 (+1)|18 (+4)|14 (+2)|
___
**Saving Throws** :: Wis +7, Cha +5
**Skills** :: Insight +7, Religion +4
**Senses** :: Passive Perception 14
**Languages** :: Common
**Challenge** :: 5 (1,800 XP)
___
***Divine Eminence.*** +4 to cleric spell damage.
### Spellcasting (9th-level Cleric)
- **Cantrips:** *sacred flame, spare the dying, thaumaturgy*
- **1st (4 slots):** *cure wounds, inflict wounds, shield of faith*
- **2nd (3 slots):** *hold person, spiritual weapon*
- **3rd (3 slots):** *bestow curse, spirit guardians*
- **4th (3 slots):** *banishment, guardian of faith*
- **5th (1 slot):** *flame strike*
### Actions
***Mace.*** *Melee Weapon Attack:* +4 to hit, reach 5 ft., one target. *Hit:* 4 (1d6 + 1) bludgeoning damage.

***Sacred Flame.*** DC 15 Dex save, 2d8 radiant damage on failed save.
}}

**Role:** Cell Gamma leadership  
**Encountered:** Optional. Quest 3.2 as written uses six SRD Priests (CR 2) around the Prophet; swapping in these makes that fight about 1.6x Deadly, so use them only for a stronger party

## Undead Creatures (Act III)

### **Zombies** (Quest 3.3, 3.4)
*Medium undead, unaligned*

**Role:** Dreadhost basic troops  
**Challenge:** 1/4 (50 XP)  
**Encountered:** Hundreds

**Stats:** Use Zombie

**Special:** Part of The Dread King's horde, all collapse when he's permanently destroyed


### **Skeleton Warriors** (Quest 3.3, 3.4)
*Medium undead, lawful evil*

**Role:** Dreadhost warriors  
**Challenge:** 1/4 (50 XP)  
**Encountered:** Hundreds

**Stats:** Use Skeleton

**Special:** More organized than zombies, fight in formation

### **Wights** (Quest 3.3, 3.4)
*Medium undead, neutral evil*

**Role:** Dreadhost officers  
**Challenge:** 3 (700 XP)  
**Encountered:** Squads of 2-8 commanding zombies

**Stats:** Use Wight

**Special:** Command zombie units

### **Wraiths** (Quest 3.4)
*Medium undead, neutral evil*

**Role:** Frozen Kingdom guardians  
**Challenge:** 5 (1,800 XP)  
**Encountered:** Pack of 6

**Stats:** Use Wraith

**Special:** Former soldiers from ancient battle, might be negotiated with (hate Dread King)

{{monster,frame
## Skeleton Champions
*Medium undead, lawful evil*
___
**Armor Class** :: 16 (corroded plate)
**Hit Points** :: 58 (9d8 + 18)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|16 (+3)|14 (+2)|15 (+2)|6 (-2)|8 (-1)|5 (-3)|
___
**Damage Vulnerabilities** :: bludgeoning
**Damage Immunities** :: poison
**Condition Immunities** :: exhaustion, poisoned
**Senses** :: darkvision 60 ft., passive Perception 9
**Languages** :: understands Common but can't speak
**Challenge** :: 3 (700 XP)
___
***Undead Fortitude.*** If damage reduces to 0 HP, make DC 5+damage Con save, succeed = 1 HP instead, unless the damage is radiant or from a critical hit.
### Actions
***Multiattack.*** Two longsword attacks.

***Longsword.*** *Melee Weapon Attack:* +5 to hit, reach 5 ft., one target. *Hit:* 7 (1d8 + 3) slashing damage, or 8 (1d10 + 3) if used with two hands.

***Heavy Crossbow.*** *Ranged Weapon Attack:* +4 to hit, range 100/400 ft., one target. *Hit:* 7 (1d10 + 2) piercing damage.
}}

**Role:** Dread King's personal guard  
**Encountered:** 6 guarding throne room (Quest 3.4)
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

## Constructs

**Vault Guardian** (Quests 2.2-U and 2.4): see Appendix A for full stats. **Challenge:** 10 (5,900 XP).

{{monster,frame
## Ice Golems
*Large construct, unaligned*
___
**Armor Class** :: 17 (natural armor)
**Hit Points** :: 178 (17d10 + 85)
**Speed** :: 30 ft.
___
|  STR  |  DEX  |  CON  |  INT  |  WIS  |  CHA  |
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|22 (+6)|9 (-1)|20 (+5)|3 (-4)|11 (+0)|1 (-5)|
___
**Damage Immunities** :: cold, poison, psychic; bludgeoning, piercing, slashing from nonmagical attacks not made with adamantine
**Condition Immunities** :: charmed, exhaustion, frightened, paralyzed, petrified, poisoned
**Senses** :: darkvision 120 ft., passive Perception 10
**Languages** :: understands Common but can't speak
**Challenge** :: 10 (5,900 XP)
___
***Immutable Form.*** Immune to form-altering spells.

***Magic Resistance.*** Advantage on saves vs spells.

***Magic Weapons.*** Attacks are magical.

***Cold Aura.*** Creatures starting turn within 10 ft. take 2d6 cold damage.
### Actions
***Multiattack.*** Two slam attacks.

***Ice Slam.*** *Melee Weapon Attack:* +10 to hit, reach 5 ft., one target. *Hit:* 19 (3d8 + 6) bludgeoning damage plus 7 (2d6) cold damage.

***Cold Breath (Recharge 5-6).*** 30-ft. cone. DC 17 Con save, 45 (10d8) cold damage (half on success).
}}

**Role:** Frozen Kingdom guardians  
**Encountered:** 2 summoned by Dread King (Quest 3.4)

## Special Encounters

### **Dreadhost Army** (Quest 3.3)
*Mass combat abstraction*

**Initial Composition:**
- 10,000+ Zombies (CR 1/4)
- 600 Skeleton Warriors (CR 1/4)
- 50 Wights (CR 3)
- 6 Necromancer Lords (CR 12)
- The Dread King (CR 18)

**After each battle:** Grows by raising fallen enemies

**Tactics:** Mindless waves, necromancers raise dead, Dread King commands from rear

\column

## Quick Reference by CR
**CR 0:** War Refugees (Commoner)  
**CR 1/8:** Unbound Cultists, Guard  
**CR 1/4:** Aethorian Militia, Zombie, Skeleton, Pembroke's Guard Dogs  
**CR 1/2:** Consortium Enforcers, Thaldros Heavy Infantry, Thaldros Soldier, Unbound Scouts  
**CR 1:** Spy  
**CR 2:** Thornwood Rangers, Unbound Fanatics  
**CR 3:** Black Chains Assassins, Knight, Veteran, Wight, Skeleton Champions  
**CR 5:** Royal Guard Elite, Unbound Assassins, Unbound High Priests, Wraith  
**CR 10:** Vault Guardian, Ice Golems  
**CR 12:** Necromancer Lords  
**CR 18:** The Dread King  
**CR 19:** The Dread King (Empowered)  

## DM Notes

### **Monster Usage Guidelines:**

**Acts I-II:** Mix of humanoid enemies (guards, cultists, mercenaries)  
**Act II Finale:** Large-scale armies abstracted  
**Act III:** Mix of continued humanoids + undead threat  

### **Scaling Encounters:**

- **Low levels (1-5):** Use guards, cultists, bandits in groups of 4-8
- **Mid levels (6-11):** Knights, veterans, fanatics in groups of 2-6
- **High levels (11-15):** Elite enemies, undead hordes, boss monsters

### **Moral Complexity:**

Many "enemies" aren't evil:
- War refugees are innocents
- Frontier militia are fighting for freedom
- Thornwood rangers are freedom fighters
- Some cultists are desperate/misled

**Don't make all combats simple good vs evil**
{{pageNumber,auto}}
{{footnote Appendix C: Monsters}}
\page

# Appendix D: DM Quick Reference

### CAMPAIGN STRUCTURE

**Act I: Blood for Coin** (Levels 1-5) ::
- Quest 1.1: Welcome to Crossroads - Arrival, first contract, Iron Guild membership
- Quest 1.2: The Price of Loyalty - Two clients with opposite goals
- Quest 1.3: Blood Money - The contract on the Red Wolf: bandit or freedom fighter?
- Quest 1.4: The Black Ledger - Heist at Lord Pembroke's estate, Consortium corruption
- Quest 1.5: The Trial - Marcus's trial: justice, corruption, or chaos

**Act II: Power Plays** (Levels 6-10) ::
- Quest 2.1: The Recruiters - Three recruiters, allegiance choice
- Quest 2.2: The First Mission - First job for the chosen side (Convoy, Defector, or Component)
- Quest 2.3: The Double Cross - Your faction is betraying you: survive and decide
- Quest 2.4: The Heist - The Royal Vault, rival teams, what to take
- Quest 2.5: The Breaking Point - War begins or is prevented: five outcomes

**Act III: Empire of Ashes** (Levels 11-15) ::
- Quest 3.1: The Peacekeepers - Mediate three crises threatening the treaty
- Quest 3.2: The Underground - Hunt down the Unbound cells
- Quest 3.3: The Alliance - Unite the Crown and the frontier against the Dreadhost
- Quest 3.4: The Unification - Destroy the Dread King's phylactery, propose a lasting union
- Quest 3.5: The Mediator's Rest - One year later: legacy and endings

*Act III is written for the Peace Achieved outcome of Quest 2.5 (Path D). Tables that ended Act II on another path close the campaign with that path's epilogue at the end of Act II.*

## QUICK SESSION BREAKDOWN

### Quest 1.1: Welcome to Crossroads (Level 1, 1-2 sessions)
**Goal:** Complete a first contract, gain Iron Guild membership ::
**Key NPCs:** Varak Ironfist (CR 5), "Lucky" Finn (Veteran, CR 3), Mira Copperstone ::
**Encounters:** One of three contracts: Rat Problem (8 giant rats, CR 1/8), Debt Collection, Caravan Guard ::
**Rewards:** 50-75 gp, Iron Guild membership (if accepted) ::
**Key Decision:** Which contract, how to handle its moral choice, and whether to join the guild ::

### Quest 1.2: The Price of Loyalty (Level 2, 2-3 sessions)
**Goal:** Choose between competing clients with opposite goals ::
**Key NPCs:** Baron Darius Thornhill (Noble), Thomas Redwood, Elara Thornhill ::
**Encounters:** The other client's mercenaries ::
**Rewards:** 150-200 gp (varies), a permanent enemy, lasting consequences ::
**Key Decision:** Work for the Baron, work for Thomas, mediate, or refuse both ::

### Quest 1.3: Blood Money (Level 3, 2-3 sessions)
**Goal:** Eliminate the "bandit leader" terrorizing the trade routes, or discover the truth ::
**Key NPCs:** Elara "Red Wolf" Thornwood (CR 7), Captain Willem Hartstone (Veteran, CR 3), Merchant Consortium representatives ::
**Encounters:** The Red Wolf's camp, if attacked (she withdraws when bloodied; see the quest) ::
**Rewards:** 500 gp (base), or 300 gp + ally, or political power ::
**Key Decision:** Switch sides, walk away, expose the Consortium, complete the contract, or fake her death ::
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Quest 1.4: The Black Ledger (Level 4, 2-3 sessions)
**Goal:** Infiltrate Lord Pembroke's estate and steal the Black Ledger ::
**Key NPCs:** Lord Pembroke (CR 4), Master Thief "Whisper" (CR 5), Marcus Blackwood (CR 3) ::
**Encounters:** Estate guards and guard dogs; Whisper (fight or bargain) ::
**Rewards:** 750 gp (guild payment) + the Black Ledger ::
**Key Decision:** Fight or deal with Whisper; a clean or a bloody escape ::

### Quest 1.5: The Trial (Level 5, 2-3 sessions)
**Goal:** Navigate Marcus's trial: choose justice, corruption, or chaos ::
**Key NPCs:** Marcus Blackwood (CR 3), Magistrate Helena Ravens (CR 5), Prosecutor Brand (CR 4), Lord Pembroke (CR 4, if he survived) ::
**Encounters:** Mostly social; a breakout faces courthouse or prison guards ::
**Rewards:** 500-1,500 gp + Act II positioning ::
**Key Decision:** Fight the case, break Marcus out, have the prosecutor killed, bribe, or reveal everything ::

### Quest 2.1: The Recruiters (Level 6, 2-3 sessions)
**Goal:** Meet three faction recruiters, investigate them, choose allegiance ::
**Key NPCs:** Commander Helena Dawnblade (CR 10), Envoy Marcus Valen (CR 6), Corvus Blackwood (CR 9) ::
**Encounters:** Investigation, no combat unless provoked ::
**Rewards:** 1,000-2,500 gp upfront + faction access ::
**Key Decision:** Join Thaldros, Aethoria or the Unbound, play several sides, or refuse all ::

### Quest 2.2: The First Mission (Level 7, 2-3 sessions)
**Goal:** Complete the chosen faction's first major mission ::
**Thaldros (2.2-T, The Convoy):** Destroy a rebel supply convoy guarded by volunteer militia; Sara Whitehaven (CR 2) ::
**Aethoria (2.2-A, The Defector):** Extract General Marcus Thorne (CR 7) from Thornfield Manor; Lieutenant Cade (Knight, CR 3) ::
**Unbound (2.2-U, The Component):** Recover Component #2 from the Vault of Whispers; the Vault Guardian (CR 10) ::
**Rewards:** 1,500-2,500 gp + faction trust ::
**Key Decision:** How far to go: each mission ends in a five-way moral choice ::

### Quest 2.3: The Double Cross (Level 8, 3-4 sessions)
**Goal:** Discover your faction is betraying you; survive and decide your response ::
**Key NPCs:** Captain Sarah Vale (CR 3, Thaldros path), General Marcus Thorne (CR 7, Aethoria path), Elara Corvus (CR 6) and Corvus Blackwood, Component-powered (CR 11, Unbound path) ::
**Encounters:** The faction's response; on the Unbound path, a possible fight with Corvus ::
**Rewards:** Survival (gold secondary) ::
**Key Decision:** Stay loyal, switch sides, go independent, expose the corruption, or take violent action ::

### Quest 2.4: The Heist (Level 9, 3-4 sessions)
**Goal:** Infiltrate the Royal Vault ahead of the rival teams ::
**Key NPCs:** Razor (CR 8), Brother Ash (CR 7), the Vault Guardian (CR 10) ::
**Encounters:** The Shadows, the Fanatics, a revenge squad if the party switched sides in 2.3, and the Vault Guardian ::
**Rewards:** 3,000-10,000 gp + vault contents ::
**Key Decision:** What to take (a shard of Component #4, military intelligence, the war-conspiracy documents, gold, magic items) and what to do with it ::

### Quest 2.5: The Breaking Point (Level 10, 3-4 sessions)
**Goal:** War begins, or is prevented ::
**Key NPCs:** King Aldric IV (CR 15, GM Guide block), the rebel general (CR 7), Corvus Blackwood, Ascended (CR 13), Commander Dawnblade, Envoy Valen ::
**Encounters:** By path: the battle, the heist during the battle, or the peace talks and the assassination attempts ::
**Rewards:** 2,000-10,000 gp + faction rewards ::
**Key Decision:** Five outcomes: Thaldros victory, Aethoria victory, Unbound apocalypse, Peace Achieved, total war ::

### Quest 3.1: The Peacekeepers (Level 11, 2-3 sessions)
**Goal:** Mediate three disputes threatening the peace treaty ::
**Key NPCs:** Commander Helena Dawnblade (CR 10), Envoy Marcus Valen (CR 6), border officials, extremists ::
**Encounters:** The Border Incident, the Trade Dispute, the Assassination Attempt (mostly investigation) ::
**Rewards:** 2,000 gp + reputation as Peacemakers ::
**Key Decision:** How to resolve each crisis; how many hold decides how strong the peace is ::

### Quest 3.2: The Underground (Level 12, 3-4 sessions)
**Goal:** Hunt down the Unbound cells sabotaging the peace ::
**Key NPCs:** Brother Ash (CR 7), Elise "The Reaper" Thornwood (CR 9), The Prophet (Elara Corvus, CR 12) ::
**Encounters:** Cell Alpha's safehouse, Cell Beta in the Thornwood Ruins, Cell Gamma and the Prophet with 6 Unbound High Priests ::
**Rewards:** 3,000 gp + Unbound artifacts ::
**Key Decision:** Fight the Prophet, try to redeem her, or join her ::

### Quest 3.3: The Alliance (Level 13, 3-4 sessions)
**Goal:** Unite the Crown and the frontier against the Dreadhost ::
**Key NPCs:** Commander Dawnblade, Envoy Valen, the Dread King (CR 18), 6 Necromancer Lords (CR 12) ::
**Encounters:** The first battle against the Dreadhost, the decapitation strike, the Dread King ::
**Rewards:** 4,000 gp + legendary cooperation ::
**Key Decision:** With the Dread King fallen: hunt his phylactery, fortify, or seal the north ::
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Quest 3.4: The Unification (Level 14, 3-4 sessions)
**Goal:** Destroy the phylactery, propose permanent unification ::
**Key NPCs:** The Dread King, Empowered (CR 19), Commander Dawnblade, Envoy Valen ::
**Encounters:** The march north, the Frozen Kingdom, the Dread King with 2 Ice Golems (CR 10) ::
**Rewards:** 5,000 gp + permanent peace (or empire) ::
**Key Decision:** Request gold, propose unification (and its form), reject both, or make specific requests ::

### Quest 3.5: The Mediator's Rest (Level 15, 2-3 sessions)
**Goal:** One year later: define your legacy and ending ::
**Key NPCs:** Everyone from the entire campaign ::
**Encounters:** None; the gathering, personal epilogues, the reunion twenty years on ::
**Rewards:** Your ending, and 5,000 gp as a final payment ::
**Key Decision:** Do the Peacekeepers continue? Eternal Vigil, The Institution, or Retirement ::

## KEY NPCs AT-A-GLANCE

### Act I - Crossroads
- **Varak Ironfist** (Dwarf, CR 5) - Iron Guild leader, quest giver
- **"Lucky" Finn** (Human, CR 3) - Informant, friendly guide
- **Kael Shadowbane** (Human, CR 6) - Black Chains leader, potential rival
- **Elara "Red Wolf" Thornwood** (Human, CR 7) - Crime boss, morally gray ally
- **Marcus Blackwood** (Human, CR 3) - Refugee leader, moral choice

### Act II - Faction Leaders
- **Commander Helena Dawnblade** (Human, CR 10) - Thaldros military, lawful
- **Envoy Marcus Valen** (Human, CR 6) - Aethorian envoy to the rebels, pragmatic
- **Corvus Blackwood** (Human, CR 9; CR 11 and 13 with Components) - Mysterious third option, secretly evil
- **Elara Corvus** (Human, CR 6; CR 12 as The Prophet) - Corvus's daughter, conflicted
- **Razor** (Tiefling, CR 8) - Master thief, heist rival

### Act III - Final Conflict
- **The Dread King** (Lich, CR 18; CR 19 Empowered) - Lord of the Dreadhost, the threat that unites the realm
- **Necromancer Lords** (CR 12) - The Dread King's six lieutenants
- **The Prophet** (Elara Corvus, CR 12) - Leader of the surviving Unbound
- **Allied Faction Leaders** - Surviving NPCs from Act I-II

\column

## IMPORTANT DCs

### Social Encounters
- Persuasion DC 12-15: Standard negotiations
- Persuasion DC 16-18: Difficult negotiations, faction leaders
- Persuasion DC 20+: Nearly impossible, changing minds

- Deception DC 13-15: Routine lies
- Deception DC 16-18: Complex deceptions, fooling experts
- Deception DC 20+: Deceiving major NPCs with high stakes

- Intimidation DC 14-16: Standard threats
- Intimidation DC 17-19: Intimidating dangerous NPCs
- Intimidation DC 20+: Intimidating faction leaders

### Investigation & Exploration
- Investigation DC 12-14: Finding obvious clues
- Investigation DC 15-17: Discovering hidden evidence
- Investigation DC 18-20: Uncovering deeply buried secrets

- Perception DC 10-12: Noticing obvious threats
- Perception DC 13-15: Spotting hidden enemies/traps
- Perception DC 16-18: Detecting expert concealment

### Stealth & Infiltration
- Stealth DC 12-14: Sneaking past guards
- Stealth DC 15-17: Infiltrating secure locations
- Stealth DC 18-20: Avoiding elite security

## COMBAT ENCOUNTERS BY CR

### Act I (Levels 1-5)
- CR 1/8: Giant rats (Quest 1.1)
- CR 1/8-3: Guards, thugs, rival mercenaries (Quests 1.1-1.2)
- CR 1/8-7: The Red Wolf and her fighters (Quest 1.3)
- CR 1/4-5: Estate guards, guard dogs, Whisper (Quest 1.4); courthouse and prison guards if the party breaks Marcus out (Quest 1.5)

### Act II (Levels 6-10)
- CR 1/8-10: Convoy militia, manor guards, Lieutenant Cade, the Vault Guardian (Quest 2.2)
- CR 3-11: Faction enforcers; Component-powered Corvus (CR 11) on the Unbound path (Quest 2.3)
- CR 2-10: Rival heist teams, the Vault Guardian (Quest 2.4)
- CR 3-13: The battle, Corvus Ascended (CR 13), assassins (CR 8) at the peace talks (Quest 2.5)
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Act III (Levels 11-15)
- CR 1/8-12: Unbound cells, Elise "The Reaper" Thornwood (CR 9), the Prophet (CR 12) (Quest 3.2)
- CR 1/4-18: The Dreadhost, Necromancer Lords (CR 12), the Dread King (CR 18) (Quest 3.3)
- CR 3-19: Wraiths, Skeleton Champions, Ice Golems, the Dread King Empowered (CR 19) (Quest 3.4)

## FACTION RELATIONSHIPS

### Thaldros (Kingdom)
- **Representative:** Commander Helena Dawnblade
- **Values:** Order, military strength, tradition
- **Conflicts with:** Frontier territories, Thornwood Syndicate
- **Allies:** Rural settlements; uses Iron Guild contracts

### Aethoria (the Aethorian Harmony, backing the frontier rebels)
- **Representative:** Envoy Marcus Valen
- **Values:** Freedom, democracy, progress
- **Conflicts with:** Crown loyalists, traditionalists
- **Allies:** Urban merchants, scholars

### The Unbound
- **Leader:** Corvus Blackwood
- **Values:** Ending suffering by remaking reality; tearing down monarchies and democracies alike
- **Conflicts with:** Thaldros, Aethoria, anyone guarding a Component
- **Allies:** Those wronged by the kingdoms

### Thornwood Syndicate
- **Leader:** Elara Thornwood / "Red Wolf"
- **Values:** Justice for the dispossessed, independence, reclaiming stolen lands
- **Conflicts with:** Merchant Consortium, corrupt nobility, law enforcement
- **Allies:** Criminal networks, desperate refugees, those wronged by the powerful

### Iron Guild
- **Leader:** Varak Ironfist
- **Values:** Contracts, reputation, neutrality
- **Conflicts with:** Anyone who breaks contracts
- **Allies:** Mercenaries, independent contractors

## TREASURE & REWARDS SUMMARY

### Act I (Levels 1-5)
- Quest 1.1: 50-75 gp + guild membership
- Quest 1.2: 150-200 gp (varies)
- Quest 1.3: 500 gp (base), or 300 gp + ally, or political power
- Quest 1.4: 750 gp + the Black Ledger
- Quest 1.5: 500-1,500 gp
- **Total Act I:** ~1,750-3,100 gp (less for refused contracts)

### Act II (Levels 6-10)
- Quest 2.1: 1,000-2,500 gp + faction access
- Quest 2.2: 1,500-2,500 gp + faction trust
- Quest 2.3: Survival (gold secondary)
- Quest 2.4: 3,000-10,000 gp + vault contents
- Quest 2.5: 2,000-10,000 gp + faction rewards
- **Total Act II:** ~7,500-25,000 gp

### Act III (Levels 11-15)
- Quest 3.1: 2,000 gp + reputation as Peacemakers
- Quest 3.2: 3,000 gp + Unbound artifacts
- Quest 3.3: 4,000 gp + legendary cooperation
- Quest 3.4: 5,000 gp + permanent peace (or empire)
- Quest 3.5: Your ending (5,000 gp final payment)
- **Total Act III:** ~19,000 gp (less for crises or cells left unresolved)

### Magic Items
- Uncommon: Quests 1.3-2.1
- Rare: Quests 2.2-3.1
- Very Rare: Quests 3.2-3.4
- Legendary: Quests 3.2-3.5

## KEY DECISION POINTS

### Quest 1.5: The Trial
**Impact:** Marcus's fate and the party's reputation carry into Act II
- Acquittal → Marcus freed, Consortium humiliated, Marcus as contact
- Hung jury → Marcus held for retrial; rescue or wait
- Conviction → Marcus sentenced to death; accept it or rescue him
- Breakout, assassination, bribery, or the whole truth → bounties, a murder inquiry, or the case explodes

### Quest 2.1: The Recruiters
**Impact:** Determines Act II questline
- Join Thaldros → Military missions, honor-bound
- Join Aethoria → Political intrigue, idealism tested
- Join the Unbound → Corvus's missions, the Component hunt
- Play several sides or refuse all → Freer, but harder

### Quest 2.5: Breaking Point
**Impact:** Decides how Act II ends
- Peace achieved → Act III, written for this outcome
- Thaldros victory, Aethoria victory, Unbound apocalypse, or total war → The campaign closes with that outcome's epilogue at the end of Act II

### Quest 3.4: The Unification
**Impact:** Campaign epilogue
- Constitutional monarchy → Balanced power
- Federal republic → Democratic future
- Complete merger → United empire
- Maintain separation → Status quo
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

## SESSION PREP CHECKLIST

### Before Each Session
☐ Review last session's events and player choices
☐ Prepare NPC voices and personalities
☐ Have stat blocks ready for likely encounters
☐ Print/prepare any handouts needed
☐ Review player character abilities and backstories
☐ Set up battle maps if combat likely

### During Session
☐ Track initiative and conditions
☐ Note player decisions for future callbacks
☐ Adjust DCs based on player creativity
☐ Reward clever solutions
☐ Track NPC reactions to player actions

### After Session
☐ Note unresolved plot threads
☐ Update faction relationships
☐ Calculate XP/treasure awarded
☐ Plan consequences for next session
☐ Ask for player feedback

## CAMPAIGN THEMES

**Core Theme:** Moral ambiguity in conflict ::
- No faction is purely good or evil
- Player choices have lasting consequences
- War affects everyone differently
- Power corrupts, even good intentions

**Secondary Themes:** ::
- Loyalty vs. personal ethics
- Cost of peace vs. cost of war
- Individual agency in grand conflicts
- Redemption and betrayal

## IMPROVISATION TIPS

### When Players Go Off-Script
1. Have 2-3 random NPCs ready (names, personalities)
2. Keep generic combat encounters prepared (bandits, guards, monsters)
3. Use faction reactions to guide consequences
4. Remember: player choices should matter, but campaign can adapt

\column

### Adjusting Difficulty
- **Too Easy:** Add reinforcements, environmental hazards, time pressure
- **Too Hard:** Give tactical advantage, allow clever solutions, add NPC aid
- **Just Right:** Players win but use resources, feel accomplished

### Pacing
- **Session feels slow:** Skip to action, introduce complication
- **Session feels rushed:** Add roleplay moment, let players breathe
- **Players stuck:** Give subtle hint through NPC or environmental clue

*Remember: This is YOUR campaign. Adapt freely, reward creativity, and most importantly, have fun!*

## RANDOM ENCOUNTER TABLES

### Act I Random Encounters (d10)
| d10 | Encounter |
|:---:|:---------:|
|1| City Watch patrol (3-5 guards, CR 1/8 each) |
|2| Pickpocket attempt (Sleight of Hand vs Passive Perception) |
|3| Bar brawl (1d4 thugs, CR 1/2 each) |
|4| Merchant offering job (investigation hook) |
|5| Rival mercenary group (potential conflict) |
|6| Street preacher warning of doom |
|7| Escaped prisoner causing chaos (CR 2) |
|8| Faction recruiter making pitch |
|9| Black Chains enforcers marking territory |
|10| Nothing - peaceful travel |

### Act II Random Encounters (d10)
| d10 | Encounter |
|:---:|:---------:|
|1| Military checkpoint (social encounter, possible combat) |
|2| Assassination attempt (2-3 assassins, CR 4-5 each) |
|3| Refugee caravan needing help |
|4| Enemy faction patrol (combat or stealth) |
|5| War profiteer offering black market goods |
|6| Deserters asking for aid |
|7| Necromantic cultists performing ritual (CR 6-7) |
|8| Spy following party (Perception DC 18 to notice) |
|9| Battlefield aftermath (investigation opportunity) |
|10| Allied NPC with urgent message |
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Act III Random Encounters (d10)
| d10 | Encounter |
|:---:|:---------:|
|1| Undead patrol (2d4 zombies, 1 wight; Easy at these levels, scale with more wights) |
|2| Desperate civilians fleeing war |
|3| Elite enemy squad (CR 11-12) |
|4| Ancient guardian awakened by war |
|5| Magical phenomenon from artifact use |
|6| Allied forces requesting aid |
|7| Enemy necromancer with undead (CR 12-13) |
|8| Corrupted area (environmental hazard) |
|9| Resistance fighters with intel |
|10| Unbound cell leader (major NPC encounter) |

## DETAILED CROSSROADS ENCOUNTERS

Use these when you want richer interactions in Crossroads. Each includes full dialogue, multiple resolution paths, and consequences. They are optional colour: their taverns, boarding house and crews (the Broken Blade, the Rusty Nail, the Dead Dog, Widow Marta's, the Black Wolves, the Red Talons) appear in no quest.

### 1. THE CONTRACT DISPUTE

##### Read Aloud:
{{description,note
*The Broken Blade tavern erupts in shouting. Two mercenary crews face off: four rough-looking fighters against three scarred veterans. Between them, a bloodied man in merchant clothes cowers.*

*"We killed the target! That's OUR bounty!"*

*"You killed his BROTHER. We killed the actual mark. Check the poster again, idiots!"*

*Hands move toward weapons. The barkeep (a one-armed woman) reaches for a crossbow under the bar.*
}}

**THE SITUATION:** ::
- Black Wolves crew killed wrong man (mistaken identity)
- Red Talons killed actual bounty target
- Both want full 200 gold payment
- Merchant caught in middle knows the truth

**RESOLUTION OPTIONS:** ::

**Mediate (Persuasion DC 14):**
{{description,note
*"Look, the Black Wolves did half the work. They flushed the target, caused chaos. Split the bounty 60-40."*
}}

- Success: Both crews grudgingly accept, owe party minor favor
- Failure: One crew storms off angry, remembers party

**Investigate (Investigation DC 12):** ::
- Examine bodies/evidence proves Red Talons right
- Black Wolves forced to back down (humiliated, may seek revenge)

**Take Sides:** ::
- Support Black Wolves: Red Talons become enemies
- Support Red Talons: Black Wolves become enemies
- Winner pays party 20 gold "consultation fee"

**Let It Play Out:**
- Bar brawl erupts (use Thug stats, 7 combatants)
- Barkeep fires crossbow at ceiling: "TAKE IT OUTSIDE!"
- Fight moves to street, city watch arrives in 5 rounds

**CONSEQUENCES:** ::
- Whoever party helped remembers: +1 or -1 faction reputation
- Merchant offers information later if party helped him escape
- Word spreads about party's mediation (or fighting) skills

### 2. THE DESPERATE VETERAN

##### Read Aloud:
{{description,note
*A grizzled dwarf in battered armor blocks your path. His left hand is missing: replaced by a crude hook. His eyes are wild, desperate.*

*"You. You look capable. I need work. Anything. I can still fight. Lost the hand, not my skill. Please. Three weeks without a contract. I've got a daughter..."*

*His voice cracks. Behind him, you notice a young dwarven girl, maybe eight years old, watching from an alley. She's thin. Too thin.*
}}

**THE SITUATION:** ::
- Torvin Steelhammer lost his hand on last job
- Guild won't hire him, liability concern
- Daughter Mira hasn't eaten properly in days
- He's not begging. He's asking for honest work

**RESOLUTION OPTIONS:** ::

**Hire Him (Any Amount):** ::
- He's genuinely capable (use Veteran stat block, -2 to attacks)
- Fiercely loyal if treated with dignity
- Daughter stays at Widow Marta's boarding house

**Offer Charity:** ::
{{description,note
*"I don't want charity. I want WORK. But... for Mira..."*
}}

- He accepts for daughter's sake
- Ashamed, but grateful
- Will seek party out later to repay debt
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

**Help Find Work (Persuasion DC 13):** ::
- Convince guild to give him light duty (guard work, training new recruits)
- Torvin becomes contact within guild
- Mira draws party a thank-you picture (kept as treasure)

**Refuse Coldly:** ::
{{description,note
*"Then you're no better than the rest. Come, Mira."*
}}

- Party sees them later begging
- Possible encounter: Torvin caught stealing bread, about to lose remaining hand
- How party responds defines their reputation

**IF HIRED - TORVIN'S STATS:** ::
- **Veteran** with following modifications:
- -2 to attack rolls (missing hand)
- Can use hook as improvised weapon (1d4 piercing)
- Speaks Dwarvish, Common
- Knows Crossroads intimately: advantage on local knowledge checks

**CONSEQUENCES:** ::
- Torvin becomes recurring NPC (ally or tragic figure)
- Guild notices party's character (compassion or coldness noted)
- Mira's fate weighs on party if abandoned

### 3. THE POISONED DRINK

##### Read Aloud:
{{description,note
*You're enjoying a quiet drink when a serving girl stumbles against your table, spilling ale across your lap. As she apologizes profusely, cleaning the mess, her eyes flick to your mug, just for an instant.*

*"So sorry! Let me get you a fresh one, on the house!"*

*She hurries away before you can respond.*
}}

**PERCEPTION DC 15 (Or Passive):** ::
- Notice her hand passed over your drink during the "accident"
- Slight discoloration in ale (barely visible)
- She's watching from across room

**THE SITUATION:** ::
- Serving girl (Nessa) was paid to poison party member
- Poison: Assassin's Blood, stronger than the standard dose (DC 15 CON or 6 (1d12) poison + poisoned 24 hrs)
- She doesn't know who hired her: dead drop payment
- She's terrified, not malicious

\column

**IF PARTY DRINKS:** ::
- Poison effect triggers
- Nessa looks horrified, then flees
- Investigation can still proceed

**RESOLUTION OPTIONS:** ::

**Confront Quietly (Intimidation DC 12):**
{{description,note
*"I saw what you did. Talk, or I go to the Iron Guild."*
}}

- Nessa breaks down crying
- Reveals: 50 gold left at her door, note said "poison the newcomers or your brother dies"
- Brother is held somewhere in town

**Confront Publicly:** ::
- Nessa tries to flee (Athletics DC 14 to catch)
- If caught publicly, she's taken by guild for "questioning"
- Party may never learn the truth

**Switch Drinks (Sleight of Hand DC 13):** ::
- Give poisoned drink to someone else (ethical implications)
- Or pour it out discretely, pretend to be affected
- Draw out whoever's watching

**Investigate the Dead Drop:** ::
- Nessa shows location (alley behind the Rusty Nail)
- Stake out reveals: Syndicate operative checking drop
- Leads to larger Syndicate subplot

**CONSEQUENCES:** ::
- Syndicate now knows party is alert (if operative spotted)
- Nessa's brother subplot (optional rescue mission)
- Party reputation: "Hard to kill" or "Showed mercy"
- Foreshadows larger conspiracy if Syndicate involvement revealed

### 4. THE ARENA INVITATION

##### Read Aloud:
{{description,note
*A massive half-orc in fighting leathers approaches your table. Scars crisscross his green skin. He drops a bronze token in front of you. It bears an image of crossed swords over a pit.*

*"You fight good. I seen you work." His voice is gravel. "The Pit needs fresh meat. Legal fights, good gold. You interested, come tonight. Warehouse by the south gate. Show the token."*
*He leaves without waiting for an answer.*
}}

**THE SITUATION:** ::
- The Pit: Crossroads' legal fighting arena
- Run by Sera "Bonecrusher" Vance (retired gladiator)
- Iron Guild tolerates it (good for morale, controlled violence)
- Good money, but injuries are real
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

**IF PARTY ATTENDS:** ::

##### Read Aloud:
{{description,note
*The warehouse is packed. A sand-floored pit, twenty feet across, surrounded by shouting spectators. Blood stains the sand. A woman built like a siege engine raises her arms for silence.*

*"Fresh blood tonight! Who wants to earn their scars?"*
}}

**FIGHT OPTIONS:** ::

**Rookie Match (50 gold prize):** ::
- Opponent: Thug (CR 1/2)
- Single combat, non-lethal (unconscious at 0 HP)
- Crowd bets heavily

**Veteran Match (150 gold prize):** ::
- Opponent: Veteran (CR 3)
- Brutal but honorable fighter
- Knocking out the veteran earns serious respect

**Team Match (200 gold split):** ::
- 2-3 party members vs equal number of fighters
- Mix of Thugs and Berserkers
- Teamwork allowed, encouraged

**BETTING:** ::
- Party can bet on themselves (2:1 odds for newcomers)
- Betting against themselves then throwing fight = discovered, banned, enemies made

**CONSEQUENCES:** ::
- Winners earn reputation: "Pit Champion"
- Sera offers ongoing work (bouncer, enforcer, trainer)
- Losers still earn respect for fighting
- Contacts made: criminals, mercenaries, information brokers all attend

### 5. THE GUILD SHAKEDOWN

##### Read Aloud:
{{description,note
*Three Iron Guild enforcers block your path as you leave your lodgings. The leader (a scarred woman with sergeant's marks) steps forward.*

*"Word is you've been taking jobs without guild registration. That's a problem. Guild takes 15% of all contracts in Crossroads. You owe us back-dues. Let's call it... 100 gold. Pay now, or we have a different conversation."*
}}

**THE SITUATION:** ::
- This is NOT official guild policy
- Sergeant Kira and her crew are running a scam
- They target newcomers who don't know better
- Real guild dues are 10%, only on guild-posted contracts

**RESOLUTION OPTIONS:** ::

\column

**Pay Up:** ::
- Lose 100 gold
- They'll be back for more later
- Marks party as easy targets

**Intimidation DC 16:** ::
{{description,note
*"We've worked with Varak directly. Want me to ask him about this 'policy'?"*
}}

- Kira's crew backs off immediately
- They'll avoid party in future (grudge held)

**Insight DC 14:** ::
- Realize this isn't legitimate
- Can call bluff: "Let's go talk to Varak right now."
- Kira makes excuses and leaves

**Fight (3 Veterans):** ::
- Deadly below level 5 (Medium at level 5), and draws attention
- Kira's crew are actual guild members (complication)
- Killing them = murder charges
- Beating them = assault charges OR respect if no witnesses

**Report to Varak:** ::
- Varak furious. This damages guild reputation
- Kira's crew disciplined (demoted or expelled)
- Party earns Varak's respect: "You handled that right."
- Possible reward: First contract fee waived

**CONSEQUENCES:** ::
- How party handles this defines relationship with guild
- Kira becomes enemy or non-issue depending on resolution
- Other newcomers may ask party for advice on "guild dues"

### 6. THE MIDNIGHT MESSAGE

##### Read Aloud:
{{description,note
*You wake to find a dagger pinning a note to your door frame. The dagger is expensive: silver handle, razor edge. The note reads:*

*"You've been noticed. The Syndicate extends professional courtesy, one time only. Walk away from the Thornwood contract. Compensation for your trouble will be left at the Dead Dog tavern, under the third floorboard from the bar. This offer expires at dawn. There will not be a second message."*
}}

**THE SITUATION:** ::
- The Thornwood Syndicate (the Red Wolf's people, Quest 1.3) wants party off a specific contract
- They're offering 200 gold to walk away
- The "courtesy" is genuine, they prefer bribery to bloodshed
- If party refuses, Syndicate becomes active enemy
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

**RESOLUTION OPTIONS:** ::

**Take the Money:** ::
- 200 gold, no questions asked
- Must actually abandon the contract
- Syndicate views party as "reasonable professionals"
- Reputation: "Can be bought" (mixed blessing)

**Refuse (Keep the Dagger):** ::
- Dagger worth 50 gold
- Syndicate sends warning: Dead rat left at lodging

**Set a Trap:** ::
- Stake out Dead Dog tavern
- Syndicate operative (Spy stat block) checks if gold is taken
- Can follow back to Syndicate safehouse
- Dangerous: they're professionals too

**Report to Client:** ::
- Client appreciates warning
- May increase payment for increased danger
- Or client gets scared, cancels contract (party loses job anyway)

**Investigate the Contract:** ::
- Why does Syndicate care about this job?
- Hidden stakes: Target has Syndicate connections
- Or: Target has something Syndicate wants
- Leads to larger conspiracy

**CONSEQUENCES:** ::
- Establishes party's relationship with Syndicate
- Taking money = future "offers" from Syndicate
- Refusing = Syndicate as recurring antagonist
- Either path creates ongoing subplot

## COMBAT TACTICS BY ENEMY TYPE

### Thugs (CR 1/2) & Bandits (CR 1/8)
- Fight in groups, flee if outnumbered
- Target spellcasters first
- Use pack tactics when possible
- Morale breaks at 50% casualties

### City Watch (CR 1/8)
- Fight defensively, call for backup
- Attempt non-lethal takedowns
- Use formations and teamwork
- Never flee unless all allies down

\column

### Assassins (CR 2-5)
- Strike from stealth, disengage frequently
- Focus single target until dead
- Use poison and status effects
- Flee if discovered before killing target

### Elite Guards (CR 5-8)
- Coordinated tactics, protect VIPs
- Shield allies, control battlefield
- Fight to the death for their charge
- Use magic items and superior equipment

### Undead (CR varies)
- No morale, fight until destroyed
- Zombies: Slow but relentless
- Wights: Tactical, use life drain
- Wraiths: Incorporeal hit-and-run
- All commanded by necromancer if present

### Necromancers (CR 12)
- Stay at range, summon undead
- Use battlefield control spells
- Animate fallen enemies mid-combat
- Flee via teleportation if threatened

## KEY ITEM QUICK REFERENCE

### Common Quest Rewards
- **Healing Potion** (50 gp) - 2d4+2 HP
- **Antitoxin** (50 gp) - Advantage on poison saves for 1 hour
- **Climber's Kit** (25 gp) - Anchor yourself; can't fall more than 25 ft
- **Thieves' Tools** (25 gp) - Required for lock picking

### Uncommon Magic Items (Quests 1.3-2.1)
- **+1 Weapon** - Most common reward
- **Cloak of Protection** - +1 AC and saves
- **Boots of Elvenkind** - Advantage on Stealth
- **Bag of Holding** - 500 lb capacity, 64 cubic feet
- **Periapt of Wound Closure** - Stabilize automatically, double healing

### Rare Magic Items (Quests 2.2-3.1)
- **+2 Weapon** - Major combat boost
- **Ring of Spell Storing** - Store 5 levels of spells
- **Figurine of Wondrous Power** - Summon creature ally
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Very Rare Magic Items (Quests 3.2-3.4)
- **+3 Weapon** - Very rare weapon tier
- **Amulet of the Planes** - Plane shift (DC 15 Int check)
- **Belt of Giant Strength** (Frost) - Strength 23

### Legendary Items (Quests 3.2-3.5)
- **Cloak of Invisibility** - True invisibility, no concentration
- **Artifact Fragments** - World-altering power (campaign finale)

## NPC STAT BLOCK QUICK REFERENCE

### Varak Ironfist (CR 5)
**HP:** 112 | **AC:** 18 | **Speed:** 25 ft ::
**Attacks:** Multiattack (3): Warhammer +1 +8 (1d8+5); Heavy Crossbow +4 (1d10+1) ::
**Special:** Dwarven Resilience, Indomitable, Guild Commander (+2 to allies' attacks), Parry ::
**Tactics:** Defensive fighter, protects allies, parries and leads his allies ::

### Kael Shadowbane (CR 6)
**HP:** 84 | **AC:** 16 | **Speed:** 30 ft ::
**Attacks:** Multiattack (2): Shortsword +7 (1d6+4); Hand Crossbow +7 (1d6+4, DC 14 Con or 2d8 poison) ::
**Special:** Sneak Attack (4d6), Cunning Action, Evasion ::
**Tactics:** Hit-and-run, targets weakest enemy, uses terrain ::

### Elara "Red Wolf" Thornwood (CR 7)
**HP:** 112 | **AC:** 15 | **Speed:** 40 ft ::
**Attacks:** Multiattack (3): Longbow +2 +9 (1d8+6), Shortsword +1 +8 (1d6+5) ::
**Special:** Sneak Attack (5d6), Action Surge, Legendary Guerrilla, Smoke Bomb, 3 legendary actions (Move, Attack, Hide) ::
**Tactics:** Strikes from cover with her bow, hides between shots, inspires followers; withdraws when bloodied (Quest 1.3) ::

### Commander Helena Dawnblade (CR 10)
**HP:** 143 | **AC:** 18 | **Speed:** 30 ft ::
**Attacks:** Longsword +2 +10 (1d8+6 +1d8 radiant), Divine Smite (+3d8 to +6d8 radiant with the Dawnblade) ::
**Special:** Multiattack (3), Aura of Protection (+3 saves), Lay on Hands (65 HP) ::
**Tactics:** Mounted combat preferred, protects allies, smites high-value targets ::

### Corvus Blackwood (CR 9/11/13)
**HP:** 99/150/180 | **AC:** 13 (16 with *mage armor*)/18/20 | **Speed:** 30 ft, fly 30/60 ft (with Components) ::
**Attacks:** Quarterstaff +4 (1d6), Eldritch Blast +9 (4d6 force), Reality Beam +11 (8d6 force) ::
**Special:** Portent (3/day), 9th-level spellcasting, Component powers (Phase Shift, Reality Distortion) ::
**Tactics:** Controls battlefield with walls and banishment, uses Portent on key saves, flees if outmatched ::

### Envoy Marcus Valen (CR 6)
Use his stat block in Quest 2.1. ::

**Background:** Marcus Valen rose from a merchant family to become the Aethorian Harmony's most skilled diplomat. He genuinely believes in democracy and freedom, but he's learned that idealism alone doesn't win wars. He'll use manipulation, blackmail, and enchantment magic to protect the Harmony. Hating himself for it afterward.

**Personality:** Warm, genuine, exhausted. Speaks like someone who desperately wants to believe in people but has seen too much. Carries guilt for the compromises he's made.

**Motivation:** Preserve Aethorian freedom and democracy at any cost. Prevent another tyrant from rising.

**Secret:** He's willing to use deeply undemocratic means (mind control, assassination) to protect democracy. The cognitive dissonance is destroying him. He drinks too much.

**Tactics:** Avoids direct combat entirely. Uses *greater invisibility* to escape. If cornered, uses *compulsion* or *suggestion* on the strongest enemy. Will surrender rather than die: too many secrets in his head.

**Quote:** *"I believe in freedom. I believe in democracy. I believe in people. And sometimes protecting those beliefs requires... flexibility."*
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

{{monster,frame,wide
## The Lich of Raven's Keep (Arcanus the Undying)
*Medium Undead, Lawful Evil*
___
**Armor Class** :: 18 (natural armor + *robe of the archmagi*)
**Hit Points** :: 209 (22d8 + 110)
**Speed** :: 30 ft.
![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/npcs/villain-arcanus-elder-lich.jpg) {width:200px,mix-blend-mode:multiply}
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
### TRAITS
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

### ACTIONS
***Paralyzing Touch.*** Melee Spell Attack: +12 to hit, reach 5 ft., one creature. *Hit:* 10 (3d6) cold damage. Target must succeed DC 20 Constitution save or be paralyzed for 1 minute. Target can repeat save at end of each turn, ending effect on success.

***Staff of the Void.*** Melee Weapon Attack: +6 to hit, reach 5 ft., one target. *Hit:* 3 (1d6) bludgeoning damage plus 14 (4d6) necrotic damage.

### LEGENDARY ACTIONS (3/round)
- **Cantrip.** Arcanus casts a cantrip.
- **Paralyzing Touch (Costs 2).** Arcanus uses Paralyzing Touch.
- **Frightening Gaze (Costs 2).** One creature within 10 feet must succeed DC 20 Wisdom save or be frightened for 1 minute. Repeat save each turn.
- **Disrupt Life (Costs 3).** Each non-undead creature within 20 feet must make DC 20 Constitution save, taking 21 (6d6) necrotic damage on failure, half on success.

### LAIR ACTIONS (Initiative 20)
When fighting in his sanctum, Arcanus can use lair actions:
- Summon 2d4 Shadows from nearby darkness
- One creature must succeed DC 18 Wisdom save or be *banished* to a demiplane until initiative 20 next round
- Necrotic energy fills a 20-foot radius; living creatures take 10 (3d6) necrotic damage, undead heal that amount
}}
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

**Background:** Arcanus was once Magistar Corvellian, Court Wizard to House Blackwood three centuries ago. His experiments into immortality succeeded, at the cost of everything else. He is bound by oath to serve the Blackwood heir, and he secretly means to use Corvus Blackwood as his next vessel. He appears in no quest of this campaign.

**Tactics:** Opens with *time stop* to buff and position. Uses *forcecage* to isolate threats. Maintains undead army as meat shields. Uses legendary actions to control action economy. Will *plane shift* to escape rather than risk true destruction.

**Secret:** If Corvus learned he was meant to become Arcanus's new body, the alliance would shatter.

**Quote:** *"I serve House Blackwood beyond death itself."*

## STATUS EFFECT QUICK REFERENCE

### Common Conditions
- **Blinded:** Can't see, auto-fail sight checks, attacks disadvantage, attacks against advantage
- **Charmed:** Can't attack charmer or target with harmful effects, charmer has advantage on social checks
- **Frightened:** Disadvantage on checks/attacks while source visible, can't move closer to source
- **Grappled:** Speed 0, ends if grappler incapacitated
- **Paralyzed:** Incapacitated, auto-fail Str/Dex saves, attacks against have advantage, hits within 5ft are crits
- **Poisoned:** Disadvantage on attack rolls and ability checks
- **Prone:** Disadvantage on attacks, attacks within 5ft have advantage, ranged attacks have disadvantage
- **Restrained:** Speed 0, disadvantage on attacks and Dex saves, attacks against have advantage
- **Stunned:** Incapacitated, auto-fail Str/Dex saves, attacks against have advantage
- **Unconscious:** Incapacitated, drop everything, auto-fail Str/Dex saves, attacks within 5ft are crits

### Exhaustion Levels
1. Disadvantage on ability checks
2. Speed halved
3. Disadvantage on attack rolls and saving throws
4. Hit point maximum halved
5. Speed reduced to 0
6. Death

## QUICK RULES REMINDERS

### Action Economy
- **Action:** Attack, Cast Spell, Dash, Disengage, Dodge, Help, Hide, Ready, Search, Use Object
- **Bonus Action:** Specific abilities only (Cunning Action, bonus action spells, etc.)
- **Reaction:** Opportunity Attack, Ready action trigger, specific abilities
- **Movement:** Can split before/after action
- **Free:** Drop item, brief communication, interact with one object

### Advantage/Disadvantage
- Roll 2d20, take higher/lower
- Multiple sources don't stack
- Any advantage + any disadvantage = straight roll

### Cover
- **Half Cover:** +2 AC and Dex saves
- **Three-Quarters Cover:** +5 AC and Dex saves
- **Full Cover:** Can't be targeted directly

### Stealth & Perception
- Heavily Obscured = Blinded condition
- Lightly Obscured = Disadvantage on Perception
- Hidden = Advantage on attack, attacks against have disadvantage

## DOWNTIME ACTIVITIES

### Between Quests (1-7 days)
- **Crafting:** Create items (5 gp progress per day)
- **Carousing:** Make contacts (25 gp per week, roll on table)
- **Research:** Learn lore (100 gp per week, Intelligence check)
- **Crime:** Risky income (25 gp per week, risk of jail)
- **Work:** Safe income (1-5 gp per day)

### Between Acts (Weeks-Months)
- **Training:** Learn tool, language (250 days total, 1 gp/day)
- Faction rank advancement
- Building connections
- Establishing safe houses
- Acquiring rare items
- Learning faction secrets
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

## NPC MOTIVATIONS & SECRETS

### Act I NPCs

**Varak Ironfist** ::
- Motivation: Maintain Iron Guild neutrality and reputation
- Secret: Knows more about Crossroads politics than he lets on
- Will Help: If party proves trustworthy and competent
- Won't Help: If party breaks contracts or threatens guild

**Lucky Finn** ::
- Motivation: Survive, gather information to sell
- Secret: Works as informant for multiple factions
- Will Help: If paid or if he likes the party
- Won't Help: If it endangers him personally

**Elara "Red Wolf" Thornwood** ::
- Motivation: Reclaim family lands, protect her people
- Secret: Knows the Merchant Consortium forged the debts that destroyed her family
- Will Help: If aligned with her justice cause or fighting corruption
- Won't Help: If party sides with the Consortium or threatens her followers

**Elara Corvus (The Prophet)** ::
- Motivation: Prevent prophesied catastrophe, stop her father's madness
- Secret: Has genuine precognitive visions, touched by divine power
- Will Help: Anyone trying to prevent war or stop Corvus
- Won't Help: Those who dismiss prophecy or serve dark powers

### Act II Faction Leaders

**Commander Helena Dawnblade** ::
- Motivation: Protect Thaldros, uphold military honor
- Secret: Doubts the righteousness of the coming war
- Will Betray: If kingdom commits atrocities
- Won't Betray: Unless absolutely necessary for greater good

**Envoy Marcus Valen** ::
- Motivation: Preserve Aethoria's freedom and democracy
- Secret: Willing to use undemocratic means to protect democracy
- Will Betray: If party becomes liability to Aethoria
- Won't Betray: Core ideals of liberty and justice

**Corvus Blackwood** ::
- Motivation: Remake reality with the Components to end suffering and vindicate House Blackwood
- Secret: A blood curse is killing him; he is manipulating all factions
- Will Betray: Everyone, always was planning to
- Won't Betray: The Blackwood name

## MORAL DILEMMA EXAMPLES

### Quest 1.2 Example
**Situation:** Baron Darius Thornhill wants his daughter Elara brought back; Thomas Redwood wants her protected ::
**Choice 1:** Work for the Baron - 200 gp and a noble's favor; Thomas's side becomes the enemy ::
**Choice 2:** Work for Thomas - 150 gp, a ring and his gratitude; the Baron becomes the enemy ::
**Choice 3:** Mediate (Persuasion DC 20) - Rare success, both sides grateful ::
**DM Tip:** No "right" answer. Emphasize consequences of all choices. ::

### Quest 2.3 Example
**Situation:** The party learns its own faction is betraying it ::
**Choice 1:** Stay loyal - Keep your place, carry the guilt ::
**Choice 2:** Switch sides or flee - Your old faction turns hostile (its team hunts you in Quest 2.4) ::
**Choice 3:** Expose or strike back - Blackmail, go public, or take violent action, with lasting consequences ::
**DM Tip:** Test player moral limits. Make consequences real and lasting. ::

### Quest 3.2 Example
**Situation:** The Prophet (Elara Corvus) confronts the party in Cell Gamma's sanctum ::
**Choice 1:** Fight - Cell Gamma destroyed, Operation Collapse uncovered ::
**Choice 2:** Redeem (Persuasion DC 22) - She disbands the Unbound; the best outcome ::
**Choice 3:** Join her - Operation Collapse goes ahead; a bad ending ::
**DM Tip:** Let her grief be real. Make the confrontation dramatic. ::

## SESSION ZERO GUIDANCE

### Set Expectations
- This is a MORALLY GREY campaign
- Player characters may commit morally questionable acts
- No guaranteed "happy ending"
- Player choices have permanent consequences
- War and its horrors will be depicted
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Establish Safety Tools
- Lines: Topics to completely avoid
- Veils: Topics to acknowledge but not detail
- X-Card: Any player can stop scene, no questions
- Check-ins: Pause if anyone uncomfortable

### Character Creation Guidelines
- Mercenaries or those willing to work as mercenaries
- Motivated by gold, survival, or pragmatic goals
- Not zealots or absolute pacifists (campaign won't work)
- Backstory connections to Crossroads encouraged
- Consider: Why would your character take morally gray contracts?

### Party Cohesion
- Establish shared history or mutual need
- Define why characters trust each other (even if cautiously)
- Agree on red lines the party won't cross
- Accept that party may disagree on major decisions

## ALTERNATE ENDINGS OVERVIEW

*Act III and these endings follow the Peace Achieved outcome of Quest 2.5; the other outcomes close with their epilogue at the end of Act II.*

### Ending 1: Eternal Vigil
**Requirements:** The party chooses to continue as Peacekeepers (Quest 3.5) ::
**Outcome:** Peace holds for fifty years and more: minor conflicts, never war ::
**Epilogue:** The heroes serve for life; statues, holidays and legends follow ::

### Ending 2: The Institution
**Requirements:** The party chooses to train successors ::
**Outcome:** The Peacekeeper Academy keeps the peace; a new generation takes over ::
**Epilogue:** Each character settles down, keeps adventuring, enters politics, teaches, or disappears ::

### Ending 3: Retirement
**Requirements:** The party ends the role entirely ::
**Outcome:** Roll on the World Outcome table: the peace breaks, barely holds, or strengthens ::
**Epilogue:** Each character retires as they wish ::

\column

## ADAPTING FOR YOUR TABLE

### If Players Are More Heroic
- Emphasize civilian suffering to motivate heroic choices
- Provide more chances for redemption arcs
- Make NPCs more sympathetic and redeemable
- Tone down faction atrocities slightly
- Still maintain consequences but lighter touch

### If Players Are More Ruthless
- Embrace the mercenary lifestyle fully
- Show world becoming darker due to choices
- Introduce even darker enemies to contrast
- Make pragmatic choices more obviously beneficial
- Consider darker ending more likely

### If Players Are Stuck
- Have Lucky Finn or other informant provide intel
- Faction handler can give strong hint
- Environmental clues can guide (wanted posters, rumors, etc.)
- Avoid direct railroad, but provide clear options

### If Campaign Going Off Rails
- Remember: through Act II, Corvus is manipulating everything
- Any major deviation in Acts I-II can be Corvus's plan
- Faction leaders can adjust strategies
- New NPCs can emerge to redirect
- Worst case: Time skip to next major plot point

## MEMORABLE MOMENTS TO CREATE

### Act I Highlights
- First seeing Crossroads (desperate but alive)
- Lucky Finn's cynical wisdom
- Two clients, one runaway daughter (Quest 1.2)
- The Trial (dramatic courtroom battle)
- Faction recruitment (major choice point)
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

### Act II Highlights
- Faction leader meetings (three very different offers)
- First faction mission (proving yourself)
- Betrayal revelation (shocking discovery)
- The Heist (Ocean's Eleven moment)
- War declaration or peace treaty (campaign-changing)

### Act III Highlights
- Undead armies marching (horror and scale)
- The Prophet's choice (fight, redeem, or join her)
- Alliance building (bringing enemies together)
- The Frozen Kingdom and the Dread King's throne room
- The Mediator's Rest (choosing your ending)

:
*For full NPC stat blocks, see Appendix A.* 
:
*For complete quest details, see individual quest chapters.* 
:
*This is YOUR campaign. Modify freely to fit your table's playstyle.* 
{{pageNumber,auto}}
{{footnote Appendix D: DM Quick Reference}}
\page

# Appendix E: Player Handouts

### Crossroads Rumors

*Give this to players during Quest 1.1-1.2*

1. "The Iron Guild is neutral, but Varak has favorites..."
2. "The Consortium's buying land cheap north of town."
3. "A syndicate nobody names moves goods through the Gray Market. Guards look the other way."
4. "Strange caravans at the gate. Flying foreign colors I don't recognize."
5. "The Black Chains are recruiting. Better pay, fewer questions."
6. "Tensions between the Crown and the frontier getting worse. War's coming."
7. "Someone's buying up all the silver. Weird, right?"
8. "The old temple district? Avoid it. Things happen there at night."
9. "Lucky Finn knows everything. For a price."
10. "That Kael fellow? Guild enforcer. Don't cross him."

---
{{pageNumber,auto}}
{{footnote Appendix E: Player Handouts}}
\page
# Appendix F: Maps

### Crossroads

![crossroads](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-crossroads.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

### Oleg's Warehouse

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-olegs-warehouse.png){position:absolute,top:150px,left:0px,width:100%}


{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Forest Road Ambush

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-forest-road-ambush.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Elara's Cottage

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-elara-cottage.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Red Wolf's Bandit Camp

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-red-wolf-bandit.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Pembroke Estate (Grounds + Ground Floor)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-pembroke-gound.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Pembroke Estate (Upper)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-pembroke-upstairs.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

### Courtroom / Trial Hall

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-courtroom.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Supply Convoy Route

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-supply-convoy-route.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Intelligence HQ / Safe House

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-defector-hq.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Vault of Whispers (Entrance + Gallery)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-vault-of-whispers-entrance.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Vault of Whispers (Bridge + Guardian)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-vault-of-whispers-bridge.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Royal Vault Level 1 (Entry Hall)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-royal-vault-floor-1.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Royal Vault Level 2 (Ward Zone)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-royal-vault-floor-2.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Royal Vault Level 3 (Trap Gallery)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-royal-vault-floor-3.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Royal Vault Level 4 (Puzzle Locks)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-royal-vault-floor-4.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Royal Vault Level 5 (The Vault)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-royal-vault-floor-5.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Judgment Border (Standoff)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-judgment-border.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Unbound Safehouse

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-unbound-safehouse.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Battlefield (Dreadhost Defense)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-dreadhost-defense.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Frozen Kingdom (Dead City)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-frozen-kingdom.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### Dread King's Throne Room

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-dread-king-throne-room.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page
### The Mediator's Rest (Grand Hall)

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/maps/BC-Maps/tirvandor-map-mediators-rest.png){position:absolute,top:150px,left:0px,width:100%}

{{pageNumber,auto}}
{{footnote Appendix F: Maps}}
\page

# Legal Notices and Licenses

---

## Copyright Notice

**TIRVANDOR: Blood & Coin Campaign Guide**

© 2025 Jason "Mixologee" Scheponik. All rights reserved.

This work contains original content created for the Tirvandor campaign setting. All original game mechanics, world lore, character names, place names, organization names, plot elements, and other creative content specific to Tirvandor are the intellectual property of Mixologee and are designated as Product Identity under the terms of the Open Game License v1.0a.

---

## System Reference Document Attribution

This work includes material from the **System Reference Document 5.2 ("SRD 5.2")** by Wizards of the Coast LLC, available at https://www.dndbeyond.com/srd. The SRD 5.2 is licensed under the **Creative Commons Attribution 4.0 International License**, available at https://creativecommons.org/licenses/by/4.0/legalcode.

This product is compatible with fifth edition.

Portions of this work that are derived from the SRD 5.2 are used under the terms of that Creative Commons license.

---

## Product Identity

The following are designated as Product Identity under the Open Game License v1.0a and are not Open Game Content:

### World Elements
- The name "Tirvandor" and all references to the Tirvandor campaign setting
- All proper names of locations, including but not limited to: Kaer Thandros, Goldreach, Silverpine, Aethermere, the Sundering Sea, the Contested Lands, Ironhold, and all settlement names
- All proper names of regions: Thaldros, Aethoria, and their subdivisions

\column

### Organizations & Factions
- The Iron Guild
- The Thornwood Syndicate
- The Silver Circle
- The Iron Legion
- All other faction names and organizational structures specific to Tirvandor

### Characters & Deities
- All character names appearing in this work, including NPCs and example characters
- The Seven Ascended (Thandros, Aethor, Moira, Kael, Sera, Mordain, and Sylvara)
- All deity names, domains, and mythologies specific to Tirvandor

### Historical Events
- The Worldrend
- The Age of Chains
- All timeline events and historical narratives specific to Tirvandor

### Game Mechanics (Tirvandor-Specific)
- All custom subclasses created for Tirvandor
- All custom spells created for Tirvandor
- Ley line magic system
- All Tirvandor-specific magic items

### Creative Elements
- All artwork, maps, and illustrations included in this work
- All narrative text, flavor text, and descriptive passages specific to Tirvandor
- Plot hooks, adventure seeds, and campaign scenarios

{{pageNumber,auto}}
{{footnote Legal Notices}}
\page

## Open Game Content

All game mechanics derived from the SRD 5.2, including but not limited to:
- Core character creation rules
- Standard race mechanics (ability score increases, traits)
- Standard class mechanics (hit points, proficiencies, class features)
- Equipment statistics
- Spell mechanics and descriptions from the SRD
- Condition descriptions
- Combat and skill check rules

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

**Open Game License v 1.0a** © 2000, Wizards of the Coast, Inc.

**System Reference Document 5.1** © 2016, Wizards of the Coast, Inc.; Authors Mike Mearls, Jeremy Crawford, Chris Perkins, Rodney Thompson, Peter Lee, James Wyatt, Robert J. Schwalb, Bruce R. Cordell, Chris Sims, and Steve Townshend, based on original material by E. Gary Gygax and Dave Arneson.

## End of License

{{padding-top:750px}}
{{homebreweryCredits
Made With

{{homebreweryIcon}}

The Homebrewery  
[Homebrewery.Naturalcrit.com](https://homebrewery.naturalcrit.com)
}}

{{pageNumber,auto}}
{{footnote Legal Notices}}
\page
{{backCover,wide}}

# Blood & Coin

*You're not heroes. You're professionals.* 
___
:
Welcome to **Crossroads**, where the only laws are contracts and survival. In **Blood & Coin**, you'll navigate a world of mercenary politics, criminal enterprises, and moral compromise. 
:
**This campaign will challenge you to:** 
- Make impossible choices where there's no "right" answer
- Build a reputation that opens doors, or closes them
- Balance profit against principle
- Survive in a world that doesn't care about your intentions

:
From fresh meat in the Iron Guild to power brokers who shape nations, your choices will echo through Tirvandor's history.
:
*Everyone has a price. What's yours?*

![background](/assets/naturalCrit/adventure_back_cover.jpg){position:absolute,bottom:0,left:0,height:100%}

{{logo

![](https://raw.githubusercontent.com/mixologee/tirvandor/main/tirvandor-project/all_artwork/janky-games-llc-logo.png){position:absolute,left:50px}

![](https://homebrewery.naturalcrit.com/assets/naturalCritLogoWhite.svg){position:absolute,right:110px}
 :: 
 ::
Homebrewery.Naturalcrit.com
}}