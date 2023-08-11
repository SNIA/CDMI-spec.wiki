CDMI containers (and data objects) can have metadata attached to indicate if they are a junction in a namespace, and to indicate if a given namespace entity is exported via other identifiers/access methods.

Definitions:

## Namespace

Definition from SNIA Dictionary - https://www.snia.org/education/online-dictionary/term/namespace

> [General] A domain of identifiers.
>
> [File System] The set of valid names recognized by a [file system](https://www.snia.org/education/online-dictionary/term/file-system).
>
> [Management] In [CIM](https://www.snia.org/education/online-dictionary/term/cim) and [WBEM](https://www.snia.org/education/online-dictionary/term/wbem), a collection of object definitions and instances that are logically consistent.
>
> [NVMe] Formatted non-volatile storage that may be accessed by a host.
> For example, an NVMe namespace may contain logical blocks for storing data or key-value pairs for storing data.

## Junction

Definition from NetApp - https://kb.netapp.com/onprem/ontap/da/NAS/What_are_junction_paths%3F

> A junction is formed when a volume is mounted to a mount point below the root, and is used to create a file-system tree.

## Overlay

Also called "Union Mount" file systems.

Definition from Linux Kernel - https://docs.kernel.org/filesystems/overlayfs.html

> An overlay filesystem combines two filesystems - an 'upper' filesystem and a 'lower' filesystem. When a name exists in both filesystems, the object in the 'upper' filesystem is visible while the object in the 'lower' filesystem is either hidden or, in the case of directories, merged with the 'upper' object.


