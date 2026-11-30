
FROM registry.suse.com/bci/openjdk:21-sles15

USER root
ENV container=docker

# Install packages required by Ansible and systemd.
RUN zypper --non-interactive install --no-recommends \
        --auto-agree-with-licenses \
        systemd \
        python311 \
        sudo \
        ca-certificates \
    && zypper clean --all \
    && rm -rf /var/log/lastlog \
              /var/log/tallylog \
              /var/log/zypper.log

# Ensure Python 3.11 is available.
RUN /usr/bin/python3.11 --version \
    && rpm -q java-21-openjdk-headless

# JRuby requires an executable temporary directory.
RUN chmod 1777 /tmp

VOLUME ["/sys/fs/cgroup"]

STOPSIGNAL SIGRTMIN+3

CMD ["/usr/lib/systemd/systemd"]
