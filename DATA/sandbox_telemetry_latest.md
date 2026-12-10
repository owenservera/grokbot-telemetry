# sandbox_telemetry_parse — 2026-12-10 06:01:22 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3574388 lines=7914
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7898 |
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
| `chromeBrowserPssKb` | {'int': 7898} |
| `chromeGpuPssKb` | {'int': 7898} |
| `chromeOtherPssKb` | {'int': 7898} |
| `chromeProcesses` | {'int': 7898} |
| `chromeProfiles` | {'int': 7898} |
| `chromeRendererMaxPssKb` | {'int': 7898} |
| `chromeRendererPssKb` | {'int': 7898} |
| `chromeRenderers` | {'int': 7898} |
| `chromeTabs` | {'int': 7898} |
| `chromeTabsProbedProfiles` | {'int': 7898} |
| `chromeUtilityPssKb` | {'int': 7898} |
| `desktopPssKb` | {'int': 7898} |
| `hostPssKb` | {'int': 7898} |
| `kind` | {'str': 7898} |
| `memAvailableKb` | {'int': 7898} |
| `memTotalKb` | {'int': 7898} |
| `otherPssKb` | {'int': 7898} |
| `processes` | {'int': 7898} |
| `pssFallbackProcesses` | {'int': 7898} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
