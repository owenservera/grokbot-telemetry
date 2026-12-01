# sandbox_telemetry_parse — 2026-12-01 04:09:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2161113 lines=4783
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4775 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 4775} |
| `chromeGpuPssKb` | {'int': 4775} |
| `chromeOtherPssKb` | {'int': 4775} |
| `chromeProcesses` | {'int': 4775} |
| `chromeProfiles` | {'int': 4775} |
| `chromeRendererMaxPssKb` | {'int': 4775} |
| `chromeRendererPssKb` | {'int': 4775} |
| `chromeRenderers` | {'int': 4775} |
| `chromeTabs` | {'int': 4775} |
| `chromeTabsProbedProfiles` | {'int': 4775} |
| `chromeUtilityPssKb` | {'int': 4775} |
| `desktopPssKb` | {'int': 4775} |
| `hostPssKb` | {'int': 4775} |
| `kind` | {'str': 4775} |
| `memAvailableKb` | {'int': 4775} |
| `memTotalKb` | {'int': 4775} |
| `otherPssKb` | {'int': 4775} |
| `processes` | {'int': 4775} |
| `pssFallbackProcesses` | {'int': 4775} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
