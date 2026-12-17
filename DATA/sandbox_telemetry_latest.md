# sandbox_telemetry_parse — 2026-12-17 15:21:05 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4867901 lines=10573
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4746 |
| `process_role_sample` | 4746 |
| `store_fuse_start` | 1071 |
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
| `chromeBrowserPssKb` | {'int': 4746} |
| `chromeGpuPssKb` | {'int': 4746} |
| `chromeOtherPssKb` | {'int': 4746} |
| `chromeProcesses` | {'int': 4746} |
| `chromeProfiles` | {'int': 4746} |
| `chromeRendererMaxPssKb` | {'int': 4746} |
| `chromeRendererPssKb` | {'int': 4746} |
| `chromeRenderers` | {'int': 4746} |
| `chromeTabs` | {'int': 4746} |
| `chromeTabsProbedProfiles` | {'int': 4746} |
| `chromeUtilityPssKb` | {'int': 4746} |
| `desktopPssKb` | {'int': 4746} |
| `hostPssKb` | {'int': 4746} |
| `kind` | {'str': 4746} |
| `memAvailableKb` | {'int': 4746} |
| `memTotalKb` | {'int': 4746} |
| `otherPssKb` | {'int': 4746} |
| `processes` | {'int': 4746} |
| `pssFallbackProcesses` | {'int': 4746} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4746} |
| `boundedLogPssKb` | {'int': 4746} |
| `boxNodeOtherPssKb` | {'int': 4746} |
| `cookiePersistPssKb` | {'int': 4746} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4746} |
| `execDaemonWindowProcesses` | {'int': 4746} |
| `execDaemonWindowPssKb` | {'int': 4746} |
| `kind` | {'str': 4746} |
| `playwrightServerPssKb` | {'int': 4746} |
| `playwrightWorkerPssKb` | {'int': 4746} |
| `sandHostPssKb` | {'int': 4746} |
| `sessionSyncPssKb` | {'int': 4746} |
| `supervisorPssKb` | {'int': 4746} |
| `uaGovernorPssKb` | {'int': 4746} |
| `unrecognizedNodeProcesses` | {'int': 4746} |
| `unrecognizedNodePssKb` | {'int': 4746} |
| `webBotAuthPssKb` | {'int': 4746} |
| `windowRouterPssKb` | {'int': 4746} |
| `xfcePanelPssKb` | {'int': 4746} |
| `xvfbPssKb` | {'int': 4746} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1071} |
| `kind` | {'str': 1071} |
| `source` | {'str': 1071} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4746 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
