# sandbox_telemetry_parse — 2026-12-06 13:49:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1791894 lines=3972
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3960 |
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
| `chromeBrowserPssKb` | {'int': 3960} |
| `chromeGpuPssKb` | {'int': 3960} |
| `chromeOtherPssKb` | {'int': 3960} |
| `chromeProcesses` | {'int': 3960} |
| `chromeProfiles` | {'int': 3960} |
| `chromeRendererMaxPssKb` | {'int': 3960} |
| `chromeRendererPssKb` | {'int': 3960} |
| `chromeRenderers` | {'int': 3960} |
| `chromeTabs` | {'int': 3960} |
| `chromeTabsProbedProfiles` | {'int': 3960} |
| `chromeUtilityPssKb` | {'int': 3960} |
| `desktopPssKb` | {'int': 3960} |
| `hostPssKb` | {'int': 3960} |
| `kind` | {'str': 3960} |
| `memAvailableKb` | {'int': 3960} |
| `memTotalKb` | {'int': 3960} |
| `otherPssKb` | {'int': 3960} |
| `processes` | {'int': 3960} |
| `pssFallbackProcesses` | {'int': 3960} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
