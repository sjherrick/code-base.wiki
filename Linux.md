# Linux

## Disk Usage

Top 5 folder usage in home partition

``du -a /home | sort -n -r | head -n 5``

## Ports Listening
``netstat -tulpn | grep LISTEN``