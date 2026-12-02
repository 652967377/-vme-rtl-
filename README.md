# -vme-rtl-
name: Generate VME RTL

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  generate:
    runs-on: ubuntu-24.04
    timeout-minutes: 60
    steps:
      - name: Checkout verified upstream revision
        uses: actions/checkout@v5
        with:
          repository: google-coral/coralnpu
          ref: 2ad41bc9bec6ceacebde467ed31f2f114d43cc21
          persist-credentials: false

      - name: Install build prerequisites
        run: |
          sudo apt-get update
          sudo apt-get install -y build-essential clang ninja-build pkg-config zip unzip

      - name: Set up Bazel
        uses: bazel-contrib/setup-bazel@0.15.0
        with:
          bazelisk-cache: true
          repository-cache: true
          disk-cache: vme-production

      - name: Generate production VME RTL package
        run: |
          bazel build --jobs=2 //hdl/chisel/src/coralnpu/prod:VmeCoreMiniAxi.zip

      - name: Prepare downloadable package and provenance
        shell: bash
        run: |
          set -euo pipefail
          mkdir -p vme-download
          cp bazel-bin/hdl/chisel/src/coralnpu/prod/VmeCoreMiniAxi.zip vme-download/
          git rev-parse HEAD > vme-download/SOURCE_COMMIT.txt
          cd vme-download
          sha256sum VmeCoreMiniAxi.zip > SHA256SUMS.txt
          unzip -Z1 VmeCoreMiniAxi.zip > PACKAGE_FILES.txt
          grep -E '(^|/)VmeCoreMiniAxi[.]sv$' PACKAGE_FILES.txt

      - name: Upload downloadable RTL
        uses: actions/upload-artifact@v4
        with:
          name: VmeCoreMiniAxi-production
          path: vme-download/
          if-no-files-found: error
          retention-days: 14
