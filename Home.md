Welcome to the Unix-and-Shell-Programming-16CS33-Assignment wiki!

COMMAND NAME: vdir
OPTIONS: d , D , f , F , g

1) vdir -d
   DESCRIPTION:-Lists out the directories themselves but not their contents of it.
   IMAGE LINK:-https://www.dropbox.com/s/f4pe7cnzvwhpsul/vdir%20-d.jpeg?dl=0
   EXPLANATION OF OUTPUT:-List directory entries instead of contents, and do not dereference symbolic links.
2) vdir -D
   DESCRIPTION:- --dired
                  generate output designed for Emacs' dired mode.
   IMAGE LINK:-https://www.dropbox.com/s/1r2phs5moa0rjnp/vdir%20-D%20%282%29.jpeg?dl=0
   EXPLANATION OF OUTPUT:-Gives the  permission of file and shows the DIRED OPTIONS.
3) vdir -f
   DESCRIPTION:-do not sort, enable -aU, disable -ls --color.
   IMAGE LINK:-https://www.dropbox.com/s/xoykvgn45pwilh1/vdir%20-f%20%282%29.jpeg?dl=0
   EXPLANATION OF OUTPUT:-The (.) before the filename indicates that its a directory file.
                          The rest of the files are ordinary files.
4) vdir -F
   DESCRIPTION:- --classify
                 append indicator (one of */=>@|) to entries.
   IMAGE LINK:-https://www.dropbox.com/s/8vh88gjpuy8i1rb/vdir%20-F.jpeg?dl=0
   EXPLANATION OF OUTPUT:-Lists out the files with the permissions, owner name, time, file name and its path located.(/)
5) vdir -g
   DESCRIPTION:- like -l, but do not list owner
   IMAGE LINK:-https://www.dropbox.com/s/73kokg4jhu634q5/vdir%20-g.jpeg?dl=0
   EXPLANATION OF OUTPUT:-Lists out the files with permissions ,file name, time.