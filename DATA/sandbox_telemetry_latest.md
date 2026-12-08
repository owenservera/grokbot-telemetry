# sandbox_telemetry_parse — 2026-12-09 00:49:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2990201 lines=6621
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6607 |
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
| `chromeBrowserPssKb` | {'int': 6607} |
| `chromeGpuPssKb` | {'int': 6607} |
| `chromeOtherPssKb` | {'int': 6607} |
| `chromeProcesses` | {'int': 6607} |
| `chromeProfiles` | {'int': 6607} |
| `chromeRendererMaxPssKb` | {'int': 6607} |
| `chromeRendererPssKb` | {'int': 6607} |
| `chromeRenderers` | {'int': 6607} |
| `chromeTabs` | {'int': 6607} |
| `chromeTabsProbedProfiles` | {'int': 6607} |
| `chromeUtilityPssKb` | {'int': 6607} |
| `desktopPssKb` | {'int': 6607} |
| `hostPssKb` | {'int': 6607} |
| `kind` | {'str': 6607} |
| `memAvailableKb` | {'int': 6607} |
| `memTotalKb` | {'int': 6607} |
| `otherPssKb` | {'int': 6607} |
| `processes` | {'int': 6607} |
| `pssFallbackProcesses` | {'int': 6607} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
