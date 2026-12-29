
#!/usr/bin/env bash

# ==========================================================
# UBUNTU SERVER 26.04 INTERACTIVE SETUP WIZARD
# Author: Walid Umar
# ==========================================================

set -Eeuo pipefail

VERSION="2.0"
LOG="/var/log/ubuntu26-wizard.log"
BACKUP="/root/ubuntu26-backup-$(date +%Y%m%d-%H%M%S)"

export DEBIAN_FRONTEND=noninteractive

# ---------------- COLORS ----------------

RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
CYAN='\033[0;36m'
NC='\033[0m'

# ---------------- LOGGING ----------------

mkdir -p "$(dirname "$LOG")"
touch "$LOG"
exec > >(tee -a "$LOG") 2>&1

# ---------------- FUNCTIONS ----------------

line() {
    echo "========================================================"
}

header() {
    clear 2>/dev/null || true
    line
    echo -e "${CYAN} $1 ${NC}"
    line
}

info() {
    echo -e "${BLUE}[INFO]${NC} $1"
}

success() {
    echo -e "${GREEN}[OK]${NC} $1"
}

warning() {
    echo -e "${YELLOW}[WARNING]${NC} $1"
}

error() {
    echo -e "${RED}[ERROR]${NC} $1"
}

confirm() {
    local answer
    while true; do
        read -r -p "$(echo -e "${YELLOW}$1 [y/N]: ${NC}")" answer
        case "$answer" in
            y|Y|yes|YES) return 0 ;;
            n|N|no|NO|"") return 1 ;;
            *) echo "Masukkan y atau n." ;;
        esac
    done
}

pause() {
    echo
    read -r -p "Tekan ENTER untuk melanjutkan..."
}

ask_value() {
    local prompt="$1"
    local default="$2"
    local result

    read -r -p "$prompt [$default]: " result
    echo "${result:-$default}"
}

skip_step() {
    warning "Tahap dilewati."
}

# ---------------- ROOT CHECK ----------------

if [[ "$EUID" -ne 0 ]]; then
    error "Jalankan menggunakan sudo."
    exit 1
fi

source /etc/os-release

if [[ "$ID" != "ubuntu" ]]; then
    error "Script hanya untuk Ubuntu."
    exit 1
fi

mkdir -p "$BACKUP"

# ---------------- START ----------------

header "UBUNTU SERVER 26.04 SETUP WIZARD"

echo "Version : $VERSION"
echo "Hostname: $(hostname)"
echo "OS      : $PRETTY_NAME"
echo "Kernel  : $(uname -r)"
echo "Date    : $(date)"
echo "Backup  : $BACKUP"
echo

if ! confirm "Mulai proses konfigurasi server?"; then
    exit 0
fi

# ==========================================================
# STEP 01 - SYSTEM INFORMATION
# ==========================================================

header "STEP 01 - SYSTEM INFORMATION"

hostnamectl
echo
ip -br address
echo
df -h
echo
free -h

pause

# ==========================================================
# STEP 02 - APT UPDATE
# ==========================================================

header "STEP 02 - SYSTEM UPDATE & UPGRADE"

echo "Perintah yang akan dijalankan:"
echo " - apt update"
echo " - apt upgrade"
echo " - apt full-upgrade"
echo

if confirm "Jalankan update dan upgrade sistem?"; then

    apt-get update

    apt-get upgrade -y

    if confirm "Lanjutkan full-upgrade?"; then
        apt-get full-upgrade -y
    fi

    success "Update selesai."
else
    skip_step
fi

# ==========================================================
# STEP 03 - TIMEZONE & NTP
# ==========================================================

header "STEP 03 - TIMEZONE & DATE-TIME"

echo "Timezone saat ini:"
timedatectl
echo
echo "Pilih timezone:"
echo "1. Asia/Jakarta"
echo "2. Asia/Makassar"
echo "3. Asia/Jayapura"
echo "4. Custom timezone"
echo "5. Lewati"

read -r -p "Pilihan [1-5]: " tz_choice

case "$tz_choice" in
    1) TIMEZONE="Asia/Jakarta" ;;
    2) TIMEZONE="Asia/Makassar" ;;
    3) TIMEZONE="Asia/Jayapura" ;;
    4)
        TIMEZONE=$(ask_value "Masukkan timezone" "Asia/Makassar")
        ;;
    *)
        TIMEZONE=""
        ;;
esac

if [[ -n "$TIMEZONE" ]]; then

    if timedatectl list-timezones | grep -Fxq "$TIMEZONE"; then

        if confirm "Set timezone menjadi $TIMEZONE?"; then
            timedatectl set-timezone "$TIMEZONE"
            success "Timezone berhasil diubah."
        fi

    else
        error "Timezone tidak valid."
    fi
fi

echo
echo "Konfigurasi NTP menggunakan Chrony."

if confirm "Install dan aktifkan Chrony?"; then

    apt-get install -y chrony

    systemctl enable --now chrony

    timedatectl set-ntp true

    success "NTP telah diaktifkan."
fi

timedatectl
pause

# ==========================================================
# STEP 04 - STANDARD PACKAGES
# ==========================================================

header "STEP 04 - INSTALL STANDARD PACKAGES"

PACKAGES=(
    software-properties-common
    ca-certificates
    gnupg
    lsb-release
    unattended-upgrades
    apt-listchanges
    needrestart
    ufw
    fail2ban
    openssh-server
    git
    curl
    wget
    rsync
    unzip
    zip
    tar
    gzip
    xz-utils
    vim
    nano
    htop
    btop
    tmux
    screen
    tree
    jq
    net-tools
    dnsutils
    iputils-ping
    traceroute
    tcpdump
    mtr-tiny
    nmap
    socat
    lsof
    ncdu
    iotop
    sysstat
    smartmontools
    logrotate
    bash-completion
)

echo "Paket yang akan diinstal:"
printf '%s\n' "${PACKAGES[@]}"
echo

if confirm "Install seluruh paket di atas?"; then
    apt-get install -y "${PACKAGES[@]}"
    success "Standard packages berhasil diinstal."
else
    skip_step
fi

pause

# ==========================================================
# STEP 05 - SSH HARDENING
# ==========================================================

header "STEP 05 - SSH SECURITY HARDENING"

echo "Konfigurasi SSH saat ini:"
sshd -T 2>/dev/null | grep -E \
'^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries)' || true

echo
echo "Pilih metode autentikasi:"
echo "1. Password + SSH Key"
echo "2. SSH Key only (pastikan key sudah diuji)"
echo "3. Lewati"

read -r -p "Pilihan [1-3]: " ssh_auth

SSH_PORT=$(ask_value "SSH port" "22")

if [[ ! "$SSH_PORT" =~ ^[0-9]+$ ]] ||
   (( SSH_PORT < 1 || SSH_PORT > 65535 )); then
    error "Port SSH tidak valid. Tahap SSH dilewati."
    ssh_auth=3
fi

if [[ "$ssh_auth" == "1" || "$ssh_auth" == "2" ]]; then

    if confirm "Terapkan hardening SSH pada port $SSH_PORT?"; then

        mkdir -p /etc/ssh/sshd_config.d

        cp -a /etc/ssh/sshd_config \
            "$BACKUP/sshd_config"

        cat > /etc/ssh/sshd_config.d/99-hardening.conf <<EOF
Port $SSH_PORT
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication $([[ "$ssh_auth" == "1" ]] && echo yes || echo no)
KbdInteractiveAuthentication no
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
MaxSessions 5
X11Forwarding no
AllowAgentForwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
UseDNS no
LogLevel VERBOSE
EOF

        if sshd -t; then
            systemctl reload ssh
            success "SSH hardening berhasil."
        else
            error "Konfigurasi SSH tidak valid."
            rm -f /etc/ssh/sshd_config.d/99-hardening.conf
            error "Konfigurasi baru dibatalkan."
            exit 1
        fi
    fi
else
    skip_step
fi

pause

# ==========================================================
# STEP 06 - UFW FIREWALL
# ==========================================================

header "STEP 06 - UFW FIREWALL"

echo "Port default yang akan diizinkan:"
echo "SSH  : $SSH_PORT"
echo "HTTP : 80"
echo "HTTPS: 443"

if confirm "Konfigurasi UFW?"; then

    if [[ -n "${SSH_PORT:-}" ]]; then
        ufw allow "${SSH_PORT}/tcp" comment 'SSH'
    fi

    ufw allow 80/tcp comment 'HTTP'
    ufw allow 443/tcp comment 'HTTPS'

    ufw default deny incoming
    ufw default allow outgoing

    echo
    ufw status verbose

    if confirm "Aktifkan UFW sekarang?"; then
        ufw --force enable
        systemctl enable ufw
        success "Firewall aktif."
    fi

else
    skip_step
fi

pause

# ==========================================================
# STEP 07 - FAIL2BAN
# ==========================================================

header "STEP 07 - FAIL2BAN"

echo "Default configuration:"
echo "Max retry : 5"
echo "Find time : 10 minutes"
echo "Ban time  : 1 hour"

F2B_RETRY=$(ask_value "Max retry" "5")
F2B_FINDTIME=$(ask_value "Find time" "10m")
F2B_BANTIME=$(ask_value "Ban time" "1h")

if confirm "Aktifkan proteksi Fail2ban SSH?"; then

    mkdir -p /etc/fail2ban/jail.d

    cat > /etc/fail2ban/jail.d/sshd.local <<EOF
[DEFAULT]
backend = systemd
usedns = no
bantime = $F2B_BANTIME
findtime = $F2B_FINDTIME
maxretry = $F2B_RETRY
banaction = ufw

[sshd]
enabled = true
port = $SSH_PORT
filter = sshd
EOF

    if fail2ban-client -t; then
        systemctl enable --now fail2ban
        systemctl restart fail2ban
        success "Fail2ban aktif."
    else
        error "Konfigurasi Fail2ban tidak valid."
        exit 1
    fi

fi

pause

# ==========================================================
# STEP 08 - AUTOMATIC SECURITY UPDATES
# ==========================================================

header "STEP 08 - AUTOMATIC SECURITY UPDATES"

echo "Fitur:"
echo "- Automatic package list updates"
echo "- Automatic unattended upgrades"
echo "- Remove unused dependencies"
echo "- No automatic reboot"

if confirm "Aktifkan automatic security updates?"; then

    apt-get install -y unattended-upgrades

    cat > /etc/apt/apt.conf.d/20auto-upgrades <<'EOF'
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Download-Upgradeable-Packages "1";
APT::Periodic::AutocleanInterval "7";
APT::Periodic::Unattended-Upgrade "1";
EOF

    cat > /etc/apt/apt.conf.d/52unattended-upgrades-local <<'EOF'
Unattended-Upgrade::Automatic-Reboot "false";
Unattended-Upgrade::Remove-Unused-Dependencies "true";
Unattended-Upgrade::Remove-New-Unused-Dependencies "true";
Unattended-Upgrade::Remove-Unused-Kernel-Packages "true";
EOF

    systemctl enable --now apt-daily.timer
    systemctl enable --now apt-daily-upgrade.timer

    success "Automatic security updates dikonfigurasi."
fi

pause

# ==========================================================
# STEP 09 - SYSTEM MAINTENANCE
# ==========================================================

header "STEP 09 - SYSTEM MAINTENANCE"

echo "Perintah:"
echo "- apt autoremove"
echo "- apt autoclean"

if confirm "Bersihkan paket yang tidak digunakan?"; then

    apt-get autoremove -y
    apt-get autoclean

    success "Maintenance selesai."
fi

pause

# ==========================================================
# STEP 10 - FINAL VERIFICATION
# ==========================================================

header "STEP 10 - FINAL VERIFICATION"

echo "SSH:"
systemctl is-active ssh || true

echo
echo "UFW:"
ufw status verbose

echo
echo "Fail2ban:"
fail2ban-client status || true

echo
echo "Chrony:"
systemctl is-active chrony || true

echo
echo "Unattended Upgrades:"
systemctl is-active unattended-upgrades || true

echo
echo "Disk:"
df -h

echo
echo "Memory:"
free -h

echo
echo "Listening ports:"
ss -tulpn

echo

line
success "UBUNTU SERVER SETUP WIZARD FINISHED"
line

echo "Backup: $BACKUP"
echo "Log   : $LOG"

if confirm "Periksa apakah perlu reboot?"; then
    if [[ -f /var/run/reboot-required ]]; then
        warning "Reboot diperlukan."
        if confirm "Reboot server sekarang?"; then
            systemctl reboot
        fi
    else
        success "Tidak ada indikator reboot-required."
    fi
fi

echo "Selesai."
