# The program that asks the finished package

Spec sheet for the Linux image that ran. Carroll Miller, d/b/a KBMill. 2026-10-10.

## Names

This image is the program that asks the finished package. The Constructor is that program. The package inside the image is `vectorforge_pro`. KBMill and that package are the same vendor.

The image file is `kbmill-shelf.tar`. The tag is `kbmill-shelf:0.1.0`. The file is 1966346240 bytes. A single-layer DVD-5 holds 4707319808 bytes, so this file fits one DVD. No disc has been burned. This file has not been written as an ISO.

## What the image contains

The image answers a question from packages it has been given. It does not prepare documents, and it does not edit a package. No chat model is in the image. The question is embedded with the weights in the image.

The baked config is `/usr/local/share/kbmill/shelf.json`. The library folder is `/library`. The listen address is `127.0.0.1:8772`. A model calls this program at `/mcp` on that door. The tools are `list_shelf`, `open_set`, and `search_shelf`. `list_shelf` reads the card. `open_set` chooses at most 3 packages by default, and 4 at the hard stop. `search_shelf` returns cites from those packages. A chunk left out of search stays out of the cites. `link_bricks` is not a tool.

`GET /status` reports the library folder, whether the card is loaded, and the counts. It does not return a passage. There is no drop page and no config page. The tool call has no password.

The catalog is written from inside the image. On the baked library path the command is `python3 -m vectorforge_pro.indexer build /library`. That writes `catalog.json` and `CATALOG.md` in `/library`. A later batch uses `python3 -m vectorforge_pro.indexer update`. This program does not build the catalog by itself.

The license marker `/usr/local/share/kbmill/license.required` is inside the image. The image listens only when a signed license for this program names this host. The variable is `VF_SHELF_LICENSE`. When that variable is unset, the file is `/var/lib/kbmill/license.json`.

Docker and Podman both load this file. Nothing is pulled. Podman 3.4 shows the tag as `localhost/kbmill-shelf:0.1.0`. The container runs with the network off.

## What the image does not contain

The image does not prepare documents, does not run the screen where a person looks, and does not run the public door. It does not charge a card. The license private key is not in the image. The operating manual is not in this image. There is no upload route.

## The host

One purchase is one host. The host is the fingerprint the image prints, not the hostname. A license for the programs that prepare the documents does not start this program. A license for the screen where a person looks does not start this program. A license for another fingerprint does not start this program. A missing file does not start this program.

The fingerprint command, run inside the container, is `python3 -m vectorforge_pro.plant_license`. That command prints one line and does not read the license. The buyer sends that line through Contact operator. There is no download URL.

## The package

The package file is the handoff. The programs that prepare the documents write it. This program searches it. The screen where a person looks may edit it and sign it. An unsigned package still belongs in this library. A stale signature still belongs in this library. Copying a package into the library folder does not put it on the card until the catalog is built from inside this image.

## What was run

A Linux guest with no copy of the repository loaded this file. Docker and Podman each ran it with the network off. With no license, both refused. With a license for the programs that prepare the documents, both refused. With a license for this program for that guest, both listed the card, chose a package, and returned cites from that package. `link_bricks` was refused. The weights in the image embedded the question. Nothing was fetched. The private key was not on that guest.

The guest's door for the programs that prepare the documents was left running. Loading this file did not replace it.
