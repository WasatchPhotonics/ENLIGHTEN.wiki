## Introduction

Enlighten had an existing plugin system before I (SB) got here. I introduced Enlighten Functional plugins to simplify existing code and extend functionality. They were initially designed to as a backwards compatible extension of the existing system.

**EFPlugins** is a continuation of Enlighten Functional plugins that drops backwards compatibility in an effort to extend simplifications beyond plugins themselves and into the underlying software. As such the minimum release of Enlighten that may include this is 5.0.0. EFPlugins will continue to extend functionality with dynamic widgets and added messaging features. 

## Specification

### Implementation Requirements

EFPlugins will be implemented in two files.

`EFPlugins.py` which can be imported by plugins.

`EFPluginLoader.py` which is a FeatureObject that manages loading plugins and plugin selection UI.

### Connected vs. Enabled

EFPlugins will do away with the "Connected" vs "Enabled" duality. The Enabled checkbox will take the place of the existing Connected one. When a plugin is enabled or disabled `on_enable` and `on_disable` events are called accordingly.

### The 'Process' button

EFPlugins will not feature the Process button. This is characteristic of a change in when plugins are allowed to execute code. EFPlugins only execute code when they are enabled. That includes widget generation, which should be done `on_enable`.

### The process_request function

The `process_request` function served two purposes. It could be continuously invoked or be the callback to the 'Process' button. `process_request` will also be removed, it's replacement depends on the use-case. Most EFPlugins that need to run continuously should implement the `on_spectra` function, which gets called once per frame when a plugin is enabled and a spectrometer is connected. Some cases may call for the `on_update` event, which is called once per frame with or without a spectrometer. This is useful for plugins that have dynamic widgets or specify x-values using horizontal lines. Finally, plugins that define discrete, one-off actions such as writing files should do so using buttons and callbacks.

### Event parameters

- `on_spectra` takes four or fewer parameters: `spectrum`, `x_axis`, `ctx`, and `ui`

    - `spectrum` is a `np.array` consisting of tuples `(pixel, wavelength, wavenumber, counts)` it is always defined
    - `x_axis` is an `int` in range [0,2] that corresponds to the currently visible x-axis: 0 - pixel, 1 - wavelength, 2 - wavenumber
    - `ctx` is the instance of `Controller`. This is usually called `ctl` in Enlighten, but it is a context variable not a controller. For now the rename only needs to occur within EFPlugins.
    - `ui` points to the UI Frame that contains the plugin's buttons, labels, and text inputs.

- `on_update` takes the same parameters as `on_spectra`, except `spectrum` may be `None` if no spec is connected.
- `on_enable` and `on_disable` have the same parameters as `on_update`.
- callbacks are connected using the underlying UI library, they will usually pass a parameter indicating which user interface element created the message.

### Second Graph

### Pandas

## More / Unedited

My whiteboard session leading up to this document is here.

![IMG-8311](https://github.com/WasatchPhotonics/ENLIGHTEN/assets/124081765/7038b5cd-e6a6-4acf-bb56-50f260a14e91)

Paste of Apple's Garageband Plugin system. Like ours it is organized into groups. It shows a design for having multiple plugins (up to four) in a signal post processing stack.

<img width="341" alt="image" src="https://github.com/WasatchPhotonics/ENLIGHTEN/assets/124081765/8aa2e251-db86-491e-8f50-704922858b3e">

One obvious complication is the `second_graph` capability. This diagram shows the soup of complexity that can arise from combining stackable plugins with optional additional graphs.

![image](https://github.com/WasatchPhotonics/ENLIGHTEN/assets/124081765/76b97564-7417-4472-91e5-88f93dcb68e5)

I think it would be better to let the user choose how many graphs there are instead of the plugin. Then each graph can have 0 or more plugins applied to it. Plugins used by a graph should be listed in the legend. 

