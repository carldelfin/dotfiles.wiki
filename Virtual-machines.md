I use QEMU/KVM to create virtual machines for testing things, including these dotfiles. The nomeclature is [a bit of a mess](https://serverfault.com/a/391932), but as far as I've understood things, [KVM](https://www.linux-kvm.org/page/Main_Page) or Kernel Virtual Machine is the virtualization technology in the Linux kernel, wheras [QEMU](https://www.qemu.org/) is a machine emulator and virtualizer that may use KVM. When used together, [KVM handles CPU and memory access while QEMU emulates other hardware resources](https://serverfault.com/a/208694). The following packages are installed:

* [qemu-system](https://packages.debian.org/bullseye/qemu-system) - Provides binaries for full system emulation.
* [libvirt-daemon-system](https://wiki.debian.org/libvirt) - Provides the libvirtd service.
* [libvirt-clients](https://wiki.debian.org/libvirt) - Command-line tools to manage virtual machines.
* [virt-manager](https://wiki.debian.org/libvirt) - GUI tool to manage virtual machines.
* [bridge-utils](https://wiki.debian.org/BridgeNetworkConnections) - Enables network sharing between host and virtual machine.