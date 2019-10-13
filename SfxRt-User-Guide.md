Using the SiloDataPlugin Node Plugin
====================================

Overview
--------

The SiloDataPlugin plugin node advertises several int, float, and string
AFields. The values in these fields come from a group in the silo, and
when field values change in the silo, the associated AField value
changes too.

The node's AFields are named I1, I2, I3 (int); F1, F2, F3 (float); and
S1, S2, S3 (string)

The silo group in which to lool is identified by another AField in the
node named SiloPath. This is a string that holds the full path name of
the silo group from which the node takes its values, e.g.
"misc/my\_data/data1". Here's a group named "data1" under a new
top=level group named "misc":

Double square brackets:

[[/images/SfxRt_User_Guide/image1.png|my image]]

Parentheses:

![](/images/SfxRt_User_Guide/image1.png)

Double square brackets top-level:

[[/images/SfxRt_User_Guide_image1.png|my image]]

Ref to image in repository:

![](https://github.com/th1761/bluewing/blob/master/Overview/SfxRt_User_Guide_media/media/image1.png)

Ref to image with size override:

<img src="https://github.com/th1761/bluewing/blob/master/Overview/SfxRt_User_Guide_media/media/image1.png" width="100">

A SiloDataPlugin node referencing looks like this:

![](SfxRt_User_Guide_media/media/image2.png)

{width="4.239583333333333in"
height="3.8333333333333335in"}

Note that unspecified fields have their default values.

If the silo path starts with "identity/", that means the rest of the
path is under the "config/identities/\<pc\>/" group for this PC, so you
can supply different values for different PCs. Here's a group named
"my\_data" whose"I1" and "s1" values have been specified for the "hp7"
PC:

![](SfxRt_User_Guide_media/media/image3.png){width="3.5104166666666665in"
height="4.65625in"}

The node referencing it looks like this:

![](SfxRt_User_Guide_media/media/image4.png){width="4.208333333333333in"
height="3.6979166666666665in"}

Add groups to the silo
----------------------

Create a new group somewhere in the silo. Inside add some fields with
specific types and names: int i1, i2, i3; double f1, f2, f3; string s1,
s2, s3. These fields must be named this way (note the lower case), but
all fields are optional -- you can include just those values you need,
and the others will be ignored.

Generally you can put a silo data group anywhere in the silo, except for
a few places. For example, the groups under the "data" group are assumed
to follow the format for DataNodeDataSilo class, with required "fade",
"transition", "source\_id", etc channels.

Add the plugin and specify the path
-----------------------------------

Add a PLUG node somewhere in the scene. Set the type of the PLUG node to
"SiloDataPlugin". Finally, set the "SiloPath" AField to the path to the
group in the silo. Click on the node again in the tree to refresh the
editor, and you should see the silo values reflected in the editor.
Change a value in the silo and click the node again, and you should see
the change in the editor.

Disconnecting and Reconnecting
------------------------------

If the connection to the silo server is lost, the previous values remain
in the AFields. When the connection is re-established, SailFx should
find the named group again, copy all the values into the AFields, and
continue monitoring for changes.

Changing SiloPath
-----------------

If you change the "SiloPath" AField to somewhere else, SailFx should
attempt the find the new path, copy the values, and continue watching
for changes.
