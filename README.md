# ATACViewPlugin

ATACViewPlugin is a ManiVault view plugin for projecting an ATAC or RNA feature component onto a spatial point dataset. It uses PCA Analysis to compute components from the selected feature dimensions, Project Averages to map a chosen component to the spatial data, and Scatterplot View to display the result.

## How it works

Select the spatial point dataset and its cluster annotations, the ATAC or RNA average feature matrix and corresponding clusters, and the component to display. The view can filter displayed cells by selected cell types and an optional QC-pass cluster, and lets you choose a color map. Imputed ATAC peaks and RNA genes can be exported through the corresponding export actions on the mapped datasets.

PCA Analysis, Project Averages, and Scatterplot View must be available in the ManiVault session for the complete workflow.

## Follow the implementation

- [`src/ATACViewPlugin.cpp`](src/ATACViewPlugin.cpp): streamed feature-matrix reads, PCA input setup, projection, and opacity data.
- [`src/Computation.cpp`](src/Computation.cpp): requests and configures the PCA Analysis, Project Averages, and Scatterplot View plugins.
- [`src/Actions/SettingsAction.cpp`](src/Actions/SettingsAction.cpp): dataset, feature, component, cell-type, QC, and color-map controls.
- [`PluginInfo.json`](PluginInfo.json): ManiVault view metadata and dataset dependencies.
- [`CMakeLists.txt`](CMakeLists.txt): build dependencies and plugin installation.

## Build

Build with CMake 3.22 or newer in a ManiVault development environment with Qt 6 Widgets and WebEngineWidgets, plus ManiVault Core, PointData, and ClusterData. The target uses C++20.

```powershell
cmake -S . -B build -DManiVault_INSTALL_DIR="C:/Path/To/ManiVault"
cmake --build build --config Release
```

## Build and test

This repository does not currently configure an automated test target.

## License

This project is distributed under the GNU Lesser General Public License, version 3. See [LICENSE](LICENSE).
