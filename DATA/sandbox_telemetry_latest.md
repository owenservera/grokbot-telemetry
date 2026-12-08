# sandbox_telemetry_parse — 2026-12-08 02:44:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2547545 lines=5641
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5629 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 5629} |
| `chromeGpuPssKb` | {'int': 5629} |
| `chromeOtherPssKb` | {'int': 5629} |
| `chromeProcesses` | {'int': 5629} |
| `chromeProfiles` | {'int': 5629} |
| `chromeRendererMaxPssKb` | {'int': 5629} |
| `chromeRendererPssKb` | {'int': 5629} |
| `chromeRenderers` | {'int': 5629} |
| `chromeTabs` | {'int': 5629} |
| `chromeTabsProbedProfiles` | {'int': 5629} |
| `chromeUtilityPssKb` | {'int': 5629} |
| `desktopPssKb` | {'int': 5629} |
| `hostPssKb` | {'int': 5629} |
| `kind` | {'str': 5629} |
| `memAvailableKb` | {'int': 5629} |
| `memTotalKb` | {'int': 5629} |
| `otherPssKb` | {'int': 5629} |
| `processes` | {'int': 5629} |
| `pssFallbackProcesses` | {'int': 5629} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
