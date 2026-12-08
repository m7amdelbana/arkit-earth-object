# ARKit Earth

Places a textured model of the Earth in front of you with ARKit and SceneKit.

![Swift](https://img.shields.io/badge/Swift-5-F05138) ![Frameworks](https://img.shields.io/badge/Frameworks-ARKit%20%7C%20SceneKit-0071E3)

## How it works

The Earth is a sphere with a map image wrapped around it, placed 30 cm in front of the starting camera position:

```swift
let sphere = SCNSphere(radius: 0.1)
sphere.firstMaterial?.diffuse.contents = UIImage(named: "8k_earth_daymap.jpg")

let sphereNode = SCNNode(geometry: sphere)
sphereNode.position = SCNVector3(x: 0, y: 0, z: -0.3)
sceneView.scene.rootNode.addChildNode(sphereNode)
```

ARKit tracks the world, so the globe stays in place while you walk around it.

## Getting started

You need a Mac with Xcode and a device that supports ARKit.

```bash
git clone https://github.com/m7amdelbana/arkit-earth-object.git
cd arkit-earth-object
open "ARObjectsApp.xcodeproj"
```

Choose your own team under **Signing & Capabilities**, connect an iPhone or iPad, and press **⌘R**. ARKit does not run in the simulator.

## Try next

- Make it spin: `sphereNode.runAction(.repeatForever(.rotateBy(x: 0, y: 2 * .pi, z: 0, duration: 30)))`
- Add light with `sceneView.autoenablesDefaultLighting = true`
- Add the Moon as a second sphere

## See also

[arkit-wolf-object](https://github.com/m7amdelbana/arkit-wolf-object) loads a full 3D model and detects the floor.

## Author

**Mohamed Elbana** · [GitHub](https://github.com/m7amdelbana) · [LinkedIn](https://www.linkedin.com/in/mohamed-elbana-a5a214ab)

Questions and suggestions are welcome: please open an issue.
