# sandbox_telemetry_parse — 2026-12-04 14:40:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=924956 lines=2055
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2043 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 2043} |
| `chromeGpuPssKb` | {'int': 2043} |
| `chromeOtherPssKb` | {'int': 2043} |
| `chromeProcesses` | {'int': 2043} |
| `chromeProfiles` | {'int': 2043} |
| `chromeRendererMaxPssKb` | {'int': 2043} |
| `chromeRendererPssKb` | {'int': 2043} |
| `chromeRenderers` | {'int': 2043} |
| `chromeTabs` | {'int': 2043} |
| `chromeTabsProbedProfiles` | {'int': 2043} |
| `chromeUtilityPssKb` | {'int': 2043} |
| `desktopPssKb` | {'int': 2043} |
| `hostPssKb` | {'int': 2043} |
| `kind` | {'str': 2043} |
| `memAvailableKb` | {'int': 2043} |
| `memTotalKb` | {'int': 2043} |
| `otherPssKb` | {'int': 2043} |
| `processes` | {'int': 2043} |
| `pssFallbackProcesses` | {'int': 2043} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
