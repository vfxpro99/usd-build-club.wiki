
-- how to install python
-- how to install virtualenv

git checkout dev

pip install PySide2
pip install pyopengl



Create the virtual env. Copy your Python's include directory, and the libs directory into the virtual environment such that they are siblings to the Lib directory. Activate the virtual env, then follow the steps above.

python USD/build_scripts/build_usd.py -v $HOME/Projects/Pixar/BUILD/USD {--options}

hack the start script
import sys
sys.path.append(directory/containing/pxr and pyside2)

https://sveinbjorn.org/platypus
https://sveinbjorn.org/files/software/platypus.zip

copy everything but the USD SDK directories
