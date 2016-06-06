Just Another .Net - Cef3 Bridge

**Steps**
 1. Extract original Cef3

 2. Do Patch with BridgeBuilder

 3. Lets build it. 

**CefBridge is under construction,**
**not stable APIs**

***Latest Original Cef*** see
http://opensource.spotify.com/cefbuilds/index.html


Cef 3.2704 NOT run on Windows Vista
 
CEF 3.2623.1399.g64e2fe1 (Chromium 49.0.2623.110) Win32
built with VS2015 ->ok  (May 2016)


CEF CEF 3.2623.1395.g3034273 (Chromium 49.0.2623.87) Win32
built with VS2015 ->ok  (March 2016)

CEF 3.2526.1366.g8617e7c (Chromium 47.0.2526.80) Win32
built with VS2015 ->ok  (Feb 2016)


CEF 3.2454 (Sep 2015)
built with VS2015 -> ok 



-----
CEF 3.2526.1366.g8617e7c (Chromium 47.0.2526.80) Win32
built with VS2010 ->ok  (Feb 2016)

but *** must suppress following warning

libcef_dll_wrapper
4481;

cefsimple
4481;4510;4610;

cefclient
4481;4510;4610;
