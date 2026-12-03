# sandbox_telemetry_parse — 2026-12-03 14:41:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=461214 lines=1028
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1018 |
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
| `chromeBrowserPssKb` | {'int': 1018} |
| `chromeGpuPssKb` | {'int': 1018} |
| `chromeOtherPssKb` | {'int': 1018} |
| `chromeProcesses` | {'int': 1018} |
| `chromeProfiles` | {'int': 1018} |
| `chromeRendererMaxPssKb` | {'int': 1018} |
| `chromeRendererPssKb` | {'int': 1018} |
| `chromeRenderers` | {'int': 1018} |
| `chromeTabs` | {'int': 1018} |
| `chromeTabsProbedProfiles` | {'int': 1018} |
| `chromeUtilityPssKb` | {'int': 1018} |
| `desktopPssKb` | {'int': 1018} |
| `hostPssKb` | {'int': 1018} |
| `kind` | {'str': 1018} |
| `memAvailableKb` | {'int': 1018} |
| `memTotalKb` | {'int': 1018} |
| `otherPssKb` | {'int': 1018} |
| `processes` | {'int': 1018} |
| `pssFallbackProcesses` | {'int': 1018} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
