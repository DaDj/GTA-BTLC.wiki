# Intro
This document describes the format of the custom weapon loader, which will allow to load more custom weapons.

#Description
The Main difference are the weapontype MEELE and GUN.

##GUN
* Name  		[custom name]
* FireType 	 //General Fire Type of weapon
         **[INSTANT_HIT, MEELE, PROJECTILE, AREA_EFFECT, CAMERA, USE]
* SubFireType //SPECIFIC WEAPONBEHAVIOUR
           [INSTANT_HIT, SHOTGUN, SNIPER, RLANUCHER, RLAUNCHER_HS, FLAMETHROWER, DETONATOR, CAMERA, NONE, GRENADE,  
            MOLOTOV, TEARGAS]
* Slot		[1-12]			//SLOT Which the weapon will occupy
* ModelA 		[IDE ID] 		//ID of the modelfile
* ModelB		[IDE ID] 		//ID of the second modelfile(only used by C4)
* Crosshair	[3rd_Person, 1st_Sniper, 1st_RPG, 1st_RPG_HEATSEEK, 1st_CAMERA] //Camera AIM mode
* AimZoom		[FLAOT 0.0-100.0]		//Camera Zoom while aiming

* Gundata
		AmmoClip	[INT 0-1000] 	//max. ammo in clip
		Damage		[INT 0-200] //damge of gun
		Accuracy	[FLOAT 0.5 - 2.0] //Accuracy
		Targetrange	[FLOAT]	//Distance the auto aim	works
		Weaponrange	[FLOAT]	//Distance Weapon deals damage
		Breakouttime[INT]	//just enter 99 

* Animations
		PlayerAnim	 //Walk animations for the player
                       [PLAY_RIFLE, PLAY_NORMAL, PLAY_RPG, PLAY_FLAMETHROWER]
		WeaponAnim //weapon animgrp
                         [rifle, riflebad, python, pythonbad, silenced,colt45, colt45pro, colt_Cop, grenade, shotgunbad,
                         shotgun, sawnoff, sawnoffbad, buddy, uzibad, uzi, rocket, flame, spraycan, goggles] 
		Movespeed	[FLOAT] //speed while aiming?
		FireAnim 	[START,END,FIRE] //Frames of weapon fire anim
		CrouchFireAnim [START,END,FIRE] //frames of weaponfire anim while crouch
		
* Flags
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

* Effects
		Offset_Gunflash [X,Y,Z]		//
		Offset_Gunshell [X,Y,Z]
		
* Sound  //from weapon sound bank first is 0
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
