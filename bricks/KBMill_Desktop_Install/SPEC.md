# KBMill Desktop

Spec sheet for the Linux image that ran. Carroll Miller, d/b/a KBMill. 2026-10-10.

## Names

The window is KBMill Desktop. The package inside the image is `vectorforge_pro`. KBMill and that package are the same vendor.

The image file is `kbmill-desk.tar`. The tag is `kbmill-desk:0.1.0`. The file is 114298880 bytes. A single-layer DVD-5 holds 4707319808 bytes, so this file fits one DVD. No disc has been burned.

## What the image contains

The image opens a finished package, marks a chunk seen, edits a chunk, leaves a chunk out of search, and signs the package. The operating manual is in the image at `/usr/local/share/kbmill/MANUAL.md`. The image can open that file as the package KBMill_Manual.

The screen where a person looks listens on `127.0.0.1:8766`. The calls are `POST /brick/open`, `POST /brick/seen`, `POST /brick/commit`, and `POST /brick/sign`. `GET /` returns the window title and the listen address.

The license marker `/usr/local/share/kbmill/license.required` is inside the image. The image asks for an auditor license that names this host. The variable is `VF_AUDIT_LICENSE`. When that variable is unset, the file is `/var/lib/kbmill/license.json`.

Docker and Podman both load this file. Nothing is pulled. Podman 3.4 shows the tag as `localhost/kbmill-desk:0.1.0`. The container runs with the network off.

## What the image does not contain

The image does not prepare documents. It does not run the public door, the program that asks the finished package, or a chat model. It does not charge a card. The license private key is not in the image. `link_bricks` is not a route on this screen.

## The host

One purchase is one host. The host is the fingerprint the image prints, not the hostname. A license for the programs that prepare the documents does not start this screen. A license for the program that asks the finished package does not start this screen. A license for another fingerprint does not start this screen. A missing file does not start this screen.

The fingerprint command, run inside the container, is `python3 -m vectorforge_pro.plant_license`. That command prints one line and does not read the license. The buyer sends that line through Contact operator. There is no download URL.

## The package

The package file is the handoff. The programs that prepare the documents write it. This screen reads it, and a person may edit it and sign it. Signing does not put the package in this library. An unsigned package still belongs in this library. A stale signature still belongs in this library.

## What was run

A Linux guest with no copy of the repository loaded this file. Docker and Podman each ran it with the network off. With no license, both refused. With a license for the programs that prepare the documents, both refused. With an auditor license for that guest, both opened a zip package, marked one chunk seen, and signed it. Opening it again matched. Nothing was fetched. The private key was not on that guest.

The screen control that opens a zip by path is not on the window yet. The image answers the calls above. Do not describe a button that is not on the screen.
