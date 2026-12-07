# sandbox_telemetry_parse — 2026-12-07 21:38:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2432078 lines=5386
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5374 |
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
| `chromeBrowserPssKb` | {'int': 5374} |
| `chromeGpuPssKb` | {'int': 5374} |
| `chromeOtherPssKb` | {'int': 5374} |
| `chromeProcesses` | {'int': 5374} |
| `chromeProfiles` | {'int': 5374} |
| `chromeRendererMaxPssKb` | {'int': 5374} |
| `chromeRendererPssKb` | {'int': 5374} |
| `chromeRenderers` | {'int': 5374} |
| `chromeTabs` | {'int': 5374} |
| `chromeTabsProbedProfiles` | {'int': 5374} |
| `chromeUtilityPssKb` | {'int': 5374} |
| `desktopPssKb` | {'int': 5374} |
| `hostPssKb` | {'int': 5374} |
| `kind` | {'str': 5374} |
| `memAvailableKb` | {'int': 5374} |
| `memTotalKb` | {'int': 5374} |
| `otherPssKb` | {'int': 5374} |
| `processes` | {'int': 5374} |
| `pssFallbackProcesses` | {'int': 5374} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
