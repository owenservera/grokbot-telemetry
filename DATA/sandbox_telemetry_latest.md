# sandbox_telemetry_parse — 2026-12-03 18:34:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=534966 lines=1191
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1181 |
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
| `chromeBrowserPssKb` | {'int': 1181} |
| `chromeGpuPssKb` | {'int': 1181} |
| `chromeOtherPssKb` | {'int': 1181} |
| `chromeProcesses` | {'int': 1181} |
| `chromeProfiles` | {'int': 1181} |
| `chromeRendererMaxPssKb` | {'int': 1181} |
| `chromeRendererPssKb` | {'int': 1181} |
| `chromeRenderers` | {'int': 1181} |
| `chromeTabs` | {'int': 1181} |
| `chromeTabsProbedProfiles` | {'int': 1181} |
| `chromeUtilityPssKb` | {'int': 1181} |
| `desktopPssKb` | {'int': 1181} |
| `hostPssKb` | {'int': 1181} |
| `kind` | {'str': 1181} |
| `memAvailableKb` | {'int': 1181} |
| `memTotalKb` | {'int': 1181} |
| `otherPssKb` | {'int': 1181} |
| `processes` | {'int': 1181} |
| `pssFallbackProcesses` | {'int': 1181} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
