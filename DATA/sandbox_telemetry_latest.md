# sandbox_telemetry_parse — 2026-12-02 21:32:49 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=126989 lines=289
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 279 |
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
| `chromeBrowserPssKb` | {'int': 279} |
| `chromeGpuPssKb` | {'int': 279} |
| `chromeOtherPssKb` | {'int': 279} |
| `chromeProcesses` | {'int': 279} |
| `chromeProfiles` | {'int': 279} |
| `chromeRendererMaxPssKb` | {'int': 279} |
| `chromeRendererPssKb` | {'int': 279} |
| `chromeRenderers` | {'int': 279} |
| `chromeTabs` | {'int': 279} |
| `chromeTabsProbedProfiles` | {'int': 279} |
| `chromeUtilityPssKb` | {'int': 279} |
| `desktopPssKb` | {'int': 279} |
| `hostPssKb` | {'int': 279} |
| `kind` | {'str': 279} |
| `memAvailableKb` | {'int': 279} |
| `memTotalKb` | {'int': 279} |
| `otherPssKb` | {'int': 279} |
| `processes` | {'int': 279} |
| `pssFallbackProcesses` | {'int': 279} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
