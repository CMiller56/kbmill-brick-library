# Programs that prepare the documents

Spec sheet for the Linux image that ran. Carroll Miller, d/b/a KBMill. 2026-10-10.

## Names

This image is the programs that prepare the documents. The package inside the image is `vectorforge_pro`. KBMill and that package are the same vendor.

The image file is `kbmill-plant.tar`. The tag is `kbmill-plant:0.1.0`. The file is 3378268160 bytes. A single-layer DVD-5 holds 4707319808 bytes, so this file fits one DVD. No disc has been burned. This file has not been written as an ISO.

## What the image contains

The image prepares a set of documents into a package. It includes the local door, the readers, and the weights the preparation uses. No chat model is in the image. A customer job does not call a model.

The local door listens on `127.0.0.1:8771`. The drop page takes a set of documents. `POST /tool/run` takes a name and a path already on the host. One job runs at a time. A second job waits. A finished job can be downloaded from that session. The drop page does not link to the config page.

The license marker `/usr/local/share/kbmill/license.required` is inside the image. The image prepares documents only when a signed license for these programs names this host. The variable is `VF_PLANT_LICENSE`. When that variable is unset, the file is `/var/lib/kbmill/license.json`.

Docker and Podman both load this file. Nothing is pulled. Podman 3.4 shows the tag as `localhost/kbmill-plant:0.1.0`. The container runs with the network off.

## What the image does not contain

The image does not run the public door, the program that asks the finished package, or the screen where a person looks. It does not charge a card. The license private key is not in the image. The operating manual is not in this image. The drop page does not show a Dealt with list.

## The host

One purchase is one host. The host is the fingerprint the image prints, not the hostname. A license for the program that asks the finished package does not start these programs. A license for another fingerprint does not start these programs. A missing file does not start these programs.

The fingerprint command, run inside the container, is `python3 -m vectorforge_pro.plant_license`. That command prints one line and does not read the license. The buyer sends that line through Contact operator. There is no download URL.

## The package

The package file is the handoff. These programs write it. The screen where a person looks reads it. The program that asks the finished package searches it. An unsigned package still belongs in this library. A stale signature still belongs in this library.

## What was run

A Linux guest with no copy of the repository loaded this file. Docker and Podman each printed the same fingerprint, with the network off. With no license, both refused. With a license for the program that asks the finished package, these programs refused. With a license for these programs for that guest, Docker took two drops. The second drop waited, and both became packages. A tool call on Docker prepared a package. A tool call on Podman prepared a package. Each receipt showed no model turn. Nothing was fetched. The private key was not on that guest.

The guest's older door for these programs was left running. That door is a different image. Loading this file did not replace it.
