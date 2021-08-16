From Carl:

I suggest starting [here](http://www.eas.slu.edu/People/LZhu/home.html), and seeing if it works. If the basic compilation and example works, then we can identify how to calculate the full database using fk.pl

[Here's the script](http://www.eas.slu.edu/People/LZhu/home.html) we use at UAF, but it involves lots of rsync and multiple directories. It can take a day or so to calculate something like 1 km spacing (1 to 1000) and sources from 1 km depth to 200 km depth. I suspect that UT has something that is way better.

A major decision is the number of points to use in fk -- this will depend on the target frequencies.

If you encounter ANY issues, please email all. Part of the goal is to imagine a new user trying to set up an fk database. We want this to be easy, since we are counting on this for mtuq.