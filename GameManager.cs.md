## TODO List:
*  Be sure to enable the **Network Object** _Active Scene Synchronization_ property
## Notes
**GameManager** (GM) manages/controls the game's execution. 
### Persistence 
GM is a persistent object. The script is attached to an empty GameObject named GameManager. Each Unity scene in the game must have a GameManager object as a child of the scene. This is so other objects can find a reference to the GM. The main purpose of persistence is to pass data between scenes. At the current moment, the only other scene is the **PanicScene**.

### Source File Structure
Several source files comprise GM. We accomplish this by using a partial class.
```
public partial class GameManager : NetworkBehaviour
```
The GM class uses the following files:
| File | Purpose |
|:---|:---|
| GameManager.cs | Common definitions for all GM source files |
| GameManagerPublicMethods.cs | All public methods |
| GameManagerRpcMethods.cs | All Remote Procedure Calls |
| GameManagerStartup.cs | All Unity startup methods (Awake, Start, etc) |

GameManager.cs is sort of the _root_ source file. It contains only property, constant and enum definitions. GM contains no method definitions.

[<Prev](https://github.com/BriarSMC/GreatMindsGame/wiki/GameConstants.cs) Page [Next>](https://github.com/BriarSMC/GreatMindsGame/wiki/Player.cs) 