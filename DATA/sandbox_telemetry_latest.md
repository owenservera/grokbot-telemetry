# sandbox_telemetry_parse — 2026-12-01 09:03:23 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2244753 lines=4968
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4960 |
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
| `chromeBrowserPssKb` | {'int': 4960} |
| `chromeGpuPssKb` | {'int': 4960} |
| `chromeOtherPssKb` | {'int': 4960} |
| `chromeProcesses` | {'int': 4960} |
| `chromeProfiles` | {'int': 4960} |
| `chromeRendererMaxPssKb` | {'int': 4960} |
| `chromeRendererPssKb` | {'int': 4960} |
| `chromeRenderers` | {'int': 4960} |
| `chromeTabs` | {'int': 4960} |
| `chromeTabsProbedProfiles` | {'int': 4960} |
| `chromeUtilityPssKb` | {'int': 4960} |
| `desktopPssKb` | {'int': 4960} |
| `hostPssKb` | {'int': 4960} |
| `kind` | {'str': 4960} |
| `memAvailableKb` | {'int': 4960} |
| `memTotalKb` | {'int': 4960} |
| `otherPssKb` | {'int': 4960} |
| `processes` | {'int': 4960} |
| `pssFallbackProcesses` | {'int': 4960} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
