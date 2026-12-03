# sandbox_telemetry_parse — 2026-12-03 18:47:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=539487 lines=1201
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1191 |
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
| `chromeBrowserPssKb` | {'int': 1191} |
| `chromeGpuPssKb` | {'int': 1191} |
| `chromeOtherPssKb` | {'int': 1191} |
| `chromeProcesses` | {'int': 1191} |
| `chromeProfiles` | {'int': 1191} |
| `chromeRendererMaxPssKb` | {'int': 1191} |
| `chromeRendererPssKb` | {'int': 1191} |
| `chromeRenderers` | {'int': 1191} |
| `chromeTabs` | {'int': 1191} |
| `chromeTabsProbedProfiles` | {'int': 1191} |
| `chromeUtilityPssKb` | {'int': 1191} |
| `desktopPssKb` | {'int': 1191} |
| `hostPssKb` | {'int': 1191} |
| `kind` | {'str': 1191} |
| `memAvailableKb` | {'int': 1191} |
| `memTotalKb` | {'int': 1191} |
| `otherPssKb` | {'int': 1191} |
| `processes` | {'int': 1191} |
| `pssFallbackProcesses` | {'int': 1191} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
