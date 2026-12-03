# sandbox_telemetry_parse — 2026-12-03 22:46:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=622277 lines=1384
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1374 |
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
| `chromeBrowserPssKb` | {'int': 1374} |
| `chromeGpuPssKb` | {'int': 1374} |
| `chromeOtherPssKb` | {'int': 1374} |
| `chromeProcesses` | {'int': 1374} |
| `chromeProfiles` | {'int': 1374} |
| `chromeRendererMaxPssKb` | {'int': 1374} |
| `chromeRendererPssKb` | {'int': 1374} |
| `chromeRenderers` | {'int': 1374} |
| `chromeTabs` | {'int': 1374} |
| `chromeTabsProbedProfiles` | {'int': 1374} |
| `chromeUtilityPssKb` | {'int': 1374} |
| `desktopPssKb` | {'int': 1374} |
| `hostPssKb` | {'int': 1374} |
| `kind` | {'str': 1374} |
| `memAvailableKb` | {'int': 1374} |
| `memTotalKb` | {'int': 1374} |
| `otherPssKb` | {'int': 1374} |
| `processes` | {'int': 1374} |
| `pssFallbackProcesses` | {'int': 1374} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
