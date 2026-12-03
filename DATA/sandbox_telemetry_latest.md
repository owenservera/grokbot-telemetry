# sandbox_telemetry_parse — 2026-12-03 13:42:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=442680 lines=987
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 977 |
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
| `chromeBrowserPssKb` | {'int': 977} |
| `chromeGpuPssKb` | {'int': 977} |
| `chromeOtherPssKb` | {'int': 977} |
| `chromeProcesses` | {'int': 977} |
| `chromeProfiles` | {'int': 977} |
| `chromeRendererMaxPssKb` | {'int': 977} |
| `chromeRendererPssKb` | {'int': 977} |
| `chromeRenderers` | {'int': 977} |
| `chromeTabs` | {'int': 977} |
| `chromeTabsProbedProfiles` | {'int': 977} |
| `chromeUtilityPssKb` | {'int': 977} |
| `desktopPssKb` | {'int': 977} |
| `hostPssKb` | {'int': 977} |
| `kind` | {'str': 977} |
| `memAvailableKb` | {'int': 977} |
| `memTotalKb` | {'int': 977} |
| `otherPssKb` | {'int': 977} |
| `processes` | {'int': 977} |
| `pssFallbackProcesses` | {'int': 977} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
