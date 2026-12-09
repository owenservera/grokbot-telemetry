# sandbox_telemetry_parse — 2026-12-09 13:04:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3233475 lines=7159
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7145 |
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
| `chromeBrowserPssKb` | {'int': 7145} |
| `chromeGpuPssKb` | {'int': 7145} |
| `chromeOtherPssKb` | {'int': 7145} |
| `chromeProcesses` | {'int': 7145} |
| `chromeProfiles` | {'int': 7145} |
| `chromeRendererMaxPssKb` | {'int': 7145} |
| `chromeRendererPssKb` | {'int': 7145} |
| `chromeRenderers` | {'int': 7145} |
| `chromeTabs` | {'int': 7145} |
| `chromeTabsProbedProfiles` | {'int': 7145} |
| `chromeUtilityPssKb` | {'int': 7145} |
| `desktopPssKb` | {'int': 7145} |
| `hostPssKb` | {'int': 7145} |
| `kind` | {'str': 7145} |
| `memAvailableKb` | {'int': 7145} |
| `memTotalKb` | {'int': 7145} |
| `otherPssKb` | {'int': 7145} |
| `processes` | {'int': 7145} |
| `pssFallbackProcesses` | {'int': 7145} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
