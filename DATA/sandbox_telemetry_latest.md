# sandbox_telemetry_parse — 2026-12-10 17:44:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3813205 lines=8443
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8425 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8425} |
| `chromeGpuPssKb` | {'int': 8425} |
| `chromeOtherPssKb` | {'int': 8425} |
| `chromeProcesses` | {'int': 8425} |
| `chromeProfiles` | {'int': 8425} |
| `chromeRendererMaxPssKb` | {'int': 8425} |
| `chromeRendererPssKb` | {'int': 8425} |
| `chromeRenderers` | {'int': 8425} |
| `chromeTabs` | {'int': 8425} |
| `chromeTabsProbedProfiles` | {'int': 8425} |
| `chromeUtilityPssKb` | {'int': 8425} |
| `desktopPssKb` | {'int': 8425} |
| `hostPssKb` | {'int': 8425} |
| `kind` | {'str': 8425} |
| `memAvailableKb` | {'int': 8425} |
| `memTotalKb` | {'int': 8425} |
| `otherPssKb` | {'int': 8425} |
| `processes` | {'int': 8425} |
| `pssFallbackProcesses` | {'int': 8425} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
