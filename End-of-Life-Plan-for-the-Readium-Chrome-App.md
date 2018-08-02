### Introduction
As of August 2018, the Readium Chrome app is still available in the [Google Chrome store](https://chrome.google.com/webstore/detail/readium/fepbnnnkkadjhjahcafoaglimekefifl/support?hl=en-US) but the changes to Google's security policies have severely curtailed its functionality.  As a result, Readium has ceased to invest new development resources in the Chrome app.  Worse, this has also led to little work on the CloudReader as well other than fixing critical bugs.  Finally, we have begun work on "Readium Web" which comprises saving the essential bits of the ReadiumJS stack and adding interfaces, cleaning up library management, etc.

As a result, the time has come to formally "end of life" the Chrome app.  More broadly, what we need to do is

* Freeze the ReadiumJS repos (readium-js-viewer, readium-js, readium-shared-js and readium-cfi-js)
* Create new repos to replace them in the new Readium-Web stack
* Thoroughly test the Readium Desktop app
* Communicate what we are doing as clearly as possible both through the readium.org site and the Chrome store
* Modify the ...

### Timing
There are two parameters controlling the timing of the EOL.  

- Preparation of the communication (readium.org, Chrome store)
- Verification that the desktop app (Readium Desktop) is ready, at least at a Beta level

Preparation of the 

### New Repos


