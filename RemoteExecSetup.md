## Server side

    $ exec <>3 out <>4 log  # opened read-write (otherwise a call to open blocks)
    $ tail -f in | sas92 -stdio 1>&3 2>&4 &  # kill % to terminate
    $ while true; do
          nc -l -p 54536 > in;
      done

## Client (Windows) side

    > opt\putty\PLINK.EXE -N -i Documents\id_rsa.ppk -L 127.0.0.1:54536:server:54536 username@server
    > opt\nc\nc.exe localhost 54536