# Necesse Spanish Localization Glossary

This glossary records the English terms and current Spanish equivalents used in Necesse. Look up the English term in its gameplay context. The `section.key` in each row identifies the source entry. Terms taken from longer strings keep their original spelling and capitalization.

Sources on `main` at `c068be9` include 7,880 matching entries across 41 sections. [en.lang](https://github.com/parcew/Necesse-Spanish-Translation/blob/c068be920181fcf769a9c9ffd1756a983a3e80be/en.lang) · [es.lang](https://github.com/parcew/Necesse-Spanish-Translation/blob/c068be920181fcf769a9c9ffd1756a983a3e80be/es.lang)

## Contents

- [Settlements, jobs, and missions](#settlements-jobs-and-missions)
- [Professions and settler roles](#professions-and-settler-roles)
- [Personalities and relationships](#personalities-and-relationships)
- [Crafting stations and item progression](#crafting-stations-and-item-progression)
- [Materials and resources](#materials-and-resources)
- [Combat and equipment](#combat-and-equipment)
- [Attributes and modifiers](#attributes-and-modifiers)
- [Status effects and temporary bonuses](#status-effects-and-temporary-bonuses)
- [Incursions](#incursions)
- [Exploration and world](#exploration-and-world)
- [Creatures and bosses](#creatures-and-bosses)
- [Building, farming, and wiring](#building-farming-and-wiring)
- [Inventory and controls](#inventory-and-controls)
- [Coinages and selected adaptations](#coinages-and-selected-adaptations)

## Settlements, jobs, and missions

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Adventure party | Grupo de aventura | Settler companions on the player's adventures. (`ui.adventureparty`) |
| `Area <number>` | `Área <number>` | A restriction area in the settlement manager. (`ui.settlementareadefname`) |
| Assign work | Trabajo | Settlement manager tab for assigning work. (`ui.settlementassignwork`) |
| Banish settler | Desterrar | Removes a settler from the settlement. (`ui.settlerbanish`) |
| Challengers Banner | Estandarte del retador | Increases raid frequency when placed in a settlement. (`object.challengersbanner`) |
| Command | Órdenes | Orders tab in the settlement manager. (`ui.settlementcommand`) |
| Disband settlement | Disolver asentamiento | `ui.settlementdisband` |
| Downed | Derribado | Settler state that can be reversed with a Revival Potion. (`activities.downed`) |
| Expand settlement | Expandir asentamiento | Settlement size upgrade. (`ui.settlementexpand`) |
| Expedition | Expedición | A Mission Board assignment. (`ui.expeditionmission`) |
| Farming | Agricultura | `jobs.farmingname` |
| Fertilize | Fertilización | Settler job category. (`jobs.fertilizename`) |
| Fertilize zone | Zona de fertilización | `ui.settlementfertilizezone` |
| Fishian raiders | Los pecinos saqueadores | Name inserted in raid announcements. (`misc.fishianraidertype`) |
| Fishing | Pesca | Settler job category. (`jobs.fishingname`) |
| Fishing | Pescando | Active settler task. (`activities.fishing`) |
| Fishing trip | Misión de pesca | A Mission Board assignment. (`ui.fishingtripmission`) |
| Forestry | Silvicultura | `jobs.forestryname` |
| Forestry zone | Zona forestal | `ui.settlementforestryzone` |
| Hauling | Acarreo | Job for moving and picking up items. (`jobs.haulingname`) |
| Hunting | Caza | `jobs.huntingname` |
| Husbandry | Ganadería | Includes collecting from apiaries. (`jobs.husbandryname`) |
| Husbandry zone | Zona de ganadería | `ui.settlementhusbandryzone` |
| inventory | contenedor | A world container assigned to settlers. See Inventory and controls for the player's inventory. (`ui.settlementaddstorage`) |
| item threshold | límite de objeto | Storage condition for a recipe. (`ui.conditiondowhenadditemthreshold`) |
| Mining trip | Misión de minería | A Mission Board assignment. (`ui.miningtripmission`) |
| Mission Board | Tablero de misiones | Object and menu title. (`object.missionboard`) |
| Mission slots | Espacios de misión | Mission Board capacity. (`ui.missionslots`) |
| NPC Village | Aldea de NPC | Non-player village on the map. (`biome.npcvillage`) |
| On strike | En huelga | Settler activity status. (`activities.onstrike`) |
| raid | saqueo | Settlement attack. (`ui.creativeraidsection`) |
| Raid frequency | Frecuencia de los saqueos | `ui.raidfrequency` |
| Raiders | Los saqueadores | Name inserted in raid announcements. (`misc.humanraidertype`) |
| Raiders | Saqueadores | Creature category. Raid announcements use Los saqueadores. (`itemcategory.raiders`) |
| Settlement | Asentamiento | `ui.settlement` |
| Settlement Flag | Bandera de asentamiento | `object.settlementflag` |
| Settlement manager | Administrador del asentamiento | `ui.settlementman` |
| settlement storage | almacenamiento del asentamiento | Shared storage assigned to settlers. (`ui.settlementstoragetip`) |
| settler | colono | Settlement resident. (`ui.settlementselectsettler`) |
| Shipping Chest | Cofre de envíos | `object.shippingchest` |
| Success rate | Tasa de éxito | Mission Board stat. (`ui.missionsucessrateheader`) |
| The Mafia | Los miembros de la mafia | Group name in raid announcements. (`misc.themafiaraidertype`) |
| Trading mission | Misión comercial | A Mission Board assignment. (`ui.tradingmission`) |
| Work priorities | Prioridades | Job priority menu. (`ui.settlementworkpriorities`) |
| Work range | Alcance de trabajo | Settler job distance. (`jobs.jobrange`) |

## Professions and settler roles

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Alchemist | Alquimista | `mob.alchemisthuman` |
| Angler | Pescador | `mob.anglerhuman` |
| Animal Keeper | Cuidador de animales | `mob.animalkeeperhuman` |
| Blacksmith | Herrero | `mob.blacksmithhuman` |
| Broken Pirate | Pirata derrotado | Recruitable NPC. The raider is listed as Pirate. (`mob.piratehuman`) |
| Elder | Anciano | NPC profession. (`mob.elderhuman`) |
| Exotic Merchant | Mercader exótico | NPC profession and special personality label. (`mob.exoticmerchanthuman`) |
| Explorer | Explorador | `mob.explorerhuman` |
| Farmer | Granjero | `mob.farmerhuman` |
| Friendly Witch | Bruja amistosa | NPC role and special personality label. (`mob.friendlywitchhuman`) |
| Guard | Guardia | `mob.guardhuman` |
| Gunsmith | Armero | `mob.gunsmithhuman` |
| Hunter | Cazador | `mob.hunterhuman` |
| Mage | Mago | NPC profession. See Magician for the combat personality. (`mob.magehuman`) |
| Miner | Minero | `mob.minerhuman` |
| Pawnbroker | Prestamista | NPC profession and special personality label. (`mob.pawnbrokerhuman`) |
| Stylist | Estilista | `mob.stylisthuman` |
| Trader | Comerciante | `mob.traderhuman` |
| Villager | Aldeano | Village resident. Settler is the settlement-management term. (`mob.human`) |

## Personalities and relationships

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Adventurer | Aventurero | Happiness from joining an adventure party outside the settlement. (`personalities.adventurer`) |
| Animal Lover | Amante de los animales | `personalities.animallover` |
| `<type> Architect` | `Arquitecto de <type>` | The placeholder names the preferred wall material. (`personalities.wallarchitect`) |
| Art Connoisseur | Conocedor de arte | `personalities.artconnoisseur` |
| Audiophile | Audiófilo | `personalities.audiophile` |
| Beach Lover | Amante de la playa | Rewards living near water. (`personalities.beachlover`) |
| beauty recreation | recreación visual | Recreation granted by Good Looking. (`personalities.goodlooking_effect`) |
| Biggest Fan | Fan número uno | `personalities.biggestfan` |
| Bloodthirsty | Sanguinario | `personalities.bloodthirsty` |
| Bodyguard | Guardaespaldas | `personalities.bodyguard` |
| Bug Lover | Amante de los insectos | `personalities.buglover` |
| Busy Bee | Abeja inquieta | Happiness scales with distance moved. The effect is reduced in an adventure party. (`personalities.busybee`) |
| Clumsy | Torpe | Settler personality. (`personalities.clumsy`) |
| Comedian | Comediante | Recreation during conversations. (`personalities.comedian`) |
| Dabbler | Todoterreno | Rewards alternating job types. (`personalities.dabbler`) |
| Ecologist | Ecologista | `personalities.ecologist` |
| entertainment recreation | recreación entretenida | Recreation granted by Comedian. (`personalities.comedian_effect`) |
| `<type> Enthusiast` | `Entusiasta de <type>` | The placeholder names the preferred furniture material. (`personalities.furnitureenthusiast`) |
| Expeditioner | Expedicionario | Happiness from being sent on a mission. (`personalities.expeditioner`) |
| Fashionista | Fashionista | `personalities.fashionista` |
| Fast Worker | Trabajador rápido | `personalities.fastworker` |
| Favorite Dish | Plato favorito | `personalities.favoritedish` |
| Fine | Fino | Meal quality in settler thoughts. (`settlement.foodfine`) |
| Flower Collector | Coleccionista de flores | `personalities.flowercollector` |
| Game Developer on Necesse | Desarrollador de Necesse | `personalities.gamedevonnecesse` |
| Gardener | Jardinero | Rewards farming tasks. (`personalities.gardener`) |
| Gem Collector | Coleccionista de gemas | `personalities.gemcollector` |
| Glyph Maniac | Maníaco de los glifos | `personalities.glyphmaniac` |
| Good Looking | Atractivo | Recreation during conversations. (`personalities.goodlooking`) |
| Gourmet | Gourmet | Meal quality in settler thoughts. (`settlement.foodgourmet`) |
| Happiness | Felicidad | Settler meter, distinct from the quality-of-life level. (`ui.settlerhappinessbar`) |
| happiness bonus | bonificación de felicidad | Personality description. (`personalities.busybee_desc`) |
| happiness boost | aumento de felicidad | Inspiring effect readout. (`personalities.inspiring_effect`) |
| Hired Hand | Asalariado | Happiness from receiving coins. (`personalities.hiredhand`) |
| Indoorsy | Hogareño | Rewards indoor work. (`personalities.indoorsy`) |
| Insomniac | Insomne | `personalities.insomniac` |
| Inspiring | Inspirador | `personalities.inspiring` |
| Jogger | Corredor | Running speed scales with quality of life. (`personalities.jogger`) |
| Life Partner | Pareja | Romance status label. (`romance.lifepartner`) |
| Life Partners | pareja | Status inserted into the settlement notification. (`ui.notificationsettlerfellinlovestatus`) |
| Lumberjack | Leñador | Rewards forestry tasks. (`personalities.lumberjack`) |
| Magician | Hechicero | Combat personality. See Mage under professions. (`personalities.magician`) |
| Maker | Artesano | Happiness from having different crafting stations in the room. (`personalities.maker`) |
| Master Crafter | Maestro artesano | Crafts extra items at once based on quality of life. (`personalities.mastercrafter`) |
| Napper | Dormilón | `personalities.napper` |
| Orderly | Ordenado | Rewards organized settlement storage. (`personalities.orderly`) |
| Pacifist | Pacifista | `personalities.pacifist` |
| perks | personalidades especiales | Personality Scroll tooltip. The incursion tree uses mejora. (`itemtooltip.personalityscrollbonustip`) |
| Persistent | Perseverante | `personalities.persistent` |
| Personality Scroll | Pergamino de personalidad | Changes a settler personality. (`item.personalityscroll`) |
| Potion Seller | Vendedor de pociones | `personalities.potionseller` |
| quality of life level | nivel de calidad de vida | Settler progression based on thoughts and happiness. (`settlement.qoltip2`) |
| Rain Dancer | Bailarín de la lluvia | `personalities.raindancer` |
| Ranger | Arquero | Ranged combat personality. See Ranger Potion under combat. (`personalities.ranger`) |
| Recreation | Recreación | Settler need. (`ui.settlerrecreationbar`) |
| Roomie | Compañero de habitación | Rewards sharing a room with one other settler. (`personalities.roomie`) |
| Settlement Elder | Anciano del asentamiento | Special personality label for the Elder. (`personalities.elder`) |
| Simple | Simple | Meal quality in settler thoughts. (`settlement.foodsimple`) |
| Snack Master | Maestro de los aperitivos | `personalities.snackmaster` |
| Stressed Out | Estresado | `personalities.stressedout` |
| Summoner | Invocador | Summoning combat personality. (`personalities.summoner`) |
| Thoughts: | Pensamientos: | Heading for the factors affecting happiness. (`settlement.thoughts`) |
| Thrill Seeker | Amante de las emociones fuertes | `personalities.thrillseeker` |
| Tourist | Turista | Rewards visiting other settlements or NPC villages with the party. (`personalities.tourist`) |
| Unrivaled | Inigualable | Highest displayed quality-of-life level. (`settlement.qualityunrivaled`) |
| Vengeful | Vengativo | `personalities.vengeful` |
| Voyager | Viajero | Completes missions faster. (`personalities.voyager`) |
| Warrior | Guerrero | Melee combat personality. (`personalities.warrior`) |
| Wealthy | Amante de las riquezas | `personalities.wealthy` |
| Weather-Bound | Dependiente del clima | `personalities.weatherbound` |

## Crafting stations and item progression

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Alchemy Table | Mesa de alquimia | `object.alchemytable` |
| Assign workstation | Asignar estación | Settlement-management action. (`ui.settlementassignworkstation`) |
| Carpenters Bench | Mesa de carpintería | `object.carpentersbench` |
| Caveglow Alchemy Table | Mesa de alquimia resplandeciente | Station name. Caveglow as a plant is Resplandor de cueva. (`object.caveglowalchemytable`) |
| Cheese Press | Prensa de queso | `object.cheesepress` |
| Clumsy | "Torpe" | Enchantment label. (`enchantment.clumsy`) |
| Compost Bin | Compostador | `object.compostbin` |
| Cooking Pot | Olla | Cooking vessel. (`object.cookingpot`) |
| Cooking Station | Cocina | Named station. (`object.cookingstation`) |
| Crafting | Fabricación | Settler job category and crafting UI term. (`jobs.craftingname`) |
| Crafting Guide | Guía de fabricación | `item.craftingguide` |
| crafting material | material de fabricación | Ingredient label in the Elder's crafting guide. (`ui.insertmat`) |
| Crafting Stations | Estaciones de fabricación | Crafting category. Also used in personality descriptions. (`itemcategory.craftingstations`) |
| Demonic Anvil | Yunque demoníaco | `object.demonicanvil` |
| Demonic Workstation | Mesa de trabajo demoníaca | `object.demonicworkstation` |
| Divine | "Divino" | Enchantment label. (`enchantment.divine`) |
| Empowered enchant | Encantamiento potenciado | `enchantment.empoweredenchant` |
| Enchant | Encantar | Action offered by the Mage. (`ui.mageenchant`) |
| Enchanting Scroll | Pergamino de encantamiento | `item.enchantingscroll` |
| enchantment or curse | encantamiento o maldición | Possible enchantment outcomes. (`ui.mageenchanttip`) |
| Fallen Alchemy Table | Mesa de alquimia corrupta | `object.fallenalchemytable` |
| Fallen Anvil | Yunque corrupto | `object.fallenanvil` |
| Fallen Carpenters Bench | Mesa de carpintería corrupta | `object.fallencarpentersbench` |
| Fallen Landscaping Station | Estación de paisajismo corrupta | `object.fallenlandscapingstation` |
| Fallen Workstation | Mesa de trabajo corrupta | `object.fallenworkstation` |
| Forge | Forja | `object.forge` |
| Godly | "Celestial" | Enchantment label. (`enchantment.godly`) |
| Grain Mill | Molino | `object.grainmill` |
| Incinerator | Incinerador | `object.incinerator` |
| Iron Anvil | Yunque de hierro | `object.ironanvil` |
| Landscaping Station | Estación de paisajismo | `object.landscapingstation` |
| Master | "Maestro" | Enchantment label. (`enchantment.master`) |
| Masterful | "Magistral" | Enchantment label. (`enchantment.masterful`) |
| Recipe Book | Libro de recetas | Item for browsing recipes. (`item.recipebook`) |
| Roasting Station | Asador | `object.roastingstation` |
| Salvage | Reciclar | Item recycling action. (`ui.salvagebutton`) |
| Salvage Station | Estación de reciclaje | `object.salvagestation` |
| Transmutation Station | Estación de transmutación | `object.transmutationstation` |
| Tungsten Anvil | Yunque de tungsteno | `object.tungstenanvil` |
| Tungsten Carpenters Bench | Mesa de carpintería de tungsteno | `object.tungstencarpentersbench` |
| Tungsten Landscaping Station | Estación de paisajismo de tungsteno | `object.tungstenlandscapingstation` |
| Tungsten Workstation | Mesa de trabajo de tungsteno | `object.tungstenworkstation` |
| Upgrade | Mejorar | Item upgrade action. (`ui.upgradeto`) |
| Upgrade Station | Estación de mejora | `object.upgradestation` |
| Void Alchemy Table | Mesa de alquimia del vacío | `object.voidalchemytable` |
| workstation | estación | Generic settlement assignment term. (`ui.settlementcannotworkstation`) |
| Workstation | Mesa de trabajo | Name of the base crafting object. (`object.workstation`) |
| workstations | estaciones de fabricación | Generic category in the crafting job description. (`jobs.craftingtip`) |

## Materials and resources

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Alchemy Shard | Fragmento de alquimia | Item and mineable deposit share the label. (`item.alchemyshard`) |
| Altar Dust | Polvo de altar | Incursion perk currency. (`item.altardust`) |
| Ancient Fossil Bar | Lingote de fósil ancestral | `item.ancientfossilbar` |
| Ancient Fossil Ore | Mena de fósil ancestral | `item.ancientfossilore` |
| Ascended Shard | Fragmento ascendido | `item.ascendedshard` |
| Bars | Lingotes | Refined materials. (`itemcategory.bars`) |
| Bio Essence | Esencia orgánica | `item.bioessence` |
| Blood Essence | Esencia de sangre | `item.bloodessence` |
| Cabbage | Repollo | Crop. Its seeds are Seed Gun ammunition. (`item.cabbage`) |
| Cabbage Seeds | Semillas de repollo | `object.cabbageseed` |
| Caveglow | Resplandor de cueva | Plant name. (`object.caveglow`) |
| Cryo Essence | Esencia gélida | `item.cryoessence` |
| Crystal Essence | Esencia de cristal | `item.crystalessence` |
| Deadwood | Madera muerta | Material family. The living-world object Deadwood Tree is Árbol muerto. (`itemcategory.deadwood`) |
| Deadwood Log | Leño de madera muerta | `item.deadwoodlog` |
| Deep Stone | Piedra profunda | `itemcategory.deepstone` |
| Demonic Bar | Lingote demoníaco | `item.demonicbar` |
| Dryad Log | Leño de dríada | `item.dryadlog` |
| Dust and Shards | Polvo y fragmentos | Incursion materials category. (`itemcategory.dustandshards`) |
| Essences | Esencias | Resource category. (`itemcategory.essences`) |
| Frost Shard | Fragmento de escarcha | `item.frostshard` |
| Glacial Bar | Lingote glacial | `item.glacialbar` |
| Glacial Ore | Mena glacial | `item.glacialore` |
| Glacial Shard | Fragmento glacial | `item.glacialshard` |
| Ivy Bar | Lingote de hiedra | `item.ivybar` |
| Ivy Ore | Mena de hiedra | `item.ivyore` |
| Life Quartz | Cuarzo de vida | `item.lifequartz` |
| Log | tronco | Furniture name. (`object.sprucelogbench`) |
| Logs | Leños | Inventory category. Furniture made from logs uses tronco. (`itemcategory.logs`) |
| Minerals | Minerales | Category listed separately from Ore. (`itemcategory.minerals`) |
| Mycelium Bar | Lingote de micelio | `item.myceliumbar` |
| Mycelium Ore | Mena de micelio | `item.myceliumore` |
| Nightsteel Bar | Lingote de acero sombrío | `item.nightsteelbar` |
| Nightsteel Ore | Mena de acero sombrío | `item.nightsteelore` |
| Ore | Menas | Inventory category and material name pattern. (`itemcategory.ore`) |
| ores | minerales | Forge tooltip. (`itemtooltip.forgetip`) |
| Phantom Dust | Polvo espectral | `item.phantomdust` |
| Primordial Essence | Esencia primigenia | `item.primordialessence` |
| Radiated Essence | Esencia irradiada | `item.radiatedessence` |
| Runestone | Piedra rúnica | `item.runestone` |
| Shadow Essence | Esencia sombría | `item.shadowessence` |
| Slime Essence | Esencia de slime | `item.slimeessence` |
| Snow Stone | Piedra gélida | `item.snowstone` |
| Spider Essence | Esencia de araña | `item.spideressence` |
| Spiderite Bar | Lingote de aracnita | `item.spideritebar` |
| Spiderite Ore | Mena de aracnita | `item.spideriteore` |
| Swamp Stone | Piedra pantanosa | `item.swampstone` |
| `Tier <tier> essence` | `Esencia de nivel <tier>` | Tiered essence tooltip. (`itemtooltip.tieressence`) |
| Tungsten Bar | Lingote de tungsteno | `item.tungstenbar` |
| Tungsten Ore | Mena de tungsteno | `item.tungstenore` |
| Upgrade Shard | Fragmento de mejora | Item and mineable deposit share the label. (`item.upgradeshard`) |
| Void Shard | Fragmento del vacío | `item.voidshard` |

## Combat and equipment

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Ammo | Munición | `itemcategory.ammo` |
| Archer | arquero | Enemy role, as in Zombi arquero. (`mob.zombiearcher`) |
| Armor | Armadura | Equipment category. (`itemcategory.armor`) |
| Armor | Armaduras | Topic in the Elder's guide. (`ui.elderarmor`) |
| armor sets | conjuntos de armadura | Settler equipment preference. (`ui.settlerpreferarmorsets`) |
| Banner of Damage | Bandera de daño | Held combat banner. (`item.bannerofdamage`) |
| Banner of Defense | Bandera de defensa | Held combat banner. (`item.bannerofdefense`) |
| Banner of Peace | Estandarte de paz | Placeable world object. (`object.bannerofpeace`) |
| Banner of Speed | Bandera de velocidad | Held combat banner. (`item.bannerofspeed`) |
| Banner of Summon Speed | Bandera de velocidad de invocación | Held combat banner. (`item.bannerofsummonspeed`) |
| Banner of War | Estandarte de guerra | Spawns nearby enemies. An incursion perk enables placement inside incursions. (`object.bannerofwar`) |
| block | bloquear | Shield action. (`itemtooltip.shieldtip`) |
| block all damage | desviar todo el daño | Timed block with the Parry Buckler. (`itemtooltip.parrybucklertip`) |
| Cosmetics | Cosméticos | Equipment category. (`itemcategory.cosmetics`) |
| dash | embestida | Katana attack. (`itemtooltip.katanasecondarytip`) |
| dash | impulso | Movement ability. (`itemtooltip.secondwindcharmtip2`) |
| dash charges | cargas de impulso | Movement ability charges. (`itemtooltip.airvesseltip`) |
| Equipment | Equipamiento | `itemcategory.equipment` |
| Gunslinger | pistolero | Armor family, also used in the set cooldown label. (`item.gunslingerhat`) |
| homing projectile | proyectil guiado | Projectile behavior. (`itemtooltip.bloodbolttip`) |
| Magic Foci | Enfoque arcano | `item.magicfoci` |
| Magic trinket | Accesorio de magia | Accessory archetype. (`itemtooltip.queenslockettip`) |
| Magic weapons | Armas mágicas | `itemcategory.magicweapons` |
| marksman | tirador | Prose in the Ranger personality description. (`personalities.ranger_desc`) |
| Melee Foci | Enfoque de guerrero | `item.meleefoci` |
| Melee trinket | Accesorio de combate cuerpo a cuerpo | Accessory archetype. (`itemtooltip.wardencarapacetip`) |
| Melee weapons | Armas cuerpo a cuerpo | `itemcategory.meleeweapons` |
| Parried | Desviado | Timed-block status. (`buff.parrybucklerparried`) |
| Parry Buckler | Broquel de desvío | `item.parrybuckler` |
| Phantom Caller | Invocador espectral | `item.phantomcaller` |
| PvP | JcJ | `ui.pvplabel` |
| Range Foci | Enfoque de tirador | Named accessory for ranged combat. (`item.rangefoci`) |
| Ranged trinket | Accesorio de combate a distancia | Accessory archetype. (`itemtooltip.dragoneyestip`) |
| Ranged weapons | Armas a distancia | `itemcategory.rangedweapons` |
| Ranger Potion | Poción de tirador | Potion name. Ranger is Arquero as a personality. (`item.rangerpotion`) |
| Reaper Scythe | Guadaña del Segador | `item.reaperscythe` |
| Seed Gun | Pistola de semillas | Weapon that uses crop seeds as ammunition. (`item.seedgun`) |
| Set bonus: | Bonificación de conjunto: | Equipment set tooltip. (`itemtooltip.setbonus`) |
| Shadow Beam | Rayo sombrío | Weapon name. The projectile is described as rayo de sombra in its tooltip. (`item.shadowbeam`) |
| Sharpshooter | tirador experto | Armor family. (`item.sharpshooterhat`) |
| Shooter | Tirador | Enemy name. (`mob.swampshooter`) |
| Six Shooter | Revólver de seis tiros | Full weapon name. (`item.sixshooter`) |
| Sniper | francotirador | `item.sniperrifle` |
| Summon Foci | Enfoque de invocador | `item.summonfoci` |
| summon slot | espacio de invocación | Summon capacity. (`itemtooltip.grizzboltspheretip2`) |
| Summon weapons | Armas de invocación | `itemcategory.summonweapons` |
| Summoning trinket | Accesorio de invocación | Accessory archetype. (`itemtooltip.grimcaskettip`) |
| Throw weapons | Armas arrojables | `itemcategory.throwweapons` |
| Trinket | Accesorio | `item.trinket` |
| Trinket ability slot | Accesorio con habilidad | Equipment slot label. (`itemtooltip.trinketabilityslot`) |
| Trinket Ability Slot | ranura de accesorio con habilidad | Tutorial wording for the equipment slot. (`objectives.equiptrinket`) |
| Trinket slot | Accesorio | Equipment slot label. (`itemtooltip.trinketslot`) |
| Use armor set ability | Habilidad de la armadura | Control binding for the armor set effect. (`controls.setability`) |
| Use trinket ability | Habilidad del accesorio | Control binding for the active trinket effect. (`controls.trinketability`) |

## Attributes and modifiers

| English | Spanish | Context / Notes |
| --- | --- | --- |
| armor penetration | penetración de armadura | `buffmodifiers.armorpen` |
| attack movement penalty | penalización de movimiento al atacar | `buffmodifiers.attackmovement` |
| attack speed | velocidad de ataque | `buffmodifiers.attackspeed` |
| bleed damage | daño por sangrado | `buffmodifiers.bleeddamage` |
| building range | rango de construcción | `buffmodifiers.buildingrange` |
| building speed | velocidad de construcción | `buffmodifiers.buildingspeed` |
| Crit chance | Prob. de ataque crítico | Weapon tooltip. (`itemtooltip.crittip`) |
| crit chance | prob. de crítico | Compact modifier wording. (`buffmodifiers.critchance`) |
| crit chance | probabilidad de ataque crítico | Full wording in the Emerald Glyph tooltip. (`bufftooltip.emeraldglyphtip`) |
| crit damage | daño crítico | `buffmodifiers.critdamage` |
| Damage dealt | Daño infligido | `stats.damage_dealt` |
| Damage taken | Daño recibido | `stats.damage_taken` |
| dash cooldown | enfriamiento entre impulsos | Movement modifier. (`buffmodifiers.dashcooldown`) |
| fire damage | daño por fuego | `buffmodifiers.firedamage` |
| fishing lines | hilos de pesca | `itemtooltip.fishinglines` |
| Fishing power | Poder de pesca | Fishing rod stat. (`itemtooltip.fishingpower`) |
| frost damage | daño por congelación | `buffmodifiers.frostdamage` |
| health | Salud | Boss health in the difficulty settings. (`ui.diffclassiceffect2`) |
| Health | Vida | HUD resource. (`ui.healthbartip`) |
| health regen | regeneración de vida | `buffmodifiers.combathealthregen` |
| incoming knockback | empuje recibido | `buffmodifiers.knockbackin` |
| knockback | empuje | `buffmodifiers.knockbackout` |
| Knockback immunity | Inmunidad al empuje | `buffmodifiers.knockbackimun` |
| Knockback resistance | Resistencia al empuje | `itemtooltip.tungstenset1` |
| Magic damage | Daño mágico | `stats.magic_damage` |
| Mana | Maná | HUD resource. (`ui.manabartip`) |
| mana regen | regeneración de maná | `buffmodifiers.combatmanaregen` |
| max health | salud máxima | Modifier. (`buffmodifiers.maxhealth`) |
| max mana | maná máximo | `buffmodifiers.maxmana` |
| max resilience | resiliencia máxima | Resource capacity. (`buffmodifiers.maxresilience`) |
| Max summons | Invocaciones máximas | Equipment tooltip. (`itemtooltip.summonslots`) |
| Melee damage | Daño cuerpo a cuerpo | `stats.melee_damage` |
| mining range | rango de minería | `buffmodifiers.miningrange` |
| mining speed | velocidad de minería | `buffmodifiers.miningspeed` |
| mob spawn cap | límite de aparición de criaturas | `buffmodifiers.mobspawncap` |
| mob spawn rate | aparición de criaturas | Compact modifier wording. (`buffmodifiers.mobspawnrate`) |
| modifiers | Modificadores | Modifier list heading. (`buffmodifiers.currentmodifiers`) |
| movement speed | velocidad de movimiento | `buffmodifiers.speed` |
| Normal damage | Daño normal | `stats.normal_damage` |
| Out of combat health regen | Regeneración de vida fuera de combate | `bufftooltip.campfiretip2` |
| out of combat mana regen | regen. de maná fuera de combate | Compact modifier wording. (`buffmodifiers.basemanaregen`) |
| poison damage | daño por envenenamiento | `buffmodifiers.poisondamage` |
| projectile bounces | rebotes de proyectil | `buffmodifiers.projectilebounce` |
| projectile pierces | perforaciones de proyectil | `buffmodifiers.projectilepierce` |
| projectile velocity | velocidad de proyectil | `buffmodifiers.projectilevel` |
| Ranged damage | Daño a distancia | `stats.ranged_damage` |
| Resilience | Resiliencia | HUD resource, distinct from Stamina. (`ui.resiliencebartip`) |
| resilience decay | pérdida de resiliencia | `buffmodifiers.resiliencedecay` |
| resilience gain | obtención de resiliencia | `buffmodifiers.resiliencegain` |
| resilience regen | regeneración de resiliencia | `buffmodifiers.resilienceregen` |
| Stamina | Resistencia | Resource used by shields and other equipment. (`buff.stamina`) |
| stamina regen | regeneración de resistencia | `buffmodifiers.staminaregen` |
| Summon damage | Daño de invocación | `stats.summon_damage` |
| summons speed | velocidad de las invocaciones | `buffmodifiers.summonsspeed` |
| throwing velocity | velocidad de lanzamiento | `buffmodifiers.throwingvel` |
| tool tier | nivel de herramienta | Resource-gathering requirement. (`buffmodifiers.tooltier`) |
| True damage | Daño verdadero | `stats.true_damage` |
| work speed | velocidad de trabajo | Settler modifier. (`buffmodifiers.workspeed`) |

## Status effects and temporary bonuses

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Amethyst Glyph | Glifo de amatista | `buff.amethystglyph` |
| Ashen Burial | Sepultado bajo las cenizas | `buff.ashenburial` |
| Barkskin | Piel de corteza | `buff.barkskin` |
| Bleeding | Sangrando | `buff.bleed` |
| Broken armor | Armadura rota | `buff.brokenarmor` |
| buff | efecto de estado | Generic status tooltip. (`bufftooltip.nomodifiers`) |
| buff potions | pociones de mejora | Control binding. (`controls.buffpotions`) |
| Buffs | bonificaciones | Positive effects granted by potions. (`ui.incursionmodifieralchemicalinterferenceinfo`) |
| Bullseye | Disparo certero | Stacking Sharpshooter effect. (`buff.bullseye`) |
| Chilled | Enfriado | `buff.chilled` |
| Combat Buffs | Mejoras de combate | Potion category. (`itemcategory.buffpotions`) |
| cooldown | enfriamiento | Ability reuse interval. (`itemtooltip.lifeline`) |
| Crystallize | Cristalizado | `buff.crystallize` |
| Dash cooldown | Enfriamiento: Impulso | Movement status label. See the modifier dash cooldown under attributes. (`buff.dashcooldown`) |
| Death Essence | Esencia de muerte | Combat effect. (`buff.deathessence`) |
| debuffs | efectos negativos | Negative effects applied on hit. (`itemtooltip.hexedbladegreatswordtip`) |
| Demonic Rage | Ira demoníaca | `buff.demonicrage` |
| Dryad Haunted | Atormentado por la dríada | `buff.dryadhaunted` |
| Dryad Possessed | Poseído por la dríada | `buff.dryadpossessed` |
| Emerald Glyph | Glifo de esmeralda | `buff.emeraldglyph` |
| Essence of Death | Esencia de la muerte | Named trinket that converts Life Essence into Death Essence. (`item.essenceofdeath`) |
| food buff | bonificación de comida | Bonus granted by food. (`itemtooltip.battlechefset`) |
| Freezing | Congelación | `buff.freezing` |
| Frenzy | Frenesí | Status label. The incursion modifier has a different label. (`buff.frenzy`) |
| Frost Slow | Lentitud helada | `buff.frostslow` |
| Frostbite | Mordedura de escarcha | `buff.frostbite` |
| Frostburn | Quemadura helada | `buff.frostburn` |
| Greater Combat Buffs | Mejoras de combate grandes | Potion category. (`itemcategory.greaterbuffpotions`) |
| Greater Health Potion | Poción de vida grande | Greater potion tier. (`item.greaterhealthpotion`) |
| Health Potion | Poción de vida | `item.healthpotion` |
| Health potion fatigue | Fatiga de la poción de vida | `buff.healthpotionfatigue` |
| Hungry | Hambre | Player status effect. (`buff.hungry`) |
| Hungry | Hambriento | Livestock status. (`misc.animalhungry`) |
| Life Elixir | Elixir de vida | Permanent maximum-health increase. (`item.lifeelixir`) |
| Life Essence | Esencia de vida | Combat effect. (`buff.lifeessence`) |
| Lifeline | Línea vital | `item.lifeline` |
| Mana Exhaustion | Agotamiento de maná | `buff.manaexhaustion` |
| Mana Potion | Poción de maná | `item.manapotion` |
| Mana potion fatigue | Fatiga de la poción de maná | `buff.manapotionfatigue` |
| Moontouched | Tocado por la luna | `buff.moonshrinebuff` |
| No Dash Charges | Sin cargas de impulso | `buff.nodash` |
| On fire | En llamas | `buff.onfire` |
| Overcharged Mana | Maná sobrecargado | `buff.overchargedmana` |
| Polymorphed | Transformado | Shared label for the transformation effects. (`buff.chickenpolymorph`) |
| Quick Tinker | Retoque rápido | `buff.quicktinker` |
| Resistance Potion | Poción de resistencia | Increases armor, as specified by the potion tooltip. (`item.resistancepotion`) |
| Revival Potion | Poción de resurrección | Revives downed settlers. (`item.revivalpotion`) |
| Ruby Glyph | Glifo de rubí | `buff.rubyglyph` |
| Runic Empowerment | Empoderamiento rúnico | `buff.runicempowerment` |
| Sapphire Glyph | Glifo de zafiro | `buff.sapphireglyph` |
| Slime Poison | Veneno de slime | `buff.slimepoison` |
| Soul Restored | Alma restaurada | `buff.soulrestored` |
| Soulless | Sin alma | `buff.soulless` |
| Spelunker Potion | Poción de espeleólogo | Highlights ores. (`item.spelunkerpotion`) |
| stack | acumulación | Stack of a status effect. See Inventory and controls for item stacks. (`bufftooltip.barkskintip`) |
| Starving | Inanición | `buff.starving` |
| Superior Health Potion | Poción de vida superior | Superior potion tier. (`item.superiorhealthpotion`) |
| Swamp Spores | Esporas de pantano | `buff.swampspores` |
| Teleport sickness | Enfermedad del teletransporte | `buff.teleportsickness` |
| Topaz Glyph | Glifo de topacio | `buff.topazglyph` |
| Untargetable | No se puede fijar como objetivo | `buffmodifiers.untargetable` |
| Utility Buffs | Mejoras de utilidad | Potion category. (`itemcategory.utilitypotions`) |
| Void Exposure | Exposición al vacío | `buff.voidexposure` |
| Void Madness | Locura del vacío | `buff.voidmadness` |

## Incursions

| English | Spanish | Context / Notes |
| --- | --- | --- |
| A Second Chance | Una segunda oportunidad | Perk that restores health on fatal damage once per incursion. (`incursion.secondlifebuff`) |
| A Third Chance? | ¿Una... tercera oportunidad? | Perk that adds a second use of the effect. (`incursion.thirdlifebuff`) |
| Alchemical Interference | Interferencia alquímica | `ui.incursionmodifieralchemicalinterference` |
| Area modifiers | Modificadores del área | Incursion modifier heading. (`ui.incursionmodifiers`) |
| Ascended Incursion | Incursión ascendida | `biome.incursionascended` |
| Ascended Incursion Tablet | Tableta de Incursión Ascendida | Named in the story objective. (`objectives.ascendedwizardtip`) |
| Ascended Pylons | pilares ascendidos | Ascended Incursion objective. (`ui.incursionascendedobjective`) |
| Blood Item | Objeto sangriento | Reward label. (`incursion.bloodthemedloot`) |
| Corrupted Desert | Desierto corrupto | `biome.corrupteddesert` |
| Corrupted Forest | Bosque corrupto | `biome.corruptedforest` |
| Corrupted Snow | Tundra corrupta | `biome.corruptedsnow` |
| Corrupted Swamp | Pantano corrupto | `biome.corruptedswamp` |
| Crossover | Cruce de incursiones | `ui.incursionmodifiercrossover` |
| Crystal Hollow | Valle de cristal | `biome.crystalhollow` |
| Dawn Equipment | Equipamiento del amanecer | Reward label. The time-of-day control uses Amanecer. (`incursion.dawnarmorloot`) |
| Dusk Equipment | Equipamiento del anochecer | Reward label. The time-of-day control uses Atardecer. (`incursion.duskarmorloot`) |
| Empowerment buffs | bonificaciones de poder | Pickups enabled by the Empowerment Time perk. (`incursion.empowermentbuffsdesc`) |
| Empowerment Time! | ¡Hora de empoderarse! | `incursion.empowermentbuffs` |
| Extraction | Extracción | Incursion objective type. (`biome.extraction`) |
| Fallen Altar | Altar corrupto | Opens incursions and hosts the perk tree. (`object.fallenaltar`) |
| Fast-Forward | Avance rápido | `ui.incursionmodifierfastforward` |
| Flameling Infested | Infestado de chaneques llameantes | `ui.incursionmodifierflamelings` |
| Frenzy | Enemigos frenéticos | Area modifier for enemies. The status effect is Frenesí. (`ui.incursionmodifierfrenzy`) |
| Gateway Tablet | Tableta de portal | Item type used to open the gateway at the Fallen Altar. (`item.gatewaytablet`) |
| Graveyard | Cementerio | `biome.graveyard` |
| Hunt | Cacería | Incursion objective type. (`biome.hunt`) |
| incursion | incursión | Activity opened at the Fallen Altar. See raid under settlements. (`ui.incursionnosettlement`) |
| Incursion Bosses | jefes de incursión | `incursion.bossbringsinvadersdesc` |
| Incursion Perk Tree | Árbol de mejoras | Short heading in the altar UI. (`ui.incursionperktree`) |
| Incursion Perk Tree | Árbol de mejoras de incursión | Full wording in objective and reset text. (`objectives.ascendedwizardtip`) |
| Loot | Botín | Altar UI. (`ui.incursionloot`) |
| Moon Arena | Arena Lunar | `biome.moonarena` |
| perk | mejora | Unlock in the incursion tree. Personality tooltips also use perk for special personalities. (`incursion.buyperk`) |
| prerequisite Perk | mejora previa | Perk-tree dependency. (`incursion.requireprerequisiteperk`) |
| Scrapyard | Desguace | `biome.scrapyard` |
| Siphon Orbs | Orbes sifón | `ui.incursionmodifiersiphonorbs` |
| Slime Cave | Cueva de slime | `biome.slimecave` |
| Spider Castle | Castillo Arácnido | Location name. The item category uses Spider in English. (`biome.spidercastle`) |
| Sun Arena | Arena Solar | `biome.sunarena` |
| Tablet | Tableta | Base name used in incursion tablet labels. (`item.tablet`) |
| Tablet Box | Caja de tabletas | `item.tabletbox` |
| Tablet Rewards | recompensas de tabletas | Completion rewards. (`incursion.improvedtiersonedesc`) |
| `Tier <tiernumber>` | `Nivel <tiernumber>` | Shared tier pattern in item and incursion progression. (`item.tier`) |
| Tremors | Temblores | `ui.incursionmodifiertremors` |
| Trial | Prueba | Incursion objective type. (`biome.trial`) |
| Void Delusions | Delirios del vacío | `ui.incursionmodifiervoiddelusions` |

## Exploration and world

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Adventure Journal | Diario del aventurero | `journal.journal` |
| Dawn | Amanecer | Time-of-day control. (`ui.creativesettimedawn`) |
| Death penalty | Penalización por morir | World setting. (`ui.deathpenalty`) |
| Death's Domain | Dominio de la Muerte | `biome.deathsdomain` |
| Deep Caves | Cuevas profundas | World layer. (`level.deepcave`) |
| Deep Plains Cave | Cueva profunda de las llanuras | Expedition label. (`expedition.deepplainscave`) |
| Deep Snow Cave | Cueva profunda de la tundra | Expedition label. (`expedition.deepsnowcave`) |
| Desert Cave | Cueva del desierto | Expedition label. (`expedition.desertcave`) |
| Desert Cave | Desierto - Cuevas | Adventure Journal section. (`journal.desertcave`) |
| Desert Deep Cave | Cueva profunda del desierto | Biome label. (`biome.desertcave`) |
| Desert Deep Cave | Desierto - Cuevas profundas | Adventure Journal section. (`journal.desertdeepcave`) |
| Dungeon | Mazmorra | Adventure Journal section. (`journal.dungeon`) |
| Dungeon Entrance | Entrada de la mazmorra | Map location. (`biome.dungeon`) |
| Dusk | Atardecer | Time-of-day control. See Dusk Equipment under incursions. (`ui.creativesettimedusk`) |
| Forest Cave | Bosque - Cuevas | Adventure Journal section. (`journal.forestcave`) |
| Forest Deep Cave | Bosque - Cuevas profundas | Adventure Journal section. (`journal.forestdeepcave`) |
| Forest Deep Cave | Cueva profunda del bosque | Biome label. (`biome.forestcave`) |
| Home Portal | Portal de hogar | `mob.homeportal` |
| Homestone | Piedra de hogar | Teleportation object linked to a settlement. (`object.homestone`) |
| Known Loot | Botín conocido | Adventure Journal loot label. (`journal.discovered`) |
| Pirate | Aldea pirata | Expedition destination label. (`expedition.pirate`) |
| Pirate Village | Aldea pirata | Map location. The expedition label is Pirate. (`biome.piratevillage`) |
| Plains Cave | Cueva de las llanuras | Expedition label. (`expedition.plainscave`) |
| Plains Cave | Llanuras - Cuevas | Adventure Journal section. (`journal.plainscave`) |
| Plains Deep Cave | Llanuras - Cuevas profundas | Adventure Journal section. (`journal.plainsdeepcave`) |
| Quest | Misión | Quest log entry. Mission Board assignments also use misión. (`quests.genericquest`) |
| Quest item | Objeto de misión | `itemtooltip.questitem` |
| Recall Flask | Frasco de retorno | `item.recallflask` |
| Recall Scroll | Pergamino de retorno | `item.recallscroll` |
| respawn point | punto de reaparición | Player respawn location. (`itemtooltip.bedtip`) |
| Return Portal | Portal de retorno | `mob.returnportal` |
| Snow | Nieve | Terrain tile. (`tile.snowtile`) |
| Snow | Tundra | Biome label. (`biome.snow`) |
| Snow Cave | Cueva de la tundra | Expedition label. (`expedition.snowcave`) |
| Snow Cave | Tundra - Cuevas | Adventure Journal section. (`journal.snowcave`) |
| Snow Deep Cave | Cueva profunda de la tundra | Biome label. The expedition uses Deep Snow Cave. (`biome.snowcave`) |
| Snow Deep Cave | Tundra - Cuevas profundas | Adventure Journal section. (`journal.snowdeepcave`) |
| Story objectives | Objetivos de la historia | Story progression tab. (`ui.storyobjectives`) |
| Swamp Cave | Cueva del pantano | Expedition label. (`expedition.swampcave`) |
| Swamp Cave | Pantano - Cuevas | Adventure Journal section. (`journal.swampcave`) |
| Swamp Deep Cave | Cueva profunda del pantano | Biome label. (`biome.swampcave`) |
| Swamp Deep Cave | Pantano - Cuevas profundas | Adventure Journal section. (`journal.swampdeepcave`) |
| Teleportation Stone | Piedra de teletransportación | `object.teleportationstone` |
| Temple | Templo | `biome.temple` |
| The Chieftain's Arena | La arena del Cacique | `biome.chieftain` |
| Trial Room | Sala de pruebas | Map location. (`biome.trialroom`) |
| Unknown Loot | Botín desconocido | Adventure Journal loot label. (`journal.undiscovered`) |
| Waystone | Piedra guía | Teleportation object linked to a Homestone. (`object.waystone`) |
| World seed | Semilla del mundo | `ui.worldseed` |
| world spawn | punto de aparición del mundo | World setting. (`ui.creativeworldspawnchanged`) |

## Creatures and bosses

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Aged Champion | Campeón envejecido | Creature name also used in equipment names. (`mob.agedchampion`) |
| Ancient Skeleton | Esqueleto antiguo | Base creature. (`mob.ancientskeleton`) |
| Ancient Skeleton | Esqueleto antiguo saqueador | Raid variant. (`mob.ancientskeletonraider`) |
| Ancient Vulture | El Buitre Antiguo | `mob.ancientvulture` |
| Ascended Wizard | El Mago Ascendido | `mob.ascendedwizard` |
| `Battle Chef <randomname>` | `Chef guerrero <randomname>` | Name includes a random-name placeholder. (`mob.battlechef`) |
| Caveling | Chaneque | Creature family. Also used in incursion rewards and dialogue. (`mob.caveling`) |
| Critters | Animalitos | Creature category. (`itemcategory.critters`) |
| Cryo Queen | La Reina Gélida | `mob.cryoqueen` |
| Crystal Dragon | El Dragón de Cristal | `mob.crystaldragon` |
| Deep Stone Caveling | Chaneque de piedra profunda | `mob.deepstonecaveling` |
| Dryad Spirit | Espíritu dríada | `mob.dryadspirit` |
| Evil's Protector | El Guardián del Mal | `mob.evilsprotector` |
| Fallen Wizard | El Mago Caído | Boss name. The Fallen crafting stations use corrupto or corrupta. (`mob.fallenwizard`) |
| Fishian Raider | Pecino saqueador | Individual raider label. (`mob.fishianraider`) |
| Flameling | Chaneque llameante | Incursion creature. (`mob.flameling`) |
| Frozen Dwarf | Enano congelado | Base creature. (`mob.frozendwarf`) |
| Frozen Dwarf | Enano congelado saqueador | Raid variant. (`mob.frozendwarfraider`) |
| Goblin | Duende | `mob.goblin` |
| Mimic | Mímico | `mob.mimic` |
| Mobs | Criaturas | Creative creature category. (`itemcategory.mobs`) |
| Moonlight Dancer | La Bailarina de la Luz de Luna | `mob.moonlightdancer` |
| Mother Slime | La Madre Slime | `mob.motherslime` |
| Mummy | Momia | Base creature. (`mob.mummy`) |
| Mummy | Momia saqueadora | Raid variant. (`mob.mummyraider`) |
| Mutant Hydra | La Hidra Mutante | `mob.mutanthydra` |
| Night Swarm | El Enjambre Nocturno | `mob.nightswarm` |
| Ninja | Ninja | Base creature. (`mob.ninja`) |
| Ninja | Ninja saqueador | Raid variant. (`mob.ninjaraider`) |
| Pest Warden | El Custodio de la Plaga | `mob.pestwarden` |
| Pirate | Pirata | Individual raider. Pirate is Aldea pirata as an expedition destination. (`mob.pirateraider`) |
| Pirate Captain | El Capitán Pirata | `mob.piratecaptain` |
| Queen Spider | La Reina Araña | `mob.queenspider` |
| Reaper | El Segador | `mob.reaper` |
| Runebound Chieftain | El Esclavo Rúnico Cacique | `mob.chieftain` |
| Sage and Grit | Sage y Grit | `mob.sageandgrit` |
| Sand Stone Caveling | Chaneque de arenisca | `mob.sandstonecaveling` |
| Snow Stone Caveling | Chaneque gélido | (`mob.snowstonecaveling`) |
| Spider | Araña | Creature. The Spider item family is Castillo Arácnido. (`mob.spider`) |
| Spider | Castillo Arácnido | Item family, also used as the full Spider Castle location name. (`itemcategory.spidercastle`) |
| Spider Empress | La Emperatriz Araña | `mob.spiderempress` |
| Spiderkin | Tejedor | `mob.spiderkin` |
| Stone Caveling | Chaneque de piedra | `mob.stonecaveling` |
| Sunlight Champion | El Campeón de la Luz Solar | `mob.sunlightchampion` |
| Swamp Guardian | El Guardián del Pantano | `mob.swampguardian` |
| Swamp Stone Caveling | Chaneque pantanoso | (`mob.swampstonecaveling`) |
| The Cursed Crone | La Bruja Maldita | `mob.thecursedcrone` |
| The Mafia | Mafioso | Individual raider. The announcement names the group. (`mob.mafiaraider`) |
| The Void | El Vacío | `mob.thevoid` |
| Vampire | Vampiro | Base creature. (`mob.vampire`) |
| Vampire | Vampiro saqueador | Raid variant. (`mob.vampireraider`) |
| Void Apprentice | Aprendiz del vacío | Base creature. (`mob.voidapprentice`) |
| Void Apprentice | Aprendiz del vacío saqueador | Raid variant. (`mob.voidapprenticeraider`) |
| Void Wizard | El Mago del Vacío | `mob.voidwizard` |
| Will-o'-Wisp | Fuego fatuo | `mob.willowisp` |

## Building, farming, and wiring

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Apiary | Apiario | `object.apiary` |
| Apiary Frame | Marco de apiario | `item.apiaryframe` |
| Arrow Trap | trampa de flechas | Trap name used in wall-trap templates. (`object.arrowtrap`) |
| Bench | Banco | Furniture. Carpenters Bench uses Mesa de carpintería. (`object.oakbench`) |
| Buffer Gate | Puerta de búfer | `logicgate.buffergate` |
| Cartographer Table | Mesa de cartografía | `object.cartographertable` |
| Countdown Gate | Puerta de cuenta regresiva | `logicgate.countdowngate` |
| Countdown Relay | Repetidor de cuenta regresiva | `logicgate.countdownrelay` |
| Counter Gate | Puerta contador | `logicgate.countergate` |
| Delay Gate | Puerta de retraso | `logicgate.delaygate` |
| Farmland | Tierra de cultivo | Crop planting surface. (`tile.farmland`) |
| Fences and Gates | Vallas y puertas de valla | `itemcategory.fencesandgates` |
| Fertilizer | Fertilizante | `item.fertilizer` |
| Floors | Suelos | Floor item category. See Tiles for the broader placement category. (`itemcategory.floors`) |
| Landscaping | Paisajismo | `itemcategory.landscaping` |
| Logic gates | Puertas lógicas | `itemcategory.logicgates` |
| logic wire | cables lógicos | Wiring placed with the wrench. (`itemtooltip.wrenchtip`) |
| Minecart Track | Vía de carro minero | `object.minecarttrack` |
| Music Player | Tocadiscos | Plays vinyl records and counts for the Audiophile personality. (`object.musicplayer`) |
| Panda Shrine | Santuario de pandas | Placeable settlement object tied to the Panda Pack. (`object.pandashrine`) |
| Pressure Plate | Placa de presión | Wired trigger. (`object.woodpressureplate`) |
| Sensor Gate | Puerta sensor | `logicgate.sensorgate` |
| Sound Gate | Puerta de sonido | `logicgate.soundgate` |
| Spike Trap | Trampa de pinchos | `object.spiketrap` |
| Sprinkler | Aspersor | `item.sprinkler` |
| SR Latch Gate | Puerta latch SR | `logicgate.srlatchgate` |
| Storagebox | Baúl | Named container. (`object.storagebox`) |
| T flip-flop Gate | Puerta flip-flop T | `logicgate.tflipflopgate` |
| Tic-Tac-Toe Board | Tablero de tres en raya | `object.tictactoeboard` |
| Ticks | Ticks | Wiring time unit. (`ui.bufferticks`) |
| Tiles | Casillas | Ground cells placed or mined. (`itemcategory.tiles`) |
| Timer Gate | Puerta temporizador | `logicgate.timergate` |
| Training Dummy | Maniquí de entrenamiento | `object.trainingdummy` |
| Trap Track | Vía trampa | `object.traptrack` |
| Trees and Saplings | Árboles y retoños | Storage category. (`itemcategory.saplings`) |
| Void Trap | trampa del vacío | `object.voidtrap` |
| Wire | Cable | `item.wire` |
| Wiring | Cableado | `itemcategory.wiring` |
| Wrench | Llave inglesa | `item.wrench` |

## Inventory and controls

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Explorer Satchel | Bolso de explorador | `item.explorersatchel` |
| Hotbar | Barra de acceso rápido | `controls.grouphotbar` |
| `Hotbar slot <number>` | `Acceso rápido <number>` | `controls.hotbarslot` |
| Inventory | Inventario | Player inventory. See inventory in the context of settlement containers. (`controls.inventory`) |
| Mount | Montar | Interaction verb. (`controls.mounttip`) |
| Mount | Montura | Equipment label. (`item.mount`) |
| Mount slot | Montura | `itemtooltip.mountslot` |
| Pet | Acariciar | Interaction verb. (`controls.pettip`) |
| Pet | Mascota | Creature role. (`mob.pet`) |
| Pouches | Sacos y bolsas | Inventory category. (`itemcategory.pouches`) |
| Quick stack nearby | Guardar rápido en cofres | Inventory shortcut. (`controls.quickstack`) |
| Quick stack to storage | Guardar rápido | Button in a storage container. (`ui.inventoryquickstack`) |
| Seed Pouch | Saco de semillas | `item.seedpouch` |
| slot | Ranura | A Waystone slot. Mission and summon slots use espacio. (`ui.waystoneempty`) |
| stack | pila | Item quantity grouped in an inventory slot. (`ui.upgradefullstack`) |

## Coinages and selected adaptations

| English | Spanish | Context / Notes |
| --- | --- | --- |
| Alchemylicious! | ¡Alquimidelicioso! | Incursion perk name. (`incursion.mobsdropalchemyshards`) |
| Arcanic | arcano | Equipment family. The feminine form appears in Pechera arcana. (`item.arcanichelmet`) |
| Backsmith | masajerrero | Blacksmith dialogue wordplay. (`romance.settlerromanceblacksmithdialogue1`) |
| Bashy Bush | Arbusto machacador | Creature name. (`mob.bashybush`) |
| Berserk | "Berserker" | Enchantment label. (`enchantment.berserk`) |
| Crawlmageddon | Arrastramagedón | Incursion modifier name. (`ui.incursionmodifiercrawlmageddon`) |
| Croppler | Cultívoro | Creature family. The full name is Cultívoro remolacha. (`mob.cropplerbeet`) |
| Cryo Cannon | Criocañón | `item.cryocannon` |
| Cryo Storm | Criotormenta | `item.cryostorm` |
| Deepfrost | escarcha profunda | Equipment family. (`item.deepfrostchestplate`) |
| Eggcellent Banner | Estandarte huevástico | Decorative banner. (`object.eggcellentbanner`) |
| Fishian | pecino | Adjectival use. The raider name is Pecino saqueador. (`object.fishianbanner`) |
| Frostfire | llamas gélidas | In the name of a Foci accessory. (`item.balancedfrostfirefoci`) |
| Hoverboard | Aerotabla | `item.hoverboard` |
| Magechanic | Mago mecánico | Creature name. (`mob.magechanic`) |
| Ooze | Baba | Terrain liquid. (`tile.liquidoozetile`) |
| Panda Pack | Paquete de pandas | DLC title. (`dlc.pandadlc`) |
| Phantom Popper | Reventador espectral | `item.phantompopper` |
| Potato Clock | Reloj de papa | `object.potatoclock` |
| Prophecy Slab | Tablilla profética | Named trinket. Incursion Tablet uses Tableta. (`item.prophecyslab`) |
| Runebound | esclavo rúnico | Creature-linked equipment and furniture family. (`object.runebounddrum`) |
| Slime | baboso | Adjective in this equipment name. The creature family uses slime. (`item.slimegreatsword`) |
| Slime | Slime | Creature family name. (`mob.swampslime`) |
| Soulseed | semilla de alma | Equipment family. (`item.soulseedcrown`) |
| Stabby Bush | Arbusto apuñalador | The creature and its summoned form share this name. (`mob.stabbybush`) |
