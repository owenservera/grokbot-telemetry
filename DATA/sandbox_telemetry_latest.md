# sandbox_telemetry_parse — 2026-12-04 20:58:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1049314 lines=2330
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2318 |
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
| `chromeBrowserPssKb` | {'int': 2318} |
| `chromeGpuPssKb` | {'int': 2318} |
| `chromeOtherPssKb` | {'int': 2318} |
| `chromeProcesses` | {'int': 2318} |
| `chromeProfiles` | {'int': 2318} |
| `chromeRendererMaxPssKb` | {'int': 2318} |
| `chromeRendererPssKb` | {'int': 2318} |
| `chromeRenderers` | {'int': 2318} |
| `chromeTabs` | {'int': 2318} |
| `chromeTabsProbedProfiles` | {'int': 2318} |
| `chromeUtilityPssKb` | {'int': 2318} |
| `desktopPssKb` | {'int': 2318} |
| `hostPssKb` | {'int': 2318} |
| `kind` | {'str': 2318} |
| `memAvailableKb` | {'int': 2318} |
| `memTotalKb` | {'int': 2318} |
| `otherPssKb` | {'int': 2318} |
| `processes` | {'int': 2318} |
| `pssFallbackProcesses` | {'int': 2318} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
