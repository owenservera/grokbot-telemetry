# sandbox_telemetry_parse — 2026-12-02 11:39:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2753650 lines=6095
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6085 |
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
| `chromeBrowserPssKb` | {'int': 6085} |
| `chromeGpuPssKb` | {'int': 6085} |
| `chromeOtherPssKb` | {'int': 6085} |
| `chromeProcesses` | {'int': 6085} |
| `chromeProfiles` | {'int': 6085} |
| `chromeRendererMaxPssKb` | {'int': 6085} |
| `chromeRendererPssKb` | {'int': 6085} |
| `chromeRenderers` | {'int': 6085} |
| `chromeTabs` | {'int': 6085} |
| `chromeTabsProbedProfiles` | {'int': 6085} |
| `chromeUtilityPssKb` | {'int': 6085} |
| `desktopPssKb` | {'int': 6085} |
| `hostPssKb` | {'int': 6085} |
| `kind` | {'str': 6085} |
| `memAvailableKb` | {'int': 6085} |
| `memTotalKb` | {'int': 6085} |
| `otherPssKb` | {'int': 6085} |
| `processes` | {'int': 6085} |
| `pssFallbackProcesses` | {'int': 6085} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
