# sandbox_telemetry_parse — 2026-11-30 14:13:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1891535 lines=4187
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4179 |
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
| `chromeBrowserPssKb` | {'int': 4179} |
| `chromeGpuPssKb` | {'int': 4179} |
| `chromeOtherPssKb` | {'int': 4179} |
| `chromeProcesses` | {'int': 4179} |
| `chromeProfiles` | {'int': 4179} |
| `chromeRendererMaxPssKb` | {'int': 4179} |
| `chromeRendererPssKb` | {'int': 4179} |
| `chromeRenderers` | {'int': 4179} |
| `chromeTabs` | {'int': 4179} |
| `chromeTabsProbedProfiles` | {'int': 4179} |
| `chromeUtilityPssKb` | {'int': 4179} |
| `desktopPssKb` | {'int': 4179} |
| `hostPssKb` | {'int': 4179} |
| `kind` | {'str': 4179} |
| `memAvailableKb` | {'int': 4179} |
| `memTotalKb` | {'int': 4179} |
| `otherPssKb` | {'int': 4179} |
| `processes` | {'int': 4179} |
| `pssFallbackProcesses` | {'int': 4179} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
