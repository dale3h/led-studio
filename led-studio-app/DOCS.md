# LED Studio

LED Studio makes light effects on a 3D view of your lights and plays them on Twinkly, Philips Hue and Govee lights. This
app runs it on your Home Assistant computer, so it is always on. It is the same program as the Docker image in the
project's [INSTALL-DOCKER.md](https://github.com/Kloozek09/LED-Studio/blob/main/INSTALL-DOCKER.md).

LED Studio stays a page of its own: it does **not** add your lights to Home Assistant as devices.

## First start

1. **Start** the app. The first start downloads the image, which can take a minute.
2. Press **Open Web UI**, or open `http://<your Home Assistant's address>:8080/studio/` in a browser.
3. LED Studio's Setup Wizard tells you what to do in your lights' own app, then finds the lights and reads their map.

Phones use `http://<your Home Assistant's address>:8080/`. Add it to the phone's home screen.

Home Assistant must be on the same network as your lights (not a guest network, and not a separate VLAN without
routing for broadcasts), because the search for lights is a broadcast.

## Ports

The app uses your Home Assistant computer's own network, so that the search can find the lights and the lights can
answer it. That means the ports are opened by LED Studio itself, not by Home Assistant, so changing them under
**Network** on this app's page has no effect. To change them, use LED Studio's **Advanced** page.

| Port | What it is |
|---|---|
| 8080 | LED Studio (`/studio/`) and the Remote for phones (`/`) |
| 8443 | The Remote over https. A phone only lets a page use its camera over a secure address, and mapping your lights with the camera needs it. The first time, the phone warns that the page is "not private": LED Studio makes that certificate for itself. Tell it to go ahead. |

If another app already uses port 8080, LED Studio cannot start and says so in this app's **Log** tab. (If 8443 is
taken, it quietly uses the next free port for the secure Remote.)

## Opening it by a name of your own

LED Studio only answers when it is opened by an address in numbers, by a plain name with no dot (such as
`homeassistant`), or by a name from a home network (such as `homeassistant.local`). This protects it from web pages
elsewhere on the internet. To open it by another name (your own domain, a VPN's name, a proxy in front of it), add the
name on LED Studio's **Advanced** page, under "Other names this server is opened by".

## Your data

Everything of yours (your lights' setup, effects, scenes, settings and logs) is kept in the app's own data folder,
which is included in Home Assistant's backups and stays when the app is updated. Uninstalling the app deletes it.

The effects that come with LED Studio are copied there the first time: an effect you have changed is never overwritten
by an update, and one you deleted does not come back.

The app uses Home Assistant's time zone, so timers fire at your local time.

## If something does not work

- In LED Studio, open **Advanced** and press **Download report**. That one file says what the server has been doing,
  errors included, and holds no PINs or passwords. Send it when asking for help.
- If LED Studio will not open at all, look at this app's **Log** tab.
- **Forgot a PIN:** with the *Advanced SSH & Terminal* app (protection mode off), run
  `docker exec $(docker ps -qf name=led_studio) python /app/server.py --clear-pin`.
- **Cannot reach it after changing a port:** the same way, run
  `docker exec $(docker ps -qf name=led_studio) python /app/server.py --reset-ports`, then restart the app.

## Support

[Project page](https://github.com/Kloozek09/LED-Studio) · [Reddit: r/LEDstudio](https://www.reddit.com/r/LEDstudio/)
