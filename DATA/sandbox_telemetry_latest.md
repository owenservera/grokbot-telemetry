# sandbox_telemetry_parse — 2026-12-02 10:52:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2741896 lines=6069
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6059 |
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
| `chromeBrowserPssKb` | {'int': 6059} |
| `chromeGpuPssKb` | {'int': 6059} |
| `chromeOtherPssKb` | {'int': 6059} |
| `chromeProcesses` | {'int': 6059} |
| `chromeProfiles` | {'int': 6059} |
| `chromeRendererMaxPssKb` | {'int': 6059} |
| `chromeRendererPssKb` | {'int': 6059} |
| `chromeRenderers` | {'int': 6059} |
| `chromeTabs` | {'int': 6059} |
| `chromeTabsProbedProfiles` | {'int': 6059} |
| `chromeUtilityPssKb` | {'int': 6059} |
| `desktopPssKb` | {'int': 6059} |
| `hostPssKb` | {'int': 6059} |
| `kind` | {'str': 6059} |
| `memAvailableKb` | {'int': 6059} |
| `memTotalKb` | {'int': 6059} |
| `otherPssKb` | {'int': 6059} |
| `processes` | {'int': 6059} |
| `pssFallbackProcesses` | {'int': 6059} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
