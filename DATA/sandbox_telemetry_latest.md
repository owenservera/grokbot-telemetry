# sandbox_telemetry_parse — 2026-11-30 18:01:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1972988 lines=4367
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4359 |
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
| `chromeBrowserPssKb` | {'int': 4359} |
| `chromeGpuPssKb` | {'int': 4359} |
| `chromeOtherPssKb` | {'int': 4359} |
| `chromeProcesses` | {'int': 4359} |
| `chromeProfiles` | {'int': 4359} |
| `chromeRendererMaxPssKb` | {'int': 4359} |
| `chromeRendererPssKb` | {'int': 4359} |
| `chromeRenderers` | {'int': 4359} |
| `chromeTabs` | {'int': 4359} |
| `chromeTabsProbedProfiles` | {'int': 4359} |
| `chromeUtilityPssKb` | {'int': 4359} |
| `desktopPssKb` | {'int': 4359} |
| `hostPssKb` | {'int': 4359} |
| `kind` | {'str': 4359} |
| `memAvailableKb` | {'int': 4359} |
| `memTotalKb` | {'int': 4359} |
| `otherPssKb` | {'int': 4359} |
| `processes` | {'int': 4359} |
| `pssFallbackProcesses` | {'int': 4359} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
