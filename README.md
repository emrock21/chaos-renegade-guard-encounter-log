# Chaos Renegade Guard Encounter Log

An on-chain ledger of Ork descriptions of encounters with Chaos Renegade Guard  
regiments: Blood Pact, Sons of Sek, Vraksian Renegades, and other traitor forces.  
Each entry uses a short 3‑line format describing how the renegades acted and  
how the scrap ended. The community votes whether the encounter was  
**WAAAGH-approved** or **not proppa'.**

---

## Contract

Deployed on Base:  
`0x87d60cCBA8752391066C8Db4D48c5D9EB8C7cB53`  
https://basescan.org/address/0x87d60ccba8752391066c8db4d48c5d9eb8c7cb53#code

Main file: `contracts/ChaosRenegadeGuardEncounterLog.sol`

---

## How it works

Each entry stores:

- `regiment` – Blood Pact, Vraksian Renegades, Sons of Sek, etc.  
- `behavior` – Short description of how they acted  
- `outcome` – Short description of how the fight ended  
- `approved` / `rejected` – Community votes  

Entry **0** is a built-in example.

---

## Example encounter

```solidity
recordEncounter(
  "Blood Pact",
  "Da renegades marched in neat lines like dey thought dey were real soldiers.",
  "Da scrap ended wiv dust, shoutin', an' da boyz admirin' how stubborn dey kept shootin'."
);

Voting
voteEncounter(1, true);   // WAAAGH-approved
voteEncounter(1, false);  // Not proppa'

Closing Note
A gritty chronicle of traitor regiments —
da disciplined ones, da messy ones,
an' da ones dat run faster than a grot dodgin' chores.
