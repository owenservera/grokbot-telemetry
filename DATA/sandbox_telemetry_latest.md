# sandbox_telemetry_parse — 2026-12-15 00:32:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2073275 lines=4560
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2024 |
| `process_role_sample` | 2024 |
| `store_fuse_start` | 504 |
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
| `chromeBrowserPssKb` | {'int': 2024} |
| `chromeGpuPssKb` | {'int': 2024} |
| `chromeOtherPssKb` | {'int': 2024} |
| `chromeProcesses` | {'int': 2024} |
| `chromeProfiles` | {'int': 2024} |
| `chromeRendererMaxPssKb` | {'int': 2024} |
| `chromeRendererPssKb` | {'int': 2024} |
| `chromeRenderers` | {'int': 2024} |
| `chromeTabs` | {'int': 2024} |
| `chromeTabsProbedProfiles` | {'int': 2024} |
| `chromeUtilityPssKb` | {'int': 2024} |
| `desktopPssKb` | {'int': 2024} |
| `hostPssKb` | {'int': 2024} |
| `kind` | {'str': 2024} |
| `memAvailableKb` | {'int': 2024} |
| `memTotalKb` | {'int': 2024} |
| `otherPssKb` | {'int': 2024} |
| `processes` | {'int': 2024} |
| `pssFallbackProcesses` | {'int': 2024} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2024} |
| `boundedLogPssKb` | {'int': 2024} |
| `boxNodeOtherPssKb` | {'int': 2024} |
| `cookiePersistPssKb` | {'int': 2024} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2024} |
| `execDaemonWindowProcesses` | {'int': 2024} |
| `execDaemonWindowPssKb` | {'int': 2024} |
| `kind` | {'str': 2024} |
| `playwrightServerPssKb` | {'int': 2024} |
| `playwrightWorkerPssKb` | {'int': 2024} |
| `sandHostPssKb` | {'int': 2024} |
| `sessionSyncPssKb` | {'int': 2024} |
| `supervisorPssKb` | {'int': 2024} |
| `uaGovernorPssKb` | {'int': 2024} |
| `unrecognizedNodeProcesses` | {'int': 2024} |
| `unrecognizedNodePssKb` | {'int': 2024} |
| `webBotAuthPssKb` | {'int': 2024} |
| `windowRouterPssKb` | {'int': 2024} |
| `xfcePanelPssKb` | {'int': 2024} |
| `xvfbPssKb` | {'int': 2024} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 504} |
| `kind` | {'str': 504} |
| `source` | {'str': 504} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2024 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
