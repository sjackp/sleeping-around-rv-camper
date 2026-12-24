<div align="center">

# Sleeping Around - RV Camper

This mod lets you own and live in the game's campers. Register and customize the Moocher and the Trotter, walk around inside, sleep in the bed, change clothes and pick your loadout.

[**Download**](https://github.com/sjackp/sleeping-around-rv-camper/releases/latest) · [Install](#install) · [Changelog](CHANGELOG.md) · [Report a problem](#report-a-problem) · [Discord](https://discord.gg/uFNfZY4MCX) · [Fluxer](https://fluxer.gg/YsZkVK3l)

</div>

<!-- photos -->
![The Trotter, the Voyager and the Moocher at sunset](images/cover.jpg)
<!-- /photos -->

It works in three campers:

| Camper | Register and customize | Walk around inside | Bed | Wardrobe | Loadout |
| --- | --- | --- | --- | --- | --- |
| Moocher | Yes | Yes | Yes | Yes | Yes |
| Trotter | Yes | Yes | Yes | Yes | Yes |
| Voyager (trailer) | No | Yes | Yes | Yes | No |

## What this mod does
- **Lets you register and customize the Moocher and the Trotter.** Normally Pay 'n' Spray turns campers away. Now you can drive in, register one as your own vehicle and customize it, with the game's own menus.
- **Lets you walk around inside.** Normally the game takes you straight to the driver's seat. Now you stop inside the side door and can move freely.
- **Makes the bed work.** It uses the game's own sleep scene. You lie down, pick a wake-up time, the clock moves forward and your character wakes up rested, with a stamina buff.
- **Shows the camper from outside while you sleep,** from different angles.
- **Lets Jason and Lucia share the bed.** If you're together, your partner gets in too. This works in the Moocher and the Trotter.
- **Lets you use your phone in bed.** Lie down and choose **Phone**.
- **Adds the game's own wardrobe,** with the same menu and clothes as at a safehouse.
- **Adds a loadout spot** in the Moocher and the Trotter. It opens the game's own vehicle loadout.
- **Shuts the side door behind you** once you've walked away.

<!-- photos -->
![Registering a Moocher at Pay 'n' Spray](images/register.jpg)

| Moocher | Trotter |
| --- | --- |
| ![Jason on his phone and Lucia asleep in the Moocher](images/moocher-inside.jpg) | ![Using the phone in bed in the Trotter](images/trotter-inside.jpg) |
<!-- /photos -->

## Coming next

I'm working on stash bags, so you can store them in your camper. They aren't in this version yet.

## What you need

GTA VI Xbox 1.0.2.1 (build `1794606036`) on Windows, and a launcher that loads native `.dll` mods.

You don't need ViceHook or VISE.

## Install

1. Open your mods folder:
   - **Vodka:** turn on **Native mods**, then click **Open folder** next to **Mods folder**.
   - **larp-more-better and LarpCity:** open the `mods` folder next to the `bin` folder.
2. Close the game if it's running.
3. Unzip the download and copy `rvcamp.dll` into that folder.
4. Start the game and load your save.

## How to use it

To get in or use anything inside, the camper has to be standing still.

- **Register and customize it.** Drive a Moocher or a Trotter into a Pay 'n' Spray and choose **Register**. You can customize it too. If the game doesn't offer Register for normal cars yet, play further in the story first.
- **Get in.** Use the side door on the right. At the Voyager, walk up to the door and use the prompt.
- **Sleep.** Walk to the bed and use the prompt. Choose **Sleep** and a time, **Phone** or **Get Up**. In the Trotter, Jason's prompt is on the left side of the bed and Lucia's is on the right.
- **Change clothes.** Walk to the wardrobe and use the prompt.
- **Pick your loadout.** Walk to the loadout spot and use the prompt.
- **Get out.** Walk to the side door. It opens for you.
- **Drive.** In the Moocher, use the driver's door. In the Trotter, get in by the side door, then press the same button again to take the wheel.

### Where everything is

Left and right are as you face the front of the camper.

| Camper | Bed | Wardrobe | Loadout |
| --- | --- | --- | --- |
| Moocher | At the back | On the left, across from the side door | On the right, just behind the front seats |
| Trotter | At the back | At the foot of the bed | On the right, just behind the front seats |
| Voyager | At the back | Between the door and the bed | None |

<!-- photos -->
| Sleep | Wardrobe | Loadout |
| --- | --- | --- |
| ![Jason and Lucia in bed in the Trotter](images/bed.jpg) | ![The wardrobe prompt in the Trotter](images/wardrobe.jpg) | ![The loadout prompt in the Trotter](images/loadout.jpg) |
<!-- /photos -->

## Settings

The first launch creates `rvcamp.ini` in your mods folder. Open it in Notepad. Changes apply a couple of seconds after you save the file.

| Setting | Default | What it does |
| --- | --- | --- |
| `trotter_scene` | `1` | The view of the bed in the Trotter. `1` is from the corner, `2` is from the middle and higher up |

## Known issues

- When your character wakes up and gets out of bed, they pop outside the camper for a second. The mod then puts them back inside.
- The campers are a tight fit for the Pay 'n' Spray. They do fit, but they're big and may scrape the sides. I can't fix that.
- Registering a camper removes the loose props inside it.
- When you play Lucia, Jason may not get into bed with her.
- The wardrobe shows your character outdoors instead of inside.
- You may see some clipping around the beds.
- You can't store stash bags in the campers yet. I'm working on it.

## If something is wrong

- **Pay 'n' Spray turns the camper away.** Check that it's a Moocher or a Trotter, and that `rvcamp.log` in your mods folder says `register: on`.
- **There are no prompts inside.** Look for `rvcamp.log` in your mods folder. No log means the launcher didn't load the mod, so check that **Native mods** is on.
- **You go straight to the driver's seat.** Check that the camper is standing still and that you used the side door.

## Remove it

Leave the camper, close the game and delete `rvcamp.dll`, `rvcamp.ini` and `rvcamp.log` from your mods folder.

## Tested on

<!-- tested -->I tested it on Vodka 0.9.0, larp-more-better 0.8.1 and LarpCity v1.4-rc.2.<!-- /tested --> Other launchers haven't been tested. If you try one, tell us how it goes.

## Report a problem

Post in **#feedback** on [Discord](https://discord.gg/uFNfZY4MCX) or [Fluxer](https://fluxer.gg/YsZkVK3l). Say which camper you were in, who you were playing and what happened, and attach `rvcamp.log` from your mods folder.

## Source code

The source isn't public. If you're a modder and want to use something from this mod, ask me on [Discord](https://discord.gg/uFNfZY4MCX). I'm usually happy to help if you credit and link the mod.

## Credits

Includes adapted [ViceHook](https://github.com/0x000NULL/vicehook) code by Ethan Aldrich, [MinHook](https://github.com/TsudaKageyu/minhook) by Tsuda Kageyu, and native declarations based on the GTA VI NativeDB. Their licenses are in the `licenses` folder. This is an independent mod with no affiliation with the makers of GTA VI.
