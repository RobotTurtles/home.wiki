To install OpenCV from scratch, you'll need to follow this guide:
http://www.pyimagesearch.com/2016/04/18/install-guide-raspberry-pi-3-raspbian-jessie-opencv-3/

Note, we *don't* install SIFT/SURF, so the make file should look like this:

`cmake -D CMAKE_BUILD_TYPE=RELEASE \`
    `-D CMAKE_INSTALL_PREFIX=/usr/local \`
    `-D INSTALL_PYTHON_EXAMPLES=ON \`
    `-D BUILD_EXAMPLES=ON ..`