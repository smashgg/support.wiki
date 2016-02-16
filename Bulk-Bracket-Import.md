## Description
This endpoint provides a way to quickly set up bracketing and seeding for multiple events of a tournament. For each event, you provide a list of phases with information describing the basic information of the phase along with the source and ordering of all seeds in it.

## Structure
#### Top-level
Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`events` | Array of `EventConfig` objects | Required | 

#### `EventConfig`
Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`type` | "melee_singles" | Required | Any underscore-joined combination of `['melee', 'wiiu', 'brawl', '64', 'pm']` and `['singles', 'doubles']`
`phases` | Array of `PhaseConfig` objects | Required | 