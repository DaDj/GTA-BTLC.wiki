# Intro
This document describes the format of the custom weapon loader, which will allow to load more custom weapons.

#Description
The Main difference are the weapontype MEELE and GUN.

##GUN
### Name  		
### FireType 	   
            //General Fire Type of weapon 
            [INSTANT_HIT, MEELE, PROJECTILE, AREA_EFFECT, CAMERA, USE]
### SubFireType 
           //SPECIFIC WEAPONBEHAVIOUR
            [INSTANT_HIT, SHOTGUN, SNIPER, RLANUCHER, RLAUNCHER_HS, FLAMETHROWER, DETONATOR, CAMERA, NONE, GRENADE,  
            MOLOTOV, TEARGAS]

### Slot				
           //SLOT Which the weapon will occupy
           [1-12]	
### ModelA 			
           //ID of the modelfile
           [IDE ID] 
### ModelB	
           //ID of the second modelfile(only used by C4)
           [IDE ID] 		
### Crosshair
           //Camera AIM mode
           [3rd_Person, 1st_Sniper, 1st_RPG, 1st_RPG_HEATSEEK, 1st_CAMERA]
### AimZoom
	   //Camera Zoom while aiming
           [FLAOT 0.0-100.0]

### Gundata
		AmmoClip	[INT 0-1000] 	//max. ammo in clip
		Damage		[INT 0-200]     //damge of gun
		Accuracy	[FLOAT 0.5 - 2.0] //Accuracy
		Targetrange	[FLOAT]	//Distance the auto aim	works
		Weaponrange	[FLOAT]	//Distance Weapon deals damage
		Breakouttime[INT]	//just enter 99 
### Animations
		PlayerAnim	 //Walk animations for the player
                       [PLAY_RIFLE, PLAY_NORMAL, PLAY_RPG, PLAY_FLAMETHROWER]
		WeaponAnim //weapon animgrp
                         [rifle, riflebad, python, pythonbad, silenced,colt45, colt45pro, colt_Cop, grenade, shotgunbad,
                         shotgun, sawnoff, sawnoffbad, buddy, uzibad, uzi, rocket, flame, spraycan, goggles] 
		Movespeed	[FLOAT] //speed while aiming?
		FireAnim 	[START,END,FIRE] //Frames of weapon fire anim
		CrouchFireAnim [START,END,FIRE] //frames of weaponfire anim while crouch
		
### Flags
		CanAim
		AimWithArm
		CanFirstperson
		OnlyfreeAim
		MoveAim
		MoveFire
		Throw
		Heavy
		ContinuousFire
		Twin_Pistol
		Reload
		CrouchFire
		Reload2Start
		Long_Reload
		Slowsdown
		RandomSpeed
		Expands

### Effects
		Offset_Gunflash [X,Y,Z]		//
		Offset_Gunshell [X,Y,Z]
		
### Sound  //from weapon sound bank first is 0
		Type
		unknown1
		Pitch
		unknown2
		EchoID
		Lowpitched_FireID
		Highpitched_FireID
		Far_FireID
		EmptyID
		RelaodID

## MELEE
### Name  		
### FireType 	   
            //General Fire Type of weapon (ONLY MELEE!)
            [MEELE]
### SubFireType 
           //SPECIFIC WEAPONBEHAVIOUR(ONLY NONE ATM)
            [NONE]

### Slot				
           //SLOT Which the weapon will occupy
           [1-12]	
### ModelA 			
           //ID of the modelfile
           [IDE ID] 
### ModelB	
           //ID of the second modelfile(only used by C4)
           [IDE ID] 		
### Crosshair
           //Camera AIM mode
           [3rd_Person, 1st_Sniper, 1st_RPG, 1st_RPG_HEATSEEK, 1st_CAMERA]
### AimZoom
	   //Camera Zoom while aiming
           [FLAOT 0.0-100.0]

### Gundata
		Targetrange	[FLOAT]	//Distance the auto aim	works
		Weaponrange	[FLOAT]	//Distance Weapon deals damage
		Numcombos       [INT]	//Number of subcombos
### Animations
		PlayerAnim	 //Walk animations for the player
                       [PLAY_RIFLE, PLAY_NORMAL, PLAY_RPG, PLAY_FLAMETHROWER]
                Comboname         //Animation of the Melee weapon
                        [Knife,dildo,sword]
                StealthAnim       //aniamtion for stealth kills?
		
### Flags
		CanAim
		AimWithArm
		CanFirstperson
		OnlyfreeAim
		MoveAim
		MoveFire
		Throw
		Heavy
		ContinuousFire
		Twin_Pistol
		Reload
		CrouchFire
		Reload2Start
		Long_Reload
		Slowsdown
		RandomSpeed
		Expands

### Effects
		TYPE		//Effect to display(moltov for example) NOT supported yet.
		Offset [X,Y,Z]
		
### Sound  //from weapon sound bank first is 0 //just enter NONE for type atm
		Type

