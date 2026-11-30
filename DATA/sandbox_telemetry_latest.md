# sandbox_telemetry_parse — 2026-11-30 12:53:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1858925 lines=4115
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4107 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4107} |
| `chromeGpuPssKb` | {'int': 4107} |
| `chromeOtherPssKb` | {'int': 4107} |
| `chromeProcesses` | {'int': 4107} |
| `chromeProfiles` | {'int': 4107} |
| `chromeRendererMaxPssKb` | {'int': 4107} |
| `chromeRendererPssKb` | {'int': 4107} |
| `chromeRenderers` | {'int': 4107} |
| `chromeTabs` | {'int': 4107} |
| `chromeTabsProbedProfiles` | {'int': 4107} |
| `chromeUtilityPssKb` | {'int': 4107} |
| `desktopPssKb` | {'int': 4107} |
| `hostPssKb` | {'int': 4107} |
| `kind` | {'str': 4107} |
| `memAvailableKb` | {'int': 4107} |
| `memTotalKb` | {'int': 4107} |
| `otherPssKb` | {'int': 4107} |
| `processes` | {'int': 4107} |
| `pssFallbackProcesses` | {'int': 4107} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
