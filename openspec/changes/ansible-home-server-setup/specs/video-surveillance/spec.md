## ADDED Requirements

### Requirement: Frigate container
The playbook SHALL deploy Frigate from the official container image.

#### Scenario: Frigate is running
- **WHEN** the `video-surveillance` role has run
- **THEN** the Frigate container is running and its web interface answers

### Requirement: Object detection on the CPU
Frigate SHALL use object detection by OpenVINO on the CPU.

#### Scenario: Detection runs without a GPU
- **WHEN** Frigate starts on a host without a GPU
- **THEN** object detection runs with OpenVINO on the CPU

### Requirement: Cameras through the NVR
Cameras SHALL be reached only through the NVR, using ONVIF and RTSP addresses taken from inventory variables.

#### Scenario: Cameras are configured
- **WHEN** the `video-surveillance` role has run with the camera list set in the inventory
- **THEN** Frigate shows one entry for each configured camera

### Requirement: Camera streams
Each camera SHALL have a main stream and a substream, with their resolutions taken from variables.

#### Scenario: Default resolutions
- **WHEN** the stream resolutions are left at their defaults
- **THEN** each camera uses a 1080p main stream and a 720p substream

### Requirement: Camera count is variable
The number of cameras SHALL be defined only by the camera list in the inventory.

#### Scenario: Cameras are added
- **WHEN** the camera list is extended from four to six entries and the role runs again
- **THEN** Frigate shows six cameras
