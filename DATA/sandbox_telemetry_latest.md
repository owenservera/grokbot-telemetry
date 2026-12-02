# sandbox_telemetry_parse — 2026-12-02 09:20:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2708429 lines=5995
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5985 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5985} |
| `chromeGpuPssKb` | {'int': 5985} |
| `chromeOtherPssKb` | {'int': 5985} |
| `chromeProcesses` | {'int': 5985} |
| `chromeProfiles` | {'int': 5985} |
| `chromeRendererMaxPssKb` | {'int': 5985} |
| `chromeRendererPssKb` | {'int': 5985} |
| `chromeRenderers` | {'int': 5985} |
| `chromeTabs` | {'int': 5985} |
| `chromeTabsProbedProfiles` | {'int': 5985} |
| `chromeUtilityPssKb` | {'int': 5985} |
| `desktopPssKb` | {'int': 5985} |
| `hostPssKb` | {'int': 5985} |
| `kind` | {'str': 5985} |
| `memAvailableKb` | {'int': 5985} |
| `memTotalKb` | {'int': 5985} |
| `otherPssKb` | {'int': 5985} |
| `processes` | {'int': 5985} |
| `pssFallbackProcesses` | {'int': 5985} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
