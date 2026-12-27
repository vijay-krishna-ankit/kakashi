# Kakashi

<img src="assets/icon.png" alt="Kakashi app icon" width="180">

The logo is an homage to Kakashi Hatake from *Naruto*.

Kakashi is a lightweight Windows file transfer utility in development, built with Rust and Slint. Named after the Copy Ninja, it aims to make copying and moving files clear, dependable, and easy to control, particularly when working with USB drives.

## What Kakashi aims to do

- Provide a responsive transfer queue with progress, pause, cancellation, conflict choices, and useful error reporting.
- Protect existing files and handle interruptions carefully, with optional copy verification and recovery of unfinished work.
- Keep resource usage low while measuring actual transfer times and stalls across different drives.
- Integrate with Windows Explorer for supported copy and move operations, while leaving unsupported operations to Windows.

The initial target is Windows 11 x64, with Windows 10 22H2 x64 compatibility testing. Local disks and removable drives are the first priority; Explorer integration and automatic handling are subject to feasibility testing.

## Project status

Kakashi is in the planning stage. The capabilities above are goals, not completed features. The development plan and user stories are in [docs/project-management](docs/project-management/).

## License

Kakashi is available under the [GNU General Public License v3.0](LICENSE) (GPL-3.0-only).
