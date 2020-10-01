# Welcome to the Ribbon NDAG Project Template

The NDAG Project template provides a set of tools and a directory structure for managing design project deliverables under source control.

The idea for this template came about when we started work on some OpenStack projects that required quite a bit of iterative development work on Heat templates and environment files for orchestrating our NFV solutions. We needed the ability to freeze releases of the templates as well as product configuration files for specific software versions and deployment environments while maintaining ongoing development for different environments and labs. This drove the need for a real source control solution and not just a shared folder for tracking and distribution.

Some of the tools in this set are pretty specific to Ribbon. For example, we provide a CSAR management utility to help designers and our customers work with CSAR orchestration archives for our own VNFM. 

Some tools are more generic. For example, we provide helper scripts to label a release or rebuild from a release label.

The tools are developed in Python or standard shell scripts. These *should* work on Linux, MacOS and Windows machines using [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10). There are no plans to port the tools to native Windows to run under the command prompt or Powershell. The shell scripts should work correctly under bash or zsh. The python scripts and packages require Python3 to be installed.