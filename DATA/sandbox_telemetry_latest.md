# sandbox_telemetry_parse — 2026-12-10 04:39:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3544079 lines=7847
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7831 |
| `egress_tunnel` | 11 |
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
| `attempt` | {'int': 11} |
| `exitStatus` | {'int': 5} |
| `kind` | {'str': 11} |
| `outcome` | {'str': 11} |
| `runtimeS` | {'int': 5} |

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
| `chromeBrowserPssKb` | {'int': 7831} |
| `chromeGpuPssKb` | {'int': 7831} |
| `chromeOtherPssKb` | {'int': 7831} |
| `chromeProcesses` | {'int': 7831} |
| `chromeProfiles` | {'int': 7831} |
| `chromeRendererMaxPssKb` | {'int': 7831} |
| `chromeRendererPssKb` | {'int': 7831} |
| `chromeRenderers` | {'int': 7831} |
| `chromeTabs` | {'int': 7831} |
| `chromeTabsProbedProfiles` | {'int': 7831} |
| `chromeUtilityPssKb` | {'int': 7831} |
| `desktopPssKb` | {'int': 7831} |
| `hostPssKb` | {'int': 7831} |
| `kind` | {'str': 7831} |
| `memAvailableKb` | {'int': 7831} |
| `memTotalKb` | {'int': 7831} |
| `otherPssKb` | {'int': 7831} |
| `processes` | {'int': 7831} |
| `pssFallbackProcesses` | {'int': 7831} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
