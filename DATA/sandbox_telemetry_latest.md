# sandbox_telemetry_parse — 2026-12-14 17:25:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1775500 lines=3916
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1734 |
| `process_role_sample` | 1734 |
| `store_fuse_start` | 440 |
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
| `chromeBrowserPssKb` | {'int': 1734} |
| `chromeGpuPssKb` | {'int': 1734} |
| `chromeOtherPssKb` | {'int': 1734} |
| `chromeProcesses` | {'int': 1734} |
| `chromeProfiles` | {'int': 1734} |
| `chromeRendererMaxPssKb` | {'int': 1734} |
| `chromeRendererPssKb` | {'int': 1734} |
| `chromeRenderers` | {'int': 1734} |
| `chromeTabs` | {'int': 1734} |
| `chromeTabsProbedProfiles` | {'int': 1734} |
| `chromeUtilityPssKb` | {'int': 1734} |
| `desktopPssKb` | {'int': 1734} |
| `hostPssKb` | {'int': 1734} |
| `kind` | {'str': 1734} |
| `memAvailableKb` | {'int': 1734} |
| `memTotalKb` | {'int': 1734} |
| `otherPssKb` | {'int': 1734} |
| `processes` | {'int': 1734} |
| `pssFallbackProcesses` | {'int': 1734} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1734} |
| `boundedLogPssKb` | {'int': 1734} |
| `boxNodeOtherPssKb` | {'int': 1734} |
| `cookiePersistPssKb` | {'int': 1734} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1734} |
| `execDaemonWindowProcesses` | {'int': 1734} |
| `execDaemonWindowPssKb` | {'int': 1734} |
| `kind` | {'str': 1734} |
| `playwrightServerPssKb` | {'int': 1734} |
| `playwrightWorkerPssKb` | {'int': 1734} |
| `sandHostPssKb` | {'int': 1734} |
| `sessionSyncPssKb` | {'int': 1734} |
| `supervisorPssKb` | {'int': 1734} |
| `uaGovernorPssKb` | {'int': 1734} |
| `unrecognizedNodeProcesses` | {'int': 1734} |
| `unrecognizedNodePssKb` | {'int': 1734} |
| `webBotAuthPssKb` | {'int': 1734} |
| `windowRouterPssKb` | {'int': 1734} |
| `xfcePanelPssKb` | {'int': 1734} |
| `xvfbPssKb` | {'int': 1734} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 440} |
| `kind` | {'str': 440} |
| `source` | {'str': 440} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1734 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
