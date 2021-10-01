
The following change seems to indicate CA could be made to be
optional, tested with a Let's Encrypt server cert with `flutter run -d
macos`.

```diff
modified   taskc/lib/src/home/impl/home.dart
@@ -213,7 +213,6 @@ class HomeImpl {
 
   Connection _getConnection(Map config) {
     var pems = [
-      'taskd.ca',
       'taskd.cert',
       'taskd.key',
     ];
@@ -245,8 +244,7 @@ class HomeImpl {
     return Connection(
       address: address,
       port: port,
-      context: SecurityContext()
-        ..setTrustedCertificates(_ca)
+      context: SecurityContext(withTrustedRoots: true)
         ..useCertificateChain(_cert)
         ..usePrivateKey(_key),
       onBadCertificate: (serverCert) {
```

I'd like to check on iOS without any certs added to device trusted
list, and if that doesn't work, I'll try adding the Let's Encrypt CA
cert to device.

I'd also like to check on Android.

I'd also like to check if this works with Taskserver's pki generated
certs, both on Android and iOS.
