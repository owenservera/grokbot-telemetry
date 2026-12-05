# sandbox_telemetry_parse — 2026-12-05 01:26:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1130706 lines=2510
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2498 |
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
| `chromeBrowserPssKb` | {'int': 2498} |
| `chromeGpuPssKb` | {'int': 2498} |
| `chromeOtherPssKb` | {'int': 2498} |
| `chromeProcesses` | {'int': 2498} |
| `chromeProfiles` | {'int': 2498} |
| `chromeRendererMaxPssKb` | {'int': 2498} |
| `chromeRendererPssKb` | {'int': 2498} |
| `chromeRenderers` | {'int': 2498} |
| `chromeTabs` | {'int': 2498} |
| `chromeTabsProbedProfiles` | {'int': 2498} |
| `chromeUtilityPssKb` | {'int': 2498} |
| `desktopPssKb` | {'int': 2498} |
| `hostPssKb` | {'int': 2498} |
| `kind` | {'str': 2498} |
| `memAvailableKb` | {'int': 2498} |
| `memTotalKb` | {'int': 2498} |
| `otherPssKb` | {'int': 2498} |
| `processes` | {'int': 2498} |
| `pssFallbackProcesses` | {'int': 2498} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
