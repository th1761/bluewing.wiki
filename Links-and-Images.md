Here's a google docs [document](https://docs.google.com/document/d/1vxHIS313ypn81I6N0siXYMWxyl-DLFoLu8Zz-Vhfhak).

Here's a docx in Dropbox: [Overview](https://www.dropbox.com/s/u0epyemnn2p3nqt/SfxRt%20User%20Guide.docx?dl=0)

Here's a pdf in the repository:
[Overview](https://github.com/th1761/bluewing/blob/master/Overview/Liveline%20Overview.pdf),
and in Dropbox:
[Overview](https://www.dropbox.com/s/d3sg2tq8ikxg6c2/Liveline%20Overview.pdf?dl=0&m=)

Here's a wiki page converted from docx using

`pandoc "SfxRt User Guide.docx" -o SfxRt_User_Guide.md -s --extract-media=SfxRt_User_Guide_media`

with lots of manual intervention to get the images uploaded and linked correctly.
See pandoc.org for details.

[[SfxRt User Guide|SfxRt User Guide]]

Here's a link to a page I created in a subfolder of the wiki using the repository:  [Topic1](topic1/Topic1Home.md)

[topic1](/topic1/Topic1Home)

[[first topic - top level | Topic1Home2]]

You can use a local repository to put md pages into a folder hierarchy, but they
still have a flat name (not a path) you link to, so md files have to have unique names,
even if they are in subfolders of the wiki.

[[first topic - in folder | Topic1Home]]

***

Images can live in the repository, or in the wiki's repository.  Web GUI can't show images or directory structure of wiki repository - need to clone it locally, where you can create structure.  To reference wiki image, need to use the double-square-bracket notation, e.g. 

`[[/images/SfxRt_User_Guide/image1.png|my image]]`

instead of

`![](/images/SfxRt_User_Guide/image1.png)`

HTML-format reference with size override:
 
<img src="https://github.com/th1761/bluewing/wiki/images/SfxRt_User_Guide/image1.png" width="100">

***

We can commit to and show images from the repository:
[[https://github.com/th1761/bluewing/blob/master/Overview/Camera%20Delays%20190110%20tph.png]]