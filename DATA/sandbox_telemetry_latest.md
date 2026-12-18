# sandbox_telemetry_parse — 2026-12-18 06:01:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5519335 lines=11972
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5382 |
| `process_role_sample` | 5382 |
| `store_fuse_start` | 1198 |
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
| `chromeBrowserPssKb` | {'int': 5382} |
| `chromeGpuPssKb` | {'int': 5382} |
| `chromeOtherPssKb` | {'int': 5382} |
| `chromeProcesses` | {'int': 5382} |
| `chromeProfiles` | {'int': 5382} |
| `chromeRendererMaxPssKb` | {'int': 5382} |
| `chromeRendererPssKb` | {'int': 5382} |
| `chromeRenderers` | {'int': 5382} |
| `chromeTabs` | {'int': 5382} |
| `chromeTabsProbedProfiles` | {'int': 5382} |
| `chromeUtilityPssKb` | {'int': 5382} |
| `desktopPssKb` | {'int': 5382} |
| `hostPssKb` | {'int': 5382} |
| `kind` | {'str': 5382} |
| `memAvailableKb` | {'int': 5382} |
| `memTotalKb` | {'int': 5382} |
| `otherPssKb` | {'int': 5382} |
| `processes` | {'int': 5382} |
| `pssFallbackProcesses` | {'int': 5382} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5382} |
| `boundedLogPssKb` | {'int': 5382} |
| `boxNodeOtherPssKb` | {'int': 5382} |
| `cookiePersistPssKb` | {'int': 5382} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5382} |
| `execDaemonWindowProcesses` | {'int': 5382} |
| `execDaemonWindowPssKb` | {'int': 5382} |
| `kind` | {'str': 5382} |
| `playwrightServerPssKb` | {'int': 5382} |
| `playwrightWorkerPssKb` | {'int': 5382} |
| `sandHostPssKb` | {'int': 5382} |
| `sessionSyncPssKb` | {'int': 5382} |
| `supervisorPssKb` | {'int': 5382} |
| `uaGovernorPssKb` | {'int': 5382} |
| `unrecognizedNodeProcesses` | {'int': 5382} |
| `unrecognizedNodePssKb` | {'int': 5382} |
| `webBotAuthPssKb` | {'int': 5382} |
| `windowRouterPssKb` | {'int': 5382} |
| `xfcePanelPssKb` | {'int': 5382} |
| `xvfbPssKb` | {'int': 5382} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1198} |
| `kind` | {'str': 1198} |
| `source` | {'str': 1198} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5382 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
