# sandbox_telemetry_parse — 2026-12-02 09:11:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2705260 lines=5988
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5978 |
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
| `chromeBrowserPssKb` | {'int': 5978} |
| `chromeGpuPssKb` | {'int': 5978} |
| `chromeOtherPssKb` | {'int': 5978} |
| `chromeProcesses` | {'int': 5978} |
| `chromeProfiles` | {'int': 5978} |
| `chromeRendererMaxPssKb` | {'int': 5978} |
| `chromeRendererPssKb` | {'int': 5978} |
| `chromeRenderers` | {'int': 5978} |
| `chromeTabs` | {'int': 5978} |
| `chromeTabsProbedProfiles` | {'int': 5978} |
| `chromeUtilityPssKb` | {'int': 5978} |
| `desktopPssKb` | {'int': 5978} |
| `hostPssKb` | {'int': 5978} |
| `kind` | {'str': 5978} |
| `memAvailableKb` | {'int': 5978} |
| `memTotalKb` | {'int': 5978} |
| `otherPssKb` | {'int': 5978} |
| `processes` | {'int': 5978} |
| `pssFallbackProcesses` | {'int': 5978} |

## redaction summary


## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
