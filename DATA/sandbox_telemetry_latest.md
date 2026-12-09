# sandbox_telemetry_parse — 2026-12-09 17:28:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3324165 lines=7361
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7345 |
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
| `chromeBrowserPssKb` | {'int': 7345} |
| `chromeGpuPssKb` | {'int': 7345} |
| `chromeOtherPssKb` | {'int': 7345} |
| `chromeProcesses` | {'int': 7345} |
| `chromeProfiles` | {'int': 7345} |
| `chromeRendererMaxPssKb` | {'int': 7345} |
| `chromeRendererPssKb` | {'int': 7345} |
| `chromeRenderers` | {'int': 7345} |
| `chromeTabs` | {'int': 7345} |
| `chromeTabsProbedProfiles` | {'int': 7345} |
| `chromeUtilityPssKb` | {'int': 7345} |
| `desktopPssKb` | {'int': 7345} |
| `hostPssKb` | {'int': 7345} |
| `kind` | {'str': 7345} |
| `memAvailableKb` | {'int': 7345} |
| `memTotalKb` | {'int': 7345} |
| `otherPssKb` | {'int': 7345} |
| `processes` | {'int': 7345} |
| `pssFallbackProcesses` | {'int': 7345} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
