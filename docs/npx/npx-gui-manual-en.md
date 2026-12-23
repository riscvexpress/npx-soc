# snnForge: GUI and Application File <span class="beta-badge beta-page">BETA</span>

## Overview

- Each snnForge application is defined by one file, `<name>.snn.jsonc`, in `#(cloned directory)/app`.

- The file describes the dataset, the training options, and the network.

- You can write it with a text editor or with the snnForge GUI. Both work on the same file.

- `<name>` becomes the make target (e.g., `make mnist_lenet5`), so use only letters, digits, `_`, and `-`.

## GUI

### Starting the GUI

The GUI needs PySide6, which `make install` does not install.

```text
cd #(cloned directory)
make install_gui
```

> On Linux, the X11/xcb libraries are also installed, which may ask for your sudo password.

```text
make gui
```

> The GUI starts with a small MNIST network.

To edit an existing application, specify its file.

```text
make gui CFG_FILE=./app/mnist_lenet5.snn.jsonc
```

### Window Layout

![](../figures/snnforge-gui-layers.png)

*Layers tab with `mnist_lenet5.snn.jsonc`.*

- Toolbar: `New`, `Open`, `Save`, `Save As`, and `Build Check`

- Left: the `Layers` tab and the `Dataset / Train / Global` tab

- Upper right: the network diagram with the output shape of each layer

    - Click a layer to edit it. Use Ctrl+wheel to zoom.

- Lower right: the errors and warnings, updated while you edit

### Editing Layers

- `Add` inserts a layer after the selected one. `Duplicate`, `Delete`, `Up`, and `Down` work on the selected layer.

- The options of the selected layer are shown next to the list.

    - An empty field means that the option is not written in the file, and the default shown in gray is used.

    - A field marked with `*` is required.

    - `other options` takes options that have no field of their own, as a JSON object.

- When `Fill in_channels / in_features automatically when editing` is checked, the input sizes of the following layers are updated for you.

- Renaming a layer also updates the shortcuts that refer to it.

### Editing Dataset, Training, and Global Options

![](../figures/snnforge-gui-sections.png)

*Dataset / Train / Global tab.*

- Selecting `mnist`, `kmnist`, `fmnist`, `cifar10`, `gtsrb`, or `dvsgesture` as `input` also sets `input_size`, `input_channels`, and `output_classes`.

- For a custom dataset, type `<name>_dataset` in `input`.

### Checking the Network

![](../figures/snnforge-gui-error.png)

*An error: `conv2d_2` does not match the output of the previous layers.*

- A layer with an error has a red border in the diagram, and the reason is shown in the lower right.

- `Build Check` (F5) builds the actual PyTorch network and runs one zero input through it. It does not train the network.

### Saving

- Saving over a file **removes its comments**. The GUI asks you first.

- Fields with a red border must be corrected before saving.

After saving the file in `app`, train it as usual.

```text
make #(name)
```

## Application File Format

The format is JSON with `//` and `/* */` comments. Trailing commas are allowed.  
The top level has four keys, and any other key is an error.

| Key | Contents |
| --- | --- |
| `preprocess` | Dataset and input |
| `train` | Training options |
| `global` | Input and output sizes, and defaults for the neurons |
| `nodes` | Layers, in order |

```text
{
  "preprocess": {"input": "mnist_opendataset", "timesteps": 4, "step_generation": "direct"},
  "train": {"epoch": 10, "kfold": 5, "repeat": 1},
  "global": {"input_size": [28, 28], "input_channels": 1, "output_classes": 10, "neuron_type": "ws8"},
  "nodes": [
    // 1x28x28 -> 16x28x28
    {"name": "conv2d_1", "type": "Conv2d", "in_channels": 1, "out_channels": 16, "kernel_size": 3, "padding": 1},
    // 16x28x28 -> 16x14x14
    {"name": "maxpool2d_1", "type": "MaxPool2d", "kernel_size": 2},
    {"name": "leaky_1", "type": "Leaky", "beta": 1.0, "reset_mechanism": "subtract"},
    // 16x14x14 -> 3136
    {"name": "flatten_1", "type": "Flatten"},
    {"name": "linear_1", "type": "Linear", "in_features": 3136, "out_features": 10},
    {"name": "leaky_2", "type": "Leaky", "beta": 1.0, "reset_mechanism": "subtract"}
  ]
}
```

### preprocess

| Option | Default | Description |
| --- | --- | --- |
| `input` | required | `<name>_opendataset` (downloaded automatically) or `<name>_dataset` (your own, in the `<name>` directory of the dataset directory) |
| `timesteps` | required | Number of timesteps |
| `step_generation` | `direct` | Only `direct` is supported |
| `augmentation` | `none` | `none` or `affine` |

- Open datasets: `mnist`, `kmnist`, `fmnist`, `cifar10`, `gtsrb`, `dvsgesture`, `speechcommands`, `ecg`, `gas`, `har`

- `affine` does not work with `split_method` set to `stratified`, and is not supported for `dvsgesture` and `speechcommands`.

### train

| Option | Default | Description |
| --- | --- | --- |
| `epoch` | required | Number of epochs |
| `kfold` | required | Number of folds the training data is split into, 4 or more. One fold is used for validation |
| `repeat` | required | Number of training runs, each with a different validation fold. It must not exceed `kfold` |
| `lr`, `weight_decay` | PyTorch Adam defaults | Optimizer options |
| `lr_schedule` | `none` | `none`, `cosine`, or `step` |
| `grad_clip` | `0.0` (off) | Maximum gradient norm |
| `split_method` | depends on the dataset | `stratified`, `random`, or `stratified_group` (default for `gtsrb`) |

### global

| Option | Default | Description |
| --- | --- | --- |
| `input_size` | required | Height and width, e.g., `[28, 28]` |
| `input_channels` | required | Number of input channels |
| `output_classes` | required | Number of classes |
| `neuron_type` | `ws8` | See [neuron_type](#neuron_type) |

Neuron options such as `beta` can also be written here. They apply to every neuron that does not set its own.

### nodes

Each node has a unique `name`, a `type`, and the options of that type.

| Type | Options (default) |
| --- | --- |
| `Conv2d` | `in_channels` (1), `out_channels` (1), `kernel_size` (3), `stride` (1), `padding` (0), `groups` (1) |
| `Linear` | `in_features` (1), `out_features` (1) |
| `MaxPool2d`, `AvgPool2d` | `kernel_size` (1), `stride` (`kernel_size`), `padding` (0) |
| `Flatten` | none |
| `Leaky` | See below |
| `Shortcut` | See [Shortcut](#shortcut) |

- `Conv2d` and `Linear` have no bias.

- `Linear` needs a `Flatten` before it when the input is 2D.

- The last node must be a `Leaky`, and its output size must be equal to `output_classes`.

- For a depthwise convolution, set `groups` to `in_channels`.

Options of `Leaky`:

| Option | Default | Description |
| --- | --- | --- |
| `beta` | `1.0` | Decay rate of the membrane potential, rounded down to a multiple of 1/256 |
| `threshold` | `1.0` | Firing threshold |
| `reset_mechanism` | `subtract` | `subtract` (subtract the threshold) or `zero` (reset to zero) |
| `reset_delay` | `true` | Whether the reset is applied at the next timestep |
| `learn_beta`, `learn_threshold` | `false` | Whether the value is trained |
| `neuron_type` | `global` value | Also applies to the weights of the layers before this neuron |
| `overflow_headroom` | `0.5` | Fraction of the membrane range kept free above the threshold, from 0 to below 1. Used with `subtract` |
| `surrogate_scale` | `0` (snnTorch default) | Slope of the surrogate gradient, relative to the threshold. Used only in training |

### neuron_type

`neuron_type` defines the precision of the weights and the membrane potential, in the form of `w<s|u><bits>[-m<s|u><bits>]`.

| Example | Weight | Membrane potential |
| --- | --- | --- |
| `ws8` | signed 8-bit | signed 32-bit (default) |
| `ws4-ms16` | signed 4-bit | signed 16-bit |
| `wf` | floating point | floating point |

- Weights can have up to 16 bits, and the membrane potential can have 2 to 32 bits.

- With `direct` input, the first neuron always uses a 32-bit membrane potential.

- Write it in a neuron or in `global`, not in `Conv2d` or `Linear`.

### Shortcut

![](../figures/snnforge-gui-shortcut.png)

*Shortcuts in `mnist_resnet_2blocks_identity_projection.snn.jsonc`.*

A `Shortcut` adds the output of an earlier node to the output of the node right before it.

```text
{"name": "shortcut_1", "type": "Shortcut", "skip_from": "conv2d_1", "op": "Identity"}
```

- `skip_from`: the name of an earlier node

- `op`: `Identity`, `Conv2d` (default), `MaxPool2d`, or `AvgPool2d`

    - `Conv2d` takes `in_channels`, `out_channels`, `kernel_size` (1), `stride`, and `padding`.

    - `MaxPool2d` and `AvgPool2d` take `kernel_size` (1), `stride` (1), and `padding`.

- Both sides must have the same shape.

- Both sides must have passed the same number of weight layers (`Conv2d` or `Linear`) since the last neuron.

    - For example, when one `Conv2d` comes right before the shortcut, use `Identity` from a `Conv2d`, or `Conv2d` from a `Leaky`.

## Converting Files

`npx_cfg_convert.py` converts application files, using the Python selected in [Installation](npx-installation-manual-en.md).

```text
python3 npx_cfg_convert.py #(name).cfg         // old .cfg -> .snn.jsonc
python3 npx_cfg_convert.py #(name).snn.jsonc   // -> NIR (.nir), with zero weights
python3 npx_cfg_convert.py #(name).nir         // NIR -> .snn.jsonc
```

> The old `.cfg` format can no longer be trained directly.  
> Only the layers that snnForge supports are converted from [NIR](https://neuroir.org).
