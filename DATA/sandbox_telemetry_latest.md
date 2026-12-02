# sandbox_telemetry_parse — 2026-12-02 03:42:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2598548 lines=5752
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5742 |
| `egress_tunnel` | 5 |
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
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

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
| `chromeBrowserPssKb` | {'int': 5742} |
| `chromeGpuPssKb` | {'int': 5742} |
| `chromeOtherPssKb` | {'int': 5742} |
| `chromeProcesses` | {'int': 5742} |
| `chromeProfiles` | {'int': 5742} |
| `chromeRendererMaxPssKb` | {'int': 5742} |
| `chromeRendererPssKb` | {'int': 5742} |
| `chromeRenderers` | {'int': 5742} |
| `chromeTabs` | {'int': 5742} |
| `chromeTabsProbedProfiles` | {'int': 5742} |
| `chromeUtilityPssKb` | {'int': 5742} |
| `desktopPssKb` | {'int': 5742} |
| `hostPssKb` | {'int': 5742} |
| `kind` | {'str': 5742} |
| `memAvailableKb` | {'int': 5742} |
| `memTotalKb` | {'int': 5742} |
| `otherPssKb` | {'int': 5742} |
| `processes` | {'int': 5742} |
| `pssFallbackProcesses` | {'int': 5742} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
