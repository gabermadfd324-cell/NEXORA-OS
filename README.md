# NEXORA OS

NEXORA OS is a Debian-based, 64-bit live Linux distribution focused on gaming and everyday desktop use.

## Build the ISO

The repository includes a GitHub Actions workflow that builds a bootable hybrid ISO on an Ubuntu runner.

1. Open **Actions** in this repository.
2. Select **Build NEXORA OS ISO**.
3. Click **Run workflow**.
4. When the job finishes, open its run and download the `NEXORA-OS-ISO` artifact.

A build also starts automatically when files under the build configuration or workflow change on `main`.

## Included desktop and tools

- Debian 12 (Bookworm), amd64
- XFCE desktop and LightDM
- Firefox ESR, NetworkManager, audio support
- Mesa utilities, Vulkan tools, GameMode, MangoHud and Lutris where available in Debian repositories
- Live boot with persistence-ready Debian Live components

This is a first build configuration, not a claim of universal game compatibility. Steam is not preinstalled; users can install it after boot according to Debian's multi-arch and repository setup.

## Requirements

The ISO is intended for x86-64 PCs. Actual game performance and GPU support depend on hardware and drivers. Secure Boot support is not guaranteed.

## License

The build configuration is provided under the MIT License. Debian and included packages retain their own licenses.
