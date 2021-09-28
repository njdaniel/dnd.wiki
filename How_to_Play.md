# How_to_Play

## Combat

Intent of combat starts Combat.

Ambush grants a bonus beginning round for the ambushers when passing a stealth check against the ambushed's awareness(perception).Ambushed could still dodge or parry if are not caught flat-footed and pass a reflex(agility).

Combat is divided into 6sec rounds.

Combat for all combatants happens at the same time. 

The DM describes the situation, surrounding, and the current state of members in combat.
All character combatants declare their intentions for the round aloud in order or in secret by writing down.  
Decisions that characters can make:
 - Movement: direction, speed(charge, advance, carefully advance, hold ground), body movements(crouching, jumping, etc) 
 - Attacks: weapon, target, type_of_attack(thrust, swing, strike, throw, shoot, alt-attack(strike with hilt), number of attacks, dragging, feints, kicks)
   * Pick weapon
   * Pick target
   * Roll d20 for attack CB+SkillWithWeapon +- DM modifiers. If fail or crit fail stop here.
   * Defender can dodge, block/parry if aware. If defender succeeds stop here.
   * Roll damage. BB+weaponDmg(usually 1d6) on 6 explode and roll again. Add up.
   * Compare DamageThreshold to damage. Outcomes: damage is <= Dth, no dmg stop here. dmg > Dth by 1-5, light wound. dmg > Dth by 6-11, serious wound. dmg > Dth by 12-17, grievous wound. dmg > Dth by 18 or more, slain.
   * For each wound roll on it's wound chart
   * Record wound and condition of defender
   * Record exertion of attacker (takes energy to swing stuff)
 - Focus area: which way the character is facing
 - Raise Shield: direction of shield
 - Speech: shout commands, teamwork call-outs, war-cry intimidation
 - Magic: channel, cast spell
 - Wait: sometimes doing nothing is better, more time to aim, counter an attack and perform a riposte, prepare a swing but wait for the right time, observe
 - Misc: everything else be creative think of something 

DM narratives the combat as it unfolds and resolves conflicts in the order of time and describes the events, outcomes, and final state of the round. To begin the next round. Continue until combat is concluded.

### Alternative d6 Melee
When engaged in melee combat rolling multiple d20 can get cumbersome(especially for the DM). Rolling d6's can be a faster alternative. 
* Each d6 represents one ~action/sec\*
* At the beginning of Combat when desired actions are declared based on the timing left the DM grants the characters engaged in melee a number of d6 dice. Eg.(Starting engaged in melee with no intent of disengaging would be awarded 6 dice each)
* After dice are awarded, each determine dice to attack/parry (how aggressive/defensive) 
* DC is compared to opponent 
  - 6+ opponent totalCombatBonus(tCB) >= 2*(your tCB)
  - 5+ opponent totalCombatBonus(tCBopp) < 2*(your tCB) && > (your tCB)
  - 4+ tCBopp = tCByours
  - 3+ tCByour > tCBopp && tCBy < 2(tCBo)
  - 2+ tCBy >= 2(tCBo
* total Combat Bonus(tCB) = Combat Bonus(~-5 - +5) + (specific skill)(0 unskilled -> 10 master)
* eg. soldier CB = 4, 1h_sword-skill = 5, tCB = 9

Example1.
1 soldier(bastard-sword) vs 2 farmers(pitch-fork) starting engaged
soldier initiative=8 tCB=9 dThreshold=7(2+5(from armor) StrenghBonus=2 full-armor

farmers init=3 tCB=4 dThreshold=2 SB=2 no-armor

#### Round1:

- s 4-attack 2-parry
- f1 6-attack
- f2 4-attack 2-parry

* Roll attacks
- s needs 2+ (3, 2, 1, 1) 2 hits
- f1 need 6+ (6, 1, 1, 2, 5, 2) 1 hit
- f2 need 6+ (2, 5) 0 hits

Determine attack order sI= 8 > 2 fI
- s
- s
- f1

* S chooses f1 for first attack
  - no parry dice
  - Roll damage 1d6(explodes on 6) + StrengthBonus(SB) => Roll(d6)-> 3 + 2(SB) = 5 -> 5>2(f1dTh) but NOT 6+ greater => 1wound
  - No armor at hit location, starts bleeding. But not badly as only on the lightly wounded state

* S chooses f2 for 2nd
  - f2 uses parry die! needs 6.. 6! Successful parry. Can use extra parry die for counter -> 5.. no hit

* f1 attacks s
  - s has parry die, needs 2+ .. oh no 1!. 
  - Roll damage.. 6! -> explodes, roll again and add to total 6! 6+6, 1! 6+6+1 =13 -> 13dmg -7dTh = 6 which is 6+ over dTh so Soldier suffers 2 wounds. Down to Moderate wound state, roll for moderate wound. 
  - d20 for location (head: (20, 19), right arm: (18,17), left arm: (16,15), right leg: (14,13), left leg (12,11), body: <11)  -> 14 right leg
  - roll for moderate wound for leg, d20 -> 9 sliced muscle reduce movement and initiative by 20%(roundup) 8*.2 =2.4 -> 3 -> 8-3 = 5

#### Round 2:
* Determine dice
  - s 2a 1powerattack 2p (power-attack half I)
  - f1 6a
  - f2 4a 2p

* pa - 1hit with init of 2.5, 2a (1, 3) 1 hit with init of 5
* f1 (6, 5, 2, 2, 1, 3) 1 hits
* f2 (6, 6, 4, 2) 2 hits

* S can go first with A or 2nd with PA -> goes first -> so order of attacks is sA-f2A-f1A-f2A-sPA
* s attacks f1
  - no parry dice, but one hit that can be convert to a parry dice (Chambering). Removes f1A attack, rolls 4. failed chamber parry
  - rd6 =1 + 2 = 3 -> 3>2 = 1 wound. f1 goes down to moderately wounded. body wound. escapes debilitating injury
* f2 attacks twice
  - f1 lost his attack when attempting to chamber
  - s has 2 parry dice, needs 2+ (2, 1). parries one, misses another. 
  - f2 rolls for damage 5, 5<7. No damage
* Soldier makes powerful attack to f2
  - f2 uses two parry dice (5, 6). one success, blunts the damage
  - soldier would make 2d6 with power attack but it was partly reduces to 1d6. r=4 + 2 = 6 damage. 6>2 1 wound suffered

* f2 makes a resolve test d20 dc 10 + wound state - willpowerBonus(-1) - CB = 10+2+1-1 = 11 => rolls 9 decides to flee
* f1 10+1+1-1 - fleeing allies = 12 => 4 flees as well
* soldier with highest willpower and gave out 3 lvls of wounds vs 2 inflicted has the battlefield







\*Can be altered. Ex heavy swing from a 2h-axe takes ~2sec and would just roll 1die


### Shields

#### Types
*Buckler +1/6+

* Kite/Round 3+/3+

* Tower 3+ for melee/2+ for range per %of shield up

  - Shield bonus doesnt have to be used (eg 2+ save)
   
*edit_comment: are the below stats for range..?

  - 6/6 no roll; all attacks can be blocked by shield
  - 5/6 2+; if 2+ is rolled all attacks can be blocked by shield stat, otherwise use regular up to 5 times
  - 4/6 3+; if 3+ is rolled all attacks can be blocked by shield, otherwise user regular up to 4 times
  - 3/6 4+; if 4+ is rolled all attacks can be blocked by shield stat, otherwise use regular up to 3 times
  - 2/6 5+; if 5+ is rolled all attacks can be blocked by shield stat, otherwise use regular up to 2 times
  - 1/6 6+; if 6+ is rolled all attacks can be blocked by shield stat, otherwise use regular up to 1 time

alternative for shield blocks:
  - +1 to block Combat roll. eg. tCBB(total Combat Blocking Bonus) = tCB + 1
  - successful blocks generate another block die
  - only can block 90degree frontal attacks
  - unused original block die can be used for shield bash

#### Additional topics:
  - dual wielding 
  - 2-hander
  - polearm
  - sneak attack
  - teamwork
  - flanking
  - dif weapon damages
  - repostle


### Range

#### Types

* Bow

* Crossbow

* Gunpowder

#### How to use
##### Bow

* Bonus based on Perception. -5 - 5
* Skill 0: -2; (1-3): +0, (4-6): +1; (7-9): +2; (10): +3 => to 4+ d6 roll
* Range: WeaponStat + PB + Skill = optimal range; -> 2*(optimal_range): -1 to d6; 2*(op_range)-3*(op_range): -2 to d6.
* Stats for each weapon
* 1sec load, 1sec draw, 1sec aim, 2sec for take aim (+1)
* large target +1, still/very slow +1
* no aim -2, small -1, fast -1, light cover -1, heavy cover -2
* need to be able to see at some point in the round

##### Crossbow

* Like bow, longer reload, faster initial aim 300ms vs 750-1000ms

##### Gunpowder

* Like crossbow long reload, rarer, good vs armor


