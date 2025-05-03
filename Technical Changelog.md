## 0.3.0-beta

[[assets/versions/0.3.0-beta.png]]

**Fixes**
- Fixed shader compilation error when settings such as `COATED_TEXTURES` are enabled
- Fix some issues with block waving for various foliage
- Fix issues with tints working correctly
- Ensure that Iris / Oculus loads the shaderpack only *after* the list of mods is available

**Additions**
- Added support for the following mods
	- Jaden's Nether Expansion
	- My Nether's Delight
	- Pigsteel
	- Soulful Nether
- Added edge effect for Oreganized's Molten Lead and JNE's Ectoplasm
- Added new particle shaders for several particles such as
	- Hollering Souls (Doom & Gloom)
	- Poise Bubble (Endergetic Expansion)
	- Ancient Souls (Wetland Whimsy)
- Add new `block_size` parameter for material shaders, which allows the same GLSL code to be applied across more than 4 material IDs
- Add new uniform `betrayed` for Betrayal effect when Treacherous Candle is activated
- Add new constants for the biomes in Soulful Nether

**Changes**
- Updated to *Complementary Shaders 5.5.1 + Euphoria Patches 1.6.1*
- Optimize how different shaders are applied to particles
- Improvements to shaders for
	- Crystal Glass (Oreganized)
	- Corundum Cluster (Quark)

## 0.2.0-beta

[[assets/versions/0.2.0-beta.png]]

**Fixes** 
- Fixed crash on Fabric 1.21.4
- Fixed shaders for sonar waves for Upgrade Aquatic
- Fixed fade-out effect when Doom & Gloom's fog effect ends
- Fixed rendering of Holler from Doom & Gloom
- Fixed haunt uniforms for Trailier Tales
- Fixed rendering of item shaders within Supplementaries pedestals, item shelves, etc.
- Fixed issues with indentation when using shader mixins

**Additions**
- Added support for the following mods
	- Endergetic Expansion
	- Buzzier Bees
	- Rodspawn
	- Nears
	- Gipples Galore
	- Frostiful
	- Scorchful
- Added the uniform `scorchfulSandstorm` to identify where Scorchful's sandstorms take place
- Add experimental volumetric atmospheric effects features, which will continue to be fleshed out in future updates

**Changes**
- Changed uniforms `sandstorm` and `sandstormWindSpeed` to `yungSandstorm` and `yungSandstormWindSpeed`

---
## 0.1.0-beta

[[assets/versions/0.1.0-beta.png]]

**Fixes**
- Fixed missing Thrasher tails from Upgrade Aquatic
- Fixed fog effect from Doom & Gloom
- Fixed sandstorm effect within Lost Caves from YUNG's Cave Biomes

**Additions**
- Added support for the following mods
	- Quark  
	- Supplementaries  
	- Twigs  
	- Dye Depot  
	- Galosphere  
	- Upgrade Aquatic  
	- Caverns & Chasms  
	- Savage & Ravage  
	- Oreganized  
	- Doom & Gloom  
	- Wetland Whimsy  
	- YUNG's Cave Biomes  
	- Friends & Foes  
	- Enderman Overhaul  
	- Farmer's Delight  
	- Pearfection  
	- Trailier Tales
- Added features to add custom shaders for
	- Blocks & Block Entities
	- Entities
	- Items
	- Particles
	- Fog
- Allow definition of custom ACL colors and tints
- Allow creation of custom waving motion for blocks / block entities
- Add ability to add custom uniforms and settings
- Add shader mixins to directly modify Euphoria Patches code through a resource-pack