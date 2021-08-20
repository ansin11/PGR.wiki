## Including The Files
Since PGR is not a mod, its files have to be both added to the mission folder and included in the config manually.
1. Download and unpack the PGR files. If necessary, rename the folder to `PGR`.
2. Place the `PGR` folder in the mission root folder.
3. If it does not exist yet, create the `description.ext` file in the mission root folder.
4. <div>
Add the following lines to `description.ext`:
* `#include "PGR\dialog.hpp"`
* `#include "PGR\functions.hpp"` (this line has to be placed inside the `CfgFunctions` class)

<br>Assuming it was empty before, the `description.ext` should now look like this:
```hpp
#include "PGR\dialog.hpp"

class CfgFunctions {
	#include "PGR\functions.hpp"
};
```
</div></ol> <!-- Markdown 🤷‍♂️ -->

Both renaming the `PGR` folder and placing the `PGR` folder in a subfolder of the mission folder is possible. In either case, the paths in the include-macros in `description.ext` as well as the path in [line 2](../blob/master/functions.hpp#L2) of the `functions.hpp` file in the `PGR` folder have to be adjusted.

## Using PGR
In keeping with its simple purpose, PGR is easy to work with: The only public function is [[PGR_fnc_createDialog]], which is used to create the Player Groups and Roles dialog.<br>
The following two examples show how [[PGR_fnc_createDialog]] can be used to make the PGR dialog available to the player:
```sqf
player addAction ["Show Player Roles", { call PGR_fnc_createDialog; }, nil, 1.5, false];
```
```sqf
player createDiaryRecord ["Diary", ["Player Groups and Roles", "Click <executeClose expression='call PGR_fnc_createDialog;'>here</executeClose> to see player groups and roles."]];
```