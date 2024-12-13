Other little things one may be aware of:

* If you're missing tChecker, please download it [here](https://github.com/ticktac-project/tchecker/releases/tag/v0.8).
* Since the program uses colors in the cli, if you want to see them, please use a compatible terminal.
* Testing has been done on MacOS Sonoma 14.0 and 14.1 only. Should work also on other Unix-based OSs.
* On MacOS you need to install the ```coreutils``` package (this can be done with Homebrew).
* If on Unix systems the tool doesn't work, try launching it from a zsh shell (instead of a bash or other default shells).
* If you see as output something like ```printf: xxx: invalid number```, where xxx is a floating point number, please perform the following command in order to avoid such a warning:
```bash
  $ export LC_NUMERIC="en_US.UTF-8"
```
This will temporarily change the rules governing nonmonetary numeric formatting during the current shell session.

***

<a href="https://github.com/andreamanini98/TABEC/wiki/Summary-on-outputs">
    <button>Prev</button>
</a>