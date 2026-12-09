# sandbox_telemetry_parse — 2026-12-09 19:24:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3359046 lines=7438
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7422 |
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
| `chromeBrowserPssKb` | {'int': 7422} |
| `chromeGpuPssKb` | {'int': 7422} |
| `chromeOtherPssKb` | {'int': 7422} |
| `chromeProcesses` | {'int': 7422} |
| `chromeProfiles` | {'int': 7422} |
| `chromeRendererMaxPssKb` | {'int': 7422} |
| `chromeRendererPssKb` | {'int': 7422} |
| `chromeRenderers` | {'int': 7422} |
| `chromeTabs` | {'int': 7422} |
| `chromeTabsProbedProfiles` | {'int': 7422} |
| `chromeUtilityPssKb` | {'int': 7422} |
| `desktopPssKb` | {'int': 7422} |
| `hostPssKb` | {'int': 7422} |
| `kind` | {'str': 7422} |
| `memAvailableKb` | {'int': 7422} |
| `memTotalKb` | {'int': 7422} |
| `otherPssKb` | {'int': 7422} |
| `processes` | {'int': 7422} |
| `pssFallbackProcesses` | {'int': 7422} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
