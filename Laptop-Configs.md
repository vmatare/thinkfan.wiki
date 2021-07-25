# Lenovo Thinkpads (various)

- Driven by the [coretemp sensor](https://www.kernel.org/doc/html/latest/hwmon/coretemp.html)
- Name-based sensor search (robust against sensor indices changing by module load order)
- Fan overdrive above 80°C (via the `thinkpad_acpi` kernel module)
- Ignores all but the highest temperature across all sensors

```yaml
sensors:
  - hwmon: /sys/class/hwmon  
    name: coretemp
    indices: [1, 2, 3, 4, 5]
  - hwmon: /sys/class/hwmon                                         
    name: acpitz
    indices: [1]

fans:
  - tpacpi: /proc/acpi/ibm/fan

levels:
  - [0,      0,     55]
  - [1,     48,     60]
  - [2,     50,     61]
  - [3,     52,     63]
  - [4,     56,     67]
  - [5,     59,     70]
  - [7,     63,     80]
  - [127,   75,     32767]
```