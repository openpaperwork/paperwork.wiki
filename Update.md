### v0.1 (stable) to v0.2 (unstable)

#### Debian/Ubuntu/whatever

    $ sudo apt-get install zlib1g-dev libjpeg-dev libblas-dev libatlas-dev liblapack-dev gfortran g++
    $ sudo pip install numpy scikit-learn
    $ git clone https://github.com/jflesch/paperwork.git
    $ cd paperwork
    $ git checkout unstable
    $ sudo python ./setup.py install

### old unstable to latest unstable

    $ cd paperwork
    $ git pull
    $ sudo python ./setup.py install

