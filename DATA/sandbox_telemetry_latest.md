# sandbox_telemetry_parse — 2026-12-03 09:25:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=359462 lines=803
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 793 |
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
| `chromeBrowserPssKb` | {'int': 793} |
| `chromeGpuPssKb` | {'int': 793} |
| `chromeOtherPssKb` | {'int': 793} |
| `chromeProcesses` | {'int': 793} |
| `chromeProfiles` | {'int': 793} |
| `chromeRendererMaxPssKb` | {'int': 793} |
| `chromeRendererPssKb` | {'int': 793} |
| `chromeRenderers` | {'int': 793} |
| `chromeTabs` | {'int': 793} |
| `chromeTabsProbedProfiles` | {'int': 793} |
| `chromeUtilityPssKb` | {'int': 793} |
| `desktopPssKb` | {'int': 793} |
| `hostPssKb` | {'int': 793} |
| `kind` | {'str': 793} |
| `memAvailableKb` | {'int': 793} |
| `memTotalKb` | {'int': 793} |
| `otherPssKb` | {'int': 793} |
| `processes` | {'int': 793} |
| `pssFallbackProcesses` | {'int': 793} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
