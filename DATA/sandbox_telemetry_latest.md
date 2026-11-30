# sandbox_telemetry_parse — 2026-11-30 17:08:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1956686 lines=4331
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4323 |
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
| `chromeBrowserPssKb` | {'int': 4323} |
| `chromeGpuPssKb` | {'int': 4323} |
| `chromeOtherPssKb` | {'int': 4323} |
| `chromeProcesses` | {'int': 4323} |
| `chromeProfiles` | {'int': 4323} |
| `chromeRendererMaxPssKb` | {'int': 4323} |
| `chromeRendererPssKb` | {'int': 4323} |
| `chromeRenderers` | {'int': 4323} |
| `chromeTabs` | {'int': 4323} |
| `chromeTabsProbedProfiles` | {'int': 4323} |
| `chromeUtilityPssKb` | {'int': 4323} |
| `desktopPssKb` | {'int': 4323} |
| `hostPssKb` | {'int': 4323} |
| `kind` | {'str': 4323} |
| `memAvailableKb` | {'int': 4323} |
| `memTotalKb` | {'int': 4323} |
| `otherPssKb` | {'int': 4323} |
| `processes` | {'int': 4323} |
| `pssFallbackProcesses` | {'int': 4323} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
