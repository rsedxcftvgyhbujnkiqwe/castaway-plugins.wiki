[![Weapon Reverts Plugin](https://github.com/user-attachments/assets/e010c79e-ebe2-41fb-838e-6398b9de5a6b)](https://www.youtube.com/watch?v=HWenueVOXZ0)
(Clicking on the image leads to the Weapon Reverts YouTube Video)

> ## Contents
> - [List of Translators for the Weapon Reverts Plugin](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Localization-Translation-Credits#list-of-translators-for-the-weapon-reverts-plugin)
> - [Checking for Localization Errors and Problems](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Localization-Translation-Credits#checking-for-localization-errors-and-problems)
> - [See also](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Localization-Translation-Credits#see-also)

## List of Translators for the Weapon Reverts Plugin
See [this folder](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/tree/master/translations) for the localization files. You may also see the names of translators in each localization file (reverts.phrases.txt)

The base language for all translations is the [English reverts.phrases.txt file](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/translations/reverts.phrases.txt)

### Translators
* Simplified Chinese (chi)
	* [Eric Zhang](https://github.com/EricZhang456)
		* https://steamcommunity.com/id/ericzhang456/
* Traditional Chinese (zho)
	* [Villy](https://github.com/villyvilly)
		* https://steamcommunity.com/id/villyvilly/
		* https://www.youtube.com/@VillyVilly
* Finnish (fi)
	* [huutti](https://github.com/haaksirikko)
		* https://steamcommunity.com/id/reactos/
* Polish (pl)
	* [Employedcamel](https://github.com/employedcamel)
		* https://steamcommunity.com/id/djhazel/
* French (fr)
	* [Brolunite](https://github.com/Brolunite)
		* https://steamcommunity.com/id/brolunite/

## Checking for Localization Errors and Problems
In the repository, there is a Python script called [check-translations.py](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/blob/master/check-translations.py) which was created by [Eric Zhang](https://github.com/EricZhang456). This script automatically checks for any problems with the localization files when compared to the base English `reverts.phrases.txt`.

This Python script is useful, but it requires some set-up to get working first.

On Windows, you need to first download and install [Python](https://www.python.org/downloads/) first. Just click the yellow Download button to begin.

After you installed Python, you then need to copy (clone) the repository. If you are a newbie, using GitHub Desktop would do, but if you just wanted to quickly check if there are any problems, you can just download it by pressing `<> Code` then `Download ZIP`. Extract it somewhere on your computer.

Once you have the repository stored on your computer, go to the repository's folder then press `SHIFT` and `right click` to open the context menu, then click on `Open command window here`. Alternatively, you can use `CTRL+R`, `cmd`, then navigate to that folder, or click on the address bar in the Explorer and type `cmd` to open up the Command Prompt.

Regardless of how you opened the Command Prompt, you then need to type the following:
1. Check if you have Python installed correctly by typing `py --version`. The output should be something like `Python 3.13.5`.
2. Check if you have Python's PIP installed correctly by typing `py -m pip --version`. Output should look like `pip 25.1.1 from C:\<some file path here> (python 3.13)`
3. Now install the dependencies needed for the Python script. Type out `py -m pip install vdf`. After VDF is done installing, type `-m pip install GitPython`. Their outputs should look like:
```
C:\<file path here...>\castaway-plugins>py -m pip install vdf
Collecting vdf
  Downloading vdf-3.4-py2.py3-none-any.whl.metadata (6.0 kB)
Downloading vdf-3.4-py2.py3-none-any.whl (10 kB)
Installing collected packages: vdf
Successfully installed vdf-3.4

C:\<file path here...>\castaway-plugins>py -m pip install GitPython
Collecting GitPython
  Downloading gitpython-3.1.45-py3-none-any.whl.metadata (13 kB)
Collecting gitdb<5,>=4.0.1 (from GitPython)
  Downloading gitdb-4.0.12-py3-none-any.whl.metadata (1.2 kB)
Collecting smmap<6,>=3.0.1 (from gitdb<5,>=4.0.1->GitPython)
  Downloading smmap-5.0.2-py3-none-any.whl.metadata (4.3 kB)
Downloading gitpython-3.1.45-py3-none-any.whl (208 kB)
Downloading gitdb-4.0.12-py3-none-any.whl (62 kB)
Downloading smmap-5.0.2-py3-none-any.whl (24 kB)
Installing collected packages: smmap, gitdb, GitPython
Successfully installed GitPython-3.1.45 gitdb-4.0.12 smmap-5.0.2
```
4. After both the VDF and GitPython packages were successfully installed, type `py check-translations.py` to use the Python script.
A sample output of the Python script would look like:
```
Problems for Chinese (Simplified):
- Key REVERT_MOONSHOT_ENABLED doesn't exist for Chinese (Simplified)
- Key REVERT_MOONSHOT_DISABLED doesn't exist for Chinese (Simplified)
- Key REVERT_MENU_TOGGLE_MOONSHOT doesn't exist for Chinese (Simplified)
- Key REVERT_MOONSHOT_MESSAGE doesn't exist for Chinese (Simplified)
- Key cowmangler doesn't exist for Chinese (Simplified)
- Key Atomizer_PreBM doesn't exist for Chinese (Simplified)
...
- Key Sleeper_PreGM doesn't exist for Chinese (Simplified)
- Key Sleeper_Release doesn't exist for Chinese (Simplified)
- Key Pocket_PreBM was changed from commit 3805604
- Key Sleeper_PreBM was changed from commit 3805604

Problems for Finnish:
- Key RocketJmp_Pre2011 doesn't exist for Finnish
- Key RocketJmp_Oct2010 doesn't exist for Finnish
- Key StkJumper_Pre2011 doesn't exist for Finnish
- Key StkJumper_ReleaseDay2 doesn't exist for Finnish

Problems for French:
No problems for French
...
```
5. Once you have done steps 1 to 3, you only need to do open the Command Prompt again and then do step 4 to check for problems with localization files from now on.
6. If there are any problems, Google is your friend here.

## See also
* [Weapon Reverts Plugin Changelog](https://github.com/rsedxcftvgyhbujnkiqwe/castaway-plugins/wiki/Weapon-Reverts-Changelog)