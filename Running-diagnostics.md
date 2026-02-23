# Diagnostics tool

<img width="972" height="721" alt="Scherm­afbeelding 2026-02-23 om 14 30 23" src="https://github.com/user-attachments/assets/03d6da3d-2e78-4e10-a80b-bc2373d51356" />


The underlying Apple Protocols library has a diagnostics tool for seeing which messages are being send to the device. As the Homey app uses the same library and sends the same messages, this tool can be helpful for finding issues.

## Requirements

- A laptop / pc.
- Some basic knowledge on how to work the the terminal.

## Download

Find the correct executable for your system over at https://bmcdn.nl/apple-protocols-diagnostics/ and download it. The executables are not signed and your system may complain.

## Running

### Step 1

- Open the Terminal application on your system.
- Navigate to your downloads folder, on macOS this is `cd ~/Downloads`.

### Step 2

- Run the diagnostics tool, on macOS this is `./ap-diagnostics-macos-arm64`.
- Choose a test to run.

<img width="972" height="721" alt="image" src="https://github.com/user-attachments/assets/c47255ce-6a1b-4739-b882-dcea3d302ad2" />

### Step 3

- After running the tool, two files are generated `error.log` and `output.log`, these files can be shared with Bas.