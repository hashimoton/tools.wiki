# Algorithm


## Visualization

### Randomart

#### OpenSSH 5.1 release notes

http://lists.mindrot.org/pipermail/openssh-unix-dev/2008-July/026693.html

New features:

 * Introduce experimental SSH Fingerprint ASCII Visualisation to ssh(1)
   and ssh-keygen(1). Visual fingerprinnt display is controlled by a new
   ssh_config(5) option "VisualHostKey". The intent is to render
   SSH host keys in a visual form that is amenable to easy recall and
   rejection of changed host keys. This technique inspired by the
   graphical hash visualisation schemes known as "random art[*]", and
   by Dan Kaminsky's musings at 23C3 in Berlin.

   Fingerprint visualisation in is currently disabled by default, as the
   algorithm used to generate the random art is still subject to change.

   [*] "Hash Visualization: a New Technique to improve Real-World
       Security", Perrig A. and Song D., 1999, International Workshop on
       Cryptographic Techniques and E-Commerce (CrypTEC '99)
   http://sparrow.ece.cmu.edu/~adrian/projects/validation/validation.pdf

#### C implementation

https://github.com/lfam/randomart

#### Python implementation

https://github.com/ansemjo/randomart

#### Drunken Bishop analysis

http://www.dirk-loss.de/sshvis/drunken_bishop.pdf

#### Superuser.com Q&A

https://superuser.com/questions/22535/what-is-randomart-produced-by-ssh-keygen