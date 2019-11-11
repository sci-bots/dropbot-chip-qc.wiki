<!-- vim-markdown-toc GFM -->

* [Set up](#set-up)
    * [Install `mosquitto` MQTT broker](#install-mosquitto-mqtt-broker)
    * [Create Conda environment](#create-conda-environment)
    * [Clone `dropbot-chip-qc` repo](#clone-dropbot-chip-qc-repo)
* [Run test using Pyside2 UI](#run-test-using-pyside2-ui)

<!-- vim-markdown-toc -->

# Set up

## Install `mosquitto` MQTT broker

1. [Download `mosquitto` MQTT broker][mosquitto-dl]:  
    [![][img-mosquitto-dl]][mosquitto-dl]
2. Install Mosquitto **as a service**. This makes the broker automatically start with Windows and run in the background.
    ![][mosquitto-service]

## Create Conda environment

```sh
# `mock` is a `jupytext` requirement for Python < 3.
conda create -n db-chip-qc -c conda-forge -c sci-bots -c sci-bots/label/dropbot dropbot-chip-qc jupytext mock
```

## Clone `dropbot-chip-qc` repo

The QC test UI is currently started from a Jupyter notebook in [Jupytext `light` format][jupytext]. The easiest way to use the notebook is to clone the `dropbot-chip-qc` source repository.

```
git clone git@github.com:sci-bots/dropbot-chip-qc
```

# Run test using Pyside2 UI

1. _(optional)_ Verify `mosquitto.exe` service is running:
   ![][task-manager-mosquitto]
2. Launch DropBot monitor service with system tray icon:
  ![][dropbot-systray]
```sh
conda activate db-chip-qc
python -m dropbot_monitor.bin.systray
```
3. In another shell, activate the Conda environment and change into the cloned `dropbot-chip-qc` directory, e.g.:
```sh
conda activate db-chip-qc
cd dropbot-chip-qc
```
4. Launch notebook:
```sh
jupyter notebook ".\src\feat(gui) PySide2 Quality Control GUI.py"
```

[img-mosquitto-dl]: https://trello-attachments.s3.amazonaws.com/5a4e5802bd8b7c317195569d/5dc97db2bb96e1733ff0a083/c056e97a1fe90d8a872b59a453591d42/image.png
[mosquitto-dl]: https://mosquitto.org/download/
[mosquitto-service]: https://trello-attachments.s3.amazonaws.com/5a4e5802bd8b7c317195569d/5dc97db2bb96e1733ff0a083/eac0279766985d111f07138a9c7040a1/image.png
[task-manager-mosquitto]: https://trello-attachments.s3.amazonaws.com/5a4e5802bd8b7c317195569d/5dc97db2bb96e1733ff0a083/3657f8ced50c48e148167f2beddc5369/image.png
[jupytext]: https://github.com/mwouts/jupytext
[dropbot-systray]: https://trello-attachments.s3.amazonaws.com/5a4e5802bd8b7c317195569d/5dc97db2bb96e1733ff0a083/e8801501ee7699b8a3b9f96ee1502f9e/image.png
