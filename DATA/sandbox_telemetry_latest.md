# sandbox_telemetry_parse — 2026-12-02 18:23:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=66848 lines=156
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 146 |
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
| `chromeBrowserPssKb` | {'int': 146} |
| `chromeGpuPssKb` | {'int': 146} |
| `chromeOtherPssKb` | {'int': 146} |
| `chromeProcesses` | {'int': 146} |
| `chromeProfiles` | {'int': 146} |
| `chromeRendererMaxPssKb` | {'int': 146} |
| `chromeRendererPssKb` | {'int': 146} |
| `chromeRenderers` | {'int': 146} |
| `chromeTabs` | {'int': 146} |
| `chromeTabsProbedProfiles` | {'int': 146} |
| `chromeUtilityPssKb` | {'int': 146} |
| `desktopPssKb` | {'int': 146} |
| `hostPssKb` | {'int': 146} |
| `kind` | {'str': 146} |
| `memAvailableKb` | {'int': 146} |
| `memTotalKb` | {'int': 146} |
| `otherPssKb` | {'int': 146} |
| `processes` | {'int': 146} |
| `pssFallbackProcesses` | {'int': 146} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
