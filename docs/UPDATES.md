[← All guides](../README.md#guides) · [Download the app](INSTALL.md)

# Updates

Once it is installed, the app looks here for a newer release, at launch and from Settings, and
installs it from Settings. An iPhone cannot install an app by itself: there **Get** opens the
release's page, and AltStore or SideStore installs its `.ipa` over the app you have, keeping
what it holds.

Every release carries `release.json`, a manifest that names the release and every file in it with
its size and SHA-256. It is signed with an Ed25519 release key, and the app has the public half of
each release key built in. Before the app installs anything it checks:

- that the manifest is signed by one of them;
- that the release is newer than the version installed, never older;
- that the file it downloaded is exactly the one the manifest names.

A release that fails any check is refused. A change to a release or a file on GitHub cannot reach
your device without the release key. On Android the APK must also be signed with the app's own
signing key, or Android refuses it. On the Mac the new app must also pass codesign's check that its
bundle is intact. On Linux the app puts the new version in place of its own folder, and only when
that folder holds the app and nothing else. On an iPhone the app checks the manifest and that it
names the iPhone app before it opens the release's page; the `.ipa` itself is downloaded by you
and installed by AltStore or SideStore, so check it against its SHA-256 in `release.json`.

Update checks and downloads go over HTTPS to GitHub's own servers only. No account, token or
device details are sent with them.

<a id="verify-a-download"></a>

<details>
<summary><b>Checking a download yourself</b></summary>

Release key (Ed25519, key id `6ad53ce485f65f52`):

    phdKnWp0AJpsdG6yLKhh1QnRfKKSJhblLxJyaTX2ncg=

Android signing certificate, SHA-256:

    55:B2:D2:CB:0F:54:86:ED:92:00:8E:26:BD:4C:C8:F4:1B:4A:C3:B1:94:7E:74:BB:D4:67:EC:E3:6A:A8:D2:75

With `release.json` and the files from a release in one folder, and OpenSSL 3:

    python3 -c "import json,base64; d=json.load(open('release.json')); open('m.txt','wb').write(d['manifest'].encode()); open('m.sig','wb').write(base64.b64decode(d['sig']))"
    (printf '302a300506032b6570032100' | xxd -r -p; printf 'phdKnWp0AJpsdG6yLKhh1QnRfKKSJhblLxJyaTX2ncg=' | base64 -d) > release-key.der
    openssl pkeyutl -verify -pubin -inkey release-key.der -keyform DER -rawin -in m.txt -sigfile m.sig

It prints `Signature Verified Successfully`. Then compare each file's SHA-256 (`shasum -a 256 <file>`)
with the one `m.txt` gives for it.

To check the APK's signing certificate:

    apksigner verify --print-certs oui-spy-recon-<version>.apk

</details>

[← All guides](../README.md#guides) · [Download the app](INSTALL.md)
