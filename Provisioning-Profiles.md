## Provisioning Profiles

Starting with Xcode 16, provisioning profiles are stored in `~/Library/Developer/Xcode/UserData/Provisioning Profiles`. On Xcode 15 and earlier, they were stored in `~/Library/MobileDevice/Provisioning Profiles`.

If you wish to view the contents of a profile, type:

```bash
security cms -D -i <XXXX.mobileprovision>
```

### Starting over

Sometimes you may have obsolete provisioning profiles (e.g., removed, expired, etc.). On Xcode 16 and later:

```bash
rm -rf ~/Library/Developer/Xcode/UserData/Provisioning\ Profiles
```

On Xcode 15 and earlier:

```bash
rm -rf ~/Library/MobileDevice/Provisioning\ Profiles
```

You can also go to Xcode and visit `Xcode`->`Settings` (or `Preferences` on macOS 12 and earlier) and remove your attached account, then re-add it.

If you want to find out what code signing identities are currently installed, you can type:

```bash
security find-identity -v -p codesigning
```

## References

* <https://www.objc.io/issues/17-security/inside-code-signing>
* <https://multithreaded.stitchfix.com/blog/2015/11/09/ios-code-signing-part-1/>
