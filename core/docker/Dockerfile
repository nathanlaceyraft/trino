# syntax=docker/dockerfile:1.7-labs

ARG BASE_REGISTRY=ghcr.io/raft-tech

FROM ${BASE_REGISTRY}/chainguard/teamraft.com/static:latest@sha256:ac1f3b1e55e43773489e5000694edc3db5b2e7256b4dcaf7a31d7aa3ce28d955

COPY --chown=trino:trino --exclude=bin/darwin-* --exclude=bin/linux-* trino-server /usr/lib/trino

USER nonroot
