## Including the Files
1. Download and unpack the PGR files. If necessary, rename the folder to `PGR`.
2. Place the `PGR` folder in the mission folder.
3. If it does not exist already, create the `description.ext` file in the mission root folder.
4. <div>
Add the following lines to `description.ext`:
* `#include "PGR\dialog.hpp"`
* `#include "PGR\functions.hpp"` (this has to be placed inside the `CfgFunctions` class)

<br>Assuming it was empty before, the `description.ext` should now look like this:
```hpp
#include "PGR\dialog.hpp"

class CfgFunctions {
	#include "PGR\functions.hpp"
};
```
</div></li></ol> <!-- Markdown 🤷‍♂️ -->

## Working with PGR
In keeping with its simple purpose, PGR is also easy to work with: The only public function is `PGR_fnc_createDialog`. It is used to create the Player Groups and Roles dialog, for instance in conjunction with the `addAction` command ...
```sqf
player addAction ["Show Player Roles", { call PGR_fnc_createDialog; }, nil, 1.5, false];
```
... or in the diary:
```sqf
player createDiaryRecord ["Diary", ["Player Groups and Roles", "Click <executeClose expression='call PGR_fnc_createDialog;'>here</executeClose> to see player groups and roles."]];
```