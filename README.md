# ArcGIS CityEngine for Unreal Engine

ArcGIS CityEngine for Unreal Engine is an [Unreal Engine 5](https://www.unrealengine.com/en-US/unreal-engine-5) (UE5) plugin for generating procedural buildings using CityEngine shape grammar rules. It brings CityEngine’s procedural modeling capabilities directly into UE5, so designers and artists can create and customize buildings without leaving the editor. Buildings remain procedural, allowing their height, style, and appearance to be adjusted through a parametric interface. The plugin also supports building generation at runtime.

The plugin uses rule packages (RPKs) authored in CityEngine. Each package contains a CGA rule file and associated assets that define an architectural style. The download section below provides ready-to-use RPKs to help you get started.

Download the latest release from the [downloads section on GitHub](https://github.com/Esri/vitruvio/releases/latest) and follow the [installation guide](doc/installation.md) to set up the plugin. Example projects are available on the [ArcGIS CityEngine for Unreal Engine page](https://esri.github.io/cityengine/vitruvio#examples).

![City generated using ArcGIS CityEngine for Unreal Engine](doc/img/vitruvio_paris.jpg)

## Documentation

-   [Installation](doc/installation.md)
-   [User Guide](doc/usage.md)
-   [Development Setup](doc/setup.md)

External documentation:

-   [CityEngine Tutorials](https://doc.arcgis.com/en/cityengine/latest/tutorials/introduction-to-the-cityengine-tutorials.htm)
-   [CityEngine CGA Reference](https://doc.arcgis.com/en/cityengine/latest/cga/cityengine-cga-introduction.htm)
-   [CityEngine Manual](https://doc.arcgis.com/en/cityengine/latest/help/cityengine-help-intro.htm)
-   [CityEngine SDK API Reference](https://esri.github.io/cityengine-sdk/html/index.html)

## Requirements

-   Windows 10
-   [Unreal Engine 5](https://www.unrealengine.com/en-US/unreal-engine-5)
-   Visual Studio (for development only)

### Unofficial Linux port

A community-maintained [Linux port by JamesClayPatton](https://github.com/JamesClayPatton/cityengine_for_unreal/tree/feature/linux-support) is available. This port is not officially supported by Esri; please direct Linux-specific questions and issues to the fork.

## Issues

Find a bug or want to request a new feature? Please let us know by submitting an issue.

## Contributing

Esri welcomes contributions from anyone and everyone. Please see our [guidelines for contributing](https://github.com/esri/contributing).

## Licensing Information

CityEngine for Unreal Engine is free for personal, educational, and non-commercial use. Commercial use requires at least one commercial license of the latest CityEngine version installed in the organization. Redistribution or web service offerings are not allowed unless expressly permitted.

CityEngine for Unreal Engine is under the same license as the included [CityEngine SDK](https://github.com/Esri/esri-cityengine-sdk#licensing). An exception is the CityEngine for Unreal Engine source code (without CityEngine SDK, binaries, or object code), which is licensed under the Apache License, Version 2.0 (the “License”); you may not use this work except in compliance with the License. You may obtain a copy of the License at http://www.apache.org/licenses/LICENSE-2.0.

For questions or enquiries, please contact the Esri CityEngine team (cityengine-info@esri.com).
