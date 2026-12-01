# sandbox_telemetry_parse — 2026-12-01 07:38:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2220791 lines=4915
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4907 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4907} |
| `chromeGpuPssKb` | {'int': 4907} |
| `chromeOtherPssKb` | {'int': 4907} |
| `chromeProcesses` | {'int': 4907} |
| `chromeProfiles` | {'int': 4907} |
| `chromeRendererMaxPssKb` | {'int': 4907} |
| `chromeRendererPssKb` | {'int': 4907} |
| `chromeRenderers` | {'int': 4907} |
| `chromeTabs` | {'int': 4907} |
| `chromeTabsProbedProfiles` | {'int': 4907} |
| `chromeUtilityPssKb` | {'int': 4907} |
| `desktopPssKb` | {'int': 4907} |
| `hostPssKb` | {'int': 4907} |
| `kind` | {'str': 4907} |
| `memAvailableKb` | {'int': 4907} |
| `memTotalKb` | {'int': 4907} |
| `otherPssKb` | {'int': 4907} |
| `processes` | {'int': 4907} |
| `pssFallbackProcesses` | {'int': 4907} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
