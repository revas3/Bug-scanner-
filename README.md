# Bug-scanner-#!/bin/bash
# Description: Checks the current Wi-Fi connection status and connected SSID (Network Name)
# Note: This script uses 'nmcli' (NetworkManager CLI) which is common on most Linux systems.
#       For macOS, you would typically use a command like '/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport -I'

# --- Configuration ---
# Set the command based on the operating system
if command -v nmcli &> /dev/null
then
    WIFI_COMMAND="nmcli"
elif command -v networksetup &> /dev/null
then
    # Assuming macOS if networksetup exists and nmcli doesn't
    WIFI_COMMAND="macos_airport"
else
    echo "Error: Neither 'nmcli' nor 'networksetup' (or 'airport' for macOS) found. Cannot check Wi-Fi status."
    exit 1
fi
# ---------------------

echo "--- Current Wi-Fi Status Check ---"

if [ "$WIFI_COMMAND" == "nmcli" ]; then
    # Linux using nmcli
    STATUS_OUTPUT=$($WIFI_COMMAND radio wifi)
    
    if [[ "$STATUS_OUTPUT" == *"enabled"* ]]; then
        echo "Wi-Fi Radio: Enabled"
        CONNECTION_NAME=$($WIFI_COMMAND connection show --active | grep wifi | awk 'NR==1{print $1}')
        
        if [ -n "$CONNECTION_NAME" ]; then
            SSID=$($WIFI_COMMAND device show $(nmcli device status | grep wifi | awk '{print $1}') | grep 'GENERAL.CONNECTION:' | awk '{print $2}')
            
            echo "Status: Connected"
            echo "Connected Network (SSID): $SSID"
            echo "Connection Name: $CONNECTION_NAME"
        else
            echo "Status: Not Connected to a Network"
        fi
    else
        echo "Wi-Fi Radio: Disabled"
    fi

elif [ "$WIFI_COMMAND" == "macos_airport" ]; then
    # macOS using the airport utility
    AIRPORT_PATH="/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport"

    if [ -f "$AIRPORT_PATH" ]; then
        STATUS_OUTPUT=$("$AIRPORT_PATH" -I)
        SSID=$(echo "$STATUS_OUTPUT" | grep 'SSID:' | awk '{print $2}')
        
        if [ -n "$SSID" ]; then
            echo "Wi-Fi Radio: Enabled"
            echo "Status: Connected"
            echo "Connected Network (SSID): $SSID"
        else
            echo "Wi-Fi Radio: Enabled"
            echo "Status: Not Connected to a Network"
        fi
    else
        echo "Error: macOS 'airport' utility path not found."
    fi
fi

echo "----------------------------------"

