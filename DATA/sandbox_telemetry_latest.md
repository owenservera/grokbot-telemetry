# sandbox_telemetry_parse — 2026-12-06 17:10:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1857499 lines=4117
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4105 |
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
| `chromeBrowserPssKb` | {'int': 4105} |
| `chromeGpuPssKb` | {'int': 4105} |
| `chromeOtherPssKb` | {'int': 4105} |
| `chromeProcesses` | {'int': 4105} |
| `chromeProfiles` | {'int': 4105} |
| `chromeRendererMaxPssKb` | {'int': 4105} |
| `chromeRendererPssKb` | {'int': 4105} |
| `chromeRenderers` | {'int': 4105} |
| `chromeTabs` | {'int': 4105} |
| `chromeTabsProbedProfiles` | {'int': 4105} |
| `chromeUtilityPssKb` | {'int': 4105} |
| `desktopPssKb` | {'int': 4105} |
| `hostPssKb` | {'int': 4105} |
| `kind` | {'str': 4105} |
| `memAvailableKb` | {'int': 4105} |
| `memTotalKb` | {'int': 4105} |
| `otherPssKb` | {'int': 4105} |
| `processes` | {'int': 4105} |
| `pssFallbackProcesses` | {'int': 4105} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
