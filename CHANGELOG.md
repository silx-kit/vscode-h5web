# Changelog

## dev

## [v0.2.6](https://github.com/silx-kit/vscode-h5web/compare/v0.2.5...v0.2.6)

- ✨ Upgrade H5Web to
  [v20.0.0](https://github.com/silx-kit/h5web/releases/tag/v20.0.0)
  - 🥳 Support float16 datasets
  - 🎉 `< Heatmap >` Add **3D surface toggle**
    - The surface visualization, which was previously hidden behind a flag, has
      been fully rewritten and can now be toggled from inside the heatmap
      visualization's toolbar.
    - This is only the first iteration — the plan is to add axes next. We do
      want to keep the feature as simple as possible to avoid scope creep, but
      we're still very much keen to hear
      [what you think](https://github.com/silx-kit/h5web/issues/1306)!
  - ✨ `< Heatmap, Scatter >` Add _RainbowNDE_ color interpolator
  - ✨ `< Line >` Add _Smooth_ interpolation based on PCHIP algorithm
  - 🐛 `< Heatmap >` Fix broken heatmap visualization for uint16 datasets

For the full list of changes, please refer to the
**[release notes for v20.0.0](https://github.com/silx-kit/h5web/releases/tag/v20.0.0)**

## [v0.2.5](https://github.com/silx-kit/vscode-h5web/compare/v0.2.4...v0.2.5)

- 🛠️ Set up _Trusted Publishing_

## [v0.2.4](https://github.com/silx-kit/vscode-h5web/compare/v0.2.3...v0.2.4)

- ✨ Upgrade H5Web to
  [v19.0.0](https://github.com/silx-kit/h5web/releases/tag/v19.0.0)
  - Fix memory leak when provider is unmounted
- 🛠️ Upgrade to React 19

## [v0.2.3](https://github.com/silx-kit/vscode-h5web/compare/v0.2.2...v0.2.3)

- 🧩 Open `.nde` files in H5Web by default
- ✨ Upgrade H5Web to
  [v18.0.0](https://github.com/silx-kit/h5web/releases/tag/v18.0.0)
- ✨ Improve error display when a file is deleted
- ✨ Reload a file automatically when it is recreated
- ✨ Follow VS Code's theme by default instead of the operating system's
- ⚙️ Add `h5web.colorScheme` setting to control the color scheme behaviour
  (requires reopening H5Web editors)
- 🐛 Fix sidebar collapsing when switching from a text editor in VS Code 1.126+
- 🐛 Release the previous contents of the file from memory when it is reloaded
- 🐛 Stop leaving a copy of every file opened from the explorer in VS Code's
  webview cache, where copies accumulated with no size limit and were never
  evicted

## [v0.2.2](https://github.com/silx-kit/vscode-h5web/compare/v0.2.1...v0.2.2)

- ✨ Upgrade H5Web to
  [v17.0.0](https://github.com/silx-kit/h5web/releases/tag/v17.0.0)
  [#75](https://github.com/silx-kit/vscode-h5web/pull/75)
  - Improve explorer **sidebar resizing** (persist size, double click to reset,
    drag to open/close, keyboard accessibility, etc.)
  - Maintain **zoom level** and pan position when possible when changing
    dataset/visualization/etc.
  - Improve **explorer icons**
  - Support
    [**bitgroom**](https://myhdf5.hdfgroup.org/view?url=https%3A%2F%2Fwww.silx.org%2Fpub%2Fh5web%2Ffilters%2Fbitgroom.h5)
    and
    [**bitround**](https://myhdf5.hdfgroup.org/view?url=https%3A%2F%2Fwww.silx.org%2Fpub%2Fh5web%2Ffilters%2Fbitround.h5)
    compression filters
  - `< Heatmap, Line, NX Heatmap, NX Line >` Add support for
    [NetCDF attributes](https://docs.unidata.ucar.edu/netcdf-c/current/attribute_conventions.html)
    **`valid_min`**, **`valid_max`** and **`valid_range`**, and improve support
    for **`_FillValue`**
  - `< Complex Line >` Support **unwrapping** complex phase values by removing
    2π discontinuities
  - `< RGB, NX RGB >` Support **RGBA/BGRA** images and **`rgba-image`** NeXus
    interpretation
  - `< Scalar >` Support array datasets not supported by other visualizations,
    including **stacks of binary JPEG/PNG images** (cf.
    [frogs.h5](https://myhdf5.hdfgroup.org/view?url=https%3A%2F%2Fwww.silx.org%2Fpub%2Fh5web%2Ffrogs.h5))
  - Show "NX" badges in explorer where NeXus visualizations are actually known
    to be supported
  - Show error preemptively when there's not enough memory available to read
    data
  - `< NX Scatter >` Force ascending axes regardless of order of axes values
  - Fix ordering of compound fields with number-like names
  - Fix flickering of toolbar controls
  - Disable <kbd>Ctrl</kbd>+left click context menu on Mac to fix
    selection-based zoom interactions
  - Fix errors with some compression filters

For the full list of changes, please refer to the
**[release notes for v17.0.0](https://github.com/silx-kit/h5web/releases/tag/v17.0.0)**

## [v0.2.1](https://github.com/silx-kit/vscode-h5web/compare/v0.2.0...v0.2.1)

- 📂 Add **JPEG** compression plugin
  [#73](https://github.com/silx-kit/vscode-h5web/pull/73)
- ⚠️ Remove SZ compression plugin (unmaintained)
  [#73](https://github.com/silx-kit/vscode-h5web/pull/73)
- ✨ Upgrade H5Web to
  [v16.0.0](https://github.com/silx-kit/h5web/releases/tag/v16.0.0)
  [#73](https://github.com/silx-kit/vscode-h5web/pull/73)
  - Support NeXus **`default_slice` attribute**
  - Always show all supported NeXus visualizations instead of only the one for
    the specified interpretation (e.g. both _NX Line_ and _NX Heatmap_ for 2D+
    datasets)
  - `< NX Line >` When auxiliary signals are present, show picker next to
    visualization tabs to allow **showing/hiding any of the signals**, including
    the main signal
  - `< NX Heatmap >` Move signals picker to toolbar to match _NX Line_, as the
    new drop-down interface is better suited to dealing with a large number of
    auxiliary signals
  - `< Line >` Support piecewise **constant interpolation**
  - `< Line >` Move _Line_/_Points_/_Both_ control into new **_Aspect_ menu**
  - `< Line >` Fix colors of auxiliary signals in dark mode
  - `< NX Line >` Hide _Errors_ toggle from toolbar completely (instead of
    disabling it) when there aren't any error values
  - `< Line >` Never show _Errors_ toggle at all in toolbar, since there can
    never be error values anyway
  - `< Matrix >` Remove _Freeze indices_ toggle from toolbar — row/column
    indices now always remain visible when scrolling
  - Remember last known dimension mapping state for a specific visualization
    more often
  - Use _Opt_ instead of _Alt_ in interactions help menu on Mac
  - Fix wrapping of value buttons in attributes inspector
- ✨ Upgrade H5Web to
  [v16.0.1](https://github.com/silx-kit/h5web/releases/tag/v16.0.1)
  [#73](https://github.com/silx-kit/vscode-h5web/pull/73)
  - Improve fallback message when no visualization is available for the selected
    entity

## [v0.2.0](https://github.com/silx-kit/vscode-h5web/compare/v0.1.9...v0.2.0)

> ⚠️ Requires VS Code **1.100.0** (January 2024) or later for
> [ESM support](https://code.visualstudio.com/updates/v1_100#_esm-support-for-extensions).

- 🛒 Publish to
  [Open VSX Registry](https://open-vsx.org/extension/h5web/vscode-h5web) for
  [VSCodium](https://vscodium.com/) users
  [#62](https://github.com/silx-kit/vscode-h5web/issues/62)
- 🧩 Open `.hf5`, `.h5ebsd`, `.h5oina`, `.h5ad`, `.edaxh5`, `.oh5`, `.dream3d`,
  and `.geoh5` files in H5Web by default
  [#60](https://github.com/silx-kit/vscode-h5web/pull/60)
  [#65](https://github.com/silx-kit/vscode-h5web/pull/65)
  [#66](https://github.com/silx-kit/vscode-h5web/pull/66)
- ✨ Upgrade H5Web to
  [v14.0.1](https://github.com/silx-kit/h5web/releases/tag/v14.0.1)
  [#69](https://github.com/silx-kit/vscode-h5web/pull/69)
  - Put `x`-axis values first in NeXus CSV exports for consistency with `XY` and
    `XYE` files
  - Add column with `x` indices when exporting 1D dataset to CSV for consistency
    with `XY` files
- ✨ Upgrade H5Web to
  [v15.0.0](https://github.com/silx-kit/h5web/releases/tag/v15.0.0)
  [#69](https://github.com/silx-kit/vscode-h5web/pull/69)
  - `[H5WasmLocalFileProvider]` Open files _greater than 2GB_ in
    **[SWMR read mode](https://support.hdfgroup.org/documentation/hdf5/latest/_s_w_m_r_t_n.html)**
    - This is relevant only when the user is asked to browse for the file from
      within the webview because it's too large to load in memory.
    - ⚠️ While we don't expect this to cause any issue, please keep an eye out,
      especially with older HDF5 files.
  - `< NX Heatmap, NX Line >` Support `NXdata` group with
    [**mixed real and complex signals**](https://myhdf5.hdfgroup.org/view?url=https%3A%2F%2Fwww.silx.org%2Fpub%2Fh5web%2Ffile_fail.nxs)
  - `< Heatmap >` Allow flipping heatmap along `x` and `y` axes when viewing
    complex dataset
  - `< RGB >` The last dimension that holds the three channel values now appears
    in the dimension mapper as a locked dimension (i.e. so users know that it's
    there but cannot map an axis to it)

## [v0.1.9](https://github.com/silx-kit/vscode-h5web/compare/v0.1.7...v0.1.9)

- ✏️ Open output file after exporting dataset/slice to CSV or JSON
  [#53](https://github.com/silx-kit/vscode-h5web/pull/53)
- ✨ Upgrade H5Web from v13.0.0 to v14.0.0
  - `< NX Line >` Support CSV export — the following columns are exported, in
    order, when the corresponding datasets are present in the `NXdata` group:
    values, abscissas, errors, aux1, aux1 errors, aux2, aux2 errors, ...
  - `< Compound >` Include field names when exporting to CSV
  - `< Matrix >` Respect transposition when exporting 2D dataset/slice to CSV
  - `< Matrix, Compound >` Replace _Fixed-point_ notation with _Exact_ notation
    in toolbar to allow viewing and copying exact values
  - `< Scalar, Matrix, Compound >` Display `int64` values with exact precision
  - Don't crash when switching to log scale while visualizing a dataset with a
    negative domain — fall back to the default domain `[0.1, 1]` so user can
    switch back to a supported scale
  - Fix broken layout when inspecting dataset with long attributes
  - For the full list of changes, please refer to the release notes for
    [v14.0.0](https://github.com/silx-kit/h5web/releases/tag/v14.0.0)

> v0.1.8 broken and skipped

## [v0.1.7](https://github.com/silx-kit/vscode-h5web/compare/v0.1.6...v0.1.7)

- 🧩 Open `.jld2` files in H5Web by default
  [#36](https://github.com/silx-kit/vscode-h5web/pull/36)
- ✨ Upgrade H5Web from v12.0.0 to v13.0.0
  - Preserve dimension mapping and slicing when possible, notably when toggling
    inspect mode or selecting another dataset with the same dimensions
  - Support visualizing enum datasets and signals
  - Support variable-length datasets
  - Support inspecting metadata of committed datatypes
  - For the full list of changes, please refer to the release notes for
    [v13.0.0](https://github.com/silx-kit/h5web/releases/tag/v13.0.0)

## [v0.1.6](https://github.com/silx-kit/vscode-h5web/compare/v0.1.5...v0.1.6)

- ✨ Upgrade H5Web from v11.2.0 to v12.0.0
  - Support virtual datasets with compressed local sources
  - `< NX Line, NX Heatmap >` Support complex auxiliary signals
  - `< Line >` Replace _Autoscale_ toggle in toolbar with domain widget to allow
    customising the `y` axis domain
  - `< Compound >` Visualize compound scalar datasets
  - `< Raw >` Add toggle to fit raw JPEG/PNG images to viewport (on by default)
  - :bug: `< Raw >` Disable dark mode on raw JPEG/PNG images
  - :bug: Don't capitalize attribute names in metadata viewer
  - :zap: Reduce delay when slicing through a dimension whenever the target
    slice is already in the cache
  - Make variable-length string types explicit in metadata viewer
  - Allow inspecting HDF5 string padding metadata with h5grove (>=2.2.0), h5wasm
    and HSDS providers
  - For the full list of changes, please refer to the release notes for
    [v12.0.0](https://github.com/silx-kit/h5web/releases/tag/v12.0.0)

## [v0.1.5](https://github.com/silx-kit/vscode-h5web/compare/v0.1.4...v0.1.5)

- ✨ **Allow opening HDF5 files of any size.** Previously, when you tried to
  open a file larger than 2 GB, you would see an error in the H5Web webview
  editor. Now, you will be able to browse for the file manually from inside the
  webview, and doing so will bypass the file size limitation.

## [v0.1.4](https://github.com/silx-kit/vscode-h5web/compare/v0.1.3...v0.1.4)

- ✨ Upgrade H5Web from v11.1.1 to v11.2.0
  - `< RGB >` Allow flipping RGB visualizations on X and Y
  - Add _NX Note_ visualization with support for JSON MIME type
  - Improve support for empty datasets and attributes
  - For the full list of changes, please refer to the release notes for
    [v11.2.0](https://github.com/silx-kit/h5web/releases/tag/v11.2.0)

## [v0.1.3](https://github.com/silx-kit/vscode-h5web/compare/v0.1.2...v0.1.3)

- ✨ Upgrade H5Web from v11.0.0 to v11.1.1
  - `< Raw >` Display JPEG/PNG images stored as
    [opaque datasets](https://docs.h5py.org/en/stable/special.html#storing-other-types-as-opaque-data)
  - `< Raw >` Fix error when encountering bigints in compound datasets
  - `< Heatmap >` Add toolbar control to flip `X` axis
  - `< NX Heatmap >` Support NeXus
    [auxiliary signals](https://manual.nexusformat.org/classes/base_classes/NXdata.html#nxdata)
  - Propagate HDF5 errors to viewer so they can be properly handled and
    displayed
  - For the full list of changes, please refer to the release notes for
    [v11.1.0](https://github.com/silx-kit/h5web/releases/tag/v11.1.0) and
    [v11.1.1](https://github.com/silx-kit/h5web/releases/tag/v11.1.1)

## [v0.1.2](https://github.com/silx-kit/vscode-h5web/compare/v0.1.1...v0.1.2)

- 📂 Add **Blosc2** and **Bitshuffle** compression plugins.
- ✨ Bump H5Web from v10.1.0 to v11.0.0
  - `[H5WasmProvider]` Support lazy-loading Blosc2 and Bitshuffle compression
    plugins
  - `[H5WasmProvider]` Correctly parse the following advanced HDF5 types:
    `H5T_OPAQUE`, `H5T_VLEN`, and `H5T_REFERENCE` so they no longer appear as
    _Unknown_ in the metadata viewer.
  - For the full list of changes, please refer to the release notes for
    [v11.0.0](https://github.com/silx-kit/h5web/releases/tag/v11.0.0)

## [v0.1.1](https://github.com/silx-kit/vscode-h5web/compare/v0.1.0...v0.1.1)

- 🐛 Fix compression plugins failing to load under symlinked user directory.

## [v0.1.0](https://github.com/silx-kit/vscode-h5web/compare/v0.0.11...v0.1.0)

> ⚠️ Requires VS Code **1.86.0** (January 2024) or later.

- 📂 Support the following seven HDF5 compression plugins: **Blosc, bzip2, LZ4,
  LZF, SZ, ZFP and Zstandard**. The plugins are loaded on demand when
  visualizing compressed datasets.
  [#35](https://github.com/silx-kit/vscode-h5web/pull/35)
- 🧩 Open `.loom` files in H5Web by default
  [#36](https://github.com/silx-kit/vscode-h5web/pull/36)
- ✨ Bump H5Web from v10.0.0 to v10.1.0
  - `[H5WasmProvider]` Support lazy-loading seven compression plugins
  - `< NX Heatmap >` Fix min axis array length off by 1 in error message
  - For the full list of changes, please refer to the release notes for
    [v10.1.0](https://github.com/silx-kit/h5web/releases/tag/v10.1.0)

## [v0.0.11](https://github.com/silx-kit/vscode-h5web/compare/v0.0.10...v0.0.11)

- ✨ Upgrade React to v18 and bump H5Web from v9.0.0 to v10.0.0
  - `< Matrix >` Support visualising compound datasets containing (u)int64 data
    — [#30](https://github.com/silx-kit/vscode-h5web/issues/30)
  - `< Line, Heatmap >` Support visualizing boolean datasets
  - For the full list of changes, please refer to the release notes for
    [v10.0.0](https://github.com/silx-kit/h5web/releases/tag/v10.0.0)

## [v0.0.10](https://github.com/silx-kit/vscode-h5web/compare/v0.0.9...v0.0.10)

- ✨ Rerender automatically on file changes
  [#31](https://github.com/silx-kit/vscode-h5web/pull/31)
- ✨ `< Matrix, Line >` Support exporting dataset/slice to CSV —
  [#23](https://github.com/silx-kit/vscode-h5web/pull/23) by @mandrew9
- ✨ `< Raw >` Support exporting dataset to JSON
  [#29](https://github.com/silx-kit/vscode-h5web/pull/29)
- ✨ Bump H5Web from v8.0.0 to v9.0.0
  - Allow zooming on very thin selection boxes
  - Fix heatmap snapshot feature and, more generally, fix saving WebGL canvas as
    image via "save image as"
  - Parse nested array types
  - For the full list of changes, please refer to the release notes for
    [v9.0.0](https://github.com/silx-kit/h5web/releases/tag/v9.0.0)
- Fall back gracefully when diffing an untracked file
  [#32](https://github.com/silx-kit/vscode-h5web/pull/32)

## [v0.0.9](https://github.com/silx-kit/vscode-h5web/compare/v0.0.8...v0.0.9)

- ✨ Bump H5Web from v7.1.0 to v8.0.0
  - Show NeXus axis labels when hovering dimension buttons D0, D1, ...
  - Add Cubehelix colormap for heatmap visualization
  - Display chunks information, if any, when inspecting a dataset
  - Fix support for big-endian numbers
  - For the full list of changes, please refer to the release notes for
    [v8.0.0](https://github.com/silx-kit/h5web/releases/tag/v8.0.0)

## [v0.0.8](https://github.com/silx-kit/vscode-h5web/compare/v0.0.7...v0.0.8)

- ✨ Bump H5Web from v7.0.0 to v7.1.0
  - Allow searching for datasets, groups and other entities by text in the
    sidebar.
  - Support NetCDF's `_FillValue` attribute to ignore missing data. When the
    attribute is set, the given value is ignored when computing the data domain
    and when rendering the line and heatmap visualizations.
  - Support unsigned 64-bit integers.
  - On heatmap visualizations, `+Infinity` and `-Infinity` no longer appear as
    transparent; they are now displayed with the lowest/highest colors of the
    selected color map just like any other under/over values.
  - For the full list of changes, please refer to the release notes for
    [v7.0.1](https://github.com/silx-kit/h5web/releases/tag/v7.0.1) and
    [v7.1.0](https://github.com/silx-kit/h5web/releases/tag/v7.1.0)

## [v0.0.7](https://github.com/silx-kit/vscode-h5web/compare/v0.0.6...v0.0.7)

- ✨ Bump H5Web from v6.5.0 to v7.0.0
  - Support stacks of RGB images
  - Support NeXus RGB visualizations with custom axis datasets
  - Fix detection of RGB datasets inside `NXdata` groups
  - In the heatmap toolbar, selecting a colormap range smaller than the data
    domain no longer reduces the slider's extent (and therefore keeps the thumbs
    where you drop them)
  - Select-to-zoom interactions now zoom only on areas of at least 20x20px,
    which avoids inadvertently zooming on very small areas
  - Fix error when switching from "NX Heatmap" to "NX Line" visualization with
    an axis dataset longer than the signal dataset by one value (i.e. pixel
    boundaries)
  - For the full list of changes, please refer to the release notes for
    [v6.6.0](https://github.com/silx-kit/h5web/releases/tag/v6.6.0),
    [v6.6.1](https://github.com/silx-kit/h5web/releases/tag/v6.6.1) and
    [v7.0.0](https://github.com/silx-kit/h5web/releases/tag/v7.0.0)

## [v0.0.6](https://github.com/silx-kit/vscode-h5web/compare/v0.0.5...v0.0.6)

- 🔄 Show loading message while opening large file
  [#16](https://github.com/silx-kit/vscode-h5web/pull/16)
- 🚩 Show error when trying to open file bigger than 2 GB
  [#16](https://github.com/silx-kit/vscode-h5web/pull/16)
- ✨ Bump H5Web from v6.2.1 to 6.5.0
  - Compression filters are now listed when inspecting a dataset
  - Visualizing a dataset compressed with external filters now brings out an
    explicit error in the UI
  - Explorer can be navigated with the keyboard's arrow keys
  - NeXus visualizations "NX Spectrum" and "NX Image" are renamed "NX Line" and
    "NX Heatmap" respectively
  - Tick labels should no longer appear underneath the ordinate axis' label
  - Selecting datatypes no longer brings out an error in the UI
  - For the full list of changes, please refer to the release notes for
    [v6.3.0](https://github.com/silx-kit/h5web/releases/tag/v6.3.0),
    [v6.4.0](https://github.com/silx-kit/h5web/releases/tag/v6.4.0),
    [v6.4.1](https://github.com/silx-kit/h5web/releases/tag/v6.4.1) and
    [v6.5.0](https://github.com/silx-kit/h5web/releases/tag/v6.5.0)

## [v0.0.5](https://github.com/silx-kit/vscode-h5web/compare/v0.0.4...v0.0.5)

- ✨ Bump H5Web from v6.1.0 to v6.2.1
  - Adds support for `int64` attributes amongst other dtypes (fixes
    [#15](https://github.com/silx-kit/vscode-h5web/issues/15))
  - For the full list of changes, please refer to the release notes for
    [v6.2.0](https://github.com/silx-kit/h5web/releases/tag/v6.2.0) and
    [v6.2.1](https://github.com/silx-kit/h5web/releases/tag/v6.2.1)

## [v0.0.4](https://github.com/silx-kit/vscode-h5web/compare/v0.0.3...v0.0.4)

- 🧩 Add `.nc4` extension
  [#11](https://github.com/silx-kit/vscode-h5web/pull/11)
- :sparkles: Allow opening _any_ file with H5Web via **Open with...** and
  **View: Reopen Editor With...**
  [#7](https://github.com/silx-kit/vscode-h5web/pull/7)
  [#12](https://github.com/silx-kit/vscode-h5web/pull/12)
- :memo: Mention VS Code's `workbench.editorAssociations` setting in README,
  which allows making H5Web the default editor for more file extensions
  [#9](https://github.com/silx-kit/vscode-h5web/pull/9)
- :zap: Remove obsolete file read when opening the viewer
  [#8](https://github.com/silx-kit/vscode-h5web/pull/8)

## [v0.0.3](https://github.com/silx-kit/vscode-h5web/compare/v0.0.2...v0.0.3)

- 🧩 Add `.nc` extension [#4](https://github.com/silx-kit/vscode-h5web/pull/4)
- 📝 List supported HDF5 filename extensions in README
  [#4](https://github.com/silx-kit/vscode-h5web/pull/4)

## [v0.0.2](https://github.com/silx-kit/vscode-h5web/compare/v0.0.1...v0.0.2)

- 🐛 Allow opening files outside of workspace folder
  [#3](https://github.com/silx-kit/vscode-h5web/pull/3)
- 📝 Update README with known limitations
  [#1](https://github.com/silx-kit/vscode-h5web/pull/1)

## [v0.0.1](https://github.com/silx-kit/vscode-h5web/tree/v0.0.1)

- ✨ [H5Web v6.1.0](https://github.com/silx-kit/h5web/releases/tag/v6.1.0)
