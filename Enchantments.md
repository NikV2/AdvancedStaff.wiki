```yaml
# +----------------------------------------------------------------------------------------------+
# |                                                                                              |
# |                                        SuperEnchantments                                     |
# |                                                                                              |
# |                                       Enchantment Settings                                   |
# |                                                                                              |
# +----------------------------------------------------------------------------------------------+
# Blast Settings
blast:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Blast

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: LEGENDARY

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - PICKAXE
    - SHOVEL

  # The description shown in the enchantments menu
  description:
    - '&7Mines the blocks around the one you break'
    - '&7and digs deeper the higher the radius is'

  # How many extra 3x3 layers are mined forward
  # The width and height never grow, only the depth does
  radius: 3

  # Holding sneak turns Blast off
  sneak_disables: true

  # Blast does not work in these worlds
  # Example: [world_nether, creative]
  disabled_worlds: []

  # Blast does not work in these gamemodes
  disabled_gamemodes:
    - CREATIVE
    - SPECTATOR

  # Drop experience from the extra blocks
  drop_xp: true

  # Never break chests, furnaces, hoppers and so on
  skip_containers: true

  # Blocks that Blast never breaks
  blocked_blocks:
    - BEDROCK
    - BARRIER
    - SPAWNER
    - END_PORTAL
    - END_PORTAL_FRAME
    - COMMAND_BLOCK
    - CHAIN_COMMAND_BLOCK
    - REPEATING_COMMAND_BLOCK
    - STRUCTURE_BLOCK
    - JIGSAW
  tool_damage:

    # Should the extra blocks wear the tool down?
    # Blast stops when the tool is nearly broken so the vanilla break happens on the block you actually mined
    enabled: true

    # Durability lost per extra block
    per-block: 1

    # Should the Unbreaking enchant reduce the damage?
    respect-unbreaking: true
  effects:

    # NONE to disable
    # Particle names depend on the server version
    particle: CLOUD

    # The amount of particles
    particle_count: 5

    # NONE to disable
    sound: entity.generic.explode

    # The volume of the sound
    sound_volume: 0.4

    # The pitch of the sound
    sound_pitch: 1.2

# Glow Settings
glow:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Glow

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: COMMON

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - HELMET

  # The description shown in the enchantments menu
  description:
    - '&7Gives you night vision'
    - '&7while the helmet is worn'

# Curse Settings
curse:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Curse

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: COMMON

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - SWORD
    - AXE

  # The description shown in the enchantments menu
  description:
    - '&7A chance to inflict wither'
    - '&7on the players you hit'

  # The chance of the enchant applying
  chance: 20.0

  # The effect duration (In ticks)
  duration: 60

  # The effect amplifier
  amplifier: 2

# Swift Settings
swift:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Swift

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: COMMON

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - BOOTS

  # The description shown in the enchantments menu
  description:
    - '&7Gives you speed'
    - '&7while the boots are worn'

  # The effect amplifier
  amplifier: 1

# Dodge Settings
dodge:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Dodge

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: RARE

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - HELMET
    - CHESTPLATE
    - LEGGINGS
    - BOOTS

  # The description shown in the enchantments menu
  description:
    - '&7A chance to completely'
    - '&7avoid the damage you take'

  # The chance of the enchant applying
  chance: 30.0

# LifeSteal Settings
lifesteal:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: LifeSteal

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: LEGENDARY

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - SWORD
    - AXE
    - TRIDENT
    - SPEAR
    - MACE

  # The description shown in the enchantments menu
  description:
    - '&7A chance to steal health'
    - '&7from the things you hit'

  # The chance of the enchant applying
  chance: 50.0

# Strike Settings
strike:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Strike

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: COMMON

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - SWORD
    - AXE
    - TRIDENT
    - SPEAR

  # The description shown in the enchantments menu
  description:
    - '&7Deals more damage'
    - '&7the more health you are missing'

  # The multiplier of the missing health
  # Max: 1.0
  multiplier: 0.5

# Smithing Settings
smithing:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Smithing

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: LEGENDARY

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - HELMET
    - CHESTPLATE
    - LEGGINGS
    - BOOTS
    - SWORD
    - AXE
    - HOE
    - PICKAXE
    - SHOVEL
    - SPEAR
    - TRIDENT
    - MACE
    - ELYTRA
    - SHIELD
    - SHEARS
    - FLINT_AND_STEEL
    - FISHING_ROD

  # The description shown in the enchantments menu
  description:
    - '&7Slowly repairs your item every second'

  # The repair amount to apply on an item
  amount: 1

# Thunder Settings
thunder:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Thunder

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: LEGENDARY

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - SWORD
    - AXE
    - SPEAR
    - TRIDENT

  # The description shown in the enchantments menu
  description:
    - '&7A chance to call lightning on your target'
    - '&7and shock everything around it'

  # The chance of the enchant applying
  chance: 20.0

  # The bonus damage dealt to the target and everything around it
  damage: 4.0

  # The radius around the target that gets shocked
  radius: 3.0

  # Should players take the bonus damage?
  damage_players: true

# Auto Smelt Settings
autosmelt:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Auto Smelt

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: RARE

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - PICKAXE

  # The description shown in the enchantments menu
  description:
    - '&7Ores you mine drop their'
    - '&7smelted version'

  # The blocks whose drops get smelted
  # The smelted result is the one from the furnace recipe of the drop
  blocks:
    - IRON_ORE
    - GOLD_ORE
    - COPPER_ORE
    - DEEPSLATE_IRON_ORE
    - DEEPSLATE_GOLD_ORE
    - DEEPSLATE_COPPER_ORE
    - ANCIENT_DEBRIS

  # Should tools with Silk Touch keep the ore as it is?
  skip_silk_touch: true

  # Should the player get the experience that smelting gives?
  give_xp: true

  # NONE to disable
  # Particle names depend on the server version
  particle: FLAME

  # The amount of particles
  particle_count: 6

# Harvester Settings
harvester:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Harvester

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: COMMON

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - HOE

  # The description shown in the enchantments menu
  description:
    - '&7Harvests all the fully grown crops'
    - '&7around the one you break'

  # How far around the broken crop the other crops are harvested
  # 1 is a 3x3 area, 2 is 5x5
  radius: 1

  # The crops that can be harvested
  # Only fully grown crops are harvested
  crops:
    - WHEAT
    - CARROTS
    - POTATOES
    - BEETROOTS
    - NETHER_WART

  # Should the harvested crops grow back from their first stage for free?
  replant: false

  # Holding sneak turns Harvester off
  sneak_disables: true

  # Harvester does not work in these worlds
  # Example: [world_nether, creative]
  disabled_worlds: []

  # Harvester does not work in these gamemodes
  disabled_gamemodes:
    - CREATIVE
    - SPECTATOR
  tool_damage:

    # Should the extra crops wear the tool down?
    # Harvester stops when the tool is nearly broken so the vanilla break happens on the crop you actually broke
    enabled: true

    # Durability lost per extra crop
    per-block: 1

    # Should the Unbreaking enchant reduce the damage?
    respect-unbreaking: true

# Planter Settings
planter:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Planter

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: COMMON

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - HOE

  # The description shown in the enchantments menu
  description:
    - '&7Right-click farmland to plant seeds'
    - '&7from your inventory in a whole area'

  # How far around the clicked block seeds are planted
  # 1 is a 3x3 area, 2 is 5x5
  radius: 1

  # The items that can be planted from your inventory
  # Also supported: MELON_SEEDS, PUMPKIN_SEEDS, NETHER_WART (on soul sand), TORCHFLOWER_SEEDS, PITCHER_POD
  seeds:
    - WHEAT_SEEDS
    - CARROT
    - POTATO
    - BEETROOT_SEEDS

  # Planter does not work in these worlds
  # Example: [world_nether, creative]
  disabled_worlds: []

  # Planter does not work in these gamemodes
  # Seeds are not used up in creative
  disabled_gamemodes:
    - SPECTATOR

  # NONE to disable
  sound: item.crop.plant

  # The volume of the sound
  sound_volume: 0.6

# Sniper Settings
sniper:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Sniper

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: RARE

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - BOW
    - CROSSBOW

  # The description shown in the enchantments menu
  description:
    - '&7Your arrows deal more damage'
    - '&7the further they travel'

  # Arrows that travel less than this many blocks do not get a bonus
  min_distance: 10.0

  # The damage bonus in percent for every block the arrow travels after the minimum distance
  bonus_per_block: 2.0

  # The maximum damage bonus in percent
  max_bonus: 100.0

# Rejuvenation Settings
rejuvenation:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Rejuvenation

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: COMMON

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - HELMET
    - CHESTPLATE
    - LEGGINGS
    - BOOTS

  # The description shown in the enchantments menu
  description:
    - '&7Slowly restores health and hunger'
    - '&7while you are out of combat'

  # What gets restored
  # HEALTH, HUNGER or BOTH
  restore: BOTH

  # The health restored each time
  # 1.0 is half a heart
  health_amount: 2.0

  # The hunger restored each time
  # 1 is half a drumstick
  hunger_amount: 2

  # The seconds between each restore
  interval: 3

  # The seconds without fighting before the enchant starts working
  combat_timeout: 10

# Telepathy Settings
telepathy:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Telepathy

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: RARE

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - PICKAXE
    - AXE
    - SHOVEL

  # The description shown in the enchantments menu
  description:
    - '&7Mined drops go straight into your inventory'

  # NONE to disable
  sound: entity.item.pickup

  # The volume of the sound
  sound_volume: 0.2

# Lumberjack Settings
lumberjack:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Lumberjack

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: LEGENDARY

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - AXE

  # The description shown in the enchantments menu
  description:
    - '&7Chops connected logs at once'

  # The most logs that get broken at once, including the one you mine
  max_blocks: 100

  # How far from the mined log the other logs can be
  max_distance: 5

  # Only works on logs that touch natural leaves
  # This keeps log builds safe
  natural_trees_only: true

  # Holding sneak turns Lumberjack off
  sneak_disables: true

  # Lumberjack does not work in these worlds
  # Example: [world_nether, creative]
  disabled_worlds: []

  # Lumberjack does not work in these gamemodes
  disabled_gamemodes:
    - CREATIVE
    - SPECTATOR
  tool_damage:

    # Should the extra logs wear the tool down?
    # Lumberjack stops when the tool is nearly broken so the vanilla break happens on the log you actually mined
    enabled: true

    # Durability lost per extra log
    per-block: 1

    # Should the Unbreaking enchant reduce the damage?
    respect-unbreaking: true

# Aegis Settings
aegis:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Aegis

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: LEGENDARY

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - HELMET
    - CHESTPLATE
    - LEGGINGS
    - BOOTS

  # The description shown in the enchantments menu
  description:
    - '&7A chance to surround you with a magical shield'
    - '&7that absorbs the incoming damage'

  # The chance of the shield appearing when you take damage
  chance: 20.0

  # The damage the shield can absorb
  absorption: 8.0

  # The seconds the shield lasts
  duration: 10

  # The seconds before a new shield can appear
  # It starts when the shield appears
  cooldown: 30

  # Shown in the action bar while the shield is active
  # Placeholders: %bar%, %amount%, %max%, %time%
  # Leave it empty to disable
  display: '&b&lAegis &7[%bar%&7] &f%amount%&7/&f%max% &8- &f%time%s'

  # Shown when the shield is used up
  # Leave it empty to disable
  break_message: '&c&lYour Aegis shield broke'

  # Shown when the shield runs out of time
  # Leave it empty to disable
  expire_message: '&7Your Aegis shield faded'

  # NONE to disable
  # Particle names depend on the server version
  particle: END_ROD

  # The amount of particles
  particle_count: 20

  # NONE to disable
  sound: block.enchantment_table.use

  # NONE to disable
  # Played when the shield ends
  break_sound: item.shield.break

  # The volume of the sounds
  sound_volume: 0.6

# Charge Settings
charge:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Charge

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: RARE

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - SWORD
    - AXE
    - TRIDENT

  # The description shown in the enchantments menu
  description:
    - '&7Consecutive hits build up rage'
    - '&7and the next hit after a full charge'
    - '&7releases a powerful blast'

  # The consecutive hits needed to fully charge
  # The hit after that releases the effect
  hits_required: 5

  # The seconds without hitting before the charge is lost
  combo_timeout: 4

  # The extra damage dealt when the charge is released
  release_damage: 6.0

  # How hard the target is pushed away when released
  # 0 to disable
  release_knockback: 1.2

  # Shown in the action bar while charging
  # Placeholders: %bar%, %charge%, %max%
  # Leave it empty to disable
  display: '&bCharge &7[%bar%&7] &f%charge%&7/&f%max%'

  # Shown in the action bar when the charge is full
  # Placeholders: %bar%, %charge%, %max%
  # Leave it empty to disable
  ready_display: '&bCharge &7[%bar%&7] &a&lREADY'

  # Shown in the action bar when the charge is released
  # Leave it empty to disable
  release_message: '&b&lCharge released!'

  # The part of the bar for every hit of charge
  bar_filled: '&b■'

  # The part of the bar for every missing hit of charge
  bar_empty: '&8□'

  # NONE to disable
  # Particle names depend on the server version
  particle: SWEEP_ATTACK

  # The amount of particles
  particle_count: 3

  # NONE to disable
  sound: entity.generic.explode

  # The volume of the sound
  sound_volume: 0.6

# Executioner Settings
executioner:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Executioner

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: COMMON

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - SWORD
    - AXE
    - TRIDENT
    - SPEAR

  # The description shown in the enchantments menu
  description:
    - '&7Deals bonus damage to targets'
    - '&7that are low on health'

  # The bonus applies when the target has this percent of its health or less
  health_threshold: 30.0

  # The percent of the hit that is added as bonus damage
  bonus_damage: 20.0

# Frostbite Settings
frostbite:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Frostbite

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: COMMON

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - SWORD
    - AXE
    - BOW
    - CROSSBOW
    - SPEAR
    - TRIDENT

  # The description shown in the enchantments menu
  description:
    - '&7A chance to briefly slow your target'
    - '&7and release a burst of frost'

  # The chance of the enchant applying
  chance: 20.0

  # The seconds the slowness lasts
  duration: 3

  # The effect amplifier
  # 1 is Slowness II
  amplifier: 1

  # NONE to disable
  # Particle names depend on the server version
  particle: SNOWFLAKE

  # The amount of particles
  particle_count: 20

# Haste Settings
haste:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Haste

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: RARE

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - PICKAXE
    - SHOVEL

  # The description shown in the enchantments menu
  description:
    - '&7Gives you haste'
    - '&7while holding the item'

  # The effect amplifier
  amplifier: 2

# Juggernaut Settings
juggernaut:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Juggernaut

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: RARE

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - HELMET
    - CHESTPLATE
    - LEGGINGS
    - BOOTS

  # The description shown in the enchantments menu
  description:
    - '&7Reduces the knockback you take'
    - '&7and some of the damage'

  # The percent of damage reduced for every enchanted armor piece
  damage_reduction: 3.0

  # The maximum percent of damage that can be reduced
  max_damage_reduction: 12.0

  # The percent of knockback reduced for every enchanted armor piece
  knockback_reduction: 7.5

  # The maximum percent of knockback that can be reduced
  max_knockback_reduction: 30.0

# Penetration Settings
penetration:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Penetration

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: LEGENDARY

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - SWORD

  # The description shown in the enchantments menu
  description:
    - '&7A chance to deal extra damage'
    - '&7that ignores part of the target''s armor'

  # The chance of the enchant applying
  chance: 20.0

  # The extra damage dealt when the enchant applies
  extra_damage: 3.0

  # The percent of the armor and other damage reduction that gets ignored
  # 100 ignores all of it
  armor_ignore: 30.0

  # NONE to disable
  # Particle names depend on the server version
  particle: CRIT

  # The amount of particles
  particle_count: 15

# Piercing Soul Settings
piercingsoul:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Piercing Soul

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: LEGENDARY

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - BOW
    - CROSSBOW

  # The description shown in the enchantments menu
  description:
    - '&7Your arrows ignore part of the armor'
    - '&7and defenses of whatever they hit'

  # The maximum percent of armor and other damage reduction an arrow ignores
  # A fully drawn bow reaches the maximum, a weaker shot ignores less
  max_penetration: 20.0

# Regeneration Settings
regeneration:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Regeneration

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: LEGENDARY

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - HELMET
    - CHESTPLATE
    - LEGGINGS
    - BOOTS

  # The description shown in the enchantments menu
  description:
    - '&7Taking damage has a chance to trigger'
    - '&7a short burst of regeneration'

  # The chance of the enchant applying
  chance: 25.0

  # The seconds the regeneration lasts
  duration: 5

  # The effect amplifier
  # 1 is Regeneration II
  amplifier: 4

  # The seconds before the enchant can apply again
  cooldown: 20

# Windburst Settings
windburst:

  # Should this enchant work?
  enabled: true

  # The name shown in the lore, it is also how the enchant is found on items
  display-name: Windburst

  # The color of the lore line
  lore-color: '&a'

  # The rarity of this enchantment
  # COMMON, RARE or LEGENDARY
  rarity: RARE

  # The material suffixes this enchant can be applied to, or ALL
  applies-to:
    - SWORD
    - AXE
    - BOW
    - CROSSBOW
    - SPEAR
    - TRIDENT

  # The description shown in the enchantments menu
  description:
    - '&7Launches the target upward'
    - '&7or knocks it back with a burst of wind'

  # The chance of the enchant applying
  chance: 20.0

  # UPWARD, KNOCKBACK, BOTH or RANDOM
  # RANDOM picks one of the two every time
  mode: RANDOM

  # How hard the target is launched upward
  upward_strength: 0.7

  # How hard the target is pushed away
  knockback_strength: 1.0

  # NONE to disable
  # Particle names depend on the server version
  particle: CLOUD

  # The amount of particles
  particle_count: 15

  # NONE to disable
  sound: entity.phantom.flap

  # The volume of the sound
  sound_volume: 0.6
```