# sandbox_telemetry_parse — 2026-12-08 02:34:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2543015 lines=5631
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5619 |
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
| `chromeBrowserPssKb` | {'int': 5619} |
| `chromeGpuPssKb` | {'int': 5619} |
| `chromeOtherPssKb` | {'int': 5619} |
| `chromeProcesses` | {'int': 5619} |
| `chromeProfiles` | {'int': 5619} |
| `chromeRendererMaxPssKb` | {'int': 5619} |
| `chromeRendererPssKb` | {'int': 5619} |
| `chromeRenderers` | {'int': 5619} |
| `chromeTabs` | {'int': 5619} |
| `chromeTabsProbedProfiles` | {'int': 5619} |
| `chromeUtilityPssKb` | {'int': 5619} |
| `desktopPssKb` | {'int': 5619} |
| `hostPssKb` | {'int': 5619} |
| `kind` | {'str': 5619} |
| `memAvailableKb` | {'int': 5619} |
| `memTotalKb` | {'int': 5619} |
| `otherPssKb` | {'int': 5619} |
| `processes` | {'int': 5619} |
| `pssFallbackProcesses` | {'int': 5619} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
