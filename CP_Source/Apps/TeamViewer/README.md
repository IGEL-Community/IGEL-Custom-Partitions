# TeamViewer (December)

-----

**NOTE:** Builder works for OS11 (build with Ubuntu 18.04 - bionic) and OS12 (build with Ubuntu 20.04 - focal)

**NOTE:** Tested on IGEL OS 12 with TeamViewer 15.84.7 (December).

-----

|  CP Information |            |
|-----------------|------------|
| Package | [TeamViewer](https://www.teamviewer.com/en-us/download/linux/) <br /><br /> - Establish incoming and outgoing connections between devices <br /> - Real-time remote access and support <br /><br /> The builder is able to build either: <br /><br /> - TeamViewer for Linux <br /> - TeamViewer Host|
| Script Name | [teamviewer-cp-init-script.sh](build/teamviewer-cp-init-script.sh) |
| Icon name | /custom/teamviewer/usr/share/icons/hicolor/scalable/apps/TeamViewer.svg |
| Command | /custom/teamviewer/usr/bin/teamviewer |
| Packaging Notes | Details can be found in the build script |
| Package automation | [build-teamviewer-cp.sh](build/build-teamviewer-cp.sh) |

-----

**NOTE:** A reboot is required before the TeamViewer service can start.

```
systemctl enable /custom/teamviewer/opt/teamviewer/tv_bin/script/teamviewerd.service; systemctl start teamviewerd.service
   ```

-----

## December updates

- Partition size increased from 400M to 800M. TeamViewer 15.84.7 unpacks to about 575 MB, so a 400M partition fails to install.
- Icon changed to `scalable/apps/TeamViewer.svg`. Current TeamViewer packages no longer ship the 256x256 PNG.
- When building for OS12, the builder sets `minfw` in `teamviewer.inf` to `12.01.100`.

-----

## IGEL OS 12

The sample profile in [igel](igel/teamviewer-profile.xml) is for OS11. On OS12, Custom Partitions are created in the **UMS Web App**. Use these values:

| Setting | Value |
|---------|-------|
| Custom partition enabled | `true` |
| Size | `800M` |
| Download source URL | `https://[UMSSERVER]:8443/ums_filetransfer/teamviewer.inf` |
| Download source username / password | UMS file transfer credentials |
| Automatic update | `true` |
| Initializing action | `/custom/teamviewer-cp-init-script.sh init` |
| Finalizing action | `/custom/teamviewer-cp-init-script.sh stop` |
| Custom application command | `/custom/teamviewer/usr/bin/teamviewer` |
| Custom application icon | `/custom/teamviewer/usr/share/icons/hicolor/scalable/apps/TeamViewer.svg` |

**System > System Customization > Custom Commands > Desktop > Final desktop command:**

```
systemctl enable /custom/teamviewer/opt/teamviewer/tv_bin/script/teamviewerd.service; systemctl start teamviewerd.service
```

### Optional: accept the EULA for all users

Append to the Final desktop command. This accepts the TeamViewer EULA and DPA on behalf of your organization.

```
; /opt/teamviewer/tv_bin/script/teamviewer license accept
```

### Optional: assign devices to your TeamViewer account

For unattended access, append the following with the Assignment ID from your TeamViewer admin console. The Assignment ID is stored in plain text in the profile, so restrict access to it.

```
; /opt/teamviewer/tv_bin/script/teamviewer assignment --id=<ASSIGNMENT_ID>
```

To reset the EULA acceptance for testing, stop `teamviewerd`, remove the `Eula` lines from `/opt/teamviewer/config/global.conf`, then start `teamviewerd`.
