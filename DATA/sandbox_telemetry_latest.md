# sandbox_telemetry_parse — 2026-12-08 03:29:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2564749 lines=5679
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5667 |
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
| `chromeBrowserPssKb` | {'int': 5667} |
| `chromeGpuPssKb` | {'int': 5667} |
| `chromeOtherPssKb` | {'int': 5667} |
| `chromeProcesses` | {'int': 5667} |
| `chromeProfiles` | {'int': 5667} |
| `chromeRendererMaxPssKb` | {'int': 5667} |
| `chromeRendererPssKb` | {'int': 5667} |
| `chromeRenderers` | {'int': 5667} |
| `chromeTabs` | {'int': 5667} |
| `chromeTabsProbedProfiles` | {'int': 5667} |
| `chromeUtilityPssKb` | {'int': 5667} |
| `desktopPssKb` | {'int': 5667} |
| `hostPssKb` | {'int': 5667} |
| `kind` | {'str': 5667} |
| `memAvailableKb` | {'int': 5667} |
| `memTotalKb` | {'int': 5667} |
| `otherPssKb` | {'int': 5667} |
| `processes` | {'int': 5667} |
| `pssFallbackProcesses` | {'int': 5667} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
