# Ethics
# Updated: 2026-10-20
#
# One entry defines one ethic. All fields are optional unless marked Required.
# Defines named below are in common/defines/00_defines.txt.
#
# An ethic is one core value of an empire. Ethics control which authorities, civics, policies, and
# diplomatic stances an empire can use. The pop_attraction and country_attraction of an ethic
# set how many pops of each pop group hold that ethic. See "Attraction".
#
# ethic_test_01 = {
#
#	### Identity ###
#
#	cost = 1									# Required. Points from the budget. Regular 1, fanatic 2,
#												# and absolute or gestalt 3. The budget is define
#												# NGameplay.ETHOS_MAX_POINTS (3).
#	category = "col"							# Required. Values: "col", "xen", "mil", "spi", "hive".
#												# Maximum one ethic per category.
#	category_value = 1							# Required. Position on the category axis. Each tier has its own
#												# value. The absolute tier has the end value, 0 or 6.
#	category_opposite = yes						# Default no. Opposite pole of the axis, for example Egalitarian in "col".
#
#	### Variants ###
#
#	absolute_variant = <ethic_key>				# Set on the regular and fanatic tiers. If absent, the ethic is
#												# absolute.
#	fanatic_variant = <ethic_key>				# Set on the regular and absolute tiers. If absent, the ethic is
#												# fanatic.
#	regular_variant = <ethic_key>				# Set on the fanatic and absolute tiers. If absent, the ethic is
#												# regular.
#	use_for_pops = no							# Default yes. If no, no pop group can hold this ethic, and the
#												# point adjustment scores it at 0.
#
#	### Hardcoded flags ###
#
#	xenophobe = yes								# Default no. If an empire holds an ethic with this flag, it sees
#												# ships and fleets it has no communications with under the loc key
#												# NO_COMMUNICATIONS_VESSEL_XENOPHOBE or
#												# NO_COMMUNICATIONS_FLEET_XENOPHOBE ("Alien Menace"). Stations
#												# keep NO_COMMUNICATIONS_STATION. The flag has no other effect.
#												# The is_xenophobe scripted trigger tests has_ethic, not this flag.
#	xenophile = yes								# Default no. If an empire holds an ethic with this flag, the AI
#												# of that empire considers buying pops on the slave market, as an AI
#												# with the slaver or liberator personality does. The AI still checks
#												# its economy before it buys. The flag has no other effect.
#
#	### Availability ###
#
#	playable = {}								# Trigger, scope: country. If no empire exists, a temporary country.
#												# Empire design availability, for example a DLC check.
#
#	### Modifiers ###
#
#	country_modifier = {}						# Country modifier applied when the empire has this ethic.
#	pop_group_modifier = {}						# Pop group modifier applied to each pop group with this ethic,
#												# multiplied by the pops of the group that hold the ethic ÷ all pops
#												# of the group. Group size and define NPop.POP_BULK_UNIT_SIZE have
#												# no effect. No effect when use_for_pops = no. Not used in vanilla.
#	triggered_country_modifier = {}				# Repeatable. Country modifier applied when the empire has this
#												# ethic and the potential trigger is true. Scope: country.
#
#	### Attraction ###
#
#	pop_attraction = {}							# Scriptable value, scope: pop group. No effect when use_for_pops = no.
#	country_attraction = {}						# Scriptable value, scope: country. Evaluated for all ethics.
#	pop_attraction_tag = {}						# Interface only. Repeatable. desc and country scope trigger for the
#												# attraction tooltip.
#	random_weight = {}							# Scriptable value, scope: country when an empire exists. Weight for
#												# random ethic selection.
#
#	### Leader generation ###
#
#	leader_background_job_weight = {}			# Avoid. Use the job fields. See "Leader generation" in
#												# ../leader_classes/00_README.txt.
#
#	### Tags ###
#
#	tags = {}									# Loc keys in the tooltip. No mechanical effect.
#
# }
#
#
# ### Slots and costs ###
#
# Budget: define NGameplay.ETHOS_MAX_POINTS (3). Regular 1, fanatic 2, absolute 3, gestalt 3.
# The engine treats an ethic as gestalt only if its key is ethic_gestalt_consciousness.
#
# Valid sets:
#
#	3 regular
#	1 fanatic + 1 regular
#	1 absolute
#	Gestalt consciousness
#
# Maximum one ethic per category. When an empire shifts to an ethic:
#
#	Held ethic					New ethic		Result
#	None in the category		Any tier		The empire adds the new ethic.
#	Opposite pole				Any tier		The new ethic replaces the held ethic.
#	Same pole, regular			Regular			The held ethic becomes fanatic.
#	Same pole, regular			Fanatic			The held ethic becomes fanatic.
#	Same pole, regular			Absolute		The held ethic becomes absolute.
#	Same pole, fanatic			Regular			No change.
#	Same pole, fanatic			Fanatic			No change.
#	Same pole, fanatic			Absolute		The held ethic becomes absolute.
#	Same pole, absolute			Any tier		No change.
#
# After any result except "No change", an adjustment brings the ethics to exactly 3 points:
#
#	Over budget								# Removes or downgrades the held ethic with the lowest attraction.
#	Under budget							# Adds or upgrades the ethic with the highest attraction.
#	Held fanatic attraction					# Its regular attraction ÷ 10.
#	Held absolute attraction				# Its own attraction, which is 0 unless defined. Thus the
#											# adjustment downgrades an absolute to fanatic first.
#	Not adjusted							# The gestalt ethic, and the category that shifted.
#
#
# ### Categories ###
#
# A category is a group of mutually exclusive ethics, identified by a short string code. The
# categories are entries in common/ethic_categories, with no fields. To add a category, add an
# entry there. The empire designer also needs an icon named ethic_<category>_selected in
# interface/customize_species_editors.gui. Without it, the selection highlight does not show.
#
#	"col"									# Authoritarian, Egalitarian
#	"xen"									# Xenophobe, Xenophile
#	"mil"									# Militarist, Pacifist
#	"spi"									# Spiritualist, Materialist
#	"hive"									# Gestalt Consciousness, no opposite
#
# Each axis has two poles. One pole sets category_opposite. Opposite poles cannot coexist.
# category_value is the position on the axis. Triggers compare it. Vanilla values:
#
#	category_opposite = no					# Absolute 0, fanatic 1, regular 2.
#	category_opposite = yes					# Regular 4, fanatic 5, absolute 6.
#
#
# ### Ethic tiers ###
#
# All ethics except gestalt: three tiers.
#
#	Tier		Key							Cost	Variant fields set
#	Regular		ethic_<name>				1		fanatic_variant, absolute_variant
#	Fanatic		ethic_fanatic_<name>		2		regular_variant, absolute_variant
#	Absolute	ethic_absolute_<name>		3		regular_variant, fanatic_variant
#
# An ethic has no tier field. Its tier is the one whose *_variant field it leaves unset. If an
# ethic sets fewer than two *_variant fields, it counts as more than one tier, with no error.
#
# Fanatic and absolute tiers in vanilla:
#
#	use_for_pops							# no.
#	pop_attraction							# Not defined.
#	country_attraction						# Not defined.
#	random_weight							# Defined. The absolute tier uses base 0 and is never selected.
#
# Leader background ethic keys use the regular tier. A fanatic or absolute empire matches the
# regular tier. See "Leader generation" in ../leader_classes/00_README.txt.
#
#
# ### Attraction ###
#
# These fields set how many pops of each pop group hold each ethic. A pop group stores a pop count
# for each ethic. The interface shows it as a percentage of the group size. A regular tier
# defines both fields.
#
#	pop_attraction							# Evaluated for each pop group. Scope: pop group.
#	country_attraction						# Evaluated once for the empire, then added to the attraction of
#											# each pop group of the empire. Scope: country.
#
# The point adjustment after a shift ranks each ethic by:
#
#	Σ (Size × Attraction)						# Each owned pop group with random ethics.
#	÷ Σ Size
#
#	Attraction = max(
#		0,
#		(
#			pop_attraction						# Scope: pop group.
#			+ country_attraction				# The cached value for the empire.
#		)
#		× (
#			1
#			+ pop_<ethic>_attraction_mult		# Modifier on the pop group.
#			+ pop_government_ethic_attraction	# Modifier on the pop group. Only when the
#												# empire holds the ethic, at any tier.
#		)
#	)
#
# Ethics recalculation of a pop group:
#
#	Interval									# Only for a country type with shuffle_pop_ethos = yes. Every
#												# define NGameplay.POP_ETHOS_DIVERGENCE_INTERVAL (18) days
#												# ÷ (1 + pop_ethics_shift_speed_mult). If 1 +
#												# pop_ethics_shift_speed_mult ≤ 0, no recalculation.
#	Chance										# Define NGameplay.POP_ETHOS_DIVERGENCE_RATE_MULT (0.05) at each
#												# interval.
#	Average										# Interval ÷ chance: 360 days at the default values.
#	No ethics									# A pop group with no ethics, for example a new one from
#												# create_pop_group, recalculates on its next daily update.
#	Result										# For each ethic, the number of pops with that ethic is equal to
#												# round(Attraction ÷ Σ Attraction × group size). An ethic with
#												# Attraction below define NGameplay.POP_ETHOS_MIN_ATTRACTION (2.1) is
#												# assigned no pops and is left out of the summation term. If the
#												# Attraction of no ethic reaches POP_ETHOS_MIN_ATTRACTION (2.1), this
#												# rule does not apply. If no ethic gets pops, all pops of the group
#												# take the ethic with the highest Attraction.
#
# Vanilla ethics use the following pattern for pop_attraction. ETHIC takes the short name,
# for example authoritarian, not ethic_authoritarian. The inline scripts and the
# blocks_ethic_attraction scripted trigger build the trigger is_$ETHIC$ from it.
#
#		pop_attraction = {
#			base = 1
#			inline_script = {
#				script = "ethics/governor_pop_attraction"
#				ETHIC = authoritarian
#				ETHIC_OPPOSED = egalitarian
#			}
#			inline_script = {
#				script = "ethics/stately_acclaim_pop_attraction"
#				ETHIC = authoritarian
#			}
#			modifier = {
#				factor = 0
#				has_trait = trait_hive_mind			# Hive minded pops get pop_attraction 0.
#			}
#			modifier = {
#				factor = 0
#				owner? = {
#					blocks_ethic_attraction = {		# See below.
#						ETHIC = authoritarian
#					}
#				}
#				desc = FROM_EMPIRE
#			}
#		}
#
# blocks_ethic_attraction is a scripted trigger in country scope. When it is true, the factor = 0
# modifier around it sets the attraction to 0. It is true only when all of these are true:
#
#	The empire is not country type default.
#	The empire does not hold the ethic.
#	The empire does not hold ethic_gestalt_consciousness.
#	The pop_government_ethic_attraction of the empire is above −1.
#	The empire is not a primitive with the country flag preftl_societal_enlightenment_pact
#		whose capital has an observation outpost of an empire that holds the ethic.
#
# Vanilla ethics use the following pattern for country_attraction. If the empire holds the
# ethic, the add values raise the attraction of the ethic for every pop group of the empire:
# +1 for the regular tier, +2 for fanatic, +3 for absolute. The last modifier sets
# country_attraction to 0 when blocks_ethic_attraction is true.
#
#		country_attraction = {
#			base = 1
#			modifier = {
#				add = 1
#				has_ethic = ethic_<name>
#			}
#			modifier = {
#				add = 2
#				has_ethic = ethic_fanatic_<name>
#			}
#			modifier = {
#				add = 3
#				has_ethic = ethic_absolute_<name>
#			}
#			modifier = {
#				factor = 0
#				blocks_ethic_attraction = {
#					ETHIC = <name>
#				}
#				desc = FROM_EMPIRE
#			}
#		}
#
# random_weight sets the chance in random ethic selection. A weight ≤ 0 excludes the ethic.
# Vanilla bases:
#
#	Absolute								# 0. Never random.
#	Regular									# Mostly 100. Some 66. Militarist 150.
#	Fanatic									# 33 to 250.
#	Gestalt									# 300.
#
#
# ### Tags ###
#
# Each tag name is a loc key that the ethic tooltip shows. Description only, no mechanical effect.
#
# Slavery and population control:
#
#	ETHIC_ALLOWS_STRATIFIED_SOCIETY						# Allows the Stratified Economy living standard
#	ETHIC_ALLOWS_SLAVERY								# Can enslave aliens
#	ETHIC_DISALLOWS_SLAVERY								# Cannot enslave entire species
#	ETHIC_DISALLOWS_DISPLACE							# Cannot displace aliens
#	ETHIC_ALLOWS_PURGE									# Can purge aliens
#	ETHIC_ALLOWS_CRUSHING								# Allows the Crushing living standard
#	ETHIC_ALLOWS_NATIVE_SUPREMACY						# Allows the Native Supremacy living standard
#
# Government and diplomacy:
#
#	ETHIC_ONLY_AUTOCRACY								# Must have an autocratic government form
#	ETHIC_NEVER_DEMOCRACY								# Cannot use democratic government forms
#	ETHIC_NEVER_AUTOCRACY								# Cannot use autocratic government forms
#	ETHIC_ONLY_DEMOCRACY								# Must have a democratic government form
#	ETHIC_IMPROVED_DIPLOMACY							# Increased opinion for other species
#	ETHIC_REDUCED_DIPLOMACY								# Decreased opinion for other species
#	ETHIC_ALWAYS_REFUGEES								# Cannot use the No Refugees species policy
#	ETHIC_NO_REFUGEES									# Cannot use the Refugees Welcome species policy
#	ETHIC_NEVER_ALIEN_CITIZENSHIP						# Cannot give aliens full citizenship
#	ETHIC_NEVER_ALIEN_MILITARY_SERVICE					# Cannot allow aliens full military service
#
# AI and robots:
#
#	ETHIC_DISALLOW_AI									# Cannot use the Full AI Rights policy
#	ETHIC_DISALLOW_BAN_AI								# Cannot use the AI Outlawed policy
#	ETHIC_DISALLOW_BAN_ROBOTS							# Cannot use the Robotic Workers Outlawed policy
#
# Research:
#
#	ETHIC_DISALLOW_RESEARCH_RESTRICTION					# Cannot use the Restrictions Imposed research policy
#
# Warfare:
#
#	ETHIC_DISALLOW_OFFENSIVE_WARS						# Must use the Defensive Wars Only policy
#	ETHIC_DISALLOW_CONQUEST_WARS						# Cannot use the Unrestricted Wars policy
#	ETHIC_DISALLOW_FULL_BOMBARDMENT						# Cannot use indiscriminate orbital bombardment
#	ETHIC_ALLOW_NO_RETREAT								# Can use the No Retreat war doctrine
#
# Buildings and living standards:
#
#	ETHIC_ALLOWS_TEMPLE									# Can build temple buildings
#	ETHIC_ALLOWS_ACADEMIC_PRIVILEGE						# Allows the Academic Privilege living standard
#	ETHIC_ALLOWS_UTOPIA									# Allows the Utopian living standard
#
# Gestalt only:
#
#	ETHIC_GESTALT_CONSCIOUSNESS_NO_TUTORIAL				# Disables the tutorial
#	ETHIC_GESTALT_CONSCIOUSNESS_AUTHORITY				# Cannot use a democratic, oligarchic, dictatorial, or imperial authority
#	ETHIC_GESTALT_CONSCIOUSNESS_IMMORTAL_RULER			# Rulers are immortal
#	ETHIC_GESTALT_CONSCIOUSNESS_NO_FACTIONS				# Native pops ignore happiness and join no factions
#	ETHIC_GESTALT_CONSCIOUSNESS_NO_CONSUMER_GOODS		# Native pops use the drone living standard and need no consumer goods
#	ETHIC_GESTALT_CONSCIOUSNESS_DOMESTIC_POP_SURVIVAL	# Native pops cannot survive in an empire that is not a gestalt consciousness
