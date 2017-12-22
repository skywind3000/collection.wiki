## crond.py

Yet another crond implementation in pure python. It's very handy and useful when you want a independent crond scheduler, or to prevent mingle with with posix crontab (eg, modifying crontab is inhibited in some NAS or Embedded Linux), or maybe you just want a crontab on windows.

Example of crontab.cfg:

```
# Edit this file to introduce tasks to be run by crond.py.
#
# Each task to run has to be defined through a single line
# indicating with different fields when the task will be run
# and what command to run for the task
#
# To define the time you can provide concrete values for
# minute (m), hour (h), day of month (dom), month (mon),
# and day of week (dow) or use '*' in these fields (for 'any').#
# Notice that tasks will be started based on the cron's system
# daemon's notion of time and timezones.
#
# Output of the crontab jobs (including errors) is sent through
# email to the user the crontab file belongs to (unless redirected).
#
# For example, you can run a backup of all your user accounts
# at 5 a.m every week with:
# 0 5 * * 1 tar -zcf /var/backups/home.tgz /home/
#
# For more information see the manual pages of crontab(5) and cron(8)
#
# m h  dom mon dow   command
15 9 * * 1-6    /home/skywind/script/svnback.sh inc
15 9 * * 0      /home/skywind/script/svnback.sh dump

#* * * * *      date >> /home/skywind/output.log
#0/3 * * * *    echo "JOB1" >> /home/skywind/output.log
#0/2 * * * *    echo "JOB2" >> /home/skywind/output.log
#0/7 * * * *    echo "JOB3" >> /home/skywind/output.log
#48 22 * 10 1   echo "monday" >> /home/skywind/output.log
@reboot         echo "REBOOT" >> /home/skywind/output.out
@shutdown       echo "SHUTDOWN" >> /home/skywind/output.log
```

usage:

```Shell
$ python crond.py -f crontab.cfg -l /var/log/crontab.log
```

## youdao.py

- Read & lookup words with `YoudaoDict`'s builtin database (`dicten.db`/`dictcn.db` from YoudaoDict 4.4). 
- Read & lookup words in `.LMS`/`.GVD` format (WenQuXing, 文曲星词典格式）. 
- Dump word list in `.WTB` (WeiQuXing Word List）.


## gobang.py

A terminal gobang game with artificial intelligence in 900 lines

```text
<ROUND 6>
  A B C D E F G H I J K L M N O
A . . . . . . . . . . . . . . .
B . . . . . . . . . . . . . . .
C . . . . . . . . . . . . . . .
D . . . . . . . . . . . . . . .
E . . . . . . . . . . . . . . .
F . . . . . . . . X . . . . . .
G . . . . . . X O O O O X . . .
H . . . . . . O O X . . . . . .
I . . . . . . . X X . . . . . .
J . . . . . . . . . . . . . . .
K . . . . . . . . . . . . . . .
L . . . . . . . . . . . . . . .
M . . . . . . . . . . . . . . .
N . . . . . . . . . . . . . . .
O . . . . . . . . . . . . . . .
Your move (u:undo, q:quit): if
```

## terminal.py

Open a new terminal window and execute some commands

Windows: open a new cmd window to execute command and pause after finish

	python terminal.py --wait dir d:\

Ubuntu: open a new window (xterm by default) to execute command

	python terminal.py --wait ls -la
	
Ubuntu: open a new gnome-terminal to execute command

	python terminal.py -m gnome-terminal --wait ls -la

Mac OS X: Open a new Terminal.app window to execute command:

	python terminal.py --wait ls -la

Cygwin: open cygwin bash window in win32:

	python terminal.py --wait -c c:\cygwin -m bash ls -la

Cygwin: open cmd window to run win32 command from cygwin:

	python terminal.py --wait -m cmd dir

## cavemake.py

Random terrain generation.

```
########################################################################
########################################################################
##########################################################..#####..#####
##########################################################.....###.#####
##########################################..############........#..#####
######################..###############............................#####
######################..########..........######.##.####.####.......####
######################.########.......#..#####################......####
########..###########..#####.....#######..####################.......###
########..############.###.....#########...###################....##...#
########..############.###....##########..##########..#######.....###..#
########..############.###........##.##...#########....##.........###..#
#######...############..##................##########..........##...###.#
######...#############.###..####.###.......##########..##########...##.#
######....###..######......#########.........#####################.....#
######.............#......##########..........####################.....#
#######....#####.........###########..####.......###################...#
#########.#######.......#####################.....########.########...##
###################.....######################........................##
####################....################################################
########################################################################
```

## gamelevel.py

generate random game level

```
################################            ################################
################################            ################################
################################            ################################
##################..############            ################################
##################...###########            # ... #####.####################
##################...C##########            ## XC ###....########..#########
########BOSS #####.....#########            ##..#####...######### C ####...#
########..########........##..##            ##..######..#########...#### XC
########.############..........#            #...######...#########..###...##
#######...###########...### XC #            # C #######..#########...##...##
######......#########..######..#            ##.########..#########. XC ...##
#######.......#####....#########            ##.########...########... C ..##
#########..............#########            #..#######..  C #####.........##
##....####...C.....#############            # C ####........###.....####..##
#..................#############            #.######.............#######..##
##.................#############            #.##.##.............########..##
## C .#...........##############            #........###........########...#
###..###...........#############            #.......#####.......#######...##
###..###......#........#########            #......#######.....#########..##
########.....###..#. XC ########            #...C..#######.....#########.###
###########..###.###.....#######            #......#######...###########.###
###########..###.#####....######            ##.....########..###########.###
##########...##..######...######            ###..#######.##..###########..##
#########.......#######...######            ##..#######..##.###########.C.##
#########.......#######...######            #...#######.C##.##########...###
#########......#######.....#####            #..C#######......####C###....###
#########C.....#######  C ######            ###########........##........###
########........#######...######            ##########....##...##........###
###............########...######            ##########..#####..##.........##
##............########....######            ####### BOSS ####C.###.C.....C##
####....####.##########...######            #########..######..####...######
###################### IN ######            ###################### IN ######

```

