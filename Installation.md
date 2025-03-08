# Installation
If downloaded via the Marketplace/FAB, installation is already done and the plugin should just be enabled via the “Plugins” menu (An engine restart will be required).

![3_Installation](https://github.com/user-attachments/assets/ce446092-dca5-4850-860c-5f9710e4dc2e)

For installing PaperZD as a “Project Plugin”, follow the same steps that on any plugin, simply add the plugin inside a folder called “Plugins” inside your project folder.

Installation of extensions can be performed by adding “Plugin Extensions”, which are intermediary plugins that give PaperZD the ability to manage other types of animation sources besides Paper2D. Due to the nature of these tools being external to the engine, said extensions cannot be provided in the marketplace and must be installed separately (More information in the “Adding support for custom animation sources” section).

### Important
For any project using C++ plugins, the user needs to be able to compile the projects. This requires having a valid VisualStudio and toolchain installations even on **Blueprint Only** projects.