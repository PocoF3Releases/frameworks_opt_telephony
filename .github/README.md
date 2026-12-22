# Telephony for the POCO F3

Android's phone and mobile network framework (`frameworks/opt/telephony`) from Synkaeon, with one change on top. It lets you turn 2G off on the POCO F3, Redmi K40 and Mi 11X (alioth, Snapdragon 870), whose radio driver is older than Android expects.

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates) · [Project notes](https://github.com/PocoF3Releases/Agents.md)

## What is different here

- **You can switch 2G off.** The SIM settings show "2G network protection" (older versions call it "Allow 2G"). 2G networks are less secure, and Android hides this switch on phones with an older radio driver.
- **Advanced Protection covers 2G too.** The 2G part of that security mode was hidden for the same reason.

How it works: Android shows these settings only if the phone reports `CAPABILITY_USES_ALLOWED_NETWORK_TYPES_BITMASK`, and it gave that only to radio HAL 1.6 and newer. Our phones have radio HAL 1.5. Android can already translate the choice into a network mode that HAL 1.5 understands, so we report the capability there too. Older radio versions behave as before.

## Use it

Checkout path `frameworks/opt/telephony`, branch `aosp-17`. In a synced Synkaeon tree:

```sh
cd frameworks/opt/telephony
git fetch https://github.com/PocoF3Releases/frameworks_opt_telephony aosp-17
git checkout FETCH_HEAD
```

The [organization page](https://github.com/PocoF3Releases) has the full steps.

## Take the fix for another device

Run the `git fetch` above, then pick the commit instead of the checkout:

```sh
git cherry-pick 'FETCH_HEAD^{/^RILUtils: Offer the allowed network types}'
```

There is no config to set. It applies to every device in the tree that reports radio HAL 1.5. Look for `@1.5::IRadio` in your device's vendor manifest.

- **GSM modems only.** HAL 1.5 has a network mode for every combination these settings use on a GSM modem.
- **CDMA modems are not tested.** They lack some of these modes, so the switch may not do what it says there.
- Radio HAL 1.4 and older get nothing from this change. HAL 1.6 and newer do not need it.

The commit also updates the unit test for HAL 1.5, `RadioConfigResponseTest`.

## Credits

Based on [Synkaeon frameworks_opt_telephony](https://github.com/Synkaeon/frameworks_opt_telephony), branch `cnb`. License: Apache 2.0, plus the older terms named in [Android.bp](../Android.bp).
