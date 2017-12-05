## Dependencies

This project uses [wx](http://erlang.org/doc/apps/wx/chapter.html), the Erlang binding of wxWidgets.  
Therefore, you might have to [build Erlang/OTP with wxWidgets](http://erlang.org/doc/installation_guide/INSTALL.html#Advanced-configuration-and-build-of-ErlangOTP_Building_Building-with-wxErlang) if you did not in the past, but we recommend you to try to compile and execute the application first.


## Compiling

To compile the release version of the project, execute the following command:
```
make
```
This should create a file `rev-erlang.sh` in the your directory.  

To start the application, simply execute this script:
```
./rev-erlang.sh
```
If everything goes well, a graphical interface will appear on your screen:

![GUI screenshot](https://github.com/mistupv/rev-erlang/blob/screens/rev-erlang-init.png?raw=true)

If a message similar to `-bash: ./rev-erlang.sh: Permission denied` appears, use the following command to give permissions:
```
chmod +x rev-erlang.sh
```
