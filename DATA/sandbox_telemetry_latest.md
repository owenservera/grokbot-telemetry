# sandbox_telemetry_parse — 2026-12-01 08:00:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2227124 lines=4929
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4921 |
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
| `chromeBrowserPssKb` | {'int': 4921} |
| `chromeGpuPssKb` | {'int': 4921} |
| `chromeOtherPssKb` | {'int': 4921} |
| `chromeProcesses` | {'int': 4921} |
| `chromeProfiles` | {'int': 4921} |
| `chromeRendererMaxPssKb` | {'int': 4921} |
| `chromeRendererPssKb` | {'int': 4921} |
| `chromeRenderers` | {'int': 4921} |
| `chromeTabs` | {'int': 4921} |
| `chromeTabsProbedProfiles` | {'int': 4921} |
| `chromeUtilityPssKb` | {'int': 4921} |
| `desktopPssKb` | {'int': 4921} |
| `hostPssKb` | {'int': 4921} |
| `kind` | {'str': 4921} |
| `memAvailableKb` | {'int': 4921} |
| `memTotalKb` | {'int': 4921} |
| `otherPssKb` | {'int': 4921} |
| `processes` | {'int': 4921} |
| `pssFallbackProcesses` | {'int': 4921} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
