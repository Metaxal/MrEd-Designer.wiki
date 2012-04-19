== Developer's Documentation ==

=== Project structure ===
A mred-id% object is an abstraction of a widget.
From it, a widget can be created, or recreated if its properties have changed.

A mred-id% is created out of a mred-plugin% (a mred-id% factory).
Each plugin is a folder in the "widgets" folder.
They are loaded automatically on startup, and buttons in the main frame are created. Clicking on them instantiate a new mred-id% and its initial associated widget.

=== Scheme Modules and other Files ===

Some modules have tests at the bottom of the file.
Here is a description of the different modules:


====mreddesigner.ss====

Main file, that launches the project.

====hierarchy-frame.ss====

Defines the frame that contains the hierarchy widgets (which should be in a separate "hierarchy-widget.ss" file ?).
The hierarchy widget is now a hierarchical-list%, which was easier for me to use.

====property-frame.ss====

Defines the frame where the properties of a widget can be modified by the user.

====toolbox-frame.ss====

Among with other buttons, this frame contains the buttons of the plugins which are added automatically.

====controller.ss====

This module controls the general behavior of the application.
It sends signal to and receives signals from the 3 main frames: toolbox-frame, property-frame and hierarchy-frame.

====tooltip.ss====

Contains a tooltip%% mixin that can be applied to any subwindow<%> class.

====widgets.ss====

Defines several generic widgets.

====mreddesigner-properties-widget.ss====

Defines other useful generic widgets, like the list editor.
Should be merged with widget.ss?

====plugin.ss====

This is a generic (usable outside MrEd Designer) module that applies a given user procedure to a folder hierarchy.
Each folder is treated as a plugin.
The current-directory is parameterized to this folder, and the name of the folder is given as an argument to the user procedure.
A partial order sequence of the folders (plugins) can be given, as well as a list a of folders to omit.

====mred-plugin.ss====

Each widget is a plugin that belongs to the "widgets" folder.
This module loads the widgets with dynamic-require and makes a <code>mred-plugin%</code> object out of it.

This object contains several information, notably the initial property values of the widgets of this class.

====widgets====

This directory contains the widget plugins, that will be `dynamic-require'd on application startup.

The "widgets/load-preferences.ss" file contains the sequence order and the "don't load" definitions for the plugins.
Non listed plugins will be loaded after the others.

Each widget plugin folder must contain a widget.ss file and two icons named icons/16x16.png and icons/24x24.png.
The widget.ss file must contain a <code>make-plugin</code> call.
Its last list of arguments are the definitions of the widget properties.

For more details on these arguments, see [[doc#Widget_Property_Fields|here]].

====properties.ss====

A "property" is the definition of a `(field value)' form that is given to the creation of a plugin widget with <code>new</code> (see the widget.ss files in the widget plugins).

Defines the classes that hold bits of properties.
A property is a property-field% that holds the name of the identifier field, and a property that holds a description of the associated value.
The property value is made of other properties.

====property-widgets.ss====

Transforms the property objects into widgets so that the user can modify them.
The widget values are synchronized with the properties.

The widget plugins only use the properties, and not the property-widgets.

====preview-widgets.ss====

Almost abandoned file. Should be merged with mred-id.ss?

====default-values.ss====

Contains definitions of useful properties, like fonts, image-labels, etc., that can be used in widget plugins.

====mred-id.ss====

Because it is not possible to modify the values of a ('widget after its creation, it has to be recreated each time a value changes.
A mred-id% object contains the properties corresponding to the widget definition.
It is thus the "model" of the visual widget.

====code-write.ss====

Generic code writer. 
It is a serializer/deserializer that outputs constructor code instead of simple data.
For example, a class that inherits the code-write%% mixin can declare fields that will be code-writable, with:
<code>(code-fields x)</code>
A class can also redefine its output constructor code.

This module is used to write template and project files.

The name "code-write" is misleading because it does not write anything, it merely returns scheme data.
Writing it to a file is up to the user.

====code-generation.ss====

Contains the function to write the generated code from a project.
How widget code is generated is defined in mred-id.ss, and uses values defined in the widget.ss of the plugins.

====templates.ss====

Defines the functions to manage template files.
A template is like a user project file, but where the root node is not a project%, but any kind of widget.
A template can be inserted several times in the current project under the selected node (if the parent-classes match).
Ids are renamed if necessary to avoid duplicates.

Cut/Copy/Paste and projects are implemented in terms of templates.

====template-load.ss====

Templates are loaded by this module.

====templates====

Contains the user template files.
There is normally no need to sneak in here.

====mreddesigner-misc.ss====

Contains several generic tools that are used in many of the modules.

Defines <code>define/provide</code> to avoid writing identifiers twice.

Contains also a <code>getter/setter</code> hygienic (? at least it uses <code>with-syntax</code>...) macro that eases the definition of getters and setters for class fields.

====mreddesigner-help.ss====

Contains callbacks for the Help menu.

====graph-editor====

This folder contains code by Peter Ivanyi for editing callbacks of the user widgets (buttons, check-boxes, etc.).
It has not yet been integrated in MrEd Designer 3 but will be soon, hopefully.

====project-manager.ss====

This file is for internal purposes only (cleaning the project, deleting non-useful files, etc.).
Warning: some functions may delete the svn folders. Use with caution!

====tests====

This folder contains tests for projects and generated code.

