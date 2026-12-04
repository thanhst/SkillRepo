---
name: windows-app-distribution
description: Package and verify Windows desktop releases, including native C++ or .NET app dependencies, installer or portable distributions, Authenticode signatures, upgrades, and WinGet manifests.
---

# Windows app distribution

Identify the existing installer or portable layout, supported Windows versions, architectures, distribution channel, and compatibility needs. Use the project's current packaging tool and release identity when they satisfy those needs.

## Assemble the release

- Trace the inputs back to the exact built revision, platform, and configuration. Inventory EXEs, DLLs and runtime-loaded plugins, resources, localization, and architecture-specific dependencies. Check the installed application layout as well as import dependencies. Dynamic plugins and resource sidecars may be absent from an import table.
- For C++ and MFC, confirm the runtime strategy for the toolset and architecture. Test on a clean Windows machine, without Visual Studio or developer PATH entries. If shipping updated DLLs for an existing EXE, verify the actual supported EXE/DLL pair and ABI, even when the installer and linker succeed.
- For .NET or Windows App SDK, verify framework-dependent or self-contained settings, RID, and prerequisites. Check path and configuration handling under the install location with a standard user account.
- Match the channel to the actual package. A portable archive needs a predictable layout, an MSI or EXE installer needs working install and uninstall behavior, and MSIX requires a compatible identity and application model. Preserve the applicable upgrade identity, including the MSI upgrade path or the MSIX package name and publisher.
- Sign and timestamp the release according to the project's signing workflow. Verify signatures on the final deliverables, for example with `signtool verify /pa /v`. Compute checksums after signing. For WinGet, set the manifest architecture, installer type, URL, silent switches when applicable, and SHA-256 from the exact downloadable installer.

## Verify the package

Confirm fresh installation, first launch as a standard user, upgrade from a supported prior version with existing settings, and uninstall when relevant. Check that release notes and manifest versions match the package. Report which verification used the installed artifact and which checks were static. Keep publishing to the requested distribution channel and scope.

## References

- [Choose a Windows distribution path](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/choose-distribution-path)
- [Visual C++ Redistributable compatibility](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)
- [SignTool commands](https://learn.microsoft.com/en-us/windows/win32/seccrypto/signtool)
- [WinGet package manifest](https://learn.microsoft.com/en-us/windows/package-manager/package/manifest)
