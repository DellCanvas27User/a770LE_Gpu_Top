# a770le_gpu_top

## 🎯 Intel Arc A770LE GPU Monitoring Tool

### Beschrijving
Real-time monitoring tool voor Intel Arc A770LE graphics card. Biedt gedetailleerde informatie over GPU frequenties, geheugengebruik, render engines, en power management.

### Features
- **Real-time monitoring** - Continue GPU statistieken
- **JSON output** - Geïntegreerde data export
- **CSV support** - Spreadsheet compatibiliteit
- **Lightweight** - Minimale systeemimpact
- **Permission aware** - CAP_PERFMON ondersteuning

### Usage
```bash
# Basis monitoring
intel_gpu_top

# JSON output
intel_gpu_top -J

# CSV output
intel_gpu_top -c

# Continue monitoring
intel_gpu_top -l

# Help
intel_gpu_top -h
```

### Output Format
- **Frequenties** - GPU, render, VCS, BCS
- **Power** - RC6 state, percentages
- **Memory** - VRAM gebruik
- **Engines** - RCS, VCS, CCS, VECS
- **Temperature** - Thermal data (indien beschikbaar)

### Integratie
- **nSuite** - Performance monitoring voor BitCore rendering
- **TestingGrounds** - Real-time stats tijdens development
- **Windsurf** - GPU acceleration monitoring

### Requirements
- Intel Arc A770LE
- Linux kernel met i915 support
- CAP_PERFMON permissies
- Mesa drivers 25.0+

### Installatie
```bash
# Permissies instellen
sudo setcap cap_perfmon+ep $(which intel_gpu_top)

# Tool uitvoeren
intel_gpu_top -l
```

### Performance Metrics
- **GPU utilization** - 0-100%
- **Render engine** - MHz en percentage
- **Memory bandwidth** - GB/s
- **Power state** - RC6 percentages
- **Thermal throttling** - Temperature monitoring

### Real-time Data Voorbeeld
```json
{
  "timestamp": "2026-03-26T15:30:00Z",
  "gpu_freq": 650.0,
  "gpu_util": 45.2,
  "render_freq": 650.0,
  "render_util": 38.7,
  "memory_bandwidth": 12.4,
  "rc6_state": 22.5,
  "power_limit": 180.0,
  "temperature": 67.0
}
```

### Integratie met nSuite
```bash
# GPU monitoring tijdens BitCore rendering
intel_gpu_top -J | jq '.gpu_util' > /tmp/gpu_stats.json

# Real-time stats in TestingGrounds
watch -n 1 intel_gpu_top -l | grep "GPU" | tail -1
```

### Advanced Features
- **Multi-GPU support** - Meerdere Arc kaarten
- **Historische data** - Performance logging
- **Alert system** - Threshold notificaties
- **Export formats** - JSON, CSV, XML
- **Custom thresholds** - Gebruiker definieerbare limieten

### Notes
- Vereist root permissies voor volledige functionaliteit
- Gebruik Intel GPU Performance API's
- Ondersteunt zowel X11 als Wayland
- Compatibel met Intel Arc serie

### Troubleshooting
- **Permission denied** - Gebruik `sudo setcap cap_perfmon+ep $(which intel_gpu_top)`
- **No data** - Controleer GPU driver installatie met `lspci | grep -i vga`
- **High CPU** - Tool is lightweight, probleem ligt elders
- **GTK errors** - Controleer libgtk-4-dev installatie met `dpkg -l | grep gtk`
- **Build failures** - Check meson dependencies met `meson setup build`
- **Wayland issues** - Gebruik `GDK_BACKEND=x11` voor X11 fallback
- **Kernel module** - Controleer i915 module met `lsmod | grep i915`

### Performance Optimalisatie
```bash
# GPU frequentie locks
echo 'performance' | sudo tee /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor

# Power management
sudo intel_gpu_top --power-state

# Memory bandwidth test
intel_gpu_top --memory-bandwidth
```

### Monitoring Scripts
```bash
#!/bin/bash
# gpu_monitor.sh - Continue monitoring met alerts

THRESHOLD=80
intel_gpu_top -J | while read line; do
    gpu_util=$(echo "$line" | jq '.gpu_util')
    if (( $(echo "$gpu_util >= $THRESHOLD" | bc -l))); then
        echo "Waarschuwing: GPU gebruik is ${gpu_util}%"
    fi
done
```

### Development
- **C++ source** - Intel GPU Performance API's
- **GTK4 interface** - Modern GNOME applicatie
- **JSON parser** - Geïntegreerde data export
- **Real-time updates** - Continue monitoring
- **Meson build** - Modern build systeem
- **GResources** - UI en help bestanden

### Source Code Structuur
```
src/
├── a770le_gpu_top-application.c    # Main applicatie
├── a770le_gpu_top-application.h   # Header
├── a770le_gpu_top-window.c         # GTK window
├── a770le_gpu_top-window.h        # Window header
├── a770le_gpu_top-window.ui         # UI definitie
├── a770le_gpu_top.gresource.xml   # Resources
├── main.c                            # Entry point
├── meson.build                       # Build configuratie
└── gtk/                             # GTK componenten
```

### API Gebruik
```c
// Intel GPU Performance Monitoring
#include <drm/i915_drm.h>
#include <intel/perfmon.h>

// GPU frequenties
struct intel_perfmon *perfmon;
intel_perfmon_read(perfmon);

// Power management
int rc6_state = intel_perfmon_get_rc6(perfmon);

// Memory bandwidth
uint64_t gpu_busy = intel_perfmon_get_gpu_busy(perfmon);
```

### GTK4 Interface
```c
// Modern GNOME applicatie
#include <gtk/gtk.h>

// Main window
GtkApplication *app;
GtkWidget *window;

// Real-time updates
g_timeout_add(100, update_gpu_stats, NULL);
```

### Build Systeem
```bash
# Meson build
meson setup build
ninja -C build

# Installatie
sudo ninja -C build install
```

---
*Laatst bijgewerkt: 2026-03-26*
*Intel Arc A770LE Performance Monitoring*
