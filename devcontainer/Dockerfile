FROM ghcr.io/biomejs/biome:latest@sha256:c80979f52821ead44985db66b9d5ccdabf6336e6cff29193aad1d72f63fb1872 AS biome

FROM mcr.microsoft.com/vscode/devcontainers/base@sha256:41ff7ce12ec45f2704f27a6e091831186ad922ec8112e6339425bfefdf5a70f9

COPY --from=biome /usr/local/bin/biome /usr/local/bin/biome
