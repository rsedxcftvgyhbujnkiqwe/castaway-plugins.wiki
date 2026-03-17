Written by: VerdiusArcana  
Editing and proofreading by: protons oppai  
Feedback: Eric Zhang, random  

`Note: Needs a section on how to change stuff once the reader has found signatures, and then how to implement that into the gamedata and reverts.sp`

> ## Contents
> * [How to Find Function signatures (Windows) using Ghidra](<https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#how-to-find-function-signatures-windows-using-ghidra>)
>   * [Setting up](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#setting-up)
>   * [A quick look at CodeBrowser](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#a-quick-look-at-codebrowser)
>   * [How to find a function](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#how-to-find-a-function)
>   * [What to do when you find a function](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#what-to-do-when-you-find-a-function)
> * [Functions involved in MemoryPatch Weapon Reverts for Castaway.tf .](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#functions-involved-in-memorypatch-weapon-reverts-for-castawaytf-)
>   * [CTFMinigun::GetProjectileDamage](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#ctfminigungetprojectiledamage)
>   * [CTFMinigun::GetWeaponSpread](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#ctfminigungetweaponspread)
>   * [CTFPlayer::ApplyPunchImpulseX](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#ctfplayerapplypunchimpulsex)
>   * [CTFProjectile_BallOfFire::Burn](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#ctfprojectile_balloffireburn)
>   * [CTFWeaponBaseMelee::OnSwingHit](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#ctfweaponbasemeleeonswinghit)
>   * [CTFGameRules::PlayerMayCapturePoint](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#ctfgamerulesplayermaycapturepoint)
>   * [CObjectSentrygun::OnWrenchHit](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#cobjectsentrygunonwrenchhit)
>   * [CTFLunchBox::ApplyBiteEffects](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#ctflunchboxapplybiteeffects)
>   * [CTFProjectile_Arrow::BuildingHealingArrow](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#ctfprojectile_arrowbuildinghealingarrow)
>   * [CBaseMultiplayerPlayer::AwardAchievement](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#cbasemultiplayerplayerawardachievement)
> * [Preparing to make it easier to decode the mess in Decompile Window](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#preparing-to-make-it-easier-to-decode-the-mess-in-decompile-window)
>   * [Functions that are good to have to make it easier to read the Decompile Window](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#functions-that-are-good-to-have-to-make-it-easier-to-read-the-decompile-window)
>   * [Vars that are good to have to make it easier to read the Decompile Window](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#vars-that-are-good-to-have-to-make-it-easier-to-read-the-decompile-window)
> * [makesig.py - the wonder tool that builds signatures for you.](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#makesigpy---the-wonder-tool-that-builds-signatures-for-you)
>   * [Speeding up makesig.py usage (optional)](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#speeding-up-makesigpy-usage-optional)
>   * [Using makesig.py](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#using-makesigpy)
> * [How to update signatures and offsets (UNDER CONSTRUCTION)](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#how-to-update-signatures-and-offsets)
> * [See also](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Guide:-Updating-and-working-with-MemoryPatch-WeaponReverts-(UNDER-CONSTRUCTION!)#See-also)


# How to Find Function signatures (Windows) using Ghidra

This guide assumes you have looked up a basic guide on how to install
Ghidra and have basic computer and programming knowledge.

## Setting up
1.
First: Copy the server_srv.so (Linux) and server.dll (Windows) from their respective folders (Dedicated server install folders typically found in `/tf/bin/`) to a new folder.  
* Name the folder something like `tf2_serverbinaries_DATEOFTF2UPDATE`  
  * For example: `tf2_serverbinaries_13May2025`  
* After running Ghidra, click on `File>New Project...`
* Make sure "Non-Shared Project" is selected.  
* For Project directory, choose the directory you placed the .so and .dll files in, which in our example is `tf2_serverbinaries_13May2025`  
* For project name, it would be appropriate to name if something like TF2-Server-Date, which for our example could be `TF2-Server-13May2025`

2.
Press `Finish`.  
* Now it should say `Active Project: TF2-Server-Date`
* Now click `File>Import File`.
* Import the `server_srv.so` file first (Just press `OK`).
![importing-file-ghidra](https://github.com/user-attachments/assets/0d6e0e1f-3820-4890-9134-520a617fe0ee)
* After it's done, you will see a result Window
![import-result-ghidra](https://github.com/user-attachments/assets/e6db0068-64ca-4836-8592-0ff90f5efb0c)
* Just press `OK`, then repeat these steps but now import the `server.dll` file.

3.
After you are done with Step 2, double-click on the `server_srv.so` file in your project folder.
* `CodeBrowser` immediately ask you if you want to analyze the file. Just press `Yes`.
![analyze-file-dialog-1-ghidra](https://github.com/user-attachments/assets/0a34e64d-b5d8-4030-ac90-fa6c8d33f2e7)
* Then it will show this dialog, just press `Analyze`
![analyze-file-dialog-2-ghidra](https://github.com/user-attachments/assets/576f5d01-cf2e-4810-9f47-cb2c68c888bb)
* Now Ghidra will start analyzing and de-compiling the file. A process bar will appear
  at the bottom right of the `CodeBrowser`. This process takes 10-45 minutes
  depending on your computer.
* When you see no more things happening with the process bar on the bottom right,
  press the tiny save button in the top left of the `CodeBrowser` Toolbar.
* Close down `CodeBrowser`, and go to the `Ghidra` Window. 
* double-click the `server.dll` file and analyze that too. But don't close
  `Codebrowser` after you are done analyzing `server.dll`.

4. 
Now you can go to `File>Open...` and open server_srv.so, this will
make it so you have both binaries open in the same `CodeBrowser`.

## A quick look at CodeBrowser

![codebrowser-overview](https://github.com/user-attachments/assets/c18c9034-5bcf-4c34-8fdc-c00e7c89a2c8)

1. Save changes. Use whenever you update a FUN_ name, rename a global var etc to save it.
2. Used to filter for functions.
3. `Listing` Window. Shows Addresses, bytes, bytes translated into instructions, XREF's etc. 
4. `Console - Scripting`, output from scripts.
5. `Decompile` Window. Shows decompiled c++ code.
6. `Defined Strings` Window. Used to search the binary for strings.

---
> **Before we begin:** `FUN_********` are functions Ghidra couldn’t name due to  
 missing debug symbols in the binary. The address suffix is unreliable, 
 so only `FUN_` is mentioned in instructions.
---

Note: 

## How to find a function

* Click on `Defined Strings` tab.
* Start typing in a string into `Filter:`
* Click on the string once. Then look in the `Listing`.

![string-search-ghidra](https://github.com/user-attachments/assets/bd2a05d9-e53f-43e2-807a-de38752d786e)

The `XREF[n]:` to the right shows the **Cross-References** to that string.
In other words: The function(s) (or generic instructions) that access that string.

What a function can look like in the `Listing`:  
![function in ghidra](https://github.com/user-attachments/assets/28adb321-b8a6-430f-ac86-73c28c6a58d2)

The `XREF[n]:` to the right shows where this function is called.
A function can be called in many functions so there can be several XREF.

## What to do when you find a function

1. When you find and have verified a function, name it:
* Rightclick the `FUN_` at the top of the `Decompile` and click "Edit Function Signature".
* Look at the field `Function Name`.
* Type in the name you want for it. Change nothing else, click `OK`.

2. (OPTIONAL) You can also choose to copy over the so-called `Plate Comment` from the Linux binary  
(`server_srv.so`) which helps with seeing what parameters the function actually has.  
This becomes usefull when comparing to original source code:  

* Switch to the `server_srv.so` tab, Filter for the function you discovered and click it so `Listing` and `Decompile` shows it.
* The `Plate Comment` is shown with pink text at the top of the `Decompile`, and sorrounded with `*` chars in the `Listing`
* Copy it, go to the server.dll binary.
* Rightclick the `FUN_` in the `Decompile` and pick `Comments>Set Plate Comment`.
* With `Plate Comment` tab selected. Paste in the text, change nothing else, click `OK`.

# Functions involved in MemoryPatch Weapon Reverts for Castaway.tf .

## CTFMinigun::GetProjectileDamage

### Signatures (last updated 13th May 2025)
```
"windows" "\x55\x8B\xEC\x51\x56\x8B\xF1\xE8\x2A\x2A\x2A\x2A\xF3\x0F\x10\x8E\x2A\x2A\x2A\x2A\x0F\x57\xD2\x0F\x2F\xCA\xA1\x2A\x2A\x2A\x2A\xD9\x55\x2A\x72\x2A\xF3\x0F\x10\x40\x2A\xF3\x0F\x5C\xC1\xEB\x2A\x0F\x28\xC2\xF3\x0F\x10\x9E\x2A\x2A\x2A\x2A\x0F\x2F\xDA\x5E\xF3\x0F\x5C\x05\x2A\x2A\x2A\x2A\x72\x2A\xF3\x0F\x10\x48\x2A\xF3\x0F\x5C\xCB\xEB\x2A\x0F\x28\xCA\x0F\x2F\xC1\x77\x2A\x0F\x28\xC1\xF3\x0F\x10\x1D\x2A\x2A\x2A\x2A\x0F\x2F\xD8\x76\x2A\xF3\x0F\x5C\x05" 
"linux"   "@_ZN10CTFMinigun19GetProjectileDamageEv"
```

### Finding It Without a Signature

1. You need to find `CTFWeaponBase::GetProjectileDamage`:  
Search for the string:
```
mult_dmg_disguised
```

2. Then to start looking for `CTFMinigun::GetProjectileDamage`:   
Search for the string:
```
ring_of_fire_while_aiming
```

3. Ignore the `FUN_` and double-click the other XREF instead.

4. Look for this in the `Listing`:
```
        1061c675 68 1c 5f    PUSH    s_ring_of_fire_while_aiming_108d5f1c = "ring_of_fire_while_aiming"
                 8d 10
        1061c67a 6a 00       PUSH    0x0
        1061c67c e8 6f 05    CALL    CALL_ATTRIB_HOOK_INT    int CALL_ATTRIB_HOOK_INT(int par
                 bc ff
        1061c681 83 c4 14    ADD     ESP,0x14
```

5. Now look for the following below the `ADD     ESP,0x14`:
* You should see a `FLDZ` instruction.
* You should see a `RET` as next instruction.
* After a small gap of undefined bytes (`??`), you should see the start of a function.
 * This is `CTFMinigun::GetProjectileDamage`.

9. Verifying:
* In the function you believe is `CTFMinigun::GetProjectileDamage`, you should see an early
  call to `CTFWeaponBase::GetProjectileDamage`.
* Look in the `Decompile` to your right and compare it to this:
  ```cpp
  fVar3 = fVar2 - 0.75;  
  if (fVar2 - 0.75 <= fVar4) {  
    fVar3 = fVar4;  
  }  
  if (fVar3 < 1.0) {  
    fVar2 = (fVar3 - 0.2) * 1.25;  
    if (fVar2 <= 0.0) {  
      fVar2 = 0.0;  
    }
    if (1.0 <= fVar2) {  
      fVar2 = 1.0;  
    }
    fVar1 = (float10)((fVar2 + 1.0) * 0.5 * (float)fVar1);  
  }
  ```
## CTFMinigun::GetWeaponSpread

### Signature (last updated 13th May 2025)
```
"windows" "\x55\x8B\xEC\x51\x56\x8B\xF1\xE8\x2A\x2A\x2A\x2A\xF3\x0F\x10\x8E\x2A\x2A\x2A\x2A\x0F\x57\xD2\x0F\x2F\xCA\xA1\x2A\x2A\x2A\x2A\xD9\x55\x2A\x72\x2A\xF3\x0F\x10\x40\x2A\xF3\x0F\x5C\xC1\xEB\x2A\x0F\x28\xC2\xF3\x0F\x10\x9E\x2A\x2A\x2A\x2A\x0F\x2F\xDA\x5E\xF3\x0F\x5C\x05\x2A\x2A\x2A\x2A\x72\x2A\xF3\x0F\x10\x48\x2A\xF3\x0F\x5C\xCB\xEB\x2A\x0F\x28\xCA\x0F\x2F\xC1\x77\x2A\x0F\x28\xC1\xF3\x0F\x10\x1D\x2A\x2A\x2A\x2A\x0F\x2F\xD8\x76\x2A\x0F\x57\xC9"
"linux"   "@_ZN10CTFMinigun15GetWeaponSpreadEv"
```

### Finding It Without a Signature

1. You need to find `CTFWeaponBase::GetWeaponSpread` first:  
Search for the string:
```
mult_spread_scales_consecutive
```

2. Just look at the next function after `CTFMinigun::GetProjectileDamage` in the `Listing`

3. Verifying:
* In the function you believe is `CTFMinigun::GetWeaponSpread`, you should see an early
  call to `CTFWeaponBase::GetWeaponSpread`.
* Look in the `Decompile` to your right and compare it to this:
~~~cpp
  fVar4 = fVar2 - 0.75;  
  if (fVar2 - 0.75 <= fVar3) {  
    fVar4 = fVar3;  
  }  
  if (fVar4 < 1.0) {  
    if (fVar4 <= 0.0) {  
      fVar4 = 0.0;  
    }  
    if (1.0 <= fVar4) {  
      fVar4 = 1.0;  
    }  
    fVar1 = (float10)((1.5 - fVar4 * 0.5) * (float)fVar1);  
  }
~~~

## CTFPlayer::ApplyPunchImpulseX

### Signature (last updated 13th May 2025)
```
"windows" "\x55\x8B\xEC\x83\xEC\x08\x53\x56\x8B\xF1\xB3\x01"
"linux"   "@_ZN9CTFPlayer18ApplyPunchImpulseXEf"
```
### Finding It Without a Signature
Search for the string:
```
aiming_no_flinch
```

## CTFProjectile_BallOfFire::Burn

### Signature (last updated 13th May 2025)
```
"windows" "\x53\x8B\xDC\x83\xEC\x08\x83\xE4\xF0\x83\xC4\x04\x55\x8B\x6B\x2A\x89\x6C\x24\x2A\x8B\xEC\x81\xEC\x48\x02\x00\x00\x56\x57\x8B\xF9\x8B\x8F"
"linux"   "@_ZN24CTFProjectile_BallOfFire4BurnEP11CBaseEntity"
```

### Finding It Without a Signature

1. Search for the string:
```
Weapon_DragonsFury.BonusDamage
```

2. Ignore the XREF that is not a `FUN_`.

3. Verify:
* In the function you believe is `CTFProjectile_BallOfFire::Burn`, 3 strings should appear in the function:
  * `Weapon_DragonsFury.BonusDamage`
  * `Weapon_DragonsFury.BonusDamagePain`
  * `Weapon_DragonsFury.BonusDamageHit`

* Look in the `Decompile` to your right and compare it to this:
```cpp
       local_d4 = "Weapon_DragonsFury.BonusDamage";  
    if (param_1[6] == 0) {  
      iVar6 = 0;  
    }  
    else {  
      iVar6 = (int)*(short *)(param_1[6] + 6);  
    }  
    FUN_1032bab0(local_60,iVar6,&local_d8);  
    FUN_1012eab0(local_a8);  
    if (piVar4 != (int *)0x0) {  
      FUN_10211f60(&local_d8);  
      local_b8 = 0;  
      local_b4 = 0.0;  
      local_d4 = "Weapon_DragonsFury.BonusDamagePain";  
      FUN_104496a0(local_114,(int)piVar4);  
      if (piVar4[6] == 0) {  
        iVar6 = 0;  
      }  
```

## CTFWeaponBaseMelee::OnSwingHit

### Signature (last updated 13th May 2025)
```
"windows" "\x55\x8B\xEC\x81\xEC\x50\x01\x00\x00\x53\x56\x57"  
"linux"   "@_ZN18CTFWeaponBaseMelee10OnSwingHitER10CGameTrace"
```

### Finding It Without a Signature

1. Search for the string:
   ```
   speed_buff_ally
   ```

2. Verify:
* Look in the `Decompile` to your right and compare it to this:
```cpp
      iVar5 = FUN_10478000(0,"speed_buff_ally",(int)this,0,'\x01');  
   if  ((0 < iVar5) && (*(int *)(param_1 + 0x4c) != 0)) {  
     FUN_1047a0c0(this_00 + 0x6b8,4.48416e-44,2.0,(int *)0x0);  
     FUN_1047a0c0(piVar4 + 0x6b8,4.48416e-44,3.6,(int *)0x0);  
     FUN_10487ba0((int)this,(int)piVar4,this_00,0x42,1);  
   }
```  
* See how the first `FUN_` call inside the if statement has `2.0` as a parameter.
* See how the second has `3.6` in the parameter?
  * Both of these are `CTFPlayerShared::AddCond`

4. After you have renamed the `FUN_` to `CTFWeaponBaseMelee::OnSwingHit`,
   you might as well grab `CTFPlayerShared::AddCond` at the same time:
* Go back to the if statement.
* Double-click one of them `FUN_`'s.

## CTFGameRules::PlayerMayCapturePoint

### Signature (last updated 13th May 2025)
```
"windows" "\x55\x8B\xEC\x53\x56\x57\x8B\x7D\x2A\x8B\xD9\x85\xFF\x74\x2A\x8B\x07\x8B\xCF\x8B\x80"  
"linux" "@_ZN12CTFGameRules21PlayerMayCapturePointEP11CBasePlayeriPci"
```
### Finding It Without a Signature
Search for the string:
```
#Cant_cap_disguised
```

## CObjectSentrygun::OnWrenchHit

### Signature (last updated 13th May 2025)
```
"windows" "\x55\x8B\xEC\x83\xEC\x08\x53\x56\x8B\xF1\x57\x80\xBE\x2A\x2A\x2A\x2A\x00\x74"  
"linux"   "@_ZN16CObjectSentrygun11OnWrenchHitEP9CTFPlayerP9CTFWrench6Vector"
```

### Finding It Without a Signature

1. First, we need to find `CTFWrench::GetRepairAmount`:
   Search for the string:
   ```
   mult_repair_value
   ```

3. You will see two `FUN_` in `XREF[n]:`, both of them are `CTFWrench::GetRepairAmount`

4. Now while still in the function `CTFWrench::GetRepairAmount`, look at the `Listing`.
* Double-Click on one of the `FUN_`'s in the `XREF[n]:`, if you arrive at a
  fairly short function, it's the wrong one. Go back and try the other one.

5. Verifying
* Now in the `Decompile`, click once anywhere inside of it. then press `CTRL+F`
  to open the `Decompiler find text` dialog.
* For `Find:` type
   ```
0.33
   ```
* Ensure that `String` is selected as format.
* Keep pressing `Next` until the dialog says `Reached the bottom, continued from top`
* What you want to check: If `0.33` appears 3 times in the decompiled code,
  and that it's attached to code similar to this:
   ```cpp
       if (*(int *)((int)this + 0xb34) == 1) {
      fVar8 = (float10)((float)fVar8 * 0.33);
    }
   ```

## CTFLunchBox::ApplyBiteEffects

### Signature (last updated 13th May 2025)
```
"windows" "\x55\x8B\xEC\x51\x53\x8B\xD9\x56\x57\x6A\x01"  
"linux" "@_ZN11CTFLunchBox16ApplyBiteEffectsEP9CTFPlayer"
```
### Finding It Without a Signature
Search for the string:
```
lunchbox_healing_scale
```


## CTFProjectile_Arrow::BuildingHealingArrow

### Signature (last updated 13th May 2025)
```
"windows" "\x55\x8B\xEC\x83\xEC\x24\x53\x56\x57\x8B\x7D\x2A\x8B\xD9\x57"  
"linux"   "@_ZN19CTFProjectile_Arrow20BuildingHealingArrowEP11CBaseEntity"
```
### Finding It Without a Signature
Search for the string:
```
arrow_heals_buildings
```


## CBaseMultiplayerPlayer::AwardAchievement

### Signature (last updated 13th May 2025)
```
"windows" "\x55\x8B\xEC\x83\xEC\x20\x56\x8B\xF1\x8D\x4D\x2A\xE8\x2A\x2A\x2A\x2A\x56\x8D\x4D\x2A\xC7\x45\x2A\x2A\x2A\x2A\x2A\xE8\x2A\x2A\x2A\x2A\x8D\x45\x2A\x68\x2A\x2A\x2A\x2A\x50\xE8\x2A\x2A\x2A\x2A\xFF\x75"  
"linux"   "@_ZN22CBaseMultiplayerPlayer16AwardAchievementEii"
```

### Finding It Without a Signature

1. It's a good idea to first find two additional functions to make  
   it easier to identify the `CBaseMultiplayerPlayer::AwardAchievement` function.  


2. `WRITE_SHORT`:
Search for the string:
```
WRITE_SHORT called with no active message\n
```

3. `UserMessageBegin`:
Search for the string:
```
UserMessageBegin:  Unregistered message
```

4. Now with those two functions discovered
* search for the string:
  ```
  AchievementEvent
  ```
* Now you will see two `FUN_`'s, double-click on one of them.  
  look in the `Decompile`.
* If you see a bunch of `FUN_`'s like this:
```
   FUN_1043f740(DAT_10a92324,"Geiger",1);  
   FUN_1043f740(DAT_10a92324,"Train",1);  
   FUN_1043f740(DAT_10a92324,"HudText",0xffffffff);  
   FUN_1043f740(DAT_10a92324,"SayText",0xffffffff);  
   FUN_1043f740(DAT_10a92324,"SayText2",0xffffffff);  
   ...
```
  You got the wrong `FUN_`,  
  go back and double-click the other one.

8. Verifying:

Now looking in the `Decompile`, you should see something like this:
```cpp
   FUN_1030c540(local_24);
   local_24[0] = &PTR_`scalar_deleting_destructor'_1078e4f0;
   FUN_1030c960(local_24,(int)this);
   UserMessageBegin(local_24,0x1079725c);
   WRITE_SHORT(param_1);
   WRITE_SHORT(param_2);
   FUN_1026fce0();
   FUN_1030c6e0(local_24);
   return;
```
# Preparing to make it easier to decode the mess in Decompile Window


## Functions that are good to have to make it easier to read the Decompile Window

### CTFPlayerShared::InCond

1. Filter for the function `CTFMinigun::GetProjectileDamage`
* In the `Decompile` Window, click somewhere inside of it. 
* Then press `CTRL+´F` to open the `Decompiler Find Text` dialog.  
* `Find:`, enter `mult_dmg_disguised`.  
* Ensure `String` is selected. Then press `Next`.

2. This should have brought you to to a place in the `Decompile` that has code like this:
```cpp
bVar2 = FUN_1051ff20(piVar3 + 0x6b8,3);  
if (!bVar2) goto LAB_106385b3;  
fVar8 = FUN_1044b7d0((float)fVar8,"mult_dmg_disguised",(int)param_1,0,'\x01');  
local_8 = (float)fVar8;  
```
* Look at the first line, look at that `FUN_` last parameter, which is 3.  
* Now go to the original SourceCode (source sdk 2013).  
* Search for `mult_dmg_disguised` in the file `src/game/shared/tf/tf_weaponbase_gun.cpp`.
* You ought to arrive at something like this:

` // Some weapons mod dmg when not disguised  
  bool bDisguised = pPlayer && pPlayer->m_Shared.InCond( TF_COND_DISGUISED );  
  if ( bDisguised )  
  {  
    CALL_ATTRIB_HOOK_FLOAT( flDamage, mult_dmg_disguised );   
  }`  

* check the file `src/game/shared/tf/tf_shareddefs.h`.  
  * The Value of `TF_COND_DISGUISED` is `3`.

 Authors note: (Yhea gonna need help with making the instructions more sane on this one)  

* Double-click the `FUN_` that has the last parameter as `3`.

### CALL_ATTRIB_HOOK_FLOAT

Just follow the steps for `CTFPlayerShared::InCond` as the `FUN_`  
directly after the if statement is `CALL_ATTRIB_HOOK_FLOAT`

## Vars that are good to have to make it easier to read the Decompile Window

### gameeventmanager

1. Search for the string: 
```
halloween_pumpkin_grab
```

2. In the `Decompile`, look for this:
```cpp
piVar8 = (int *)(**(code **)(*DAT_10a2b7d4 + 0x18))("halloween_pumpkin_grab");
```
That `DAT_` is the gameeventmanager.

3. Renaming it  
* Rightclick on the `DAT_` in the `Decompile` and click `Rename Global`.  
* `Enter Label:` should be `gameeventmanager`, change nothing else and just press OK.  

### engine
Located just below the `gameeventmanager` in PackTouch.  
Since you have already done the steps for it, you can just rightclick  
on the DAT_ and repeat with renaming  

The code should look something like this:  
```cpp
uVar7 = (**(code **)(*DAT_10a2b7b4 + 0x3c))();
```
but use `engine` instead as the label.

### gpGlobals

1. Filter for the function `CTFWeaponBaseGun::GetProjectileDamage`
* In the `Decompile`, click somewhere inside of it. 
* Then press `CTRL+´F` to open the `Decompiler Find Text` dialog.  
* `Find:`, enter `accuracy_scales_damage`.  
* Ensure `String` is selected. Then press `Next`.

2. In the `Decompile`, you should see this code:
```cpp
fVar8 = CALL_ATTRIB_HOOK_FLOAT(1.0,"accuracy_scales_damage",(int)param_1,0,'\x01');  
iVar6 = DAT_10a2b7e8;
```
It's the `DAT_`

3. Renaming it:
* Rightclick on the `DAT_` in the `Decompiled` and click `Rename Global`.  
* `Enter Label:` should be `gpGlobals`, change nothing else and just press OK.  

# makesig.py - the wonder tool that builds signatures for you.

makesig.py can be used for both Windows and Linux Binaries.

Original script: 
https://github.com/nosoop/ghidra_scripts
Modified version:
https://github.com/BringBackQuickPlay/ghidra_scripts

1. Setup folder (first time usage of Script Manager)

* Copy the script from one of the given repos.
* In `CodeBrowser`, click either the Green Play Button or `Window>Script Manager`
  * If Ghidra at this point asks you to create a folder, do so and jump directly to *2*
    otherwise keep reading.
* Click on the following button in `Script Manager`
![scriptmanager_toolbar](https://github.com/user-attachments/assets/4dcb7671-d26a-493f-907f-d875e569132f)
* In `Bundle Manager` Window, click the *+* sign.   
* In the `Select Bundles` dialog. Create a folder named `ghidra_scripts` (Case-Sensitive!),
  this is where your custom Ghidra Scripts will be stored.
* With the folder selected, press `OK`.
* Close down `Bundle Manager`

2. Installing the Script

* In `Script Manager`, press this button:
![scriptmanager_toolbar_createnew](https://github.com/user-attachments/assets/e13ecda9-076c-41eb-9372-e888b9e162c7)

* Jython, then click `OK`
* Select the `ghidra_scripts` folder you made. 
* Name it `makesig.py`, click `OK`.
  * If you see this dialog:
  ![dialog directory activate automatically scriptmanager](https://github.com/user-attachments/assets/50c7ea9a-4ea4-47e9-808f-28e47becccc8)
  Then just press OK.

* In the editor:
![script editor scriptmanager](https://github.com/user-attachments/assets/8e9aeb7c-94cf-46a4-a188-f7f72f0d3e94)

* Remove everything that was pre-generated. Paste in the script you got from Step *1*.
* It should look like this:
![finished makesig scriptmanager](https://github.com/user-attachments/assets/914b375b-60f6-4598-99b3-0cd4b2b7a0a9)
* Click the tiny Save Disk in the editor.

## Speeding up makesig.py usage (optional)

1. you can assign a hotkey to `makesig.py` script.
![hotkeying makesig - scriptmanager](https://github.com/user-attachments/assets/fc63b3e2-6cc3-4664-8ec1-68b13acf6db1)

* If you have issues finding the makesig.py script, just type `makesig` 
  into the `Filter:` field at the bottom of `Script Manager`.
* Right-click `makesig.py` script and select `Assign Key Binding`.
* Press your Hotkey (or Hotkey-Combo), then click OK.
  * (I use CTRL+NUMPAD0 if you are wondering).

## Using makesig.py

We will use `CTFWeaponBaseGun::GetProjectileDamage` for this exercise.  

1.
* Begin by opening the function in the `CodeBrowser`.
* Look in `Listing`.
* Click once on either function address or function name in `Decompile`. 
![click here or here for makesig - signature_generation](https://github.com/user-attachments/assets/a95c64b8-8cc2-4889-8fae-1ebe68482dd5)

* Press Hotkey Combo (if you made one) or open `Script Manager`
  and double-click `makesig.py`.  
* A dragon logo will appear chewing bits, after a couple of seconds you should see this:
![running makesig - generating signature](https://github.com/user-attachments/assets/d8c8d943-970d-4ef1-89a5-b5fd32aad619)

* With `start of function` selected, click `OK`.


2. Example output
* Using modified makesig.py:  
```
Signature for CTFWeaponBaseGun::GetProjectileDamage  
Shortest Unique:  
Ghidra:   55 8B EC 83 EC 1C 53 56 8B D9 57 89 5D  
Gamedata: \x55\x8B\xEC\x83\xEC\x1C\x53\x56\x8B\xD9\x57\x89\x5D  
Optional 24-Byte Signature:  
Ghidra:   55 8B EC 83 EC 1C 53 56 8B D9 57 89 5D ? E8 ? ? ? ? 8B F8 85 FF 74  
Gamedata: \x55\x8B\xEC\x83\xEC\x1C\x53\x56\x8B\xD9\x57\x89\x5D\x2A\xE8\x2A\x2A\x2A\x2A\x8B\xF8\x85\xFF\x74  
Optional 32-Byte Signature:  
Ghidra:   55 8B EC 83 EC 1C 53 56 8B D9 57 89 5D ? E8 ? ? ? ? 8B F8 85 FF 74 ? 8B 17 8B CF 8B 92 ?  
Gamedata: \x55\x8B\xEC\x83\xEC\x1C\x53\x56\x8B\xD9\x57\x89\x5D\x2A\xE8\x2A\x2A\x2A\x2A\x8B\xF8\x85\xFF\x74\x2A\x8B\x17\x8B\xCF\x8B\x92\x2A
```  
* Using original makesig.py:
```
Signature for CTFWeaponBaseGun::GetProjectileDamage  
55 8B EC 83 EC 1C 53 56 8B D9 57 89 5D  
\x55\x8B\xEC\x83\xEC\x1C\x53\x56\x8B\xD9\x57\x89\x5D
```

# How to update signatures and offsets (UNDER CONSTRUCTION AND WILL CHANGE OFTEN)

You have learned how to find functions, you have learned to find their signatures.
But now it's time to actually start using this knowledge!

## How to update the gamedata files.

We will need to consider two files in `tf/addons/sourcemod/gamedata/`:

* reverts.txt - This is the primary gamedata file for the Castaway.tf Weapon Reverts Plugin
  it should NOT be added to for the purposes of memorypatching, you may only add to/update the signatures in there
  for the purposes of Dhooks etc, which is outside of the scope of this guide. But of course if you notice that shit breaks,
  you should try to find the new signatures and update it.
* memorypatch_reverts.txt - This is the primary gamedata file for all memorypatches in the Castaway.tf Weapon Reverts plugin.
  This is where you want to add to or update signatures when working with memorypatching. 
  This is also where you update offsets for the patches.

### Updating the signatures

In order to have something to work with, we will work with a fictional scenario:

Valve has added a boolean parameter to the OnSwingHit function.
This will absolutely cause a neccesity for a signature update (sometimes simply changing code early enough inside of a function or a different compiler flag is enough).
Signatures have likely changed.
This has also changed the offsets for a couple of things related to the memorypatch reverts.

Now normally, sourcemod should throw a absolute fit and refuse to load reverts.sp and
you should get a message from the offending patch thanks to `ValidateAndNullCheck` (which uses sourcescramble's `validate` function combined with a nullcheck).
But very very rarely things might slip trough and neither sourcemod or sourcescramble will complain, but you will get
strange bugs or a crash later on. 
Some random trivia that supports this: When the author was developing the minigun nerf revert (to remove the 1 second penalty to accuracy and damage).
The game would crash as soon as any heavy started firing, due to issues with signatures and offsets.

First, we need to update the signature.
Let's go into memorypatch_reverts.txt and have a look at the `OnSwingHit` function:

```
"CTFWeaponBaseMelee::OnSwingHit"
      {
        "library" "server"
        "windows" "\x55\x8B\xEC\x81\xEC\x50\x01\x00\x00\x53\x56\x57"
        "linux"   "@_ZN18CTFWeaponBaseMelee10OnSwingHitER10CGameTrace"
      }
```

In 99.99.....∞ % of cases, you never need to update the symbol for Linux, once found, the
only three (known) times it needs to update are:

* If the name of the function is changed.
* If a parameter is added or removed from the function.
* If (however unlikely) the symbol stops working and you need to input a hexadecimal signature
  like is needed on Windows. This is extremly rare, but still possible so keep it in mind.

In our fictional scenario, a simple boolean parameter was added to the function, so you will
need to update both Linux and Windows signatures.

Start by filtering for functions (something you should have learned in the earlier section)
and try inputting "OnSwingHit".
After some time, you should now see 
`_ZN18CTFWeaponBaseMelee10OnSwingHitER10CGameTraceb`

Notice how a small `b` was added to the end, this stands for "Boolean" (remember this is a fictional scenario,
you might see something else entirely).
Update the "linux" signature accordingly, so we have this now:

```
"CTFWeaponBaseMelee::OnSwingHit"
      {
        "library" "server"
        "windows" "\x55\x8B\xEC\x81\xEC\x50\x01\x00\x00\x53\x56\x57"
        "linux"   "@_ZN18CTFWeaponBaseMelee10OnSwingHitER10CGameTraceb"
      }
```

Now, let's deal with Windows.
After you having found the OnSwingHit in Windows on the new .dll and
having used makesig.py, you got this new signature (fictional scenario by ChatGPT where the bool is used somewhere in the function):
`\x55\x8B\xEC\x81\xEC\x50\x01\x00\x00\x53\x56\x57\x0F\xB6\x45\x0C\x85\xC0\x74\x2A`

Update the "windows" signature accordingly, so we have this now:

```
"CTFWeaponBaseMelee::OnSwingHit"
      {
        "library" "server"
        "windows" "\x55\x8B\xEC\x81\xEC\x50\x01\x00\x00\x53\x56\x57\x0F\xB6\x45\x0C\x85\xC0\x74\x2A"
        "linux"   "@_ZN18CTFWeaponBaseMelee10OnSwingHitER10CGameTraceb"
      }
```

You have now updated the signatures for the `OnSwingHit` function. Good job!


### Finding and updating the offset.

Now that we have done the first of making sure Sourcescramble can find `OnSwingHit`,
we now need to update the offsets for all our patches.
We are now going to continue on our fictional scenario.

Since `OnSwingHit` has had code added to it, the offsets for everything will shift.
But most importantly, the bytes of our `verify` and `patch` fields are likely
to stay the same as long no significant changes were made.
It's important to know that a compiler can decide (depending on arch and optimization flags, i.e Linux or Windows)
on several different ways to accomplish the same task as written by the programmer in the higher level language
(Yes, even c++ is a higher level language compared to machine code).

This means something like `if (a == true) {b = 10;}` can express itself in different ways.
It will often be very consistent (which is a reason why often you only need to update the signature, and sometimes also the offset and
you can be fine with that).

A random fictional scenario of c++ code:

#### Before code change
```cpp
void MyFunction(bool doDebug, int* b)
{
    *b = 10;
}
```
#### After code change
```cpp
void MyFunction(bool doDebug, int* b)
{
    if (doDebug == true)
    {
        *b = 10;
        print("b is now 10");
    }
    else
    {
        *b = 10;
    }
}
```

The compiler could perhaps turn it into this (random unrelated hexadecimal added for padding):

#### Before code change (in machine code).
```asm
00401000  8B 44 24 04           mov     eax, [esp+4]         
00401004  8B 4C 24 08           mov     ecx, [esp+8]      
00401008  90                    nop                          
00401009  C7 01 0A 00 00 00     mov     dword ptr [ecx], 0Ah
0040100F  90                    nop
00401010  C3                    ret
00401011  8D 64 24 00           lea     esp, [esp]          
```
#### After code change (in machine code).
```asm
00401000  8B 44 24 04           mov     eax, [esp+4]         
00401004  8B 4C 24 08           mov     ecx, [esp+8]         
00401008  85 D2                 test    edx, edx             
0040100A  74 0A                 je      00401016             
0040100C  68 2A 2A 2A 2A        push    offset aBIsNow10     
00401011  E8 2A 2A 2A 2A        call    print
00401016  83 C4 04              add     esp, 4               
00401019  C7 01 0A 00 00 00     mov     dword ptr [ecx], 0Ah 
0040101F  90                    nop
00401020  C3                    ret
00401021  8D 64 24 00           lea     esp, [esp]          
```

Our goal, is to find the part where 10 is used and patch it so it uses 15 instead.

Looking at the machine code, we need to look at the context of the OPcodes to understand
what are values.

That `mov    dword ptr [ecx], 0Ah` looks interesting, it's copying a hex into 
the register ecx.
Examing the hex, we find out it represents the value 10.

Case closed, simply get the offset of 00401019, and 
change `C7 01 0A 00 00 00` to `C7 01 0F 00 00 00`.

How do you get the offset in ghidra then?

![Hover mouse over a address in Ghidra's "Listing" view to see Function Offset](https://github.com/user-attachments/assets/d7d11685-c9c9-48b5-9ecb-edf0b8c2e725)

It's that easy. 

But if you are unlucky, the compiler might also have decided to change the way it was compiled.
Like mentioned earlier, this can be due to a flag change, optimization or whatever or merely changing a tiny piece of code.

#### After code change (in machine code) and optimizer used a different method.
```
00401000  8B 44 24 04           mov     eax, [esp+4]         
00401004  8B 4C 24 08           mov     ecx, [esp+8]         
00401008  85 D2                 test    edx, edx             
0040100A  74 0A                 je      00401016             
0040100C  68 2A 2A 2A 2A        push    offset aBIsNow10     
00401011  E8 2A 2A 2A 2A        call    print
00401016  83 C4 04              add     esp, 4               
00401019  B8 0A 00 00 00        mov     eax, 0Ah             
0040101E  89 01                 mov     [ecx], eax
00401020  C3                    ret
00401021  8D 64 24 00           lea     esp, [esp]           
```

This time, the b = 10 thing is turned into something that is stored for later usage.
It's up to you to do detective work (ChatGPT and other AI is great to get started besides conventional learning of assembly,
as a sidenote, lots of this memorypatch work and guide is done with AI)
to learn to understand stuff.

Since we know that we are looking for the value 10, you can examine the
machine code again, and again notice that 0Ah shows up, but now it's a 5 byte
operation instead of a 6 byte operation.

These were very simple examples constructed by AI and does not represent the full reality.
But it should be enough to get you into the mindset.

### Now it's getting real.


Now let's observe The Disciplinary Action revert in `memorypatch_reverts.txt`:

```
        // ╔══════════════════════════════════════════════╗
        // ║                   Soldier                    ║
        // ╚══════════════════════════════════════════════╝

        // ================================================
        //  Disciplinary Action speed buff to allies 
        //  for 3 seconds instead of 2 seconds.

        "CTFWeaponBaseMelee::OnSwingHit_2fTO3fOnAllySpeedBuff"
        {
          "signature" "CTFWeaponBaseMelee::OnSwingHit"
          "linux"
          {
            "offset"    "941"
            "verify"    "\x68\x00\x00\x00\x40" // PUSH 2.0f
            "patch"     "\x68\x00\x00\x40\x40" // PUSH 3.0f
          }
          "windows"
          {
            "offset"    "1049"
            "verify"    "\xD9\x05\x2A\x2A\x2A\x2A" // FLD instruction, address wildcarded.
            "patch"     "\xD9\x05\x00\x00\x00\x00" // FLD instruction, 00 x4 to prep for setup later in reverts.sp
          }
        }
```

This is a real memorypatch that also uses something called "Address-of-natives" from
sourcescramble. This is neccesary because it's impossible to know beforehand what
the addresses of different things are, we need to get them dynamically.
This is because the Windows compile does not directly PUSH the value needed, instead
it loads the float from memory.

Please consult the reverts.sp file to see how a Address of Natives is done.

This is why when the `patch` is made in these situations, we simple patch it to be 4 `00`
because we will manually patch in the correct address of our own float variable
in Sourcemod during runtime, as it's only during runtime that addresses of functions, memory etc is "fixed".

Unless destroyed during runtime, which also happens, the compilers tend to put often used floats into one
memory address to be used several times by many functions and these are unlikely to be destroyed, unfortanly they are also often outside of the +-2gb range limits, which is where address of natives becomes usefull, you can see this happening by doing a memory search in ghidra for a float such as 2.0.

For Linux when it comes to OnSwingHit as of the 13th may 2025 update, the compiler just makes a simple push.
By taking the bytes from the `verify` in the `linux` section, we can do a memory search:

![Searching for PUSH 2.0f in OnSwingHit](https://github.com/user-attachments/assets/efef1fe3-820c-4134-a161-271849086c3b)

This gives us a single result (there might be more depending on what you are working on, so make
use of the `Decompiler` view for the context in c++ psuedo code).

Clicking it takes us to this:

```
        00e0a5fd 68 00 00        PUSH       DAT_40000000
                 00 40
```

And now simply hover the mouse over the address, and boom you got your offset.



## See also
* [Weapon Reverts Plugin Changelog](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Weapon-Reverts-Changelog)
* [Weapon Reverts List & Other Cvars](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Weapon-Revert-List)
