# syntax=docker/dockerfile:1.7-labs

ARG BASE_REGISTRY=ghcr.io/raft-tech

FROM ${BASE_REGISTRY}/chainguard/teamraft.com/static:latest@sha256:7089304686c68ae69f5c02a49b711e375abd1e5a7ccb0d211091fce93c48daf6

COPY --chown=trino:trino --exclude=bin/darwin-* --exclude=bin/linux-* trino-server /usr/lib/trino

USER nonroot
