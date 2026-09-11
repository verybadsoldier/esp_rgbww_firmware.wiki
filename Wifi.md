# WiFi Setup & Behavior

> **Note:** This documentation applies to firmware version **6.1.0 and newer**.

This guide explains how the controller connects to WiFi, how the setup Access Point works, what happens if your home network is unavailable, and how reconnection is handled while you are connected to the Access Point.

---

## 1. Initial Setup (First Boot)

When you power on the controller for the first time (or after resetting settings):

1. **Setup Network**: The controller creates its own WiFi network named **`RGBWW<ID>`** (e.g., `RGBWW123456`). By default, this network is open (no password).
2. **Open Setup Page**: Connect your phone or computer to the `RGBWW...` network. Open a web browser; you should automatically be redirected to the setup page (or visit `http://192.168.4.1`).
3. **Select Your Home WiFi**: Choose your 2.4 GHz WiFi network from the list, enter the password, and click **Connect**.
4. **Transition**: The setup network remains active for ~90 seconds so you can verify the connection and see the assigned IP address before it turns off.

---

## 2. Normal Operation

- During normal operation, the controller stays connected to your home WiFi.
- The setup Access Point is turned off.
- You can access the controller anytime via its assigned local IP address (via DHCP or a static IP configured in the settings).

---

## 3. What Happens If WiFi Is Lost?

If your router restarts, WiFi drops, or your network goes down:

- **Automatic Reconnection**: The controller periodically searches for your home WiFi (every 30 seconds) and reconnects automatically as soon as it is back online.
- **Fallback Access Point**: If the controller cannot reconnect for **10 minutes** (configurable via `fallback_delay`), it automatically reactivates its own **`RGBWW...`** setup network.
  - This ensures you never get locked out if you change your router, SSID, or password.
  - Connect to the `RGBWW...` network, open `http://192.168.4.1`, and update your WiFi settings.
  - Once your home WiFi is restored, the controller reconnects and turns the setup network off again.

---

## 4. Reconnection Behavior While Connected to the Access Point

Because the hardware shares a single radio between its Access Point and Station modes, hopping between WiFi channels to search for your router would abruptly disconnect any device connected to the setup network.

To prevent you from being kicked off while configuring the controller:

- **Reconnection is paused**: As long as any device (phone, laptop) is connected to the controller's Access Point, all background WiFi scans and reconnection attempts are **temporarily paused**.
- **Uninterrupted Setup**: This guarantees a stable, reliable connection while you enter passwords and change settings.
- **Automatic Resume**: As soon as all devices disconnect from the Access Point, the controller resumes searching for your home WiFi in the background. It will only initiate a connection if it actually detects your router's signal, preventing unnecessary channel switches.

---

## 5. Configuration Settings

In the web interface under **Network Settings** (or via the JSON configuration under `network.ap` and `network.connection`), you can configure:

| Setting | Parameter Name | Default | Description |
| :--- | :--- | :--- | :--- |
| **DHCP / Static IP** | `network.connection.dhcp` | `true` (DHCP) | Use automatic IP assignment or assign a fixed IP, netmask, and gateway. |
| **AP SSID** | `network.ap.ssid` | `RGBWW<ID>` | Name of the controller's setup network. |
| **AP Security** | `network.ap.secured` | `false` (Open) | When enabled, requires a WPA2 password (default: `rgbwwctrl`). |
| **AP Fallback Delay** | `network.ap.fallback_delay` | `600` (10 min) | Seconds without a connection before the setup network turns on. Set to `0` to disable fallback AP. |

---

## 6. Troubleshooting

- **Wrong Password**: If you enter an incorrect WiFi password during setup, the controller immediately re-enables the setup network with an error message so you can try again without waiting for a timeout.
- **Factory Reset**: If you are locked out or want to erase all settings, hold down the controller's **Flash / CLEAR button** while powering it on. This clears all saved WiFi credentials and restarts the controller in setup mode.
