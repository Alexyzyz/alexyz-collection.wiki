### (Legend) Context type
|Type|Description|
|---|:---|
|Data|This is just data|
|Event|This indicates an event that is triggered once|
|State|Similar to Event, but this is triggered every frame while still in that State|

### (Enum) CardArea
|Enum|Description|
|---|:---|
|`G.play`|Cards in your played hand|
|`G.hand`|Cards held in hand|
|`G.jokers`|Jokers in the Joker area|

### (Table) Context
`context` is a table that's used everywhere to pass around important data during the game.
|Property|Data type|Context type|Description|Base game example|
|:---|:---:|:---:|:---|:---|
|`poker_hands`|list **(table(???))**|Data|List containing data on each poker hand and their involvement in scoring (e.g. whether a played hand contains a Two Pair)|Spare Trousers|
|`blind`|table **(Blind)**|Data|Table containing data about the current blind|
|`cardarea`|enum **(CardArea)**|Data|The area currently "in play"|
|`other_card`|table **(Card)**|Data|The card currently "in play" other than this Joker|
|`other_joker`|table **(Card)**|Data|The Joker currently "in play" other than this Joker|
|`card_effects`|list **(???)**|Data|???|
|`scoring_name`|string|Data|The name of the poker hand being played|
|`full_hand`|list **(Card)**|Data|A list of every card in your played hand|
|`scoring_hand`|list **(Card)**|Data|A list of every _scoring_ card in your played hand|
|`repetition`|bool|Data|To indicate that repetition is being handled|
|`blueprint`|bool||Whether a Blueprint is being triggered|
|`blueprint_card`|||
|`setting_blind`|bool|Event|When entering a blind|Certificate, Chicot|
|`first_hand_drawn`|bool|Event|When the first hand of a round is drawn|DNA, Sixth Sense|
|`hand_drawn`|bool|Event|When a hand is drawn|
|`before`|bool|Event **(Scoring)**|(1) Before scoring begins|Spare Trousers|
|`individual`|bool|Event **(Scoring)**|(2) Scoring cards|
|`main_scoring`|bool|Event **(Scoring)**|(3) ???|
|`joker_main`|bool|Event **(Scoring)**|(4) Jokers|
|`after`|bool|Event **(Scoring)**|(5) After scoring ends|Ice Cream|
|`pre_discard`|bool|Event **(Discarding)**|(1) Before discarding|
|`discard`|bool|Event **(Discarding)**|(2) When discarding|
|`open_booster`|bool|Event|When opening a booster pack|Hallucination|
|`buying_card`|bool|Event|When buying a card|
|`selling_card`|bool|Event|When selling a card|Diet Cola, Invisible Joker, Luchador|
|`playing_card_added`|bool|Event|When a playing card is added to the deck|Hologram|
|`destroying_card`|bool|Event|_(Base source code, don't use)_ For marking a card to be destroyed|
|`destroy_card`|bool|Event|_(SMODS, use this one instead)_ For marking a card to be destroyed|
|`selling_self`|bool|Event|When this card is sold|
|`reroll_shop`|bool|Event|When the shop is rerolled|Flash Card|
|`ending_shop`|bool|Event|When the shop is exited|Perkeo|
|`skip_blind`|bool|Event|When the blind is skipped|Throwback|
|`skipping_booster`|bool|Event|When a booster pack is skipped|Red Card|
|`glass_shattered`|bool|Event|When a Glass card shattered||
|`remove_playing_cards`|bool|Event|When a playing card is removed from the deck (Hanged Man, Glass card shattering, etc)|
|`removed`|list **(table(Card))**|Data|List containing data on cards that were removed|
|`using_consumeable`|bool|Event|When a Consumable card is used|
|`consumeable`|table **(Card)**|Data|Table containing data on the Consumable card that was used|
|`debuffed_hand`|bool|Event|When a debuffed card is played|Matador|
|`end_of_round`|bool|State|At the end of the round|
|`game_over`|bool|Event|When encountering a game over|
|``|||
|``|||

### (Table) Blind
`blind` is a table containing data about the current blind.
|Property|Data Type|Description|
|---|---|---|
|`boss`|bool|Whether the current blind is a boss blind.|

### (Table) Game
`G.GAME` is a table containing data on the game.
|Property|Data Type|Description|
|:---|:---:|:---|
|`hands`|list **(PokerHand)**|Data on all of your poker hands (level, # of times played, etc)|
|`current_round`|table **(CurrentRound)**|Data on the current round|
|`hand`|table**(Hand)**|List of all cards held in hand|

### (Table) Hand
`G.GAME.hand` is a table containing data on the cards currently drawn and held in hand.
|Property|Data Type|Description|
|:---|:---:|:---|
|`cards`|list **(Card)**|List of cards held in hand|
|`add_to_highlighted(forced_card)`|method|`forced_card` The card to be force-selected|
|`unhighlight_all()`|method|Unselect every card held in hand|

### (Table) PokerHand
|Property|Data Type|Description|
|:---|:---:|:---|
|`level`|number|The level of this poker hand|
|`played_this_round`|number|How many times this poker hand has been played this run|

### (Table) CurrentRound
`current_round` is a table containing data on the current round.
|Property|Data Type|Description|
|:---|:---:|:---|
|`hands_played`|number|The amount of hands played this round|
|`discards_used`|number|The amount of discards used this round|

### (Table) PlayedHand
"PlayedHand" is an unofficial name. This is a table containing data on a card that's part of a played hand.
|Property|Data Type|Description|
|:---|:---:|:---|
|label|string|??? (ex "Base Card")|
|rank|number|This card's rank|
|playing_card|number|???|
|base_cost|number|This card's base cost|
|cost|number|This card's buying price|
|extra_cost|number|???
|sell_cost|number|This card's selling price|
|debuff|bool|Whether this card is debuffed|
|facing|string|Which way this card is facing (ex "front")|
|sprite_facing|string|Which way this card is _displayed_ facing (ex "front")|
|highlighted|bool||
|ability|table **(???)**|This card's ability, if any|
|params|table **(???)**|Additional parameters|
|||
|||
|||
|||
|||
|||