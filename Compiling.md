## Dependencies

This project uses [wx](http://erlang.org/doc/apps/wx/chapter.html), the Erlang binding of wxWidgets.  
Thus, you must have [built Erlang/OTP with wxWidgets](http://erlang.org/doc/installation_guide/INSTALL.html#Advanced-configuration-and-build-of-ErlangOTP_Building_Building-with-wxErlang). This is usually done by default, unless you are running an outdated Erlang/OTP distribution (or Operative System).

## Compiling

To compile the release version of the project, execute the following command:
```
make
```
This should create a file `cauder.sh` in the your directory.  

To start the application, simply execute this script:
```
./cauder.sh
```
If everything goes well, a graphical interface will appear on your screen:

![GUI screenshot](https://github.com/mistupv/cauder/blob/screens/cauder.png?raw=true)

If a message similar to `-bash: ./cauder.sh: Permission denied` appears, use the following command to give permissions:
```
chmod +x cauder.sh
```
