# sandbox_telemetry_parse — 2026-12-07 16:46:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2340135 lines=5183
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5171 |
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
| `chromeBrowserPssKb` | {'int': 5171} |
| `chromeGpuPssKb` | {'int': 5171} |
| `chromeOtherPssKb` | {'int': 5171} |
| `chromeProcesses` | {'int': 5171} |
| `chromeProfiles` | {'int': 5171} |
| `chromeRendererMaxPssKb` | {'int': 5171} |
| `chromeRendererPssKb` | {'int': 5171} |
| `chromeRenderers` | {'int': 5171} |
| `chromeTabs` | {'int': 5171} |
| `chromeTabsProbedProfiles` | {'int': 5171} |
| `chromeUtilityPssKb` | {'int': 5171} |
| `desktopPssKb` | {'int': 5171} |
| `hostPssKb` | {'int': 5171} |
| `kind` | {'str': 5171} |
| `memAvailableKb` | {'int': 5171} |
| `memTotalKb` | {'int': 5171} |
| `otherPssKb` | {'int': 5171} |
| `processes` | {'int': 5171} |
| `pssFallbackProcesses` | {'int': 5171} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
