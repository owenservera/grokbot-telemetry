# sandbox_telemetry_parse — 2026-12-08 05:34:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2608665 lines=5776
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5764 |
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
| `chromeBrowserPssKb` | {'int': 5764} |
| `chromeGpuPssKb` | {'int': 5764} |
| `chromeOtherPssKb` | {'int': 5764} |
| `chromeProcesses` | {'int': 5764} |
| `chromeProfiles` | {'int': 5764} |
| `chromeRendererMaxPssKb` | {'int': 5764} |
| `chromeRendererPssKb` | {'int': 5764} |
| `chromeRenderers` | {'int': 5764} |
| `chromeTabs` | {'int': 5764} |
| `chromeTabsProbedProfiles` | {'int': 5764} |
| `chromeUtilityPssKb` | {'int': 5764} |
| `desktopPssKb` | {'int': 5764} |
| `hostPssKb` | {'int': 5764} |
| `kind` | {'str': 5764} |
| `memAvailableKb` | {'int': 5764} |
| `memTotalKb` | {'int': 5764} |
| `otherPssKb` | {'int': 5764} |
| `processes` | {'int': 5764} |
| `pssFallbackProcesses` | {'int': 5764} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
