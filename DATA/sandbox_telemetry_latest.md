# sandbox_telemetry_parse — 2026-12-03 21:35:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=596935 lines=1328
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1318 |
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
| `chromeBrowserPssKb` | {'int': 1318} |
| `chromeGpuPssKb` | {'int': 1318} |
| `chromeOtherPssKb` | {'int': 1318} |
| `chromeProcesses` | {'int': 1318} |
| `chromeProfiles` | {'int': 1318} |
| `chromeRendererMaxPssKb` | {'int': 1318} |
| `chromeRendererPssKb` | {'int': 1318} |
| `chromeRenderers` | {'int': 1318} |
| `chromeTabs` | {'int': 1318} |
| `chromeTabsProbedProfiles` | {'int': 1318} |
| `chromeUtilityPssKb` | {'int': 1318} |
| `desktopPssKb` | {'int': 1318} |
| `hostPssKb` | {'int': 1318} |
| `kind` | {'str': 1318} |
| `memAvailableKb` | {'int': 1318} |
| `memTotalKb` | {'int': 1318} |
| `otherPssKb` | {'int': 1318} |
| `processes` | {'int': 1318} |
| `pssFallbackProcesses` | {'int': 1318} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
