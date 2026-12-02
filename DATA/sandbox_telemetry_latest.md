# sandbox_telemetry_parse — 2026-12-02 07:09:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2663668 lines=5896
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5886 |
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
| `chromeBrowserPssKb` | {'int': 5886} |
| `chromeGpuPssKb` | {'int': 5886} |
| `chromeOtherPssKb` | {'int': 5886} |
| `chromeProcesses` | {'int': 5886} |
| `chromeProfiles` | {'int': 5886} |
| `chromeRendererMaxPssKb` | {'int': 5886} |
| `chromeRendererPssKb` | {'int': 5886} |
| `chromeRenderers` | {'int': 5886} |
| `chromeTabs` | {'int': 5886} |
| `chromeTabsProbedProfiles` | {'int': 5886} |
| `chromeUtilityPssKb` | {'int': 5886} |
| `desktopPssKb` | {'int': 5886} |
| `hostPssKb` | {'int': 5886} |
| `kind` | {'str': 5886} |
| `memAvailableKb` | {'int': 5886} |
| `memTotalKb` | {'int': 5886} |
| `otherPssKb` | {'int': 5886} |
| `processes` | {'int': 5886} |
| `pssFallbackProcesses` | {'int': 5886} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
