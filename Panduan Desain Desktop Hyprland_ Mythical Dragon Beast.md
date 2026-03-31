# Panduan Desain Desktop Hyprland: Mythical Dragon Beast

Selamat datang di panduan komprehensif untuk mengubah desktop EndeavourOS Anda menjadi lingkungan kerja yang canggih, modern, dan elegan dengan Hyprland, terinspirasi dari wallpaper anime samurai dan naga ungu-biru Anda. Panduan ini akan memandu Anda melalui setiap langkah, mulai dari persiapan hingga implementasi konfigurasi, memastikan proses yang semudah dan seakurat mungkin.

## 1. Gambaran Umum Desain

Desain ini berpusat pada estetika **modern, elegan, dan canggih**, dengan palet warna yang diambil langsung dari wallpaper Anda. Dominasi warna ungu gelap, biru, dan aksen merah muda neon akan menciptakan suasana yang imersif dan menawan. Kami akan menggunakan komponen-komponen ricing Hyprland yang paling populer dan efisien untuk mencapai tampilan yang mulus dan fungsionalitas yang optimal.

**Elemen Kunci Desain:**

*   **Palet Warna:** Ungu gelap, biru tua, dan aksen merah muda neon untuk konsistensi visual.
*   **Tipografi:** Font modern dan bersih seperti Noto Sans CJK JP untuk keterbacaan yang optimal.
*   **Layout:** Hyprland sebagai tiling window manager untuk manajemen jendela yang efisien.
*   **Komponen UI:** Waybar untuk panel status, Rofi untuk peluncur aplikasi, dan Kitty sebagai terminal emulator, semuanya disesuaikan agar selaras dengan tema.
*   **Efek Visual:** Blur, shadow, dan animasi halus untuk sentuhan modern dan elegan.

## 2. Persiapan Awal

Sebelum memulai, pastikan sistem EndeavourOS Anda sudah terinstal dengan KDE Plasma. Kami akan mengintegrasikan Hyprland di samping KDE Plasma, memungkinkan Anda untuk memilih sesi desktop saat login.

### 2.1. Instalasi Dependensi Dasar

Buka terminal dan instal paket-paket dasar yang diperlukan:

```bash
sudo pacman -Syu
sudo pacman -S hyprland kitty rofi waybar dunst polkit-kde-agent brightnessctl playerctl grim slurp swww qt5ct
```

*   **`hyprland`**: Tiling Window Manager utama.
*   **`kitty`**: Terminal emulator yang cepat dan kaya fitur.
*   **`rofi`**: Peluncur aplikasi dan pengganti menu yang sangat dapat disesuaikan.
*   **`waybar`**: Panel status yang ringan dan dapat dikonfigurasi.
*   **`dunst`**: Daemon notifikasi yang ringan dan tidak mengganggu.
*   **`polkit-kde-agent`**: Agen otentikasi Polkit untuk KDE, penting untuk izin sistem.
*   **`brightnessctl`**: Utilitas baris perintah untuk mengontrol kecerahan layar.
*   **`playerctl`**: Utilitas baris perintah untuk mengontrol pemutar media.
*   **`grim`**: Utilitas baris perintah untuk mengambil tangkapan layar di Wayland.
*   **`slurp`**: Utilitas baris perintah untuk memilih wilayah di Wayland.
*   **`swww`**: Utilitas untuk mengatur wallpaper di Wayland dengan efek transisi.
*   **`qt5ct`**: Alat konfigurasi tema Qt5, penting untuk aplikasi Qt agar terlihat konsisten.

### 2.2. Penempatan Wallpaper

Tempatkan wallpaper Anda (`mythical-dragon-beast-anime-style.webp`) di direktori `~/Pictures/`.

```bash
mkdir -p ~/Pictures
mv /path/to/your/mythical-dragon-beast-anime-style.webp ~/Pictures/
```

## 3. Konfigurasi Hyprland

File konfigurasi utama Hyprland adalah `~/.config/hypr/hyprland.conf`. Kami akan membuat direktori dan file ini, lalu mengisi dengan konfigurasi yang telah dirancang.

### 3.1. Buat Direktori Konfigurasi

```bash
mkdir -p ~/.config/hypr
```

### 3.2. Salin Palet Warna

Salin file palet warna yang telah dibuat ke direktori konfigurasi Hyprland agar dapat diimpor:

```bash
mv /home/ubuntu/hyprland_colors.conf ~/.config/hypr/
```

### 3.3. Isi `hyprland.conf`

Buat atau edit file `~/.config/hypr/hyprland.conf` dan tempelkan konten berikut:

```ini
# =============================================================================
# HYPRLAND CONFIGURATION
# Theme: Mythical Dragon Beast (Purple/Blue/Neon Pink)
# =============================================================================

# Import color palette
source = ~/.config/hypr/hyprland_colors.conf

# --- Monitor ---
monitor=,preferred,auto,1

# --- Autostart ---
exec-once = waybar
exec-once = swww-daemon
exec-once = swww img ~/Pictures/mythical-dragon-beast-anime-style.webp --transition-type wipe --transition-angle 30 --transition-step 90
exec-once = dunst
exec-once = /usr/lib/polkit-kde-authentication-agent-1

# --- Environment Variables ---
env = XCURSOR_SIZE,24
env = QT_QPA_PLATFORMTHEME,qt5ct
env = MOZ_ENABLE_WAYLAND,1

# --- Input ---
input {
    kb_layout = us
    follow_mouse = 1
    touchpad {
        natural_scroll = yes
    }
    sensitivity = 0 # -1.0 - 1.0, 0 means no modification.
}

# --- General ---
general {
    gaps_in = 5
    gaps_out = 10
    border_size = 2
    
    # Colors based on the wallpaper
    col.active_border = rgba(b388ffaa) rgba(ff4081aa) 45deg # Bright purple to pink gradient
    col.inactive_border = rgba(2A204Aaa) # Darkest Blue/Purple

    layout = dwindle
    allow_tearing = false
}

# --- Decoration ---
decoration {
    rounding = 10
    
    blur {
        enabled = true
        size = 8
        passes = 2
        new_optimizations = true
        ignore_opacity = true
    }

    drop_shadow = yes
    shadow_range = 15
    shadow_render_power = 3
    col.shadow = rgba(1a1a1aee)
    
    active_opacity = 0.90
    inactive_opacity = 0.80
    fullscreen_opacity = 1.0
}

# --- Animations ---
animations {
    enabled = yes

    # Custom bezier curves for smooth, elegant animations
    bezier = overshot, 0.05, 0.9, 0.1, 1.05
    bezier = smoothOut, 0.36, 0, 0.66, -0.56
    bezier = smoothIn, 0.25, 1, 0.5, 1

    animation = windows, 1, 5, overshot, slide
    animation = windowsOut, 1, 4, smoothOut, slide
    animation = windowsMove, 1, 4, default
    animation = border, 1, 10, default
    animation = borderangle, 1, 8, default
    animation = fade, 1, 5, smoothIn
    animation = workspaces, 1, 6, default, slidefade 20%
}

# --- Layouts ---
dwindle {
    pseudotile = yes
    preserve_split = yes
}

master {
    new_is_master = true
}

# --- Window Rules ---
windowrulev2 = float,class:^(pavucontrol)$
windowrulev2 = float,class:^(blueman-manager)$
windowrulev2 = float,class:^(nm-connection-editor)$
windowrulev2 = opacity 0.90 0.90,class:^(kitty)$
windowrulev2 = opacity 0.95 0.95,class:^(thunar)$

# --- Keybindings ---
$mainMod = SUPER

# Core
bind = $mainMod, Return, exec, kitty
bind = $mainMod, Q, killactive, 
bind = $mainMod, M, exit, 
bind = $mainMod, E, exec, thunar
bind = $mainMod, V, togglefloating, 
bind = $mainMod, Space, exec, rofi -show drun -theme ~/.config/rofi/config.rasi
bind = $mainMod, P, pseudo, # dwindle
bind = $mainMod, J, togglesplit, # dwindle
bind = $mainMod, F, fullscreen,

# Move focus
bind = $mainMod, left, movefocus, l
bind = $mainMod, right, movefocus, r
bind = $mainMod, up, movefocus, u
bind = $mainMod, down, movefocus, d

# Switch workspaces
bind = $mainMod, 1, workspace, 1
bind = $mainMod, 2, workspace, 2
bind = $mainMod, 3, workspace, 3
bind = $mainMod, 4, workspace, 4
bind = $mainMod, 5, workspace, 5
bind = $mainMod, 6, workspace, 6
bind = $mainMod, 7, workspace, 7
bind = $mainMod, 8, workspace, 8
bind = $mainMod, 9, workspace, 9
bind = $mainMod, 0, workspace, 10

# Move active window to a workspace
bind = $mainMod SHIFT, 1, movetoworkspace, 1
bind = $mainMod SHIFT, 2, movetoworkspace, 2
bind = $mainMod SHIFT, 3, movetoworkspace, 3
bind = $mainMod SHIFT, 4, movetoworkspace, 4
bind = $mainMod SHIFT, 5, movetoworkspace, 5
bind = $mainMod SHIFT, 6, movetoworkspace, 6
bind = $mainMod SHIFT, 7, movetoworkspace, 7
bind = $mainMod SHIFT, 8, movetoworkspace, 8
bind = $mainMod SHIFT, 9, movetoworkspace, 9
bind = $mainMod SHIFT, 0, movetoworkspace, 10

# Scroll through existing workspaces
bind = $mainMod, mouse_down, workspace, e+1
bind = $mainMod, mouse_up, workspace, e-1

# Move/resize windows with mainMod + LMB/RMB and dragging
bindm = $mainMod, mouse:272, movewindow
bindm = $mainMod, mouse:273, resizewindow

# Volume and Media Control
bind = , XF86AudioRaiseVolume, exec, wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+
bind = , XF86AudioLowerVolume, exec, wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-
bind = , XF86AudioMute, exec, wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle
bind = , XF86AudioPlay, exec, playerctl play-pause
bind = , XF86AudioNext, exec, playerctl next
bind = , XF86AudioPrev, exec, playerctl previous

# Brightness Control
bind = , XF86MonBrightnessUp, exec, brightnessctl s +5%
bind = , XF86MonBrightnessDown, exec, brightnessctl s 5%-

# Screenshot
bind = , Print, exec, grim -g "$(slurp)" - | wl-copy
bind = $mainMod SHIFT, S, exec, grim -g "$(slurp)" ~/Pictures/Screenshots/$(date +'%Y%m%d_%H%M%S').png
```

## 4. Konfigurasi Waybar

Waybar akan berfungsi sebagai panel status Anda. Kami telah menyiapkan konfigurasi dan stylesheet yang selaras dengan tema.

### 4.1. Buat Direktori Konfigurasi

```bash
mkdir -p ~/.config/waybar
```

### 4.2. Isi `config` Waybar

Buat atau edit file `~/.config/waybar/config` dan tempelkan konten berikut:

```json
{
    "layer": "top",
    "position": "top",
    "height": 38,
    "spacing": 4,

    "modules-left": ["hyprland/workspaces", "hyprland/window"],
    "modules-center": ["clock"],
    "modules-right": ["tray", "pulseaudio", "network", "cpu", "memory", "battery"],

    "hyprland/workspaces": {
        "format": "{icon}",
        "on-click": "activate",
        "format-icons": {
            "1": "",
            "2": "",
            "3": "",
            "4": "",
            "5": "",
            "urgent": "",
            "default": ""
        }
    },
    "hyprland/window": {
        "format": "{}",
        "max-length": 35
    },
    "clock": {
        "format": " {:%H:%M  %d/%m}",
        "tooltip-format": "<big>{:%Y %B}</big>\n<tt><small>{calendar}</small></tt>"
    },
    "tray": {
        "icon-size": 18,
        "spacing": 10
    },
    "pulseaudio": {
        "format": "{icon} {volume}%",
        "format-muted": " Muted",
        "on-click": "pavucontrol",
        "format-icons": {
            "headphone": "",
            "hands-free": "",
            "headset": "",
            "phone": "",
            "portable": "",
            "car": "",
            "default": ["", ""]
        }
    },
    "network": {
        "format-wifi": " {essid}",
        "format-ethernet": " {ifname}",
        "format-disconnected": "⚠ Disconnected",
        "tooltip-format": "{ipaddr}/{cidr} ",
        "on-click": "nm-connection-editor"
    },
    "cpu": {
        "format": " {usage}%",
        "tooltip": true,
        "interval": 1
    },
    "memory": {
        "format": " {}%",
        "interval": 1
    },
    "battery": {
        "states": {
            "good": 95,
            "warning": 30,
            "critical": 15
        },
        "format": "{icon} {capacity}%",
        "format-charging": " {capacity}%",
        "format-plugged": " {capacity}%",
        "format-alt": "{time}",
        "format-icons": ["", "", "", "", ""]
    }
}
```

### 4.3. Isi `style.css` Waybar

Buat atau edit file `~/.config/waybar/style.css` dan tempelkan konten berikut:

```css
/* =============================================================================
 * Waybar Style Configuration
 * Theme: Mythical Dragon Beast (Purple/Blue/Neon Pink)
 * ============================================================================= */

@import "~/.config/hypr/hyprland_colors.conf"; /* Import color palette */

* {
    border: none;
    border-radius: 0px;
    font-family: "Noto Sans CJK JP", "Font Awesome 6 Free"; /* Modern font with icon support (should be installed first) */
    font-size: 14px;
    min-height: 0;
}

window#waybar {
    background-color: $color6; /* Dark Grey background */
    color: $color5; /* Light Grey/White text */
}

#workspaces button {
    padding: 0 5px;
    background-color: transparent;
    color: $color7; /* Muted Grey for inactive workspaces */
}

#workspaces button.active {
    color: $color3; /* Bright Purple for active workspace */
}

#workspaces button.urgent {
    color: $color9; /* OrangeRed for urgent workspace */
}

#mode {
    background-color: $color1; /* Deep Purple */
    border-bottom: 3px solid $color3; /* Bright Purple border */
}

#clock, #battery, #cpu, #memory, #disk, #temperature, #backlight, #network, #pulseaudio, #custom-media, #custom-power, #custom-spotify, #tray, #mode, #idle_inhibitor, #mpd {
    padding: 0 10px;
    color: $color5; /* Light Grey/White text */
}

#window {
    padding: 0 10px;
    color: $color5; /* Light Grey/White text */
}

#pulseaudio {
    background-color: $color0; /* Darkest Blue/Purple */
}

#network {
    background-color: $color1; /* Deep Purple */
}

#cpu {
    background-color: $color2; /* Medium Purple */
}

#memory {
    background-color: $color3; /* Bright Purple */
}

#battery {
    background-color: $color4; /* Pinkish Purple */
}

#tray {
    background-color: $color0; /* Darkest Blue/Purple */
}
```

## 5. Konfigurasi Rofi

Rofi akan menjadi peluncur aplikasi Anda. Kami akan mengkonfigurasinya agar memiliki tampilan yang bersih dan modern.

### 5.1. Buat Direktori Konfigurasi

```bash
mkdir -p ~/.config/rofi
```

### 5.2. Isi `config.rasi` Rofi

Buat atau edit file `~/.config/rofi/config.rasi` dan tempelkan konten berikut:

```rasi
/* =============================================================================
 * Rofi Configuration
 * Theme: Mythical Dragon Beast (Purple/Blue/Neon Pink)
 * ============================================================================= */

configuration {
    modi: "drun";
    font: "Noto Sans CJK JP 12";
    show-icons: true;
    icon-theme: "Papirus"; /* Or any other icon theme you prefer */
    display-drun: "Apps";
    drun-display-format: "{icon} {name}";
    sidebar-mode: false;
}

@theme "~/.config/rofi/theme.rasi"
```

### 5.3. Isi `theme.rasi` Rofi

Buat atau edit file `~/.config/rofi/theme.rasi` dan tempelkan konten berikut:

```rasi
/* =============================================================================
 * Rofi Theme Configuration
 * Theme: Mythical Dragon Beast (Purple/Blue/Neon Pink)
 * ============================================================================= */

@import "../../hyprland_colors.conf"; /* Import color palette */

* {
    background-color: @color0;
    text-color: @color5;
}

window {
    background-color: @color0;
    border: 2px;
    border-color: @color3;
    padding: 10px;
    border-radius: 10px;
}

inputbar {
    children: [ prompt, entry ];
    background-color: @color1;
    border-radius: 5px;
    padding: 5px;
}

prompt {
    text-color: @color4;
    padding: 0 5px 0 0;
}

entry {
    text-color: @color5;
}

listview {
    background-color: @color0;
    columns: 1;
    lines: 8;
    spacing: 5px;
    cycle: true;
    dynamic: true;
    layout: vertical;
}

element {
    background-color: @color0;
    text-color: @color5;
    padding: 5px;
    border-radius: 5px;
}

element selected {
    background-color: @color2;
    text-color: @color5;
}

element-icon {
    size: 1em;
}

element-text {
    vertical-align: 0.5;
}
```

## 6. Konfigurasi Kitty

Kitty akan menjadi terminal emulator pilihan Anda, dengan tema warna yang serasi.

### 6.1. Buat Direktori Konfigurasi

```bash
mkdir -p ~/.config/kitty
```

### 6.2. Isi `kitty.conf`

Buat atau edit file `~/.config/kitty/kitty.conf` dan tempelkan konten berikut:

```ini
# =============================================================================
# Kitty Terminal Configuration
# Theme: Mythical Dragon Beast (Purple/Blue/Neon Pink)
# =============================================================================

# BEGIN_KITTY_THEME
# Mythical Dragon Beast
include current-theme.conf
# END_KITTY_THEME

font_family      Noto Sans CJK JP
font_size        11.0

# Colors (using the defined palette)
background_opacity 0.85

# The basic colors
foreground              #F0F0F0
background              #1A1A1A
selection_foreground    #1A1A1A
selection_background    #A060C0

# Cursor colors
cursor                  #E080E0
cursor_text_color       #1A1A1A

# Tab bar colors
tab_bar_background      #2A204A
tab_bar_active_text     #E080E0
tab_bar_inactive_text   #808080
tab_bar_active_indicator #E080E0

# The 16 terminal colors
color0 #2A204A
color8 #4A3B7C
color1 #E080E0
color9 #FF4500
color2 #A060C0
color10 #6A5B9C
color3 #FFD700
color11 #F0F0F0
color4 #4A3B7C
color12 #6A5B9C
color5 #E080E0
color13 #A060C0
color6 #6A5B9C
color14 #2A204A
color7 #F0F0F0
color15 #FFFFFF
```

## 7. Integrasi KDE Plasma

Karena Anda menggunakan EndeavourOS dengan KDE Plasma, Anda dapat memilih untuk masuk ke sesi Hyprland atau KDE Plasma. Untuk memastikan integrasi yang mulus dan tampilan yang konsisten saat menggunakan aplikasi KDE di Hyprland:

1.  **Pengaturan Tema Qt:** Buka `qt5ct` (ketik `qt5ct` di terminal atau Rofi) dan pilih tema yang gelap dan modern yang sesuai dengan palet warna Anda. Pastikan variabel lingkungan `QT_QPA_PLATFORMTHEME` diatur ke `qt5ct` di `hyprland.conf` (sudah termasuk dalam konfigurasi di atas).
2.  **Kursor:** Pastikan ukuran kursor diatur di `hyprland.conf` (`env = XCURSOR_SIZE,24`). Anda juga dapat mengatur tema kursor di pengaturan sistem KDE.
3.  **Font:** Instal font `Noto Sans CJK JP` untuk konsistensi di seluruh sistem.

## 8. Langkah Akhir dan Reboot

Setelah semua file konfigurasi ditempatkan, Anda perlu me-reboot sistem Anda. Saat layar login (Display Manager, misalnya SDDM), pilih sesi **Hyprland** alih-alih Plasma.

```bash
sudo reboot
```

Setelah login ke sesi Hyprland, Anda akan disambut dengan desktop yang telah disesain dengan indah, selaras dengan wallpaper Anda, dan siap untuk produktivitas yang canggih dan elegan.

Selamat menikmati desktop Hyprland baru Anda!
