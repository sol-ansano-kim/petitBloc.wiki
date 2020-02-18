# Release Notes
## 1.3.0

### Public API Changes
- Added python interfaces <br>
```python
Version()
AllBlockTypes()
BlockInfo(blockName)
GetParams(path, block=None)
GetContextParams(path)
GetConnections(path)
GetBlocks(path)
QueryScene(path)
```
- SubprocessWorker provides outputs and errors function

### New Features
- Optional port : New option to notify explicitly that the port is not mandatory.
```python
class SomeBlock(Block):
    def initialize(self):
        self.addInput(str, "someInput", optional=True)
```
- Parameter linking :　Sometimes process may want to use fixed and static options(without duplicating same packet). A linked input port generates an infinite number of packets from the parameter if the port is not connected to another port.

```python
class SomeBlock(Block):
    def initialize(self):
        some_port = self.addInput(str, "someInput")
        some_param = self.addParam(str, "someParam")
        some_port.linkParam(some_param)
```

### Block Changes
- Packet duplicator blocks : Repeat, DuplicateFlow
- Name changes : Selector -> Fork, RegexSelector -> RegexFork, CastToFloat -> ToFloat, CastToInt -> ToInt, CastToBool -> ToBool and many ports and parameters. (Will be fixed automatically when scene open)
- New List blocks : ToList, ListHas, ListSet, ListRemove, ListFormat
- New Dict blocks : Dict, ToDict, DictHas, DictGet, DictSet, DictKeys, DictValues, DictItems, DictIter, DictRemove, DictUpdate, DictFormat
- New File blocks : PathDirname, PathBasename, PathJoin, FileExtension, FileSetExtension
- New Logic blocks : BooleanOp, Repeat, DuplicateFlow
- New Math blocks : Min, Max
- New String blocks : StringSplit, StringJoin, StringIsEmpty, StringCompare, StringStrip, StringFormat
- ContextDict : Generates a dict packet of containing SceneContext values 

### GUI improvements
- Improve Backdrop handling
- Default log level is now Warning
- Packet history viewer scrolls per pixel
- Boolean type parameter support expression by mouse right click
- Improve the appearance of the parameter editor

### Internal
- using das 0.10.0
