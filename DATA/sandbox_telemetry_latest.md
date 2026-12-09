# sandbox_telemetry_parse — 2026-12-09 06:14:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3096007 lines=6855
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6841 |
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
| `chromeBrowserPssKb` | {'int': 6841} |
| `chromeGpuPssKb` | {'int': 6841} |
| `chromeOtherPssKb` | {'int': 6841} |
| `chromeProcesses` | {'int': 6841} |
| `chromeProfiles` | {'int': 6841} |
| `chromeRendererMaxPssKb` | {'int': 6841} |
| `chromeRendererPssKb` | {'int': 6841} |
| `chromeRenderers` | {'int': 6841} |
| `chromeTabs` | {'int': 6841} |
| `chromeTabsProbedProfiles` | {'int': 6841} |
| `chromeUtilityPssKb` | {'int': 6841} |
| `desktopPssKb` | {'int': 6841} |
| `hostPssKb` | {'int': 6841} |
| `kind` | {'str': 6841} |
| `memAvailableKb` | {'int': 6841} |
| `memTotalKb` | {'int': 6841} |
| `otherPssKb` | {'int': 6841} |
| `processes` | {'int': 6841} |
| `pssFallbackProcesses` | {'int': 6841} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
