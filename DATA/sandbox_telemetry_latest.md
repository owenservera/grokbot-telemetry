# sandbox_telemetry_parse — 2026-12-19 04:53:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6478670 lines=14058
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6320 |
| `process_role_sample` | 6320 |
| `store_fuse_start` | 1408 |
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
| `chromeBrowserPssKb` | {'int': 6320} |
| `chromeGpuPssKb` | {'int': 6320} |
| `chromeOtherPssKb` | {'int': 6320} |
| `chromeProcesses` | {'int': 6320} |
| `chromeProfiles` | {'int': 6320} |
| `chromeRendererMaxPssKb` | {'int': 6320} |
| `chromeRendererPssKb` | {'int': 6320} |
| `chromeRenderers` | {'int': 6320} |
| `chromeTabs` | {'int': 6320} |
| `chromeTabsProbedProfiles` | {'int': 6320} |
| `chromeUtilityPssKb` | {'int': 6320} |
| `desktopPssKb` | {'int': 6320} |
| `hostPssKb` | {'int': 6320} |
| `kind` | {'str': 6320} |
| `memAvailableKb` | {'int': 6320} |
| `memTotalKb` | {'int': 6320} |
| `otherPssKb` | {'int': 6320} |
| `processes` | {'int': 6320} |
| `pssFallbackProcesses` | {'int': 6320} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6320} |
| `boundedLogPssKb` | {'int': 6320} |
| `boxNodeOtherPssKb` | {'int': 6320} |
| `cookiePersistPssKb` | {'int': 6320} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6320} |
| `execDaemonWindowProcesses` | {'int': 6320} |
| `execDaemonWindowPssKb` | {'int': 6320} |
| `kind` | {'str': 6320} |
| `playwrightServerPssKb` | {'int': 6320} |
| `playwrightWorkerPssKb` | {'int': 6320} |
| `sandHostPssKb` | {'int': 6320} |
| `sessionSyncPssKb` | {'int': 6320} |
| `supervisorPssKb` | {'int': 6320} |
| `uaGovernorPssKb` | {'int': 6320} |
| `unrecognizedNodeProcesses` | {'int': 6320} |
| `unrecognizedNodePssKb` | {'int': 6320} |
| `webBotAuthPssKb` | {'int': 6320} |
| `windowRouterPssKb` | {'int': 6320} |
| `xfcePanelPssKb` | {'int': 6320} |
| `xvfbPssKb` | {'int': 6320} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1408} |
| `kind` | {'str': 1408} |
| `source` | {'str': 1408} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6320 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
