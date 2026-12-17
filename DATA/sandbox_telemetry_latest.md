# sandbox_telemetry_parse — 2026-12-17 14:41:25 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4840011 lines=10511
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4719 |
| `process_role_sample` | 4719 |
| `store_fuse_start` | 1063 |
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
| `chromeBrowserPssKb` | {'int': 4719} |
| `chromeGpuPssKb` | {'int': 4719} |
| `chromeOtherPssKb` | {'int': 4719} |
| `chromeProcesses` | {'int': 4719} |
| `chromeProfiles` | {'int': 4719} |
| `chromeRendererMaxPssKb` | {'int': 4719} |
| `chromeRendererPssKb` | {'int': 4719} |
| `chromeRenderers` | {'int': 4719} |
| `chromeTabs` | {'int': 4719} |
| `chromeTabsProbedProfiles` | {'int': 4719} |
| `chromeUtilityPssKb` | {'int': 4719} |
| `desktopPssKb` | {'int': 4719} |
| `hostPssKb` | {'int': 4719} |
| `kind` | {'str': 4719} |
| `memAvailableKb` | {'int': 4719} |
| `memTotalKb` | {'int': 4719} |
| `otherPssKb` | {'int': 4719} |
| `processes` | {'int': 4719} |
| `pssFallbackProcesses` | {'int': 4719} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4719} |
| `boundedLogPssKb` | {'int': 4719} |
| `boxNodeOtherPssKb` | {'int': 4719} |
| `cookiePersistPssKb` | {'int': 4719} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4719} |
| `execDaemonWindowProcesses` | {'int': 4719} |
| `execDaemonWindowPssKb` | {'int': 4719} |
| `kind` | {'str': 4719} |
| `playwrightServerPssKb` | {'int': 4719} |
| `playwrightWorkerPssKb` | {'int': 4719} |
| `sandHostPssKb` | {'int': 4719} |
| `sessionSyncPssKb` | {'int': 4719} |
| `supervisorPssKb` | {'int': 4719} |
| `uaGovernorPssKb` | {'int': 4719} |
| `unrecognizedNodeProcesses` | {'int': 4719} |
| `unrecognizedNodePssKb` | {'int': 4719} |
| `webBotAuthPssKb` | {'int': 4719} |
| `windowRouterPssKb` | {'int': 4719} |
| `xfcePanelPssKb` | {'int': 4719} |
| `xvfbPssKb` | {'int': 4719} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1063} |
| `kind` | {'str': 1063} |
| `source` | {'str': 1063} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4719 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
