.. zephyr:code-sample:: webrtc_datachannel
   :name: libpeer WebRTC datachannel test

   Sample application for libpeer. Establishes a datachannel WebRTC
   connection using the https://sepfy.github.io service.

Overview
********

This sample demonstrates the use of libpeer by establishing a
datachannel WebRTC connection to the https://sepfy.github.io test
service.

Building and Running
********************

Build the sample application like this:

.. zephyr-app-commands::
   :zephyr-app: samples/libpeer_test
   :board: <board to use>
   :goals: build

Example building for :zephyr:board:`native_sim`:

.. zephyr-app-commands::
   :zephyr-app: samples/libpeer_test
   :board: native_sim
   :goals: build

Adjusting the application network configuration settings may be
necessary depending on your network setup.

Once the application is running, connect to the board serial terminal to
access the Zephyr shell and start the test with the `libpeer_test`
command, specifying a connection id, then follow the instructions to
start the peer in a browser:

.. code-block:: console
   libpeer_test <connection_id>
   [00:04:54.240,000] <inf> libpeer_test: Open https://sepfy.github.io/libpeer/?id=<connection_id> in a browser and click 'Connect'

**Note**: the outcome of the test depends on the WebRTC peer
application and the network setup. For the application used in this
example (https://sepfy.github.io/libpeer), it's recommended to disable
ICE host address obfuscation in the browser if both peers are in the
same LAN.
