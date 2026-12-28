# syntax=docker/dockerfile:1
FROM opensuse/leap:16.1

LABEL maintainer="Michael Buluma <bulumaknight@gmail.com>"
LABEL build_date="2026-12-28"

LABEL org.opencontainers.image.title="openSUSE Leap 16.1 Systemd" \
      org.opencontainers.image.description="openSUSE Leap 16.1 Container for Ansible Tests." \
      org.opencontainers.image.url="https://github.com/buluma/docker-molecule-images/" \
      org.opencontainers.image.source="https://github.com/buluma/docker-molecule-images" \
      org.opencontainers.image.licenses="Apache-2.0"

ENV container=docker

RUN zypper refresh && \
    zypper install -y systemd python3 sudo && \
    zypper clean -a && \
    rm -rf /var/cache/zypp && \
    rm -rf /lib/systemd/system/multi-user.target.wants/* && \
    rm -rf /etc/systemd/system/*.wants/* && \
    rm -rf /lib/systemd/system/local-fs.target.wants/* && \
    rm -rf /lib/systemd/system/sockets.target.wants/*udev* && \
    rm -rf /lib/systemd/system/sockets.target.wants/*initctl* && \
    rm -rf /lib/systemd/system/sysinit.target.wants/systemd-tmpfiles-setup* && \
    rm -rf /lib/systemd/system/systemd-update-utmp*

CMD ["/usr/lib/systemd/systemd"]
