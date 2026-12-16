# Generate FCOS disk image with image-builder - experimentation

## Overview

This work aims to identify the missing pieces required to FCOS disk images using `image-builder-cli`.
We use `image-builder-cli` instead of `bootc-image-builder` because it is the designated successor in the near future.
Adopting the target binary now helps catch issues early and ensures we receive updates first, as `bootc-image-builder` inherits its changes from i-b-c.

This is a logical continuation of the work done in [coreos-assembler PR #4224](https://github.com/coreos/coreos-assembler/pull/4224/),
which introduced the ability to use `bootc install to-filesystem` for FCOS image generation.

## Goals

 1. Identify gaps between current `image-builder` capabilities and FCOS requirements
 2. Document the missing features/stages needed for full FCOS support
 3. Propose solutions that can be contributed upstream to `osbuild/images`.
 4. Develop and iterate on an image-builder Tekton task for Konflux.
 5. Develop an automated workflow with Konflux and its facilities

## Requirements

 1. We aim to not define any custom tekton task and use only upstream vetted tasks.
    We treat konflux as a black-box that we don't own, in order to conform with coforma-compliance
    policies.

## Repository structure

```
.
├── .github/
│   ├── merge-blueprints.py       # Merges layered blueprints into one (concatenates kernel args)
│   └── workflows/
│       └── check-blueprints.yaml # CI: ensures generated blueprints are up to date
│
├── .tekton/                      # Konflux/Tekton pipeline definitions
│   ├── rawhide-x86-*-{pull-request,push}.yaml
│   └── tasks/
│       └── image-builder.yaml    # Tekton task for image-builder-cli
│
├── blueprints/
│   ├── sources/                  # Source blueprint layers (hand-edited)
│   │   ├── shared/
│   │   │   ├── base.toml         # Common blueprint: image name, ignition firstboot, shared kargs
│   │   │   └── x86_64.toml      # Arch-specific shared kargs (e.g. $ignition_firstboot)
│   │   ├── qemu/                 # One dir per platform
│   │   │   ├── x86_64.toml      # ignition.platform.id + console kargs + grub config
│   │   │   ├── aarch64.toml
│   │   │   └── ...
│   │   ├── metal/
│   │   ├── aws/
│   │   └── ...                   # applehv, azure, gcp, hetzner, ibmcloud, kubevirt,
│   │                             # openstack, oraclecloud, proxmoxve, virtualbox, vmware
│   └── generated/                # Auto-generated merged blueprints (do not edit)
│       ├── qemu-x86_64.toml
│       ├── metal-aarch64.toml
│       └── ...                   # One file per platform-arch combination
│
├── image-builder-config.yaml     # Builder and CLI image references
└── platforms.yaml                # Canonical console kargs per arch/platform (reference)
```

### Design principles

- **Blueprints are layered** and merged by `.github/merge-blueprints.py`.
  The script deep-merges TOML files in order, with one special rule:
  `customizations.kernel.append` values are **concatenated** (space-separated)
  instead of overridden, so kernel arguments accumulate across layers.
  1. `blueprints/sources/shared/base.toml` — config common to every image (ignition firstboot, name, shared kargs)
  2. `blueprints/sources/shared/<arch>.toml` *(optional)* — arch-specific shared kargs
  3. `blueprints/sources/<platform>/<arch>.toml` — platform ID, console kargs, and grub config

  Future variants (e.g. `debug`) can add a fourth layer.

- Each `<platform>/<arch>.toml` is explicit and self-contained — every arch has
  its own file even when the kargs happen to be identical.

- **`blueprints/generated/`** contains pre-merged blueprints (one per
  platform-arch combination) produced by `merge-blueprints.py --generate-all`.
  These files are committed to the repo and validated by CI — do not edit
  them by hand.

## Usage

```bash
TARGET_FCOS_IMAGE=quay.io/fedora/fedora-coreos:rawhide
BUILDER=quay.io/bootc-devel/fedora-bootc-rawhide-standard

# verify the bootc configuration
sudo podman run --rm $TARGET_FCOS_IMAGE bootc install print-configuration | jq

mkdir -p output

alias ibc='sudo podman run --rm --privileged \
           --network=none \
           -v /var/lib/containers/storage:/var/lib/containers/storage \
           -v ./output:/output \
           -v .:/srv \
           ghcr.io/osbuild/image-builder:latest'

# Regenerate all merged blueprints (sources → generated)
python3 .github/merge-blueprints.py --generate-all

# Or merge specific layers manually:
python3 .github/merge-blueprints.py -o blueprint-merged.toml \
    blueprints/sources/shared/base.toml \
    blueprints/sources/shared/x86_64.toml \
    blueprints/sources/qemu/x86_64.toml

ibc build qcow2 \
          --bootc-build-ref $BUILDER \
          --bootc-ref $TARGET_FCOS_IMAGE \
          --output-dir fedora-coreos \
          --output-name fedora-coreos-rawhide \
          --with-buildlog \
          --with-manifest \
          --with-metrics \
          --blueprint /srv/blueprints/generated/qemu-x86_64.toml

# Boot the image with cosa
cosa run -c --qemu-image output/fedora-coreos/fedora-coreos-rawhide.qcow2

# Run the tests
kola run --qemu-image output/fedora-coreos/fedora-coreos-rawhide.qcow2
```

### Bootc update source in Tekton

The image-builder task separates the installed content (`SOURCE_IMAGE`) from the
guest's update origin (`BOOTC_TARGET_REF`) using image-builder's
`--bootc-target-ref` option. Both rawhide pipelines retain their digest-pinned
Konflux source and set `bootc-target-ref` to
`quay.io/fedora/fedora-coreos:rawhide`, so future updates follow the official FCOS
rawhide channel.

### Adding a new platform

1. Create `blueprints/sources/<platform>/<arch>.toml` for each supported arch.
2. Add the platform name to `_PLATFORM_DIRS` in `.github/merge-blueprints.py`.
3. Regenerate: `python3 .github/merge-blueprints.py --generate-all`
4. Commit both the source and the generated files.

CI (`check-blueprints.yaml`) will fail if generated files are out of date.

### Console karg reference

Console kargs follow the canonical FCOS
[platforms.yaml](https://github.com/coreos/fedora-coreos-config/blob/testing-devel/platforms.yaml).

## Konflux output

The output of the pipelines in `.tekton` is an OCI manifest containing all the built disk images
as well as the original container.

The disk images entries are identified with the `artifactType` attribute, built injecting the
platform and the file extension.
e.g. for the qemu artifact, the resulting `artifactType` string
would be `application/vnd.diskimage.qemu.qcow2`.

So retrieving the QEMU disk image can be done with :
```
DIGEST=$(oras manifest fetch <registry>/<repo>:<tag> | \
  jq -r '.manifests[] | select(.artifactType=="application/vnd.diskimage.qemu.qcow2") | .digest')
oras pull <registry>/<repo>@${DIGEST}
```

Here is a quick bash function as a helper
```bash
disk_image_digest() (
  set -o pipefail
  local image_url="$1"
  local arch="${2:-$(arch)}"
  local image_type="${3:-qemu.qcow2}"

  if [[ -z "$image_url" ]]; then
    echo "Usage: disk_image_digest <image-url> [arch] [disk-image-type]" >&2
    return 1
  fi

  oras manifest fetch "$image_url" |
    jq -er \
      --arg arch "$arch" \
      --arg type "application/vnd.diskimage.${image_type}" \
      '.manifests[]
       | select(.platform.architecture == $arch and .artifactType == $type)
       | .digest'
)
```

