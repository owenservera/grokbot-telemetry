# sandbox_telemetry_parse — 2026-12-02 06:01:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2643312 lines=5851
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5841 |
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
| `chromeBrowserPssKb` | {'int': 5841} |
| `chromeGpuPssKb` | {'int': 5841} |
| `chromeOtherPssKb` | {'int': 5841} |
| `chromeProcesses` | {'int': 5841} |
| `chromeProfiles` | {'int': 5841} |
| `chromeRendererMaxPssKb` | {'int': 5841} |
| `chromeRendererPssKb` | {'int': 5841} |
| `chromeRenderers` | {'int': 5841} |
| `chromeTabs` | {'int': 5841} |
| `chromeTabsProbedProfiles` | {'int': 5841} |
| `chromeUtilityPssKb` | {'int': 5841} |
| `desktopPssKb` | {'int': 5841} |
| `hostPssKb` | {'int': 5841} |
| `kind` | {'str': 5841} |
| `memAvailableKb` | {'int': 5841} |
| `memTotalKb` | {'int': 5841} |
| `otherPssKb` | {'int': 5841} |
| `processes` | {'int': 5841} |
| `pssFallbackProcesses` | {'int': 5841} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
