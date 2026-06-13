# About this tool
A tool that extracts interface names, descriptions, and IP addresses from Cisco `show run` outputs and exports them to an Excel file.

## Background
Automated the manual process of transcribing network configuration data into Excel using Python.

## Key Features
- Parsing logic using regular expressions.
- Runs on Google Colab (no installation required, making it easy to share with the team).

## How to Use
1. Open the code in Google Colab.
2. Upload the `show run` text file you wish to analyze.
3. Run the script, and the Excel file will be downloaded automatically.

## Supported Input Format
The tool expects a standard Cisco-style configuration format starting with `interface` and delimited by `!`:

```text
show_run_text = """
interface GigabitEthernet0/1
 description Uplink_to_Core
 ip address 192.168.1.1 255.255.255.0
!
interface GigabitEthernet0/2
 description Server_VLAN_10
 description AAA
 ip address 10.0.0.1 255.255.255.0
!
"""
