# sandbox_telemetry_parse — 2026-12-04 05:07:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=742574 lines=1650
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1640 |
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
| `chromeBrowserPssKb` | {'int': 1640} |
| `chromeGpuPssKb` | {'int': 1640} |
| `chromeOtherPssKb` | {'int': 1640} |
| `chromeProcesses` | {'int': 1640} |
| `chromeProfiles` | {'int': 1640} |
| `chromeRendererMaxPssKb` | {'int': 1640} |
| `chromeRendererPssKb` | {'int': 1640} |
| `chromeRenderers` | {'int': 1640} |
| `chromeTabs` | {'int': 1640} |
| `chromeTabsProbedProfiles` | {'int': 1640} |
| `chromeUtilityPssKb` | {'int': 1640} |
| `desktopPssKb` | {'int': 1640} |
| `hostPssKb` | {'int': 1640} |
| `kind` | {'str': 1640} |
| `memAvailableKb` | {'int': 1640} |
| `memTotalKb` | {'int': 1640} |
| `otherPssKb` | {'int': 1640} |
| `processes` | {'int': 1640} |
| `pssFallbackProcesses` | {'int': 1640} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
