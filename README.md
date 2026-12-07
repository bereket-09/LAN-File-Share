# LAN-File-Share: send a folder between computers over a local network

**A Tkinter desktop app with a Sender and a Receiver panel that copies a whole folder, subfolders included, over a plain TCP socket on your LAN. No server, no cloud, no third-party packages.**

## What it does

- **Sender panel**: pick a folder and a port, then **Send Files**. Every file under the folder is listed in a table with its status as it goes out.
- **Receiver panel**: pick a port and a destination folder, then **Receive Files**. It listens on that port, recreates the sent folder under the destination and lists files as they arrive.
- Both panels run their socket work on background threads so the window stays responsive.

## Tech stack

Python 3 standard library only: `tkinter`/`ttk` for the GUI, `socket` and `threading` for the transfer.

## Run it

You need Python 3 with Tk (included with the python.org installers on Windows and macOS; on Debian/Ubuntu install `python3-tk`). Nothing to `pip install`.

```bash
git clone https://github.com/bereket-09/LAN-File-Share.git
cd LAN-File-Share
python3 file_transfer_app.py
```

1. On the receiving computer, enter a port (for example `5001`), click **Receive Files** and choose where to save.
2. On the sending computer, enter the same port, click **Select Folder**, then **Send Files**.

## Limitations

This is a learning project, so know its limits before relying on it:

- The Sender's **Hostname** field is filled with the local machine's name and is read-only. To send to another computer, change `self.sender_hostname` in `file_transfer_app.py` to the receiver's hostname or IP.
- The transfer protocol sends file names and contents back to back without length headers, so large files or many files can be split or merged wrongly on the receiving side. Check received files before deleting the originals.
- No encryption or authentication: use it only on a network you trust.

## Project layout

```
file_transfer_app.py   the whole app: FileTransferApp (GUI, send and receive threads)
```

## Author

Bereket Zelalem.

## Acknowledgements

- Inspired by [Simple-File-Transfer](https://github.com/Soumi7/Simple-File-Transfer).
- Some socket code adapted from [this tutorial](https://www.thepythoncode.com/article/send-receive-files-using-sockets-python).
