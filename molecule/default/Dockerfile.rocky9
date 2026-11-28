FROM rockylinux:9

ENV container=docker

RUN dnf -y install \
        systemd \
        python3 \
        sudo \
        ca-certificates \
        curl \
    && dnf clean all \
    && rm -rf /var/cache/dnf

STOPSIGNAL SIGRTMIN+3

CMD ["/usr/sbin/init"]
