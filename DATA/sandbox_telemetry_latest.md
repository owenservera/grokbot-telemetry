# sandbox_telemetry_parse — 2026-12-10 18:12:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3820450 lines=8459
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8441 |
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
| `chromeBrowserPssKb` | {'int': 8441} |
| `chromeGpuPssKb` | {'int': 8441} |
| `chromeOtherPssKb` | {'int': 8441} |
| `chromeProcesses` | {'int': 8441} |
| `chromeProfiles` | {'int': 8441} |
| `chromeRendererMaxPssKb` | {'int': 8441} |
| `chromeRendererPssKb` | {'int': 8441} |
| `chromeRenderers` | {'int': 8441} |
| `chromeTabs` | {'int': 8441} |
| `chromeTabsProbedProfiles` | {'int': 8441} |
| `chromeUtilityPssKb` | {'int': 8441} |
| `desktopPssKb` | {'int': 8441} |
| `hostPssKb` | {'int': 8441} |
| `kind` | {'str': 8441} |
| `memAvailableKb` | {'int': 8441} |
| `memTotalKb` | {'int': 8441} |
| `otherPssKb` | {'int': 8441} |
| `processes` | {'int': 8441} |
| `pssFallbackProcesses` | {'int': 8441} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
