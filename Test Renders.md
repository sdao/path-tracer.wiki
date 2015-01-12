Stanford dragon
---------------
![Cornell box with Stanford dragon (400 iterations)](pathtracer_dragon_400iters_30min.png)

```json
{
  "lights" : {
    "ceiling" : {
      "type" : "area",
      "color" : "4 4 4"
    }
  },
  "materials" : {
    "green" : {
      "type" : "lambert",
      "albedo" : "0.5 1.0 0.5"
    },
    "white" : {
      "type" : "lambert",
      "albedo" : "1 1 1"
    },
    "red" : {
      "type" : "lambert",
      "albedo" : "1.0 0.5 0.5"
    },
    "dielectric" : {
      "type" : "dielectric",
      "ior" : 1.5,
      "color" : "1 1 1"
    },
    "glossy" : {
      "type" : "phong",
      "exponent" : 100,
      "color" : "1 1 1"
    }
  },
  "geometry" : {
    "smallSphere" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "-2 -14 -16",
      "radius" : 4.0
    },
    "bigSphere" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "10 -12 -22",
      "radius" : 6.0
    },
    "bottom" : {
      "type" : "disc",
      "mat" : "white",
      "light" : "",
      "origin" : "0 -18 -25",
      "normal" : "0 1 0",
      "radiusOuter" : 100.0,
      "radiusInner" : 0.0
    },
    "top" : {
      "type" : "disc",
      "mat" : "white",
      "light" : "",
      "origin" : "0 18 -25",
      "normal" : "0 -1 0",
      "radiusOuter" : 100.0,
      "radiusInner" : 10.0
    },
    "back" : {
      "type" : "disc",
      "mat" : "white",
      "light" : "",
      "origin" : "0 0 -50",
      "normal" : "0 0 1",
      "radiusOuter" : 100.0,
      "radiusInner" : 0.0
    },
    "left" : {
      "type" : "disc",
      "mat" : "red",
      "light" : "",
      "origin" : "-22 0 -25",
      "normal" : "1 0 0",
      "radiusOuter" : 100.0,
      "radiusInner" : 0.0
    },
    "right" : {
      "type" : "disc",
      "mat" : "green",
      "light" : "",
      "origin" : "22 -0 -25",
      "normal" : "-1 0 0",
      "radiusOuter" : 100.0,
      "radiusInner" : 0.0
    },
    "lightSource" : {
      "type" : "disc",
      "mat" : "",
      "light" : "ceiling",
      "origin" : "0 18.5 -25",
      "normal" : "0 -1 0",
      "radiusOuter" : 12.0,
      "radiusInner" : 0.0
    },
    "dragon" : {
      "type" : "mesh",
      "mat" : "glossy",
      "light" : "",
      "origin" : "-8 -18 -28",
      "file" : "assets/dragon100k.obj"
    }
  },
  "cameras" : {
    "default" : {
      "type" : "persp",
      "translate" : "0 0 32",
      "rotateAngle" : 0,
      "rotateAxis" : "1 0 0",
      "objects" : [
      "smallSphere", "bigSphere", "bottom", "top", "back", "left", "right",
      "lightSource", "dragon"
      ],
      "width" : 512,
      "height" : 384,
      "fov" : 0.78540,
      "focalLength" : 48.0,
      "fStop" : 32.0
    }
  }
}
```

Spheres
-------
![Spheres with depth of field, aperture f/8 (400 iterations)](pathtracer_spheres_400iters_15min.png)

```json
{
  "lights" : {
    "sunLight" : {
      "type" : "area",
      "color" : "10 10 10"
    },
    "skyLight" : {
      "type" : "area",
      "color" : "0.3 0.4 0.5"
    }
  },
  "materials" : {
    "green" : {
      "type" : "lambert",
      "albedo" : "0.5 1.0 0.5"
    },
    "ground" : {
      "type" : "lambert",
      "albedo" : "0.4 0.3 0.2"
    },
    "sky" : {
      "type" : "lambert",
      "albedo" : "0.4 0.5 0.6"
    },
    "dielectric" : {
      "type" : "dielectric",
      "ior" : 1.5,
      "color" : "1 1 1"
    }
  },
  "geometry" : {
    "worldSphere" : {
      "type" : "sphere",
      "mat" : "sky",
      "light" : "skyLight",
      "origin" : "0 0 0",
      "radius" : 2000.0
    },
    "worldSphereInv" : {
      "type" : "inverted",
      "original" : "worldSphere"
    },
    "bottom" : {
      "type" : "disc",
      "mat" : "ground",
      "light" : "",
      "origin" : "0 -20 -0",
      "normal" : "0 1 0",
      "radiusOuter" : 2001.0,
      "radiusInner" : 0.0
    },
    "lightSource" : {
      "type" : "sphere",
      "mat" : "",
      "light" : "sunLight",
      "origin" : "0 2500 0",
      "radius" : 1000.0
    },
    "sphere1" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "16 -12 -22",
      "radius" : 8.0
    },
    "sphere2" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "2 -12 -40",
      "radius" : 8.0
    },
    "sphere3" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "-12 -12 -58",
      "radius" : 8.0
    },
    "sphere4" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "-26 -12 -76",
      "radius" : 8.0
    },
    "sphere5" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "-40 -12 -94",
      "radius" : 8.0
    },
    "sphere6" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "-54 -12 -112",
      "radius" : 8.0
    },
    "sphere7" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "-68 -12 -130",
      "radius" : 8.0
    },
    "sphere8" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "-82 -12 -148",
      "radius" : 8.0
    },
    "sphere9" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "-96 -12 -166",
      "radius" : 8.0
    },
    "sphere10" : {
      "type" : "sphere",
      "mat" : "dielectric",
      "light" : "",
      "origin" : "-110 -12 -184",
      "radius" : 8.0
    }
  },
  "cameras" : {
    "default" : {
      "type" : "persp",
      "translate" : "-2 8 30",
      "rotateAngle" :  -0.26180,
      "rotateAxis" : "1 0 0",
      "objects" : [
      "worldSphereInv", "bottom", "lightSource", "sphere1", "sphere2",
      "sphere3", "sphere4", "sphere5", "sphere6", "sphere7", "sphere8",
      "sphere9", "sphere10"
      ],
      "width" : 512,
      "height" : 384,
      "fov" : 0.78540,
      "focalLength" : 88.0,
      "fStop" : 16.0
    }
  }
}
```
