# sandbox_telemetry_parse — 2026-12-06 20:54:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1935793 lines=4290
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4278 |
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
| `chromeBrowserPssKb` | {'int': 4278} |
| `chromeGpuPssKb` | {'int': 4278} |
| `chromeOtherPssKb` | {'int': 4278} |
| `chromeProcesses` | {'int': 4278} |
| `chromeProfiles` | {'int': 4278} |
| `chromeRendererMaxPssKb` | {'int': 4278} |
| `chromeRendererPssKb` | {'int': 4278} |
| `chromeRenderers` | {'int': 4278} |
| `chromeTabs` | {'int': 4278} |
| `chromeTabsProbedProfiles` | {'int': 4278} |
| `chromeUtilityPssKb` | {'int': 4278} |
| `desktopPssKb` | {'int': 4278} |
| `hostPssKb` | {'int': 4278} |
| `kind` | {'str': 4278} |
| `memAvailableKb` | {'int': 4278} |
| `memTotalKb` | {'int': 4278} |
| `otherPssKb` | {'int': 4278} |
| `processes` | {'int': 4278} |
| `pssFallbackProcesses` | {'int': 4278} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
