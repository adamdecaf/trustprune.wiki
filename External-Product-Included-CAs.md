Many products include certificate stores and list which certificates are included on webpages. `cert-manage` offers support for listing directly from some urls (certdata.txt and PEM), but others are only listed in html.

| Description | URL | 
|---|---|
| Adobe | http://trustlist.adobe.com/tl10.acrobatsecuritysettings [PDF] |
| Android | https://android.googlesource.com/platform/system/ca-certificates/+/master [Git Repo] | 
| Apple iOS | https://support.apple.com/kb/HT208125 | 
| Apple iOS | https://github.com/golang/go/blob/master/src/crypto/x509/root_darwin_arm_gen.go#L126 | 
| Apple macOS | https://support.apple.com/kb/HT208127 | 
| Google | https://pki.google.com/roots.pem | 
| Mozilla CA DB | https://github.com/mozilla/tls-observatory/blob/master/tools/retrieveTruststoreFromCADatabase.go | 
| NSS | https://hg.mozilla.org/mozilla-central/raw-file/tip/security/nss/lib/ckfw/builtins/certdata.txt |
| Windows | http://ctldl.windowsupdate.com/msdownload/update/v3/static/trustedr/en/authrootstl.cab [Binary] | 
| Windows | https://gallery.technet.microsoft.com/Trusted-Root-Certificate-38d12b11/file/182782/1/Trusted%20Root%20Program%20Participants%20As%20of%20November%2028%202017.xlsx |