# sandbox_telemetry_parse — 2026-12-09 19:53:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3367653 lines=7457
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7441 |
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
| `chromeBrowserPssKb` | {'int': 7441} |
| `chromeGpuPssKb` | {'int': 7441} |
| `chromeOtherPssKb` | {'int': 7441} |
| `chromeProcesses` | {'int': 7441} |
| `chromeProfiles` | {'int': 7441} |
| `chromeRendererMaxPssKb` | {'int': 7441} |
| `chromeRendererPssKb` | {'int': 7441} |
| `chromeRenderers` | {'int': 7441} |
| `chromeTabs` | {'int': 7441} |
| `chromeTabsProbedProfiles` | {'int': 7441} |
| `chromeUtilityPssKb` | {'int': 7441} |
| `desktopPssKb` | {'int': 7441} |
| `hostPssKb` | {'int': 7441} |
| `kind` | {'str': 7441} |
| `memAvailableKb` | {'int': 7441} |
| `memTotalKb` | {'int': 7441} |
| `otherPssKb` | {'int': 7441} |
| `processes` | {'int': 7441} |
| `pssFallbackProcesses` | {'int': 7441} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
