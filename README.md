# Skilltest Simulator

[![Play on Roblox](https://img.shields.io/badge/Play_on-Roblox-red?style=for-the-badge&logo=roblox)](https://www.roblox.com/share?code=d71dc8d17314c949be9a246565087933&type=ExperienceDetails&stamp=1796397459191)

**Skilltest Simulator** is a challenging driving game on Roblox built around precision, control and patience. Players take on a series of increasingly difficult levels behind the wheel, getting through deep snow, sticky mud, rough cave trails and changing weather, all powered by a fully custom vehicle physics engine and a deformable terrain system.

<div style="overflow-x: auto; padding: 10px 0;">
   <img src="images/SkillTestLogo.png" height="300" style="margin-right: 10px;" />
</div>
<table>
  <tr>
     <td><img src="images/SkillTestGif.gif" width="600"></td>
     <td><img src="images/Roblox 04.12.2026 23_14_01.png" width="300"></td>
     <td><img src="images/Roblox 04.12.2026 23_17_58.png" width="300"></td>
  </tr>
</table>

## Key Features & Mechanics

### Custom Vehicle Physics
Every vehicle runs on a physics system written from scratch rather than on the default Roblox constraints:
* **Realistic Handling:** Suspension and wheel contact are calculated using a combination of **Shapecast** and **Raycast**, giving accurate grip and weight on any surface.
* **Engine Sound Profiles:** Each vehicle has its own engine sound profile that reacts to RPM and load.
* **Lights:** Working headlights with a switchable high beam, which you'll need at night and in caves.
* **Immersion Details:** Wheel effects, a working horn and a dedicated driving camera.
* **Ghost Mode on Spawn:** Freshly spawned vehicles pass through others for a short time, so players don't block or push each other at the start.
* **Zone Barriers:** Invisible barriers keep vehicles out of restricted areas without getting in the way of players on foot.

### Deformable Snow
* **Compactable Snow Layer:** Wheels press down and pack the snow, leaving real tracks that affect the next driver.
* **Distant Snow:** A lightweight far-distance snow layer keeps the landscape white all the way to the horizon.
* **Snow on Vehicles & Objects:** Cars, props and structures are covered with snow to match the season.
* **Full Winter Mode:** A separate setting covers the entire map with deformable snow.
* **How it works:** Deformation is handled by several levels of **EditableMesh** grids, so detail stays high near the player while performance stays stable.
* **Winter Tools:** Built-in developer tools for scanning the map and marking up winter areas.

### Mud & Water
* **Mud with Ruts:** Wheels dig ruts into the mud, and vehicle underbodies leave drag marks when the car bottoms out.
* **Walking in Mud:** Players on foot also interact with the mud.
* **Water & Waterfalls:** Streams, water crossings and waterfalls across the map.
* Built with **EditableMesh** and custom visual effects.

### Dynamic Weather
* **Snowfall & Rain:** Weather effects that change the atmosphere of each level.
* **Smart Shelter Detection:** Rays are cast from the sky to find the surface below, so the game knows where roofs and overhangs are and no particles fall where they shouldn't.

### World & Atmosphere
* **Caves:** Dark cave sections with their own lighting and glowing fireflies.
* **City Ambience:** Background city sounds bring the urban areas to life.

### Gameplay & Progression
* **Levels, Routes & Checkpoints:** Hard driving challenges split into routes with checkpoints along the way.
* **Guide & Tutorial:** A built-in guide and tutorial help new players learn the controls and mechanics.
* **Shop:** Unlock new vehicles and items.
* **Custom Controls:** Rebind controls to fit your own play style.
* **Modern UI:** A clean, modern interface throughout the game.

### Technical Details
* Fully custom vehicle physics (Shapecast + Raycast), independent of Roblox's built-in vehicle constraints.
* Multi-level **EditableMesh** grids for real-time terrain deformation (snow and mud).
* Raycast-based weather occlusion for accurate rain and snow placement.
* Scalable systems designed to support new vehicles, levels and features.
