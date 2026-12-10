# sandbox_telemetry_parse — 2026-12-10 08:47:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3633256 lines=8044
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8028 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 8028} |
| `chromeGpuPssKb` | {'int': 8028} |
| `chromeOtherPssKb` | {'int': 8028} |
| `chromeProcesses` | {'int': 8028} |
| `chromeProfiles` | {'int': 8028} |
| `chromeRendererMaxPssKb` | {'int': 8028} |
| `chromeRendererPssKb` | {'int': 8028} |
| `chromeRenderers` | {'int': 8028} |
| `chromeTabs` | {'int': 8028} |
| `chromeTabsProbedProfiles` | {'int': 8028} |
| `chromeUtilityPssKb` | {'int': 8028} |
| `desktopPssKb` | {'int': 8028} |
| `hostPssKb` | {'int': 8028} |
| `kind` | {'str': 8028} |
| `memAvailableKb` | {'int': 8028} |
| `memTotalKb` | {'int': 8028} |
| `otherPssKb` | {'int': 8028} |
| `processes` | {'int': 8028} |
| `pssFallbackProcesses` | {'int': 8028} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
