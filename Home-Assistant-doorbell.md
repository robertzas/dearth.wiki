# Home Assistant doorbell

With Home Assistant connected, a ring wakes the displays, chimes and shows
the door camera until someone taps **Dismiss** on any of them. It works with
any doorbell Home Assistant knows, and with any automation.

The Hub keeps one connection to Home Assistant, so HA doesn't need to reach
the Hub. In **Settings → Home Assistant** (from an admin display):

1. **Address**: the address the Hub reaches HA at, like
   `http://homeassistant.local:8123`.
2. **Token**: in HA, open your profile → Security → **Long-lived access
   tokens** → Create token. Use an administrator's profile: HA lets only an
   administrator listen for `dearth_doorbell` events. The token stays on
   the Hub.
3. **Doorbells**: pick your doorbell's press event (`event.…`, which most
   doorbell integrations have), or a sensor that turns on when it rings.
   You can also type in any entity id.
4. **Camera**: the camera the pop-up shows.
5. **Ring it now** shows the pop-up on every display, so you can try it.

Any HA automation can ring it too, for a gate button, a motion zone or a
doorbell HA has no entity for:

```yaml
action:
  - event: dearth_doorbell
    event_data:
      camera: camera.back_gate   # optional: another camera
      name: Back gate            # optional: what the pop-up calls the door
```

Kid-room displays never ring. The pop-up closes by itself after two
minutes.
