# sandbox_telemetry_parse — 2026-12-05 21:13:40 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1477090 lines=3276
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3264 |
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
| `chromeBrowserPssKb` | {'int': 3264} |
| `chromeGpuPssKb` | {'int': 3264} |
| `chromeOtherPssKb` | {'int': 3264} |
| `chromeProcesses` | {'int': 3264} |
| `chromeProfiles` | {'int': 3264} |
| `chromeRendererMaxPssKb` | {'int': 3264} |
| `chromeRendererPssKb` | {'int': 3264} |
| `chromeRenderers` | {'int': 3264} |
| `chromeTabs` | {'int': 3264} |
| `chromeTabsProbedProfiles` | {'int': 3264} |
| `chromeUtilityPssKb` | {'int': 3264} |
| `desktopPssKb` | {'int': 3264} |
| `hostPssKb` | {'int': 3264} |
| `kind` | {'str': 3264} |
| `memAvailableKb` | {'int': 3264} |
| `memTotalKb` | {'int': 3264} |
| `otherPssKb` | {'int': 3264} |
| `processes` | {'int': 3264} |
| `pssFallbackProcesses` | {'int': 3264} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
