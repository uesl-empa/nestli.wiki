## Main Interface
Controls the whole simulation process from initialization to result gathering.

### Methods
`init()`
- initializes the interface itself

`build_simulation_environment()`
- initializes the mosaik world
- invokes config and input loading
- invoke Simulator creation
- invoke Signal connecting

`run()`
- run the world

## Input loader
Loads and validates the input.

### Methods
...

## Simulator template
Mosaik expects the simulator to have some methods...

## Simulator creator
Takes input and creates all the needed simulators

## Simulator signal connector
Takes input of how to connect the inputs and connects them accordingly

## Output collector
Saves all the generated data during simulation and provides methods to process after