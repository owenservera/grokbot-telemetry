# sandbox_telemetry_parse — 2026-12-05 01:37:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1133418 lines=2516
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2504 |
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
| `chromeBrowserPssKb` | {'int': 2504} |
| `chromeGpuPssKb` | {'int': 2504} |
| `chromeOtherPssKb` | {'int': 2504} |
| `chromeProcesses` | {'int': 2504} |
| `chromeProfiles` | {'int': 2504} |
| `chromeRendererMaxPssKb` | {'int': 2504} |
| `chromeRendererPssKb` | {'int': 2504} |
| `chromeRenderers` | {'int': 2504} |
| `chromeTabs` | {'int': 2504} |
| `chromeTabsProbedProfiles` | {'int': 2504} |
| `chromeUtilityPssKb` | {'int': 2504} |
| `desktopPssKb` | {'int': 2504} |
| `hostPssKb` | {'int': 2504} |
| `kind` | {'str': 2504} |
| `memAvailableKb` | {'int': 2504} |
| `memTotalKb` | {'int': 2504} |
| `otherPssKb` | {'int': 2504} |
| `processes` | {'int': 2504} |
| `pssFallbackProcesses` | {'int': 2504} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
