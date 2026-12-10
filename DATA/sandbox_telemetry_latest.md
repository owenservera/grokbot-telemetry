# sandbox_telemetry_parse — 2026-12-10 18:48:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3833585 lines=8488
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8470 |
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
| `chromeBrowserPssKb` | {'int': 8470} |
| `chromeGpuPssKb` | {'int': 8470} |
| `chromeOtherPssKb` | {'int': 8470} |
| `chromeProcesses` | {'int': 8470} |
| `chromeProfiles` | {'int': 8470} |
| `chromeRendererMaxPssKb` | {'int': 8470} |
| `chromeRendererPssKb` | {'int': 8470} |
| `chromeRenderers` | {'int': 8470} |
| `chromeTabs` | {'int': 8470} |
| `chromeTabsProbedProfiles` | {'int': 8470} |
| `chromeUtilityPssKb` | {'int': 8470} |
| `desktopPssKb` | {'int': 8470} |
| `hostPssKb` | {'int': 8470} |
| `kind` | {'str': 8470} |
| `memAvailableKb` | {'int': 8470} |
| `memTotalKb` | {'int': 8470} |
| `otherPssKb` | {'int': 8470} |
| `processes` | {'int': 8470} |
| `pssFallbackProcesses` | {'int': 8470} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
