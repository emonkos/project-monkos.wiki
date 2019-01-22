
Yocto is used to build the Monk OS distribution.


# Getting the source code
All of Monk OS's source is available for you to start tinkering. Since Monk OS is a distro, it relies on may opensource component. And most of the source is fetched at the time of compilation by the Yocto build system. below step allow you to get the different layres used by Monk OS.

Since the layer are spread across different repos and also the layers needs to be selected based on the device, we are using **repo** tool from [**depot-tools**](https://www.chromium.org/developers/how-tos/depottools).
### Setting up repo tool
Clone the depot_tools repository:

`$ git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git`

Add depot_tools to the end of your PATH (you will probably want to put this in your ~/.bashrc or ~/.zshrc). Assuming you cloned depot_tools to /path/to/depot_tools:

`$ export PATH=$PATH:/path/to/depot_tools`

### Fetching the Monk OS Layers
`repo init -u https://gitlab.com/monkos/monkos-setup`

`repo sync`
