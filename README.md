# RTSP to ONVIF

A Home Assistant add-on that puts RTSP cameras into **UniFi Protect** as third-party ONVIF cameras, with the motion events Protect needs to record on detections.

It handles two kinds of camera:

- **Continuous**: an always-on stream, such as an IP camera or an old phone or tablet running an RTSP app. Video goes to Protect untouched (optionally with audio). The add-on looks for motion on the side, either by frame differences or with an object detector.
- **Battery**: a camera that sleeps until its own motion sensor wakes it, and only then serves RTSP for a few seconds. Protect drops dead streams and waits minutes before retrying, so it would miss every wake. The add-on keeps one continuous stream going for Protect: live video while the camera is awake, and its last frame (dimmed, labelled `ASLEEP 2h 14m`) while it sleeps. Each wake becomes an event only when the detector sees a person or an animal, so sun and wind don't fill your recordings. A battery camera can also be woken by a Home Assistant entity instead, for a source that's always up but only worth watching at times, like a robot vacuum's camera while it's off the dock.

Object detection uses [Scrypted](https://github.com/koush/scrypted)'s YOLOv9c model on the CPU through OpenVINO, with the same preprocessing as Scrypted, so it filters the same way. Event thumbnails show the best-scoring frame of the event rather than whatever is in view when it ends.

## Install

1. In Home Assistant: **Settings → Add-ons → Add-on store → ⋮ → Repositories**, and add `https://github.com/krasnoukhov/hassio-rtsp-onvif`.
2. Install **RTSP to ONVIF**, set up your cameras on the **Configuration** tab (see the **Documentation** tab), and start it. One add-on serves several cameras, each on its own ONVIF port.
3. In Protect: **Settings → System → Discover 3rd-Party Cameras** on, then **Add device → Advanced adoption** with `<camera host IP>:<onvif_port>`. Any username and password work.

When serving several cameras, use a different, stable host IP for each camera,
not only a different ONVIF port. UniFi Protect 7.3.70 can merge cameras
advanced-adopted from the same IP even when their ONVIF ports, MACs, model
names, and stream paths differ. A second Home Assistant network interface, or
multiple static addresses on one interface, can provide those identities. For
example:

| Camera | Host IP | ONVIF port | Advanced adoption |
| --- | --- | --- | --- |
| Camera 1 | `192.168.21.2` | `8000` | `192.168.21.2:8000` |
| Camera 2 | `192.168.21.3` | `8001` | `192.168.21.3:8001` |
| Camera 3 | `192.168.21.4` | `8002` | `192.168.21.4:8002` |

The addresses must remain stable. Use static addresses outside the DHCP pool
or fixed reservations, keep each `onvif_port` unique, and keep each camera's
reported `mac` stable. The add-on derives different MACs when `mac` is unset,
but on affected Protect versions the separate host IP is still required.

Images are built for `amd64` and `aarch64` (Raspberry Pi 4/CM4, Home Assistant Yellow and Green).

## How it works

- [go2rtc](https://github.com/AlexxIT/go2rtc) serves the RTSP streams and the ONVIF basics.
- The add-on runs one small ONVIF server per camera in front of go2rtc. It adds PullPoint motion events (`tns1:VideoSource/MotionAlarm`, in the format [scrypted-onvif-rebroadcast](https://github.com/apocaliss92/scrypted-onvif-rebroadcast) uses), the MAC address Protect identifies cameras by, and audio descriptions.
- One ffmpeg decode per camera feeds motion analysis, the detector and JPEG snapshots. For battery cameras it also feeds an always-on H.264 encoder.

## Credits

- [go2rtc](https://github.com/AlexxIT/go2rtc) (MIT) for RTSP and ONVIF.
- Scrypted's detection model from [scrypted/plugin-models](https://huggingface.co/scrypted/plugin-models) (MIT), downloaded at build time.
- [scrypted-onvif-rebroadcast](https://github.com/apocaliss92/scrypted-onvif-rebroadcast), whose event format UniFi Protect accepts.

## Development

```bash
uv sync
uv run ruff format . && uv run ruff check .
uv run python -m unittest discover -s tests -t .
```

Pushing to `main` builds and publishes the images to `ghcr.io/krasnoukhov/{arch}-hassio-rtsp-onvif`. To release, bump `version` in `rtsp_onvif/config.yaml` and add a `## <version>` section to `rtsp_onvif/CHANGELOG.md`. CI then creates the GitHub release `v<version>` from that section, and Home Assistant offers the update.

## License

MIT
