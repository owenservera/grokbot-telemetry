# sandbox_telemetry_parse — 2026-12-09 01:27:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3003761 lines=6651
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6637 |
| `egress_tunnel` | 9 |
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
| `attempt` | {'int': 9} |
| `exitStatus` | {'int': 4} |
| `kind` | {'str': 9} |
| `outcome` | {'str': 9} |
| `runtimeS` | {'int': 4} |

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
| `chromeBrowserPssKb` | {'int': 6637} |
| `chromeGpuPssKb` | {'int': 6637} |
| `chromeOtherPssKb` | {'int': 6637} |
| `chromeProcesses` | {'int': 6637} |
| `chromeProfiles` | {'int': 6637} |
| `chromeRendererMaxPssKb` | {'int': 6637} |
| `chromeRendererPssKb` | {'int': 6637} |
| `chromeRenderers` | {'int': 6637} |
| `chromeTabs` | {'int': 6637} |
| `chromeTabsProbedProfiles` | {'int': 6637} |
| `chromeUtilityPssKb` | {'int': 6637} |
| `desktopPssKb` | {'int': 6637} |
| `hostPssKb` | {'int': 6637} |
| `kind` | {'str': 6637} |
| `memAvailableKb` | {'int': 6637} |
| `memTotalKb` | {'int': 6637} |
| `otherPssKb` | {'int': 6637} |
| `processes` | {'int': 6637} |
| `pssFallbackProcesses` | {'int': 6637} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
