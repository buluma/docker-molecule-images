# syntax=docker/dockerfile:1
FROM openeuler/openeuler:26.09

LABEL maintainer="Michael Buluma <me@buluma.me.ke>"
LABEL build_date="2026-12-28"

LABEL org.opencontainers.image.title="Docker openEuler 26.09 Systemd" \
      org.opencontainers.image.description="openEuler 26.09 Container for Ansible Tests." \
      org.opencontainers.image.url="https://github.com/buluma/docker-molecule-images/" \
      org.opencontainers.image.source="https://github.com/buluma/docker-molecule-images" \
      org.opencontainers.image.licenses="Apache-2.0"

ENV container=docker

# Enable systemd.
RUN dnf -y --repo=OS --repo=update install systemd python3 sudo util-linux which && \
    dnf clean all && \
    rm -rf /var/cache/dnf && \
    rm -rf /lib/systemd/system/multi-user.target.wants/* && \
    rm -rf /etc/systemd/system/*.wants/* && \
    rm -rf /lib/systemd/system/local-fs.target.wants/* && \
    rm -rf /lib/systemd/system/sockets.target.wants/*udev* && \
    rm -rf /lib/systemd/system/sockets.target.wants/*initctl* && \
    rm -rf /lib/systemd/system/sysinit.target.wants/systemd-tmpfiles-setup* && \
    rm -rf /lib/systemd/system/systemd-update-utmp*

CMD ["/usr/lib/systemd/systemd"]
