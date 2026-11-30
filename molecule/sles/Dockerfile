FROM registry.suse.com/bci/openjdk:21-sles15

USER root
ENV container=docker

# SLES 15 keeps Python 3.6 as the system interpreter.
# Install Python 3.11 for compatibility with current Ansible modules.
RUN zypper --non-interactive install --no-recommends --auto-agree-with-licenses \
        systemd \
        python311 \
        sudo \
        ca-certificates \
    && zypper clean --all \
    && rm -rf /var/log/lastlog /var/log/tallylog /var/log/zypper.log

# Fail the image build early if the expected interpreter is unavailable.
RUN /usr/bin/python3.11 --version \
    && rpm -q java-21-openjdk-headless

VOLUME ["/sys/fs/cgroup"]
STOPSIGNAL SIGRTMIN+3
CMD ["/usr/lib/systemd/systemd"]
