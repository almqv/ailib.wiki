## class ai.neural_network
#### ai.neural_network(enableDebug: bool = True, weights: numpy.matrix = None, bias: numpy.matrix = None, correctFuncPointer=None)

#### Functions
```
correctFunc(self, inp: <built-in function array>)

debug(self, text: str, level: str = '\x1b[94m[DEBUG]\x1b[0m', indent: int = 0, end: str = '\n')

generateLayers(self, neuronDimensions: list = [1, 1], offset: float = -0.25)

getError(self, inp: <built-in function array>, predicted: <built-in function array>)

loadLayers(self, savefile: str)

mutate(self, gradient: list, lr: float)

setTeachTimes(self, teachTimes: int)

teach_sgd(self, theta: float = 0.001, lr: float = 0.1, showDebug: bool = False)

think(self, inp: <built-in function array>, layerIndex: int = 0, maxPropLayer: int = None, showDebug: bool = True, firstInput: <built-in function array> = None)
```
