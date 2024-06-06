### install
Installing is pretty straight forward if you understand fivem escrow assets

1. get the asset from your email or https://keymaster.fivem.net/asset-grants
2. extract the zip into your resources server folder
3. configure the config.lua to your liking or try it with the default values
4. add "ensure PurpleBytes_Zombies" to your server.cfg
5. start server / resource

you are done!

### the config file looks like this:

```lua
Config = {}

Config.MaxZombies = 100                                                           -- Max zombies that will be spawned per player, not global
Config.MaxZombiesPerPlayer = 200                                                  -- Max zombies that can be in the scope of a player if more than this server will start deleting zombies
Config.MaxZombiesPerPlayerRadius = 600                                            -- The radius that the zombies will be counted for the MaxZombiesPerPlayer
Config.CullingRadius = 1000                                                       -- Radius that the zombies will be culled (removed) if no player is near
Config.Population = 3                                                             -- 0 - 3 (0 = Low, 1 = Medium, 2 = High, 3 = Ultra)

Config.ZombieDeleteTime = 1000                                                    -- Time in milliseconds that the zombies will be deleted if MaxZombiesPerPlayer is reached

Config.StopVehiclesSpawn = true                                                   -- if true then the script will stop vehicles from spawning
Config.StopParkedVehiclesSpawn = true                                             -- if true then the script will stop parked vehicles from spawning
Config.StopDispatch = true                                                        -- if true then the script will stop dispatch Service
Config.StopAnimalsFromListSpawn = true                                            -- if true then the script will stop animals from the AnimalList from spawning
Config.StopAmbientSounds = true                                                   -- if true then the script will stop ambient sounds
Config.blackOut = false                                                           -- if true then the script will black out the city

Config.ZombifiedPeds = true                                                       -- if true then the script will zombiefy the peds (add blood)

Config.ZombieWalkAnimations = { "move_m@drunk@verydrunk" }                        -- Animations that the zombies will use when walking
Config.ZombieAttackAnimations = {
    { dict = "melee@unarmed@streamed_core_fps", anim = "ground_attack_0_psycho" } -- Animations that the zombies will use when attacking peds
}

Config.ZombieAttackAnimationsVehicle = {
    { dict = "melee@unarmed@streamed_core_fps", anim = "ground_attack_0_psycho" } -- Animations that the zombies will use when attacking vehicles
}

Config.ZombieSpeedSeeMax = 3.0   -- max speed of the zombies when seeing the player
Config.ZombieSpeedSeeMin = 2.0   -- min speed of the zombies when seeing the player

Config.ZombieSpeedSoundMax = 1.0 -- max speed of the zombies when hearing the player
Config.ZombieSpeedSoundMin = 0.5 -- min speed of the zombies when hearing the player


Config.MaxZombieHealth = 500           -- max Health of the zombies
Config.MinZombieHealth = 250           -- min Health of the zombies
Config.HeadShotMultiplier = true       -- Multiplier for headshots
Config.MaxZombieDamage = 10            -- max Damage of the zombies 10
Config.MinZombieDamage = 5             -- min Damage of the zombies 5
Config.AttackSpeed = 1500              -- time until next zombie attack in milliseconds
Config.MaxZombieAttackRange = 1.5      -- Attack range of the zombies
Config.MaxZombieAttackAngle = 160.0    -- Attack angle of the zombies
Config.ChanceToTripPlayer = 10         -- Chance that the player will trip when attacked by a zombie

Config.PlayerTripTime = 1000           -- Time in milliseconds that the player will trip

Config.ZombieTimeToForgetTarget = 1000 -- Time in milliseconds for the zombies to forget the explosions

--its in meters
Config.ZombieProximityRun = 15.0              -- Proximity that the zombies will be attracted to the player when running
Config.ZombieProximityWalk = 3.0              -- Proximity that the zombies will be attracted to the player when walking
Config.ZombieProximitySprinting = 15.0        -- Proximity that the zombies will be attracted to the player when spriting
Config.ZombieProximityStealthMin = 1.0        -- Proximity that the zombies will be attracted to the player when in stealth mode skill at 0
Config.ZombieProximityStealthMax = 0.0        -- Proximity that the zombies will be attracted to the player when in stealth mode skill at 100
Config.ZombieProximityStealthRunningMin = 5.0 -- Proximity that the zombies will be attracted to the player when in stealth mode skill at 0
Config.ZombieProximityStealthRunningMax = 1.0 -- Proximity that the zombies will be attracted to the player when in stealth mode skill at 100
Config.ZombieProximityJump = 25.0             -- Proximity that the zombies will be attracted to the player when jumping
Config.ZombieProximityDisparseRadius = 3      -- the radius the zombies will spread when arriving to the place where the sound came from


Config.ZombieProximitySee = 50.0 -- Proximity that the zombies will be attracted to the player when seeing the player
Config.ZombieSeeAngle = 90.0     -- Angle that the zombies will be attracted to the player when seeing the player


Config.ZombieCheckBones = { -- Bones that the zombies will check if he can see the plyaer, more bones more accuracy but more performance impact
    0x796E,                 -- head ,the zombie will ray cast from the first bone on this list
    0x2E28                  -- pelvis
}

Config.ZombiesGunShotRanges = { -- hashes of the weapons and the range a weapon makes noise. if hash not found uses default
    default = 360.0,            -- if weapon is not found in the table then it will use the default value
    [-1813897027] = 0.0         -- grenade hash
}

Config.ZombiesGunShotSilencedRanges = { -- hashes of the weapons when silenced and the range a weapon makes noise. if hash not found uses default
    default = 20,                       -- if weapon is not found in the table then it will use the default value
}
Config.ZombiesExplosionRanges = {
    default = 600, -- if explosion type is not found in the table then it will use the default value
}
Config.ZombiesVehicleEngineOnRanges = {
    default = 60, -- if vehicle is not found in the table then it will use the default value
    BMX = 0
}
Config.ZombiesVehicleEngineMaxRPMRanges = {
    default = 120, -- if vehicle is not found in the table then it will use the default value, it will be added to engine on
}
Config.ZombiesVehicleHornsRanges = {
    default = 280, -- if vehicle is not found in the table then it will use the default value
}
Config.ZombiesVehicleSirensRanges = {
    default = 280, -- if vehicle is not found in the table then it will use the default value
}

Config.SafeZones = { -- zombies wont spawn inside safe zones
    { x = 4482.2158, y = -4486.8242, z = 4.2063, radius = 600 }
}

Config.ZombiesVehicleCanHitPedsInSeats = {
    [0x2F03547B] = { doorSeatsBroken = { [-1] = 0, [0] = 2 }, seats = { 1, 2 } } -- buzzard
}

Config.ZombiePedModels = { -- Ped models that will be used for the zombies
    "u_m_y_zombie_01",     -- you can stream your own models and add them to this table or add normal peds to the table
    "a_m_m_hillbilly_01",
    "a_m_m_hillbilly_02",
    "a_m_m_rurmeth_01",
    "a_m_m_salton_01",
    "a_m_m_salton_02",
    "a_m_o_salton_01",
    "a_m_y_salton_01",
}

Config.ZombieDeadModels = { -- Ped models that will be used for the dead zombies
    "v_ilev_body_parts",
}

Config.AnimalList = {
    0xCE5FF074, --a_c_boar
    0x8B297EF4, --a_c_boar_02
    0x573201B8, --a_c_cat_01
    0xAAB71F62, --a_c_chickenhawk
    0xA8683715, --a_c_chimp
    0x7E0C64AA, --a_c_chimp_02
    0x14EC17EA, --a_c_chop
    0x3DF40FC1, --a_c_chop_02
    0x56E29962, --a_c_cormorant
    0xFCFA9E1E, --a_c_cow
    0x644AC75E, --a_c_coyote
    0x2BC8D6C7, --a_c_coyote_02
    0x18012A9F, --a_c_crow
    0xD86B5A95, --a_c_deer
    0xAA4B67D0, --a_c_deer_02
    0x8BBAB455, --a_c_dolphin
    0x2FD800B7, --a_c_fish
    0x6AF51FAF, --a_c_hen
    0x471BE4B2, --a_c_humpback
    0x4E8F95A2, --a_c_husky
    0x8D8AC8B9, --a_c_killerwhale
    0x1250D7BA, --a_c_mtlion
    0x8D2B8F51, --a_c_mtlion_02
    0xE71D5E68, --a_c_panther
    0xB11BAB56, --a_c_pig
    0x6A20728,  --a_c_pigeon
    0x431D501C, --a_c_poodle
    0x6D362854, --a_c_pug
    0x3FF2BA91, --a_c_pug_02
    0xDFB55C81, --a_c_rabbit_01
    0x5C9D564B, --a_c_rabbit_02
    0xC3B52966, --a_c_rat
    0x349F33E1, --a_c_retriever
    0xC2D06F53, --a_c_rhesus
    0x9563221D, --a_c_rottweiler
    0xD3939DFD, --a_c_seagull
    0x3C831724, --a_c_sharkhammer
    0x6C3F072,  --a_c_sharktiger
    0x431FC24C, --a_c_shepherd
    0xA148614D, --a_c_stingray
    0xAD7844BB, --a_c_westy
}
