# sandbox_telemetry_parse — 2026-12-02 03:30:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2594478 lines=5743
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5733 |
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
| `chromeBrowserPssKb` | {'int': 5733} |
| `chromeGpuPssKb` | {'int': 5733} |
| `chromeOtherPssKb` | {'int': 5733} |
| `chromeProcesses` | {'int': 5733} |
| `chromeProfiles` | {'int': 5733} |
| `chromeRendererMaxPssKb` | {'int': 5733} |
| `chromeRendererPssKb` | {'int': 5733} |
| `chromeRenderers` | {'int': 5733} |
| `chromeTabs` | {'int': 5733} |
| `chromeTabsProbedProfiles` | {'int': 5733} |
| `chromeUtilityPssKb` | {'int': 5733} |
| `desktopPssKb` | {'int': 5733} |
| `hostPssKb` | {'int': 5733} |
| `kind` | {'str': 5733} |
| `memAvailableKb` | {'int': 5733} |
| `memTotalKb` | {'int': 5733} |
| `otherPssKb` | {'int': 5733} |
| `processes` | {'int': 5733} |
| `pssFallbackProcesses` | {'int': 5733} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
