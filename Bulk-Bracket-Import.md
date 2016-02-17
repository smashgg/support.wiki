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
`type`   | `"melee_singles"`              | Required | Any underscore-joined combination of `["melee", "wiiu", "brawl", "64", "pm"]` and `["singles", "doubles"]`.
`skills` | `{1234: 10, 1235: 6}`          | Optional | Optional mapping of participant ID to skill tier. Skill tiers range from 0 to 10 where 10 is the most skilled tier of player. This is used in bracket projections and automatic bracket ordering.
`phases` | Array of `PhaseConfig` objects | Optional |

#### `PhaseConfig`
Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`name`  | `"Pools"`, `"Top 32"`         | Required | Publicly visible name of the phase
`type`  | `"double_elimination"`        | Required | One of `["round_robin", "double_elimination", "single_elimination"]`
`pools` | `4` or `PoolConfig` object    | Optional | Either an integer number of pools or `PoolConfig` object. Defaults to 1.
`seeds` | array of `SeedConfig` objects | Optional |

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
`seed`        | `3`                       | Optional | The ordering of this seed within the phase. 1 is the highest seeded position.
`origin`      | `SeedOriginConfig` object | Required | [SeedOriginConfig](#seedoriginconfig)
`destination` | `SeedDestConfig` object   | Required |

#### `SeedOriginConfig`
This object defines the way that this seed enters the phase. If this is a phase where participants are
added directly, then only the `id` of the participant is required. If this seed's participant
progresses from another phase, both `pool` and `progression_order` are required.

Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`id`                | `10252` | Optional | ID of the participant to assign to this seed. Participant IDs can be found in our attendee export CSV. If this is provided, all other parameters are ignored.
`pool`              | `B201`  | Optional |
`progression_order` | `1`     | Optional |


#### `SeedDestConfig`
This object defines the location of this seed within the phase. 

Argument   | Example     | Required   | Description
---------- | ----------- | ---------- | -----------
`pool`             |  | Optional |
`seed`             |  | Optional |
`bracket_location` |  | Optional |
