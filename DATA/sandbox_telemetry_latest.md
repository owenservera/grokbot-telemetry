# sandbox_telemetry_parse — 2026-12-07 10:10:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2198838 lines=4871
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4859 |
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
| `chromeBrowserPssKb` | {'int': 4859} |
| `chromeGpuPssKb` | {'int': 4859} |
| `chromeOtherPssKb` | {'int': 4859} |
| `chromeProcesses` | {'int': 4859} |
| `chromeProfiles` | {'int': 4859} |
| `chromeRendererMaxPssKb` | {'int': 4859} |
| `chromeRendererPssKb` | {'int': 4859} |
| `chromeRenderers` | {'int': 4859} |
| `chromeTabs` | {'int': 4859} |
| `chromeTabsProbedProfiles` | {'int': 4859} |
| `chromeUtilityPssKb` | {'int': 4859} |
| `desktopPssKb` | {'int': 4859} |
| `hostPssKb` | {'int': 4859} |
| `kind` | {'str': 4859} |
| `memAvailableKb` | {'int': 4859} |
| `memTotalKb` | {'int': 4859} |
| `otherPssKb` | {'int': 4859} |
| `processes` | {'int': 4859} |
| `pssFallbackProcesses` | {'int': 4859} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
