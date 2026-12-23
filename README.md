⚠️ Disclaimer: This was mostly hallucinated by an LLM use at your own risk. ⚠️

# chups "Check UPS" (Network UPS Tools CLI Utility)

A lightweight, platform-agnostic Bash utility wrapper for Network UPS Tools (`upsc`). It offers quick single-line status reporting, a live dashboard, and automated multi-init driver stack recovery during hardware lockups.

## Features

- **Default Mode**: Prints a single, clean line showing current battery charge, for scripting, desktop status modules, or piping into tools like `cowsay`.
- **emoji Mode (`-e`)**: Same as Default, but prints a representative emoji along with the current battery charge percentage.
- **Name & Model (`-n`)**: Prints the make and model of the UPS.
- **Status (`-s`)**: Exposes the status of the UPS, (Online/Offline), If it's charging or discharging, for how long can it maintain the devices on battery power, and how long till charge is at 100% when charging.
- **Continuous Monitoring (`-c`)**: Launches an interactive, alternate-buffer live fullscreen dashboard that updates dynamically every second without polluting your terminal scrollback history.
- **Hardware Stack Reset (`-r`)**: Dynamically detects your system init architecture (`systemd`, `OpenRC/SysVinit`, or raw `upsdrvctl` binaries) to force-cycle a frozen USB connection during power transition anomalies.
- **Platform Agnostic**: Auto-discovers the local active UPS profile name dynamically via `upsc -l`.

## Installation

1. Download the script directly into your local execution path:
   ```bash
   curl -sSL https://raw.githubusercontent.com/Aliamus4Hobby/chups/main/chups -o ~/.local/bin/chups
   ```

2. Make the script executable:

    ```bash
    chmod +x ~/.local/bin/chups
    ```

## Usage: 

chups [OPTIONS]

Options:

  -n, --name          Print manufacturer and model details

  -s, --status        Print detailed power status and estimated battery runtime/charge time

  -e, --emoji         Print the current state of charge with an emoji ("🔋" for full / good enough, "🪫" for low battery, "⚠️" for critical)

  -r, --restart       Force-restart the NUT driver stack based on local system layout

  -c, --continuous    Launch the fullscreen btop-style monitoring dashboard

  -h, --help          Show this help message

Note: Running 'chups' without options prints the battery charge once and exits.

Examples

Standard status check:

	
	$ chups
	UPS [myups] Charge: 100%

## "Fun" pipeline integrations:
	
	
	$ chups | cowsay
 	______________________
	< UPS [mgeups] Charge: 95% >
	 ----------------------
        	\   ^__^
        	 \  (oo)\_______
            	(__)\       )\/\
                	||----w |
                	||     ||


!["chups -e" in action within the Command output widget (KDE)](images/chups_-e_in_action.png)

"chups -e" in action within the Command output widget (KDE)

