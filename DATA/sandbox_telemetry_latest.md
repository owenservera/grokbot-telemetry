# sandbox_telemetry_parse — 2026-12-08 07:21:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2647561 lines=5862
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5850 |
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
| `chromeBrowserPssKb` | {'int': 5850} |
| `chromeGpuPssKb` | {'int': 5850} |
| `chromeOtherPssKb` | {'int': 5850} |
| `chromeProcesses` | {'int': 5850} |
| `chromeProfiles` | {'int': 5850} |
| `chromeRendererMaxPssKb` | {'int': 5850} |
| `chromeRendererPssKb` | {'int': 5850} |
| `chromeRenderers` | {'int': 5850} |
| `chromeTabs` | {'int': 5850} |
| `chromeTabsProbedProfiles` | {'int': 5850} |
| `chromeUtilityPssKb` | {'int': 5850} |
| `desktopPssKb` | {'int': 5850} |
| `hostPssKb` | {'int': 5850} |
| `kind` | {'str': 5850} |
| `memAvailableKb` | {'int': 5850} |
| `memTotalKb` | {'int': 5850} |
| `otherPssKb` | {'int': 5850} |
| `processes` | {'int': 5850} |
| `pssFallbackProcesses` | {'int': 5850} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
