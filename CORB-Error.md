You might encounter an error:
```
Cross-Origin Read Blocking (CORB) blocked cross-origin response https://raw.githubusercontent.com/donaldli2020/hacks/main/blooket/games/caf%C3%A9/index.js with MIME type text/plain. See https://www.chromestatus.com/feature/5629709824032768 for more details.
```
For help, go to:<br>https://www.chromestatus.com/feature/5629709824032768<br>and<br>https://www.chromium.org/Home/chromium-security/corb-for-developers
<br>
You may use the command prompt:
```
--disable-features=CrossSiteDocumentBlockingAlways,CrossSiteDocumentBlockingIfIsolating
```
It will help you bypass CORB.