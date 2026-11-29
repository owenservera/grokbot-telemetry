# sandbox_telemetry_parse — 2026-11-30 00:34:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1630955 lines=3611
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3603 |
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
| `chromeBrowserPssKb` | {'int': 3603} |
| `chromeGpuPssKb` | {'int': 3603} |
| `chromeOtherPssKb` | {'int': 3603} |
| `chromeProcesses` | {'int': 3603} |
| `chromeProfiles` | {'int': 3603} |
| `chromeRendererMaxPssKb` | {'int': 3603} |
| `chromeRendererPssKb` | {'int': 3603} |
| `chromeRenderers` | {'int': 3603} |
| `chromeTabs` | {'int': 3603} |
| `chromeTabsProbedProfiles` | {'int': 3603} |
| `chromeUtilityPssKb` | {'int': 3603} |
| `desktopPssKb` | {'int': 3603} |
| `hostPssKb` | {'int': 3603} |
| `kind` | {'str': 3603} |
| `memAvailableKb` | {'int': 3603} |
| `memTotalKb` | {'int': 3603} |
| `otherPssKb` | {'int': 3603} |
| `processes` | {'int': 3603} |
| `pssFallbackProcesses` | {'int': 3603} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
