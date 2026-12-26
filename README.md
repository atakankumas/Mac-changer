# Mac-changer

import subprocess
import random
import re
import sys
import platform
import argparse

def generate_random_mac():
    """Yerel olarak yönetilen (unicast) rastgele bir MAC adresi üretir."""
    # İlk baytın en anlamsız ikinci biti 1 (locally administered), 
    # en anlamsız birinci biti 0 (unicast) olmalıdır (ör. 02, 06, 0A, 0E).
    first_byte = random.choice([0x02, 0x06, 0x0A, 0x0E])
    mac = [first_byte] + [random.randint(0x00, 0xFF) for _ in range(5)]
    return ":".join(f"{byte:02x}" for byte in mac)

def validate_mac(mac):
    """Girilen MAC adresinin formatını doğrular."""
    return bool(re.match(r"^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$", mac))

def get_current_mac(interface, os_type):
    """Belirtilen ağ arayüzünün mevcut MAC adresini döndürür."""
    try:
        output = subprocess.check_output(["ifconfig", interface], stderr=subprocess.DEVNULL).decode()
        match = re.search(r"([0-9a-fA-F]{2}:){5}[0-9a-fA-F]{2}", output)
        return match.group(0) if match else None
    except subprocess.CalledProcessError:
        return None

def change_mac(interface, new_mac):
    """İşletim sistemine göre arayüzün MAC adresini günceller."""
    os_type = platform.system()

    if not validate_mac(new_mac):
        print(f"[-] Hata: Geçersiz MAC adresi formatı ({new_mac}). Örnek: 02:11:22:33:44:55")
        sys.exit(1)

    old_mac = get_current_mac(interface, os_type)
    if not old_mac:
        print(f"[-] Hata: '{interface}' arayüzü bulunamadı veya MAC adresi okunamadı.")
        sys.exit(1)

    print(f"[*] Mevcut MAC ({interface}): {old_mac}")
    print(f"[*] Hedef MAC: {new_mac}")

    try:
        if os_type == "Linux":
            # iproute2 komutları ile arayüzü kapatıp MAC değiştirme ve tekrar açma
            subprocess.run(["ip", "link", "set", "dev", interface, "down"], check=True)
            subprocess.run(["ip", "link", "set", "dev", interface, "address", new_mac], check=True)
            subprocess.run(["ip", "link", "set", "dev", interface, "up"], check=True)
        elif os_type == "Darwin":  # macOS
            # macOS Wi-Fi arayüzleri için bağlantıyı kesip ether adresini güncelleme
            subprocess.run(["ifconfig", interface, "ether", new_mac], check=True)
        else:
            print(f"[-] Desteklenmeyen işletim sistemi: {os_type}")
            sys.exit(1)
    except subprocess.CalledProcessError as e:
        print(f"[-] Komut çalıştırılırken hata oluştu (Yetki/sudo kontrolü yapın): {e}")
        sys.exit(1)

    updated_mac = get_current_mac(interface, os_type)
    if updated_mac and updated_mac.lower() == new_mac.lower():
        print(f"[+] Başarılı! Yeni MAC adresi: {updated_mac}")
    else:
        print("[-] MAC adresi değiştirilemedi. Arayüz meşgul olabilir veya sürücü desteklemiyor olabilir.")

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Linux ve macOS için Python MAC Changer")
    parser.add_argument("-i", "--interface", required=True, help="Ağ arayüzü adı (ör. eth0, wlan0, en0)")
    parser.add_argument("-m", "--mac", help="Yeni MAC adresi (belirtilmezse rastgele üretilir)")
    parser.add_argument("-r", "--random", action="store_true", help="Rastgele MAC adresi ata")

    args = parser.parse_args()

    if args.mac:
        target_mac = args.mac
    else:
        target_mac = generate_random_mac()

    change_mac(args.interface, target_mac)
