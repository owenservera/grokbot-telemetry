# sandbox_telemetry_parse — 2026-12-06 18:52:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1892833 lines=4195
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4183 |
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
| `chromeBrowserPssKb` | {'int': 4183} |
| `chromeGpuPssKb` | {'int': 4183} |
| `chromeOtherPssKb` | {'int': 4183} |
| `chromeProcesses` | {'int': 4183} |
| `chromeProfiles` | {'int': 4183} |
| `chromeRendererMaxPssKb` | {'int': 4183} |
| `chromeRendererPssKb` | {'int': 4183} |
| `chromeRenderers` | {'int': 4183} |
| `chromeTabs` | {'int': 4183} |
| `chromeTabsProbedProfiles` | {'int': 4183} |
| `chromeUtilityPssKb` | {'int': 4183} |
| `desktopPssKb` | {'int': 4183} |
| `hostPssKb` | {'int': 4183} |
| `kind` | {'str': 4183} |
| `memAvailableKb` | {'int': 4183} |
| `memTotalKb` | {'int': 4183} |
| `otherPssKb` | {'int': 4183} |
| `processes` | {'int': 4183} |
| `pssFallbackProcesses` | {'int': 4183} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
