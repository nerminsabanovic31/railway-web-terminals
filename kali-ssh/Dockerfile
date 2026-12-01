FROM kalilinux/kali-rolling:latest

ENV TERMINAL_TITLE="Kali Linux (rolling) + SSH"
ENV ENABLE_SSH=1
RUN apt-get update && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends bash sudo tmux openssh-server xz-utils curl wget git vim nano htop less unzip ca-certificates tzdata python3 python3-pip openssh-client procps iputils-ping dnsutils nmap whois netcat-traditional sqlmap ffuf gobuster hydra nikto john hashid whatweb dirb wordlists && rm -rf /var/lib/apt/lists/* && ln -sf /usr/sbin/john /usr/local/bin/john
RUN curl -fsSL --retry 5 --retry-all-errors --retry-delay 3 -o /usr/local/bin/ttyd https://github.com/tsl0922/ttyd/releases/download/1.7.7/ttyd.x86_64 \
 && echo "8a217c968aba172e0dbf3f34447218dc015bc4d5e59bf51db2f2cd12b7be4f55  /usr/local/bin/ttyd" | sha256sum -c - \
 && chmod +x /usr/local/bin/ttyd

COPY motd /etc/motd
COPY entrypoint.sh /usr/local/bin/entrypoint.sh
RUN chmod +x /usr/local/bin/entrypoint.sh

EXPOSE 7681 22
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
