# sandbox_telemetry_parse — 2026-12-17 03:18:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4305648 lines=9368
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4198 |
| `process_role_sample` | 4198 |
| `store_fuse_start` | 962 |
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
| `chromeBrowserPssKb` | {'int': 4198} |
| `chromeGpuPssKb` | {'int': 4198} |
| `chromeOtherPssKb` | {'int': 4198} |
| `chromeProcesses` | {'int': 4198} |
| `chromeProfiles` | {'int': 4198} |
| `chromeRendererMaxPssKb` | {'int': 4198} |
| `chromeRendererPssKb` | {'int': 4198} |
| `chromeRenderers` | {'int': 4198} |
| `chromeTabs` | {'int': 4198} |
| `chromeTabsProbedProfiles` | {'int': 4198} |
| `chromeUtilityPssKb` | {'int': 4198} |
| `desktopPssKb` | {'int': 4198} |
| `hostPssKb` | {'int': 4198} |
| `kind` | {'str': 4198} |
| `memAvailableKb` | {'int': 4198} |
| `memTotalKb` | {'int': 4198} |
| `otherPssKb` | {'int': 4198} |
| `processes` | {'int': 4198} |
| `pssFallbackProcesses` | {'int': 4198} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4198} |
| `boundedLogPssKb` | {'int': 4198} |
| `boxNodeOtherPssKb` | {'int': 4198} |
| `cookiePersistPssKb` | {'int': 4198} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4198} |
| `execDaemonWindowProcesses` | {'int': 4198} |
| `execDaemonWindowPssKb` | {'int': 4198} |
| `kind` | {'str': 4198} |
| `playwrightServerPssKb` | {'int': 4198} |
| `playwrightWorkerPssKb` | {'int': 4198} |
| `sandHostPssKb` | {'int': 4198} |
| `sessionSyncPssKb` | {'int': 4198} |
| `supervisorPssKb` | {'int': 4198} |
| `uaGovernorPssKb` | {'int': 4198} |
| `unrecognizedNodeProcesses` | {'int': 4198} |
| `unrecognizedNodePssKb` | {'int': 4198} |
| `webBotAuthPssKb` | {'int': 4198} |
| `windowRouterPssKb` | {'int': 4198} |
| `xfcePanelPssKb` | {'int': 4198} |
| `xvfbPssKb` | {'int': 4198} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 962} |
| `kind` | {'str': 962} |
| `source` | {'str': 962} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4198 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
