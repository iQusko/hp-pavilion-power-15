# hp-pavilion-power-15
fix for hibernate on linux
# Гайд: гибернация и рендер шрифтов на HP Pavilion Power 15-cb006ng

Тестировано на: Ubuntu 26.04, GNOME, Wayland, ядро 7.0.0-48-generic.
Основная проблема: без параметров ноутбук не выходит из гибернации, пока не отключить батарею.

## 1. Проверка перед настройкой

Выполните команды и сохраните вывод, чтобы сравнить его после переустановки.

```bash
cat /proc/cmdline
cat /sys/power/mem_sleep      # должно быть [s2idle] deep
cat /sys/power/disk           # должно быть [platform] shutdown ...
cat /sys/power/resume         # ожидается 8:1 (swap-раздел)
cat /proc/swaps
mokutil --sb-state            # SecureBoot disabled
sudo dmidecode -s bios-version
```

Swap-раздел должен быть не меньше объёма ОЗУ. В `/etc/fstab` он должен быть указан по UUID.

## 2. Гибернация

### 2.1. Параметры загрузчика

Файл: `/etc/default/grub`

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash acpi_osi=! acpi_osi=\"Windows 2015\" acpi_ec_no_wakeup=1 mem_sleep_default=s2idle button.lid_init_state=open loglevel=2 vt.global_cursor_default=0"
```

Применение:

```bash
sudo update-grub
sudo update-initramfs -u
```

Параметр `resume=` не требуется: initramfs определяет swap автоматически. Если этого не происходит, добавьте `resume=UUID=<UUID swap-раздела>` в `GRUB_CMDLINE_LINUX_DEFAULT`.

### 2.2. systemd: сон и гибернация

Файл: `/etc/systemd/sleep.conf`

```ini
[Sleep]
AllowSuspend=no
AllowHibernation=yes
HibernateMode=platform
SuspendMode=hibernate
HibernateOnACPower=yes
```

Файл: `/etc/systemd/logind.conf`

```ini
[Login]
HandleLidSwitch=hibernate
HandleLidSwitchExternalPower=hibernate
# Необязательно: кнопка сна вызывает гибернацию
HandleSuspendKey=hibernate
```

Применение:

```bash
sudo systemctl restart systemd-logind
```

### 2.3. Разрешения polkit

Файл: `/etc/polkit-1/rules.d/10-enable-hibernate.rules`

```javascript
polkit.addRule(function(action, subject) {
    if (action.id == "org.freedesktop.login1.hibernate" ||
        action.id == "org.freedesktop.login1.hibernate-multiple-sessions" ||
        action.id == "org.freedesktop.upower.hibernate" ||
        action.id == "org.freedesktop.login1.handle-hibernate-key" ||
        action.id == "org.freedesktop.login1.hibernate-ignore-inhibit")
    {
        return polkit.Result.YES;
    }
});
```

### 2.4. NVIDIA

Файл: `/etc/modprobe.d/nvidia-power-management.conf`

```
options nvidia NVreg_PreserveVideoMemoryAllocations=1
options nvidia NVreg_TemporaryFilePath=/tmp/nvidia
```

Применение: `sudo update-initramfs -u` и перезагрузка.

### 2.5. Проверка

```bash
sudo systemctl hibernate
```

После включения ноутбук должен выйти из гибернации без отключения батареи.

## 3. Рендер шрифтов

### 3.1. Системный уровень (GNOME)

```bash
gsettings set org.gnome.desktop.interface font-hinting 'slight'        # none, slight, medium, full
gsettings set org.gnome.desktop.interface font-antialiasing 'rgba'     # none, grayscale, rgba
```

Переменная для FreeType:

```bash
echo 'FREETYPE_PROPERTIES="truetype:interpreter-version=35"' | sudo tee -a /etc/environment
```

Выйдите из сеанса и войдите снова, чтобы переменная применилась.

### 3.2. Экран входа GDM

```bash
sudo mkdir -p /etc/dconf/profile
cat << 'EOF' | sudo tee /etc/dconf/profile/gdm
user-db:user
system-db:gdm
file-db:/usr/share/gdm/greeter-dconf-defaults
EOF
sudo dconf update
```

### 3.3. Flatpak

Переменная для всех Flatpak-приложений:

```bash
sudo flatpak override --env=FREETYPE_PROPERTIES="truetype:interpreter-version=35"
```

Проверка: `flatpak override --show`.

### 3.4. Snap

Snap-приложения не наследуют переменные из `/etc/environment`. Один из способов: скопировать ярлык приложения и задать переменную в нём.

```bash
mkdir -p ~/.local/share/applications
cp /var/lib/snapd/desktop/applications/firefox_firefox.desktop ~/.local/share/applications/
sed -i 's|^Exec=|Exec=env FREETYPE_PROPERTIES="truetype:interpreter-version=35" |' ~/.local/share/applications/firefox_firefox.desktop
```

Имя файла ярлыка зависит от приложения. Проверьте его в `/var/lib/snapd/desktop/applications/`.

## 4. Переустановка: что сохранить и где проверить

Перед переустановкой скопируйте файлы:

```bash
mkdir -p ~/backup-config
sudo cp /etc/default/grub /etc/systemd/sleep.conf /etc/systemd/logind.conf ~/backup-config/
sudo cp /etc/polkit-1/rules.d/10-enable-hibernate.rules /etc/modprobe.d/nvidia-power-management.conf ~/backup-config/
sudo cp /etc/environment ~/backup-config/
sudo cp /etc/dconf/profile/gdm ~/backup-config/
```

Расположение файлов по дистрибутивам:

| Настройка | Ubuntu / Mint | Fedora | Arch |
|---|---|---|---|
| Параметры ядра | `/etc/default/grub`, `sudo update-grub` | `/etc/default/grub`, `sudo grub2-mkconfig -o /boot/grub2/grub.cfg` или `grubby --update-kernel=ALL --args=...` | `/etc/default/grub`, `sudo grub-mkconfig -o /boot/grub/grub.cfg` |
| initramfs | `update-initramfs -u` | `dracut -f` (resume обычно уже в модулях) | `/etc/mkinitcpio.conf`, в `HOOKS` нужен `resume`, затем `mkinitcpio -P` |
| systemd sleep, logind, polkit | Без изменений | Без изменений | Без изменений |
| Переменные окружения | `/etc/environment` | `/etc/environment` | `/etc/environment` |
| Настройки GNOME | `gsettings` | `gsettings` | `gsettings` |
| Экран входа GDM | `/etc/dconf/profile/gdm` | `/etc/dconf/profile/gdm` | `/etc/dconf/profile/gdm` |
| NVIDIA | `/etc/modprobe.d/` | `/etc/modprobe.d/` (драйвер через akmod) | `/etc/modprobe.d/` (пакет nvidia-utils) |

Для Fedora и Arch путь и команды нужно проверить на месте: версии GRUB, initramfs и драйверов отличаются.

## 5. Контрольный список после переустановки

- [ ] `cat /sys/power/resume` показывает swap-раздел
- [ ] `cat /sys/power/disk` показывает `[platform]`
- [ ] `sudo systemctl hibernate` выводит ноутбук в гибернацию и выходит из неё без отключения батареи
- [ ] Закрытие крышки вызывает гибернацию
- [ ] Шрифты в GNOME, Flatpak и Snap отображаются с нужным рендером
