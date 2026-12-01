# sandbox_telemetry_parse — 2026-12-01 22:24:52 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2493638 lines=5520
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5510 |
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
| `chromeBrowserPssKb` | {'int': 5510} |
| `chromeGpuPssKb` | {'int': 5510} |
| `chromeOtherPssKb` | {'int': 5510} |
| `chromeProcesses` | {'int': 5510} |
| `chromeProfiles` | {'int': 5510} |
| `chromeRendererMaxPssKb` | {'int': 5510} |
| `chromeRendererPssKb` | {'int': 5510} |
| `chromeRenderers` | {'int': 5510} |
| `chromeTabs` | {'int': 5510} |
| `chromeTabsProbedProfiles` | {'int': 5510} |
| `chromeUtilityPssKb` | {'int': 5510} |
| `desktopPssKb` | {'int': 5510} |
| `hostPssKb` | {'int': 5510} |
| `kind` | {'str': 5510} |
| `memAvailableKb` | {'int': 5510} |
| `memTotalKb` | {'int': 5510} |
| `otherPssKb` | {'int': 5510} |
| `processes` | {'int': 5510} |
| `pssFallbackProcesses` | {'int': 5510} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
