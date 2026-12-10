# sandbox_telemetry_parse — 2026-12-10 10:56:59 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3674468 lines=8135
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8119 |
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
| `chromeBrowserPssKb` | {'int': 8119} |
| `chromeGpuPssKb` | {'int': 8119} |
| `chromeOtherPssKb` | {'int': 8119} |
| `chromeProcesses` | {'int': 8119} |
| `chromeProfiles` | {'int': 8119} |
| `chromeRendererMaxPssKb` | {'int': 8119} |
| `chromeRendererPssKb` | {'int': 8119} |
| `chromeRenderers` | {'int': 8119} |
| `chromeTabs` | {'int': 8119} |
| `chromeTabsProbedProfiles` | {'int': 8119} |
| `chromeUtilityPssKb` | {'int': 8119} |
| `desktopPssKb` | {'int': 8119} |
| `hostPssKb` | {'int': 8119} |
| `kind` | {'str': 8119} |
| `memAvailableKb` | {'int': 8119} |
| `memTotalKb` | {'int': 8119} |
| `otherPssKb` | {'int': 8119} |
| `processes` | {'int': 8119} |
| `pssFallbackProcesses` | {'int': 8119} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
