# sandbox_telemetry_parse — 2026-11-30 00:08:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1621448 lines=3590
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3582 |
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
| `chromeBrowserPssKb` | {'int': 3582} |
| `chromeGpuPssKb` | {'int': 3582} |
| `chromeOtherPssKb` | {'int': 3582} |
| `chromeProcesses` | {'int': 3582} |
| `chromeProfiles` | {'int': 3582} |
| `chromeRendererMaxPssKb` | {'int': 3582} |
| `chromeRendererPssKb` | {'int': 3582} |
| `chromeRenderers` | {'int': 3582} |
| `chromeTabs` | {'int': 3582} |
| `chromeTabsProbedProfiles` | {'int': 3582} |
| `chromeUtilityPssKb` | {'int': 3582} |
| `desktopPssKb` | {'int': 3582} |
| `hostPssKb` | {'int': 3582} |
| `kind` | {'str': 3582} |
| `memAvailableKb` | {'int': 3582} |
| `memTotalKb` | {'int': 3582} |
| `otherPssKb` | {'int': 3582} |
| `processes` | {'int': 3582} |
| `pssFallbackProcesses` | {'int': 3582} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
