# sandbox_telemetry_parse — 2026-12-10 05:11:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3558111 lines=7878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7862 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7862} |
| `chromeGpuPssKb` | {'int': 7862} |
| `chromeOtherPssKb` | {'int': 7862} |
| `chromeProcesses` | {'int': 7862} |
| `chromeProfiles` | {'int': 7862} |
| `chromeRendererMaxPssKb` | {'int': 7862} |
| `chromeRendererPssKb` | {'int': 7862} |
| `chromeRenderers` | {'int': 7862} |
| `chromeTabs` | {'int': 7862} |
| `chromeTabsProbedProfiles` | {'int': 7862} |
| `chromeUtilityPssKb` | {'int': 7862} |
| `desktopPssKb` | {'int': 7862} |
| `hostPssKb` | {'int': 7862} |
| `kind` | {'str': 7862} |
| `memAvailableKb` | {'int': 7862} |
| `memTotalKb` | {'int': 7862} |
| `otherPssKb` | {'int': 7862} |
| `processes` | {'int': 7862} |
| `pssFallbackProcesses` | {'int': 7862} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
