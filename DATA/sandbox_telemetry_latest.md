# sandbox_telemetry_parse — 2026-12-06 11:29:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1749364 lines=3878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3866 |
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
| `chromeBrowserPssKb` | {'int': 3866} |
| `chromeGpuPssKb` | {'int': 3866} |
| `chromeOtherPssKb` | {'int': 3866} |
| `chromeProcesses` | {'int': 3866} |
| `chromeProfiles` | {'int': 3866} |
| `chromeRendererMaxPssKb` | {'int': 3866} |
| `chromeRendererPssKb` | {'int': 3866} |
| `chromeRenderers` | {'int': 3866} |
| `chromeTabs` | {'int': 3866} |
| `chromeTabsProbedProfiles` | {'int': 3866} |
| `chromeUtilityPssKb` | {'int': 3866} |
| `desktopPssKb` | {'int': 3866} |
| `hostPssKb` | {'int': 3866} |
| `kind` | {'str': 3866} |
| `memAvailableKb` | {'int': 3866} |
| `memTotalKb` | {'int': 3866} |
| `otherPssKb` | {'int': 3866} |
| `processes` | {'int': 3866} |
| `pssFallbackProcesses` | {'int': 3866} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
