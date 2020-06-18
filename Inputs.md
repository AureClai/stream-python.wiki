Stream's input has to be in `.npy` (numpy dictionnary) format or in `.csv` to be imported into the simulation framework. The name and the class of the different variables are provided in the following sections.

An example of [input file](https://github.com/AureClai/stream-python/blob/master/example/inputs.npy) is provided in the source-code.

## Inputs

The list of keys for the different categories are listed below.

- [Inputs](#inputs)
- [RoadTypes <class 'dict'>](#roadtypes-class-dict)
- [Nodes <class 'dict'>](#nodes-class-dict)
- [Links <class 'dict'>](#links-class-dict)
  - [FD <class 'dict'>](#fd-class-dict)
  - [Points <class 'numpy.ndarray'>](#points-class-numpyndarray)
- [Vehicle Class <class 'dict'>](#vehicle-class-class-dict)
- [Periods <class 'dict'>](#periods-class-dict)
- [Entries <class 'dict'>](#entries-class-dict)
- [Exits <class 'dict'>](#exits-class-dict)
- [General <class 'dict'>](#general-class-dict)
- [Regulations <class 'dict'>](#regulations-class-dict)
- [Demand <class 'numpy.ndarray'>](#demand-class-numpyndarray)

## RoadTypes <class 'dict'>

The road types consists in assigning different types of roads to the links in the network. The parameters of capacity, jam density and speed will be the default parameters before calibration.

- name : string
- capacity : float
- jam_density : float
- speed : float

## Nodes <class 'dict'>

key **i** : id of node
for each **i** :

- name , <class 'str'>
- Type , <class 'int'>
- OutgoingLinksID , <class 'numpy.ndarray'>
- IncomingLinksID , <class 'numpy.ndarray'>
- NumOutgoingLinks , <class 'int'>
- NumIncomingLinks , <class 'int'>

## Links <class 'dict'>

key **i** : id of link
for each **i** :

- name , <class ‘str'>
- Priority , <class ‘float'>
- NumLanes , <class 'int'>
- NodeUpID , <class 'int'>
- NodeDownID , <class 'int'>
- road_type , <class 'int'>
- Capacity , <class ‘float'>
- Speed , <class 'float'>
- [FD , <class 'dict'>](#fd-class-dict)
- Length , <class 'float'>
- [Points <class 'numpy.ndarray'>](#points-class-numpyndarray)

### FD <class 'dict'>

- u , <class 'float'>
- C , <class 'float'>
- kx , <class 'float'>
- w , <class 'float'>

### Points <class 'numpy.ndarray'>

array 
- [0] : <class 'numpy.ndarray’> list of X
- [1] : <class 'numpy.ndarray’> list of Y

## Vehicle Class <class 'dict'>

key **i** : id of class
for each **i** :

- Name , <class 'str'>

## Periods <class 'dict'>

key **i** : id of period
for each **i** :

- start , <class ‘int'>

## Entries <class 'dict'>

key **i** : id of entry (**WARNING : id of corresponding node**)
for each **i** :

Nothing

## Exits <class 'dict'>

key **i** : id of entry (**WARNING : id of corresponding node**)
for each **i** :

Nothing

## General <class 'dict'>

- SimulationDuration , <class 'list'>
- ActiveUpStreamCapacity , <class 'bool'>

## Regulations <class 'dict'>

See Regulations dedicated page

## Demand <class 'numpy.ndarray'>

The demand is built thanks to a numpy array with the following columns :

| 0 : Period | 1 : VehicleClass | 2 : Entry | 3 : Exit | 4 : Flow (veh/h) |
| ---------- | ---------------- | --------- | -------- | ---------------- |
| int        | int              | int       | int      | float            |







