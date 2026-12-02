# sandbox_telemetry_parse — 2026-12-02 15:41:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8763 lines=26
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 18 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 18} |
| `chromeGpuPssKb` | {'int': 18} |
| `chromeOtherPssKb` | {'int': 18} |
| `chromeProcesses` | {'int': 18} |
| `chromeProfiles` | {'int': 18} |
| `chromeRendererMaxPssKb` | {'int': 18} |
| `chromeRendererPssKb` | {'int': 18} |
| `chromeRenderers` | {'int': 18} |
| `chromeTabs` | {'int': 18} |
| `chromeTabsProbedProfiles` | {'int': 18} |
| `chromeUtilityPssKb` | {'int': 18} |
| `desktopPssKb` | {'int': 18} |
| `hostPssKb` | {'int': 18} |
| `kind` | {'str': 18} |
| `memAvailableKb` | {'int': 18} |
| `memTotalKb` | {'int': 18} |
| `otherPssKb` | {'int': 18} |
| `processes` | {'int': 18} |
| `pssFallbackProcesses` | {'int': 18} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
