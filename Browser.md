# Browser


## Bookmark

### Bookmarklet maker
https://userjs.up.seesaa.net/js/bookmarklet.html

### Create Link

https://chromewebstore.google.com/detail/create-link/gcmghdmnkfdbncmnmlkkglmnnhagajbm

## HAR

#### Chrome DevTools > Network Panel

https://developer.chrome.com/docs/devtools/network/overview?hl=ja

#### HAR Analyzer

https://toolbox.googleapps.com/apps/har_analyzer/

### HAR Adaptors

http://www.softwareishard.com/blog/har-adopters/

#### HAR 1.2 Spec

http://www.softwareishard.com/blog/har-12-spec/




## Profiles

### Shortcuts

In order to avoid cache/cookie problem during testing with browsers, create shortcuts with different paths for profile data like:

```
C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --incognito --user-data-dir="C:\Users\nhashimo\etc\profiles\chrome1"
C:\Program Files (x86)\Google\Chrome\Application\chrome.exe" --incognito --user-data-dir="C:\Users\nhashimo\etc\profiles\chrome2"
```
```
C:\tools\internet\firefox\firefox.exe -no-remote -profile "C:\Users\nhashimo\etc\profiles\firefox1"
C:\tools\internet\firefox\firefox.exe -no-remote -profile "C:\Users\nhashimo\etc\profiles\firefox2"
```

When you want to have a fresh browser, delete existing profile folder or create another shortcut with a new path for profile.
The profile folder is a snapshot of your activity on the browser (e.g. cookie for a certain user). This is useful for performing user dependent feature of web apps.

For chrome, "--incognito" specifies the secret mode. If you don't want the secret mode, just remove the option.
For firefox, add "-no-remote" option to your daily-use shortcut, too. With this option, the frequency of all browser process hang decreases (experience tells).


## Translation

### Live captions

Chrome > Three vertical dots > Settings > Accessibility.
Check on Live Caption.
Check on Live Translation.

When a site started playing a video, suspend it.
Click "control your music, videos, and more icon" in the address bar.
Click "Live caption" to enable the feature.
Resume the video.

After you close the live caption window, you can reopen it by disabling the feature and enable it again.



### References

#### Chrome

https://chromium.googlesource.com/chromium/src/+/master/docs/user_data_dir.md

#### Firefox

https://support.mozilla.org/en-US/kb/profiles-where-firefox-stores-user-data

https://wiki.mozilla.org/Firefox/CommandLineOptions

https://developer.mozilla.org/ja/docs/Web/API/Storage_API/Storage_quotas_and_eviction_criteria
