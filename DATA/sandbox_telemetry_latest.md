# sandbox_telemetry_parse — 2026-12-10 00:41:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3459515 lines=7660
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7644 |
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
| `chromeBrowserPssKb` | {'int': 7644} |
| `chromeGpuPssKb` | {'int': 7644} |
| `chromeOtherPssKb` | {'int': 7644} |
| `chromeProcesses` | {'int': 7644} |
| `chromeProfiles` | {'int': 7644} |
| `chromeRendererMaxPssKb` | {'int': 7644} |
| `chromeRendererPssKb` | {'int': 7644} |
| `chromeRenderers` | {'int': 7644} |
| `chromeTabs` | {'int': 7644} |
| `chromeTabsProbedProfiles` | {'int': 7644} |
| `chromeUtilityPssKb` | {'int': 7644} |
| `desktopPssKb` | {'int': 7644} |
| `hostPssKb` | {'int': 7644} |
| `kind` | {'str': 7644} |
| `memAvailableKb` | {'int': 7644} |
| `memTotalKb` | {'int': 7644} |
| `otherPssKb` | {'int': 7644} |
| `processes` | {'int': 7644} |
| `pssFallbackProcesses` | {'int': 7644} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
