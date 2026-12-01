FROM rockylinux:9

ENV TERMINAL_TITLE="Rocky Linux 9 + SSH"
ENV ENABLE_SSH=1
RUN dnf install -y --allowerasing bash sudo tmux openssh-server curl wget git vim nano less unzip tzdata python3 python3-pip openssh-clients procps-ng iputils bind-utils gcc make && dnf clean all
RUN curl -fsSL --retry 5 --retry-all-errors --retry-delay 3 -o /usr/local/bin/ttyd https://github.com/tsl0922/ttyd/releases/download/1.7.7/ttyd.x86_64 \
 && echo "8a217c968aba172e0dbf3f34447218dc015bc4d5e59bf51db2f2cd12b7be4f55  /usr/local/bin/ttyd" | sha256sum -c - \
 && chmod +x /usr/local/bin/ttyd

COPY motd /etc/motd
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

EXPOSE 7681 22
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
