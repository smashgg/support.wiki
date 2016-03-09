## Description
This endpoint provides a way to quickly set up bracketing and seeding for multiple events of a tournament. For each event, you provide a list of phases with information describing the basic information of the phase along with the source and ordering of all seeds in it.

## Structure
#### Top-level
Argument   | Example                        | Required   | Description
---------- | -----------                    | ---------- | -----------
`events`   | Array of `EventConfig` objects | Required   | [EventConfig](#eventconfig)
`partial`  | `true`                         | Optional   | If this is not set (or `false`), then the import will assume that each `EventConfig` is a full representation of an event. This means that any data or relationships not specified in the config is subject to be modified or deleted.

#### `EventConfig`
Argument   | Example                        | Required    | Description
---------- | -----------                    | ----------  | -----------
`type`     | `"melee_singles"`              | Conditional | Any underscore-joined combination of `["melee", "wiiu", "brawl", "64", "pm"]` and `["singles", "doubles"]`. Required unless `id` is provided.
`id`       | `10024`                        | Optional    | ID of the event
`skills`   | `{1234: 10, 1235: 6}`          | Optional    | Optional mapping of participant ID to skill tier. Skill tiers range from 0 to 10 where 10 is the most skilled tier of player. This is used in bracket projections and automatic bracket ordering.
`phases`   | Array of `PhaseConfig` objects | Optional    | [PhaseConfig](#phaseconfig)

#### `PhaseConfig`
Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`name`  | `"Pools"`, `"Top 32"`                            | Required | Publicly visible name of the phase
`type`  | `"double_elimination"`                           | Required | One of `["round_robin", "double_elimination", "single_elimination"]`
`pools` | `4`, `PoolConfig`, or `[PoolConfig, PoolConfig]` | Optional | Either an integer number of pools, [PoolConfig](#poolconfig) object or array of [PoolConfigs](#poolconfig). Defaults to 1.
`seeds` | array of `SeedConfig` objects                    | Optional | [SeedConfig](#seedconfig)

#### `PoolConfig`
Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`stationStart` | `1`   | Optional | Used in conjunction with `stationEnd` or `stations`, specifies the starting station number in a range
`stationEnd`   | `16`  | Optional | The ending station number in a range
`station`      | `1`   | Optional | If specified, all pools in the phase will be assigned to this station
`stations`     | `4`   | Optional | A range offset for the number of stations. `{stations: 4, stationStart: 4}` will create stations 4, 5, 6, and 7.
`waveStart`    | `"A"` | Optional | Used in conjunction with `waveEnd` or `waves`, specifies the starting wave name in a range
`waveEnd`      | `"D"` | Optional | The ending wave name in a range
`wave`         | `"C"` | Optional | If specified, all pools in the phase will be assigned to this wave
`waves`        | `2`   | Optional | A range offset for the number of waves. `{waves: 4, waveStart: "C"}` will create waves C, D, E, and F.

#### `SeedConfig`
Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`seed`        | `3`                       | Optional | The ordering of this seed within the phase. 1 is the highest seeded position. If this field is omitted from all seeds in this phase, the current / default seeding will be used. If only some seeds are given a seed number, the rest will be considered unseeded and ordered randomly below the seeded players.
`origin`      | `SeedOriginConfig` object | Required | [SeedOriginConfig](#seedoriginconfig)
`destination` | `SeedDestConfig` object   | Required | [SeedDestConfig](#seeddestconfig)

#### `SeedOriginConfig`
This object defines the way that this seed enters the phase. If this is a phase where participants are
added directly, then only the `id` of the participant is required. If this seed's participant
progresses from another phase, both `pool` and `progression_order` are required.

Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`id`                | `10252` | Optional | ID of the participant to assign to this seed. Participant IDs can be found in our attendee export CSV. If this is provided, all other parameters are ignored.
`pool`              | `B201`  | Optional | Name of the pool that progresses a player to this seed spot
`progression_order` | `1`     | Optional | Progression order in the origin pool. This is ordered so that the highest placed progression is order 1. If multiple players progress from the same placement, order is sorted vertically descending down the bracket.


#### `SeedDestConfig`
This object defines the location of this seed within the phase. 

Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`pool`             | `E200`    | Conditional | The pool that this seed should be placed in. This is required unless the phase has only 1 pool.
`seed`             | `4`       | Optional    | The ordering of this seed within its destination pool. If omitted, this will be assigned based on phase-level seeding.
`bracket_location` | `1`, `L3` | Optional    | This field gives advanced control of the way seeds are laid out on the bracket. Locations start at 1 at the first player spot of the top match of round 1. So, the first matchup is location 1 vs 2. In double elimination brackets 'W1' and 'L1' can be used to place people directly into the losers side of the bracket. Rounds must have a power of 2 number of players, so any missing location will be filled with a bye. `seed` must also be specified for this field to be used.


### Example
This example sets up 4 round robin pools, each with 3 players in them. The top 2 players progress to
a Top 8 bracket, where 1st place from moves into the winners side of the bracket and 2nd moves into
losers.
```
{
	"events": [{
		"type": "melee_singles",
		"skills": {
		},
		"phases": [{
			"name": "Pools",
			"type": "round_robin",
			"pools": {
				"waveStart": "A",
				"waveEnd": "B",
				"stationStart": "1",
				"stationEnd": "2"
			},
			"seeds": [
				{
					"seed": "1",
					"origin": {
						"id": "10000"
					},
					"destination": {
						"pool": "A1"
					}
				},
				{
					"seed": "2",
					"origin": {
						"id": "10001"
					},
					"destination": {
						"pool": "A2"
					}
				},
				{
					"seed": "3",
					"origin": {
						"id": "10002"
					},
					"destination": {
						"pool": "B1"
					}
				},
				{
					"seed": "4",
					"origin": {
						"id": "10003"
					},
					"destination": {
						"pool": "B2"
					}
				},
				{
					"seed": "5",
					"origin": {
						"id": "10004"
					},
					"destination": {
						"pool": "B2"
					}
				},
				{
					"seed": "6",
					"origin": {
						"id": "10005"
					},
					"destination": {
						"pool": "B1"
					}
				},
				{
					"seed": "7",
					"origin": {
						"id": "10006"
					},
					"destination": {
						"pool": "A2"
					}
				},
				{
					"seed": "8",
					"origin": {
						"id": "10007"
					},
					"destination": {
						"pool": "A1"
					}
				},
				{
					"seed": "9",
					"origin": {
						"id": "10008"
					},
					"destination": {
						"pool": "A1"
					}
				},
				{
					"seed": "10",
					"origin": {
						"id": "10009"
					},
					"destination": {
						"pool": "A2"
					}
				},
				{
					"seed": "11",
					"origin": {
						"id": "10010"
					},
					"destination": {
						"pool": "B1"
					}
				},
				{
					"seed": "12",
					"origin": {
						"id": "10011"
					},
					"destination": {
						"pool": "B2"
					}
				},
			]
		}, {
			"name": "Top 8",
			"type": "double_elimination",
			"pools": 1,
			"seeds": [
				{
					"seed": "1",
					"origin": {
						"pool": "A1",
						"progression_order": "1"
					},
					"destination": {
						"seed": "1",
						"bracket_location": "W1"
					}
				},
				{
					"seed": "2",
					"origin": {
						"pool": "A2",
						"progression_order": "1"
					},
					"destination": {
						"seed": "2",
						"bracket_location": "W3"
					}
				},
				{
					"seed": "3",
					"origin": {
						"pool": "A3",
						"progression_order": "1"
					},
					"destination": {
						"seed": "3",
						"bracket_location": "W4"
					}
				},
				{
					"seed": "4",
					"origin": {
						"pool": "A4",
						"progression_order": "1"
					},
					"destination": {
						"seed": "4",
						"bracket_location": "W2"
					}
				},
				{
					"seed": "5",
					"origin": {
						"pool": "A4",
						"progression_order": "2"
					},
					"destination": {
						"seed": "5",
						"bracket_location": "L1"
					}
				},
				{
					"seed": "6",
					"origin": {
						"pool": "A3",
						"progression_order": "2"
					},
					"destination": {
						"seed": "6",
						"bracket_location": "L3"
					}
				},
				{
					"seed": "7",
					"origin": {
						"pool": "A2",
						"progression_order": "2"
					},
					"destination": {
						"seed": "7",
						"bracket_location": "L4"
					}
				},
				{
					"seed": "8",
					"origin": {
						"pool": "A1",
						"progression_order": "2"
					},
					"destination": {
						"seed": "8",
						"bracket_location": "L2"
					}
				}
			]
		}]
	}, {
```
