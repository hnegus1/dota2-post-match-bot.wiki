
# Introduction

In addition to the (loosely) [documented](https://wiki.teamfortress.com/wiki/WebAPI) API calls, Valve also has a number of undocumented calls. These have been tracked by [this website](https://steamapi.xpaw.me/#). A lot of the undocumented ones don't work, but some of them are available to us (for now at least!).

GetLeagueData contains information on a given tournament, from the name to the prize pool, to the streams, to the tournament bracket. 

The main thing that we are after is the tournament bracket. This means that matches are not tracked and parsed in a vacuum - we can add context to the matches. IE - we can say that PSG.LGD have won their match and have moved on to winners finals while Team Liquid have fallen to the lower bracket.

Nonetheless, this document attempts to note down the response given from GetLeagueData and what each thing means.

Note that everything in *italics* is assumed and not confirmed.

# info

Contains some basic information on the tournament

| Node | Description |
|--|--|
| league_id | The official ID of the league used by Valve and third party websites |
| name | The tournament name |
| tier | The tournament tier |
| region | The tournament region |
| url | The tournament organiser's website |
| description | Tournament description (sometimes it's just the URL repeated) |
| start_timestamp | The time that the tournament starts in [unix time](https://en.wikipedia.org/wiki/Unix_time) |
| end_timestamp | The time that the tournament ends in [unix time](https://en.wikipedia.org/wiki/Unix_time) |
| image_bits | Unknown |
| status | The status of the tournament |
| most_recent_activity | *The time of the most recent match of the tournament in [unix time](https://en.wikipedia.org/wiki/Unix_time)*  | 
| registration_period | Unknown |

## tier
From what I can tell...  

|Tier| Description |
|--|--|
| 5 | The International |
| 4 | DPC Major Events |
| 3 | DPC Minor Events|
| 2 | Non-DPC Events |
| 1 | Unknown |

Overall, I wouldn't recommend using this system to distinguish between tournament tiers unless you are distinguishing DPC events from other events. Many low-key, semi-pro leagues can be bundled in the same tier as an international ESL event for example.
## region

| Region ID| Region |
|--|--|
| 1 | North America |
| 2 | South America |
| 3 | Europe |
| 4 | CIS |
| 5 | China |
| 6 | South-East Asia |

*Proof that NA is the number 1 region* ;)

## status

| Status ID | Description |
|--|--|
| 5 | Finished |
| 3 | *Just finished? Or could be ongoing*  |

The rest is unknown. Need to track a league through its life-cycle to gain more information

# prize_pool

Documents a tournaments prize pool

|Node| Description |
|--|--|
| base_prize_pool | The base prize pool before crowdfunding/Valve's contribution for DPC events|
| total_prize_pool | The total prize pool for the tournament including crowdfunding/Valve's contribution for DPC events|
| prize_split_pct_x100 | The prize money for each placing, divided by 100 for some reason.|
| prize_pool_items | Steam items that contribute to the prize pool of the tournament|

## prize_pool_items

Steam items that contribute to the prize pool of the tournament. Most of this stuff I am heavily assuming what it is.

|Node| Description |
|--|--|
| item_def | *The steam item ID* |
| sales_stop_timestamp | *The time in which the item is removed from sale* |
| revenue_pct | The percentage of revenue from the item that goes towards the prize pool |
| revenue_cents_per_sale | *The number of cents from each sale that goes towards the prize pool (heavily assumed)*|   

# admins

No tournaments seem to use this node so I can't document what it is. I would assume it has something to do with the details of the TOs - potentially used for qualifiers, etc?

# streams

Information about the tournament streams (twitch, steamtv, etc)

| Node | Description |
|--|--|
| stream_id | Stream ID (Appears to be unique for each URL) |
| language | The stream's language |
| name | The stream's description |
| broadcast_provider | The streaming platform |
| stream_url | The stream's URL | 
| vod_url | The VOD URL (TOs don't seem to use this) |

## language

Because ISO 639.2 is too much hassle...

| Language ID | Language |
|--|--|
| 0 | English |
| 6 | Chinese |
| 8 | Russian |

This is all I have so far. Please let me know if you find any more.

## broadcast_provider

The streaming platform

|Broadcast Provider ID| Streaming Platform |
|--|--|
| 1 | Steam TV |
| 2 | Twitch |
| 100 | Other (I've seen ESL and Huomao)|

Again, this is all I have. Please let me know if you find any more.

# node_groups

The tournament bracket itself. Most DPC events use this. Many international tournaments may opt to not use it in which case series_infos should be examined instead.

Also note that occasionally these nodes are not used by TOs or not used in the correct way - starting times for series can be 0, node groups from a year ago can still be ongoing, etc.

|Node| Description |
|--|--|
| name | The name of the node (ie- 'group stage' or 'playoffs' |
| node_group_id | The node group ID. Is local to each tournament |
| parent_node_group_id | The node group ID of its parent. Is 0 if it has no parent |
| incoming_node_group_ids | Node groups that have influenced the seeding/setup of the current node group's matches (eg - the playoff node group will have the group stage node groups as its incoming node groups) |
| advancing_node_group_id | The node group which seeding/setups will be affected by the current node group |
| advancing_team_count | The number of teams that will advance from this node group into the advancing node group | 
| team_count | The number of teams competing in the node group |
| node_group_type | The node group type | 
| default_node_type | Unknown |
| round | Unknown - it's been 1 for all nodes examined so far - probably unused |
| max_rounds | Unknown - it's been 1 for all nodes examined so far - probably unused|   
| is_tiebreaker | Is this node group a tie-breaker (eg - round robin group stages)|
| is_final_group | Is the final node group in the tournament (likely the playoffs) | 
| is_completed | Has the final match of the node group been played? Note that some TOs never set this value in some node groups to true - TI8 is still ongoing, forever into the infinity. |
| phase | The phase of the tournament |
| region | The region the node group takes place in. It's here as well as in info since sometimes qualifiers are documented and in that case, the region that the qualifier is in is used. 
| start_time | The start time of the node group in [unix time](https://en.wikipedia.org/wiki/Unix_time)|
| end_time | The end time of the node group in [unix time](https://en.wikipedia.org/wiki/Unix_time)|
| team_standings | The team standings for the node group. Note that this may not necessarily reflect the actual standings for a node group. Check if it has a standing field first. | 
| nodes| Essentially represents a series that belongs to that node group. |
| node_groups | Any child node groups that the node group has (eg - group stages will often have a bunch of node groups to represent each group) | 

## phase

The phase of the tournament.

| Phase ID | Description |
|--|--|
| 1 | Qualifier |
| 2 | Group Stage|
| 3 | Playoffs |

## region

The region that the node group takes place in

| Region ID| Region |
|--|--|
| 1 | North America |
| 2 | South America |
| 3 | Europe |
| 4 | CIS |
| 5 | China |
| 6 | South-East Asia |

## team_standings

As mentioned, the safe bet here is that if the response has a standing field, then it's an accurate ranking. Otherwise, it's kind of useless. 

| Node | Description |
|--|--|
| standing | The team's standing within a node group |
| team_id | The Dota 2 team ID that Valve and third party websites use |
| team_name | The team name |
| team_tag | The team tag (the thing preceding the player's name in game among other things) |
| team_logo | The team logo's UGC id ([see here)](https://wiki.teamfortress.com/wiki/WebAPI/GetUGCFileDetails) |  
| team_logo_url | The link to the team logo itself because Valve got bored of using UGC ids apparently. You also have to add the .png extension to the end once you've downloaded it. | 
| score | *The inverse ranking of a team in the node_group (eg- if you win TI, you get a score of 16. If you lose, you get a score of 1) I'm sure TOs will use this in lots of different, interesting ways*   |
| wins | The number of wins a team has. Not used by some TOs |
| losses | The number of losses a team has. Not used by some TOs |

## nodes

Essentially represents a series in a node group

|Node| Description  |
|--|--|
| name | The given name of a node. Sometimes it's blank. Other times, it has a helpful name like 'UB Quarterfinal' or something. |
| node_id | The id of a node. Node IDs are local to tournaments |
| node_group_id | The id of the node_group that the node belongs to | 
| winning_node_id | The id of the node that the winner will advance to next. If it's 0, it means the tournament is over or it's some kind of group stage round-robin match |
| losing_node_id | The id of the node that the loser will advance to next. If it's 0, it means the loser will be eliminated or it's some kind of group stage round-robin match |
| node_type | The node type |
| scheduled_time | The time that the series is meant to start. This will likely be 0 until it's closer until a day or so before the series |
| actual_time | The actual time the series started. This is sometimes unused.|
| series_id | The Dota 2 series ID used by Valve and third party sites |
| team_1_id | The Dota 2 team ID of the first team in the series used by Valve and third party sites |
| team_2_id | The Dota 2 team ID of the second team in the series used by Valve and third party sites| 
| matches | A list of matches in the series |
| team_1_wins | The number of wins that team 1 has |
| team_2_wins | The number of wins that team 2 has |
| has_started | Has the series started? |
| is_completed | Has the series finished? |   
| stream_ids | The stream ids of the streams of which the game was broadcast |
| incoming_node_id_1 | For a series whose participants are determined for a previous round, the incoming node id represents one of the nodes from whence it came. |
| incoming_node_id_2 | For a series whose participants are determined for a previous round, the incoming node id represents one of the nodes from whence it came. |

Note that this service is a lot slower to update than the SteamPowered API. 

### node_type

|Node Type ID| Description |
|--|--|
| 1 | Best of One  |
| 2 | Best of Three |
| 3 | Best of Five | 
| 4 | Best of Two (*The technology is here!*) | 

### matches

|Node| Description |
|--|--|
| match_id | The Dota 2 match ID used by Valve and third-party sites |
| winning_team_id | The Dota2 team ID of the team who won the match |

# series_infos

In the event that the tournament does not used node_groups, you are stuck with just a list of series. These series are not in sequence (ie- the grand finals of a tournament will not be the last element in the list)

| Node | Description |
|--|--|
| series_id | The Dota 2 Series ID used by Valve and third-party websites |
| series_type | The series type (this is different from node type)|
| start_time | The start time of the series in [unix time](https://en.wikipedia.org/wiki/Unix_time) |
| match_ids | A list of all match ids in the series |
| team_id_1 | The Dota 2 Team ID of team 1 |
| team_id_2 | The Dota 2 Team ID of team 2 | 

## series type

| Series Type ID | Description | 
| -- | -- |
| 0 | Best of One |
| 1 | Best of Three |
| 2 | Best of Five |

There is no ID for best of twos.  

# registered_players

In terms of finding a list of players that played for a specific team in a specific tournament, this node is pretty useless. The reason being is that it automatically updates the rosters based on the present day. Eg- if you look at the registered players for TI8, It'll say w33 is playing for Liquid instead of Matumbaman. 

A better way would probably be to parse a match to check the roster of each team.

Nonetheless...

|Node| Description |
|--|--|
| account_id | The Steam account ID of the player |
| name | The player name |
| team_id | The Dota 2 team ID of the team that the player belongs to | 