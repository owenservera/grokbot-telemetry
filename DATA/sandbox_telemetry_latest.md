# sandbox_telemetry_parse — 2026-12-10 19:38:51 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3852153 lines=8529
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8511 |
| `egress_tunnel` | 13 |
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
| `attempt` | {'int': 13} |
| `exitStatus` | {'int': 6} |
| `kind` | {'str': 13} |
| `outcome` | {'str': 13} |
| `runtimeS` | {'int': 6} |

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
| `chromeBrowserPssKb` | {'int': 8511} |
| `chromeGpuPssKb` | {'int': 8511} |
| `chromeOtherPssKb` | {'int': 8511} |
| `chromeProcesses` | {'int': 8511} |
| `chromeProfiles` | {'int': 8511} |
| `chromeRendererMaxPssKb` | {'int': 8511} |
| `chromeRendererPssKb` | {'int': 8511} |
| `chromeRenderers` | {'int': 8511} |
| `chromeTabs` | {'int': 8511} |
| `chromeTabsProbedProfiles` | {'int': 8511} |
| `chromeUtilityPssKb` | {'int': 8511} |
| `desktopPssKb` | {'int': 8511} |
| `hostPssKb` | {'int': 8511} |
| `kind` | {'str': 8511} |
| `memAvailableKb` | {'int': 8511} |
| `memTotalKb` | {'int': 8511} |
| `otherPssKb` | {'int': 8511} |
| `processes` | {'int': 8511} |
| `pssFallbackProcesses` | {'int': 8511} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
