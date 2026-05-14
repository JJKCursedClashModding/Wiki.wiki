# Data Tables Overview

## Attack Related Tables


**Action:** Assigns AttackSets to buttons + move/jump/dash/step/break fall 

**AttackSet:** Combos OR Multiple Attacks per button (based on Action or Behaviour Controller)

**Attack:** Controls attack properties such as animation, homing, transitions into other attacks, cursed energy usage, etc

**Damage:** Controls attack properties related to damage, hitstun, cursed energy gain, knockback, etc

For both Attack and Damage tables, each character has their attacks in one of the five files. This file "index" stays consistent across files. For example, if a characters attack is in AttackDataTable2.json, then his damage will also be in DamageDataTable2.json, and his dash will be in ActionDashDataTable2.json, etc.


### ActionDataTable

### AttackSetDataTable

### AttackDataTable(1-5)

### DamageDataTable(1-5)

## Movement Related Tables

### ActionBreakFallDataTable

### ActionDashDataTable(1-5)

### ActionMoveDataTable

### ActionStepDataTable


## Animation Related Tables

### CharacterAnimationDataTable

### CharacterAnimationSetDataTable

## Other Character Related Tables

### CharacterDataTable
### CharacterBaseParameterDataTable
### CharacterCursedEnergyDataTable
### CharacterSelectDataTable
### CharacterImageDataTable