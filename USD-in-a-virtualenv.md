
# Python and virtualenv

Building USD in a virtualenv is most robust when the installation is completely self-contained and does not rely on globally available resources, such as a system installation of Python. A good way to achieve this is to install a version of Python in a non-global place, using an installer from [https://python.org](https://python.org). Install virtualenv, and USD's other prerequisites as follows:

```
pip install virtualenv
pip install PySide2
pip install pyopengl
```

# A virtualenv for USD

You will need to create a virtualenv once, and you will subsequently activate it whenever you wish use that environment for development or running usd tools.

## Creating the virtual env

I suggest naming the virtual env something like usd-20.05-env. Create it as follows:

```
cd /where/I/want/the/env
virtualenv usd-20.05-env
```

Activate it on mac or linux using the activate script.

```
source usd-20.05-env/bin/activate
```

Typing ```which python``` should allow you to verify that the python in use is within the usd-20.05-env directory hierarchy. Whenever you need to leave this environment you can either close your shell, or source the deactivate script.

Windows is similar, except there are batch files.

After your virtual environment is created, copy your Python's include directory, and the python library itself into the environment. On Mac, the python library is named ```libpython2.7.dylib``` or similar, depending on your Python version. The result should be

```
+--/ usd-20.05-env
   +--- ...
   +---/include
   +---/lib
       +--- ...
       +--- libpython2.7.dylib
```

Now that the environment has been created, set up, and activated, build USD.

```
python /path/to/USD/build_scripts/build_usd.py -v /path/to/usd-20.05-env
```

## Hack all the things

When the dust settles, you are almost done. Set PATH as instructed by the build output. Unfortunately virtualenvs completely ignore the PYTHONPATH environment variable. The last step therefore is to hack the scripts you want to use. For example, to run usdview, hack the usdview script as follows. Right after the import sys line, add

```
import sys
sys.path.append("/path/to/usd-20.05-env/lib/python")
```

## Next, packaging on Mac with Platypus.

https://sveinbjorn.org/platypus
https://sveinbjorn.org/files/software/platypus.zip

copy everything but the USD SDK directories
