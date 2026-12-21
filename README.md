# Experiment 3 – TCP File Transfer

This repository contains the TCP file-transfer client and server programs from the Computer Networks Laboratory manual.

## Files
- `tcp_server.py` – Receives files and saves them in the `received_files` folder.
- `tcp_client.py` – Sends a selected file to the server.
- `sample_output.txt` – Sample output reproduced from the manual.

## Run
Open two terminal windows in this folder.

1. Start the server: `python tcp_server.py`
2. Start the client in the second terminal: `python tcp_client.py`
3. Enter the full path of a file when prompted.
4. Check the server's `received_files` folder for the transferred file.

For testing on one computer, keep `SERVER_HOST` as `127.0.0.1`. For two-computer testing, set it to the server computer's IPv4 address.

The code is transcribed from the supplied manual. The output file contains the manual's sample output, not a claim of a fresh run.
