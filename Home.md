How-to-create-Stations-in-zones-XR

Sure thing mate!  I am presuming you know how to extract the files, if not I suggest Sedir's Extractor http://forum.egosoft.com/viewtopic.php?t=349543

1) Open up: hiigarancrossroads/maps/XU_ep1_universe/Hiigara_zones.xml  using notepad++ or another xml editor

2) Make a back-up copy of: Hiigara_zones.xml & save it some where - just in case :wink: 

3) Search for the macro for the Hithlim Ice Fields zone, which is: Hiigara_Zone_010106_macro   (all the mod's zones are named using this logic, i.e. the numbers)

You'll see this:<macro name="Hiigara_Zone_010106_macro" class="zone">
		<component ref="standardzone" />
		<connections>
			<!-- Build Locations -->
			<connection ref="buildcon1">
				<offset>
					<position x="-15000" y="0" z="-15000" />
				</offset>
			</connection>

3) Add the following line of code under: <!-- Build Locations -->.


                   <!-- Outpost -->
			<connection name="$AlbOutpost5" ref="stations">
				<offset>
					<position y="-20000" />
				</offset>
				<macro ref="struct_bt_alb_outpost_macro" connection="space">
					<properties>
						<identification owner="reivers" />
						<build>
							<plan sequence="A" stage="1" />
							<plan sequence="F" stage="3" />
						</build>
					</properties>
				</macro>
			</connection>

4)  All together it will look like this:
              <macro name="Hiigara_Zone_010106_macro" class="zone">
		<component ref="standardzone" />
		<connections>

			<!-- Build Locations -->
			<!-- Outpost -->
			<connection name="$AlbOutpost5" ref="stations">
				<offset>
					<position y="-20000" />
				</offset>
				<macro ref="struct_bt_alb_outpost_macro" connection="space">
					<properties>
						<identification owner="reivers" />
						<build>
							<plan sequence="A" stage="1" />
							<plan sequence="F" stage="3" />
						</build>
					</properties>
				</macro>
			</connection>
			<connection ref="buildcon1">
				<offset>
					<position x="-15000" y="0" z="-15000" />
				</offset>
			</connection>

Notes:  
-You may change <identification owner="reivers" /> to any ownership you wish, I chose "reivers" (which worked) and also noticed that "enemy" does not work for some reason (when changed to "enemy" the Outpost was indestructible).

-You may also change it to "player" so that you start owning the region.
-Bear in mind that Stations in general need 15km x 15km x 15km of space to build (the red box that you see in-game sometimes)

-If you choose to place other stations in-game, I suggest you use the "buildcon" positions, which is referenced by the code: <position x="-15000" y="0" z="-15000" /> and then simply delete that entire node.

-<connection name="$AlbOutpost5" ; "$AlbOutpost5" is the "custom name" for the xml document which allows the code to differentiate between that station and another that uses the same macro 
(in this case: struct_bt_alb_outpost_macro), it does NOT show up in-game.  You can change it to whatever you want, BUT it MUST have the "$" (dollar sign) before the name you choose.

Let me know if you have any questions whatsoever - Always happy  to help! :+1: 