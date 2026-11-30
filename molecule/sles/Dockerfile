FROM registry.suse.com/bci/openjdk:21-sles15

USER root
ENV container=docker

# Install systemd and the Python dependencies required by Ansible.
# The base image already provides the SLES 15 OpenJDK 21 runtime.
RUN zypper --non-interactive install --no-recommends --auto-agree-with-licenses \
        systemd \
        python3 \
        python3-xml \
        python3-rpm \
        sudo \
        ca-certificates \
    && zypper clean --all \
    && rm -rf /var/log/lastlog /var/log/tallylog /var/log/zypper.log

RUN rpm -q java-21-openjdk-headless

VOLUME ["/sys/fs/cgroup"]
STOPSIGNAL SIGRTMIN+3
CMD ["/usr/lib/systemd/systemd"]
