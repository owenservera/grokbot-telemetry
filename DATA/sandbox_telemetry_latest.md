# sandbox_telemetry_parse — 2026-12-02 06:06:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2645577 lines=5856
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5846 |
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
| `chromeBrowserPssKb` | {'int': 5846} |
| `chromeGpuPssKb` | {'int': 5846} |
| `chromeOtherPssKb` | {'int': 5846} |
| `chromeProcesses` | {'int': 5846} |
| `chromeProfiles` | {'int': 5846} |
| `chromeRendererMaxPssKb` | {'int': 5846} |
| `chromeRendererPssKb` | {'int': 5846} |
| `chromeRenderers` | {'int': 5846} |
| `chromeTabs` | {'int': 5846} |
| `chromeTabsProbedProfiles` | {'int': 5846} |
| `chromeUtilityPssKb` | {'int': 5846} |
| `desktopPssKb` | {'int': 5846} |
| `hostPssKb` | {'int': 5846} |
| `kind` | {'str': 5846} |
| `memAvailableKb` | {'int': 5846} |
| `memTotalKb` | {'int': 5846} |
| `otherPssKb` | {'int': 5846} |
| `processes` | {'int': 5846} |
| `pssFallbackProcesses` | {'int': 5846} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
