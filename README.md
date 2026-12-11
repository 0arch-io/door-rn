# React Native: Door access check

Here is a React Native project in TypeScript that handles this case. Opens an access-controlled door for enrolled staff.

Reader captures, the on-site service matches against the enrolled list, and the controller gets a yes or no.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Getting it running

1. Run `npm install`.
2. Link the `face-recognition-sdk` module. Its README covers the native steps.
3. Start the app with `npx react-native run-android` or `run-ios`.

## Files

- `App.tsx`
- `package.json`

## Notes

Activation is a one-time call per launch. Cache the result instead of activating on every screen.

I tested this on a couple of devices only. Your results may differ.
