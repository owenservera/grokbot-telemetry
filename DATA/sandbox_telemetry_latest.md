# sandbox_telemetry_parse — 2026-12-02 01:00:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2543849 lines=5631
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5621 |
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
| `chromeBrowserPssKb` | {'int': 5621} |
| `chromeGpuPssKb` | {'int': 5621} |
| `chromeOtherPssKb` | {'int': 5621} |
| `chromeProcesses` | {'int': 5621} |
| `chromeProfiles` | {'int': 5621} |
| `chromeRendererMaxPssKb` | {'int': 5621} |
| `chromeRendererPssKb` | {'int': 5621} |
| `chromeRenderers` | {'int': 5621} |
| `chromeTabs` | {'int': 5621} |
| `chromeTabsProbedProfiles` | {'int': 5621} |
| `chromeUtilityPssKb` | {'int': 5621} |
| `desktopPssKb` | {'int': 5621} |
| `hostPssKb` | {'int': 5621} |
| `kind` | {'str': 5621} |
| `memAvailableKb` | {'int': 5621} |
| `memTotalKb` | {'int': 5621} |
| `otherPssKb` | {'int': 5621} |
| `processes` | {'int': 5621} |
| `pssFallbackProcesses` | {'int': 5621} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
