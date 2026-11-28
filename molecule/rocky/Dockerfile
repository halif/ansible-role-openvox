FROM rockylinux/rockylinux:9

ENV container=docker

# Install packages required by Ansible and systemd
RUN dnf -y install \
        systemd \
        python3 \
        sudo \
        ca-certificates \
    && dnf clean all \
    && rm -rf /var/cache/dnf

# Prepare systemd for running inside Docker
RUN (cd /lib/systemd/system/sysinit.target.wants/; \
        for i in *; do \
            [ "$i" = "systemd-tmpfiles-setup.service" ] || rm -f "$i"; \
        done) \
    && rm -f /lib/systemd/system/multi-user.target.wants/* \
    && rm -f /etc/systemd/system/*.wants/* \
    && rm -f /lib/systemd/system/local-fs.target.wants/* \
    && rm -f /lib/systemd/system/sockets.target.wants/*udev* \
    && rm -f /lib/systemd/system/sockets.target.wants/*initctl* \
    && rm -f /lib/systemd/system/basic.target.wants/* \
    && rm -f /lib/systemd/system/anaconda.target.wants/*

VOLUME ["/sys/fs/cgroup"]

STOPSIGNAL SIGRTMIN+3

CMD ["/usr/sbin/init"]