---
layout: default
title: IDE Setup
---

# IDE Setup

An IDE is required to browse, edit, and manage Bank of Z source code. Bank of Z supports IBM Bob Premium Package for Z and Visual Studio Code. Both environments support the development workflows described in the documentation.

IDE setup is independent of your chosen deployment workflow. Complete this setup before continuing your deployment tooling.

## Prerequisites

Java 21 is required to run the IDE and its embedded tooling.

Install IBM Semeru Runtime for Java 21 or later, and then verify the installation:

```bash
java -version
```

## Install the required extensions

Bank of Z lists its required extensions in [`.vscode/extensions.json`](../../../../.vscode/extensions.json) as workspace recommendations. VS Code and IBM Bob Premium Package for Z both read this file, and they install extensions from whichever marketplace your IDE is configured to use. That can be the public marketplace, Open VSX, or a private marketplace hosted by your organization.

1. Open the Bank of Z repository folder in your IDE.
2. When prompted to install the recommended extensions, select **Install**. If you don't see the prompt, open the Command Palette and run **Extensions: Show Recommended Extensions**, or run **Extensions: Install Workspace Recommended Extensions**.
3. In the **Extensions** view, filter by `@recommended` and confirm that every extension in the following table is installed and enabled.

If your organization restricts which extensions can be installed, ask your administrator to make the extensions in the following table available in your marketplace. If an extension is missing from your marketplace, the IDE doesn't install it and doesn't show an error.

### Extensions

| Extension | Extension ID | Description | VS Code Marketplace | Open VSX | VSIX |
|-----------|--------------|-------------|---------------------|----------|------|
| Zowe Explorer | `Zowe.vscode-extension-for-zowe` | Access z/OS data sets, USS files, and jobs. | [Link](https://marketplace.visualstudio.com/items?itemName=Zowe.vscode-extension-for-zowe) | [Link](https://open-vsx.org/extension/Zowe/vscode-extension-for-zowe) | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/Zowe/vsextensions/vscode-extension-for-zowe/latest/vspackage) |
| Zowe CICS Explorer | `Zowe.cics-extension-for-zowe` | Browse and manage CICS resources. | [Link](https://marketplace.visualstudio.com/items?itemName=Zowe.cics-extension-for-zowe) | [Link](https://open-vsx.org/extension/Zowe/cics-extension-for-zowe) | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/Zowe/vsextensions/cics-extension-for-zowe/latest/vspackage) |
| IBM Z Open Editor | `IBM.zopeneditor` | Language support for COBOL, PL/I, HLASM, and JCL. | [Link](https://marketplace.visualstudio.com/items?itemName=IBM.zopeneditor) | [Link](https://open-vsx.org/extension/IBM/zopeneditor) | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/IBM/vsextensions/zopeneditor/latest/vspackage) |
| IBM Z Open Debug | `IBM.zopendebug` | Debug z/OS applications. | [Link](https://marketplace.visualstudio.com/items?itemName=IBM.zopendebug) | [Link](https://open-vsx.org/extension/IBM/zopendebug) | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/IBM/vsextensions/zopendebug/latest/vspackage) |
| IBM Compiled Code Coverage | `IBM.compiledcodecoverage` | Code coverage for compiled z/OS programs. | [Link](https://marketplace.visualstudio.com/items?itemName=IBM.compiledcodecoverage) | [Link](https://open-vsx.org/extension/IBM/compiledcodecoverage) | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/IBM/vsextensions/compiledcodecoverage/latest/vspackage) |
| IBM CICS Interdependency Analyzer Extension for Zowe Explorer | `IBM.cics-ia-extension-for-zowe` | CICS application and resource analysis. | [Link](https://marketplace.visualstudio.com/items?itemName=IBM.cics-ia-extension-for-zowe) | N/A | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/IBM/vsextensions/cics-ia-extension-for-zowe/latest/vspackage) |
| IBM IMS Explorer for VS Code | `IBM.ims-explorer-for-vscode` | IMS application development support. | [Link](https://marketplace.visualstudio.com/items?itemName=IBM.ims-explorer-for-vscode) | [Link](https://open-vsx.org/extension/IBM/ims-explorer-for-vscode) | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/IBM/vsextensions/ims-explorer-for-vscode/latest/vspackage) |
| IBM Db2 for z/OS Developer Extension | `IBM.db2forzosdeveloperextension` | Db2 development and SQL tooling. | [Link](https://marketplace.visualstudio.com/items?itemName=IBM.db2forzosdeveloperextension) | [Link](https://open-vsx.org/extension/IBM/db2forzosdeveloperextension) | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/IBM/vsextensions/db2forzosdeveloperextension/latest/vspackage) |
| IBM z/OS Connect development tools | `IBM.ibm-zosconnect` | API development and management for z/OS Connect. | [Link](https://marketplace.visualstudio.com/items?itemName=IBM.ibm-zosconnect) | N/A | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/IBM/vsextensions/ibm-zosconnect/latest/vspackage) |
| IBM TAZ Early Development Testing | `IBM.taz-edt-extension` | Test automation and early development testing. | [Link](https://marketplace.visualstudio.com/items?itemName=IBM.taz-edt-extension) | [Link](https://open-vsx.org/extension/IBM/taz-edt-extension) | [Link](https://marketplace.visualstudio.com/_apis/public/gallery/publishers/IBM/vsextensions/taz-edt-extension/latest/vspackage) |

The IBM Developer for z/OS Enterprise Edition (IDzEE) Extension Pack members (Z Open Editor, Z Open Debug, and Compiled Code Coverage) are listed individually rather than as the pack.

**Note:** For IBM MQ there is no IBM extension in the VS Code Marketplace. See the [IBM MQ Console extension](https://community.ibm.com/community/user/blogs/dorothy-quincy/2026/05/08/ibm-mq-console-extension) available from the `ibm-messaging` GitHub group.

**Note:** Not every extension is published to every marketplace. For example, the IBM CICS Interdependency Analyzer and IBM z/OS Connect extensions are not available in Open VSX. If you use IBM Bob Premium Package for Z and an extension is unavailable in your marketplace, install it manually from a VSIX file.

## Install an extension manually

Use this option if an extension isn't available in your configured marketplace. Your administrator or the extension publisher can supply a VSIX file.

1. Open the **Extensions** view.
2. Select **More Actions (…)** → **Install from VSIX…**
3. Browse to the VSIX file and complete the installation.

## Verify the IDE configuration

After completing the installation:

1. Launch your development environment.
2. Confirm all required extensions are installed and enabled.
3. Open the Bank of Z repository and confirm that the workspace tasks are available from **Terminal** → **Run Task**.

## Next steps

Continue to [Zowe Profile Setup](zowe-profile-setup.html) to configure connectivity to your z/OS system.
