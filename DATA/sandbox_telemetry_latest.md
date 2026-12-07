# sandbox_telemetry_parse — 2026-12-07 15:26:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2313887 lines=5125
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5113 |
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
| `chromeBrowserPssKb` | {'int': 5113} |
| `chromeGpuPssKb` | {'int': 5113} |
| `chromeOtherPssKb` | {'int': 5113} |
| `chromeProcesses` | {'int': 5113} |
| `chromeProfiles` | {'int': 5113} |
| `chromeRendererMaxPssKb` | {'int': 5113} |
| `chromeRendererPssKb` | {'int': 5113} |
| `chromeRenderers` | {'int': 5113} |
| `chromeTabs` | {'int': 5113} |
| `chromeTabsProbedProfiles` | {'int': 5113} |
| `chromeUtilityPssKb` | {'int': 5113} |
| `desktopPssKb` | {'int': 5113} |
| `hostPssKb` | {'int': 5113} |
| `kind` | {'str': 5113} |
| `memAvailableKb` | {'int': 5113} |
| `memTotalKb` | {'int': 5113} |
| `otherPssKb` | {'int': 5113} |
| `processes` | {'int': 5113} |
| `pssFallbackProcesses` | {'int': 5113} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
