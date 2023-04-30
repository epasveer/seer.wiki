
Download the latest code using 'clone'.

    % git clone https://github.com/epasveer/seer

Setup cmake and build

    % cd seer/src
    % mkdir build
    % cd build
    % cmake ..

    % make seergdb

Some common cmake settings can be specified.

    % cmake -DCMAKE_BUILD_TYPE=Debug ..     # Debug release -g.
    % cmake -DCMAKE_BUILD_TYPE=Release ..   # Optimized release -O.
    % cmake -DCMAKE_CXX_FLAGS=-Wall ..      # With all compile warnings turned on.

Copy the Seer binary to your bin directory of choice. One of the below. May need
root access.

    % cd seer/src/build
    % cp seergdb ~/bin/seergdb
    % cp seergdb /usr/local/bin/seergdb
    % cp seergdb /usr/bin/seergdb
    % rehash

Or use the 'install' make target, which will usually copy it to /usr/local/bin.
May need root access.

    % cd seer/src/build
    % sudo make install

For Debian based releases, you can use the normal tooling to build a .deb
package containing Seer. You need the `build-essential` package installed.

    % cd seer
    % dpkg-buildpackage

For building on MacOS, you most likely need to provide cmake the location of your Qt5 installation.
There's lots of info on the web. Here's one source.

https://stackoverflow.com/questions/18722329/cmake-does-not-find-qt-5-1-1

However, you can try one of these ways. The first manually specifies where the Qt5 is installed. The second asks **brew**.

    % cmake -DCMAKE_PREFIX_PATH=/usr/local/opt/qt5/ ..
    % cmake -DCMAKE_PREFIX_PATH=$(brew --prefix qt5) ..

