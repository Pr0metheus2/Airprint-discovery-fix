# Samsung M2875ND AirPrint discovery fix for iOS

Restore AirPrint discovery on iOS (tested on an iPhone 17 Pro) for a wired
Samsung M2875ND by publishing a valid
AirPrint announcement from an existing Linux host. DietPi was used for the
tested setup. Discovery and actual
iPhone printing were confirmed working after this fix.

## What failed

The printer was reachable in Safari, and its IPP printing service responded,
but the iPhone showed **No AirPrint Printers Found**. Repeated DNS-SD captures
showed malformed trailing data in the printer's AirPrint TXT record, including
a TXT item extending 14 bytes beyond the record boundary. Restarting the
printer and toggling mDNS/AirPrint did not repair it.

Avahi on DietPi now publishes a separate valid announcement. The iPhone sends
jobs directly to the Samsung; DietPi only provides discovery.

Android also failed to discover the original printer. Android discovery and
printing were tested and confirmed working after this fix.

## Tested setup

| Device | Address/details |
| --- | --- |
| Samsung M2875ND | Ethernet, `192.168.2.5` |
| Printer hostname | `SEC84251901E391.local` |
| Printer firmware | `V3.00.01.38`, January 2017; latest available per owner |
| DietPi | `192.168.2.250` |
| Router | Ubiquiti UDM-Pro, `192.168.2.1` |
| iPhone 17 Pro | Wi-Fi, `192.168.2.171/24` |
| Published printer name | **Samsung M2875ND AirPrint** |

The iPhone and printer are on the same subnet. An inter-VLAN mDNS proxy is
not needed for this setup. The Avahi configuration is specific to this
printer's verified capabilities and hostname.

## Other Linux distributions

DietPi is not required. This approach can be used on any Linux distribution
that supports Avahi service publishing. Only DietPi was tested in this setup.

`dietpi-software` is a DietPi-specific tool; it is not present on other
Linux distributions. Install Avahi using your distribution's package manager
instead. For example, run the appropriate commands **as root**:

Debian, Ubuntu, or Raspberry Pi OS:

```sh
apt update
apt install avahi-daemon
```

Fedora:

```sh
dnf install avahi
```

For other distributions, use their package manager to install the Avahi
daemon. Then continue with step 3 below: create the same service XML file.
Use the actual address/account of your Linux host when connecting by SSH;
`192.168.2.250` is the address of the tested DietPi only.

The `systemctl` commands below assume systemd. On distributions using a
different init system, use that distribution's service manager to start,
restart, and enable Avahi at boot. The Avahi service XML is unchanged.

## Install on DietPi (tested setup)

The fix is already running on the tested DietPi. These steps document how to
restore it after a reinstall or reproduce the configuration.

1. SSH into DietPi, using the account you normally use:

   ```sh
   ssh root@192.168.2.250
   ```

   Verify the SSH fingerprint before accepting an unfamiliar host key. If
   using a non-root administrator account, run `sudo -i` for a root shell.
   All following commands run on **DietPi/Linux as root**.

2. On DietPi, install **Avahi-Daemon** through DietPi-Software if not already installed:

   ```sh
   dietpi-software
   ```

   Select Avahi-Daemon, choose Install, wait for installation, then exit.
   DietPi-Software handles starting Avahi and configuring it to start at boot.
   The owner rebooted DietPi and confirmed that Avahi was still running.
   On other distributions, use the installation commands above instead.

3. Create the directory and advertisement. Paste this complete block into
   the DietPi terminal, including the final `EOF` line:

   ```sh
   mkdir -p /etc/avahi/services
   cat > /etc/avahi/services/samsung-airprint.service <<'EOF'
   <?xml version="1.0" standalone="no"?>
   <!DOCTYPE service-group SYSTEM "avahi-service.dtd">
   <service-group>
     <name>Samsung M2875ND AirPrint</name>
     <service protocol="ipv4">
       <type>_ipp._tcp</type>
       <subtype>_universal._sub._ipp._tcp</subtype>
       <host-name>SEC84251901E391.local</host-name>
       <port>631</port>
       <txt-record>txtvers=1</txt-record>
       <txt-record>qtotal=1</txt-record>
       <txt-record>rp=ipp/print</txt-record>
       <txt-record>ty=Samsung M2875ND</txt-record>
       <txt-record>product=(Samsung M267x 287x Series)</txt-record>
       <txt-record>pdl=image/urf,application/PCLm</txt-record>
       <txt-record>URF=W8,RS600,IS1,CP1,IFU0,PQ4,OB10,DM1,V1.2</txt-record>
       <txt-record>Color=F</txt-record>
       <txt-record>Duplex=T</txt-record>
       <txt-record>Copies=T</txt-record>
     </service>
   </service-group>
   EOF
   ```

   The same XML is provided in [`samsung-airprint.service`](samsung-airprint.service).
   When installing onto an existing system, preserve a copy of that service
   file first if it already contains a configuration you need to retain.

4. **DietPi installed via DietPi-Software:** no manual enable/start step is
   needed. Avahi is already running and starts automatically after reboot.
   It normally detects new service files automatically. Optionally check:

   ```sh
   systemctl is-active avahi-daemon
   ```

   Expected output: `active`. If the new announcement does not appear, ask
   the running daemon to reread its service files:

   ```sh
   avahi-daemon --reload
   ```

   **Other distributions using systemd:** after creating the XML file,
   use these commands if installation has not already enabled and started
   Avahi, or if you need to ensure the new configuration is loaded:

   ```sh
   systemctl enable --now avahi-daemon
   systemctl restart avahi-daemon
   systemctl is-active avahi-daemon
   ```

   Use the distribution's equivalent service commands on non-systemd systems.

5. Keep **mDNS and AirPrint enabled on the printer**. Keep DietPi running.

6. On iPhone, cancel any stuck job in Print Center. Toggle Wi-Fi off/on if
   necessary, then choose **Samsung M2875ND AirPrint** and print one page.

## Important hostname correction

Use `SEC84251901E391.local` as the service target. The initial custom alias
`samsung-airprint.local` was not resolving in tests: discovery worked, but
the iPhone showed "printing" with no paper output. Switching to the original
printer hostname fixed actual printing.

No custom `/etc/avahi/hosts` entry is required by the final configuration.
Keep printer mDNS enabled so its original hostname continues to resolve.
If the printer hostname changes, update `<host-name>` and restart Avahi.

## Network checks performed

Screenshots showed multicast filtering, multicast suppression, proxy ARP,
and client device isolation disabled. Enabling UniFi Multicast to Unicast
did not restore discovery. The owner subsequently said they would turn it
back off; the final setting was not independently verified.

These checks did not prove that every network factor was excluded, but
printing succeeded after the corrected discovery advertisement and hostname
were used.

## Troubleshooting

Run on DietPi as root:

```sh
systemctl status avahi-daemon --no-pager
journalctl -u avahi-daemon -n 50 --no-pager
```

Confirm that the printer's website opens at `http://192.168.2.5/`, that mDNS
and AirPrint remain enabled, and that the XML target is the original printer
hostname. `active` alone confirms only that Avahi is running; verify discovery
and a real printed page too.

## Remove the workaround

On DietPi as root:

```sh
rm -f /etc/avahi/services/samsung-airprint.service
systemctl restart avahi-daemon
```

Leave Avahi installed if other services depend on it. The unused original
`192.168.2.5 samsung-airprint.local` mapping may be removed manually from
`/etc/avahi/hosts` if it was created during troubleshooting.

## Cost and maintenance

Avahi is free, and the existing always-on DietPi hardware is reused. Extra
resource and electricity use should be negligible, though not measured.
No CUPS server, document relay, or printer driver is required for this setup.
Automatic Avahi startup on the tested DietPi was confirmed after reboot.

## Full record

[`AirPrint_fix.txt`](AirPrint_fix.txt) preserves the full investigation,
network details, original attempts, complete DietPi commands, and successful
printing confirmation. Its handoff section reflects the repository task
status at the time it was written.

## Publish with GitHub Desktop

1. Put this repository in `C:\MEGA\GitHub\Airprint_discovery_fix`, preserving
   the hidden `.git` folder. Keep any pre-existing guide until copies have
   been compared.
2. In GitHub Desktop choose **File -> Add local repository**, then select
   that folder.
3. Choose **Publish repository**, use `Airprint_discovery_fix` as the name,
   and keep **Keep this code private** checked.
4. Publish, then use **View on GitHub** to confirm the files are present.

The guide contains local network addresses and device identifiers. This
repository is intended to be private unless its owner chooses otherwise.

## References

- [Related Samsung malformed-TXT report on HP Community](https://h30434.www3.hp.com/t5/Printers-Knowledge-Base/AirPrint-not-working-on-iOS-with-Samsung-M283X-printers/ta-p/9494385)
- [DietPi advanced networking / Avahi](https://dietpi.com/docs/software/advanced_networking/)
- [Avahi service-file documentation](https://github.com/avahi/avahi/blob/master/man/avahi.service.5.xml.in)
- [UniFi mDNS proxy](https://help.ui.com/hc/en-us/articles/12648701398807-UniFi-Gateway-Multicast-DNS-mDNS-Proxy)
- [UniFi multicast settings](https://help.ui.com/hc/en-us/articles/27384925962647-Managing-Broadcast-Traffic-with-UniFi)

- [Debian avahi-daemon package](https://packages.debian.org/stable/avahi-daemon)
- [Fedora avahi package](https://packages.fedoraproject.org/pkgs/avahi/avahi/)

- [Avahi daemon reload documentation](https://github.com/avahi/avahi/blob/master/man/avahi-daemon.8.xml.in)
