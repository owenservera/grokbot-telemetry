# sandbox_telemetry_parse — 2026-11-30 23:49:00 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2074733 lines=4592
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4584 |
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
| `chromeBrowserPssKb` | {'int': 4584} |
| `chromeGpuPssKb` | {'int': 4584} |
| `chromeOtherPssKb` | {'int': 4584} |
| `chromeProcesses` | {'int': 4584} |
| `chromeProfiles` | {'int': 4584} |
| `chromeRendererMaxPssKb` | {'int': 4584} |
| `chromeRendererPssKb` | {'int': 4584} |
| `chromeRenderers` | {'int': 4584} |
| `chromeTabs` | {'int': 4584} |
| `chromeTabsProbedProfiles` | {'int': 4584} |
| `chromeUtilityPssKb` | {'int': 4584} |
| `desktopPssKb` | {'int': 4584} |
| `hostPssKb` | {'int': 4584} |
| `kind` | {'str': 4584} |
| `memAvailableKb` | {'int': 4584} |
| `memTotalKb` | {'int': 4584} |
| `otherPssKb` | {'int': 4584} |
| `processes` | {'int': 4584} |
| `pssFallbackProcesses` | {'int': 4584} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
