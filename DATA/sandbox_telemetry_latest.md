# sandbox_telemetry_parse — 2026-12-02 08:26:43 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2690342 lines=5955
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5945 |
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
| `chromeBrowserPssKb` | {'int': 5945} |
| `chromeGpuPssKb` | {'int': 5945} |
| `chromeOtherPssKb` | {'int': 5945} |
| `chromeProcesses` | {'int': 5945} |
| `chromeProfiles` | {'int': 5945} |
| `chromeRendererMaxPssKb` | {'int': 5945} |
| `chromeRendererPssKb` | {'int': 5945} |
| `chromeRenderers` | {'int': 5945} |
| `chromeTabs` | {'int': 5945} |
| `chromeTabsProbedProfiles` | {'int': 5945} |
| `chromeUtilityPssKb` | {'int': 5945} |
| `desktopPssKb` | {'int': 5945} |
| `hostPssKb` | {'int': 5945} |
| `kind` | {'str': 5945} |
| `memAvailableKb` | {'int': 5945} |
| `memTotalKb` | {'int': 5945} |
| `otherPssKb` | {'int': 5945} |
| `processes` | {'int': 5945} |
| `pssFallbackProcesses` | {'int': 5945} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
