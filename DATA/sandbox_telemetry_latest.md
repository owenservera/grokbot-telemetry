# sandbox_telemetry_parse — 2026-12-10 10:42:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3669939 lines=8125
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8109 |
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
| `chromeBrowserPssKb` | {'int': 8109} |
| `chromeGpuPssKb` | {'int': 8109} |
| `chromeOtherPssKb` | {'int': 8109} |
| `chromeProcesses` | {'int': 8109} |
| `chromeProfiles` | {'int': 8109} |
| `chromeRendererMaxPssKb` | {'int': 8109} |
| `chromeRendererPssKb` | {'int': 8109} |
| `chromeRenderers` | {'int': 8109} |
| `chromeTabs` | {'int': 8109} |
| `chromeTabsProbedProfiles` | {'int': 8109} |
| `chromeUtilityPssKb` | {'int': 8109} |
| `desktopPssKb` | {'int': 8109} |
| `hostPssKb` | {'int': 8109} |
| `kind` | {'str': 8109} |
| `memAvailableKb` | {'int': 8109} |
| `memTotalKb` | {'int': 8109} |
| `otherPssKb` | {'int': 8109} |
| `processes` | {'int': 8109} |
| `pssFallbackProcesses` | {'int': 8109} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
