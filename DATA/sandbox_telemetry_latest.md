# sandbox_telemetry_parse — 2026-12-02 13:42:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2788918 lines=6173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6163 |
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
| `chromeBrowserPssKb` | {'int': 6163} |
| `chromeGpuPssKb` | {'int': 6163} |
| `chromeOtherPssKb` | {'int': 6163} |
| `chromeProcesses` | {'int': 6163} |
| `chromeProfiles` | {'int': 6163} |
| `chromeRendererMaxPssKb` | {'int': 6163} |
| `chromeRendererPssKb` | {'int': 6163} |
| `chromeRenderers` | {'int': 6163} |
| `chromeTabs` | {'int': 6163} |
| `chromeTabsProbedProfiles` | {'int': 6163} |
| `chromeUtilityPssKb` | {'int': 6163} |
| `desktopPssKb` | {'int': 6163} |
| `hostPssKb` | {'int': 6163} |
| `kind` | {'str': 6163} |
| `memAvailableKb` | {'int': 6163} |
| `memTotalKb` | {'int': 6163} |
| `otherPssKb` | {'int': 6163} |
| `processes` | {'int': 6163} |
| `pssFallbackProcesses` | {'int': 6163} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
