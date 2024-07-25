Lines are the top level geographical representation of the world in OpenTrainER, and contains all geographical data for a certain section of railway, such as Plymouth-Exeter or Stockholm-Uppsala. 

## The line directory
Each line is defined by a directory placed under Documents/OpenTrainER/lines. The directory structure is as follows:
```
lines/
├── <line_name>/
│   ├── routes.json
│   ├── scene.json
│   ├── scene/
│   │   ├── <area_1>
│   │   └── <area_2>
│   └── track.json
└── <line_name_2>/
    └── ...
```

### routes.json
route.json contain information about all created routes in the line. A route is a path with a start point, where the simulation session starts, and an end point, where the simulation session ends. 

```json
{
  "routes": {
    "<route_name>": {
      "points": [
        "1344331359", 
        "1344331353", 
        "1506060474", 
        "9949058331",
        ...
      ]
    },
    "<route_name_2>": {
      ...
    }
  }
}
```

### scene
The `scene` directory