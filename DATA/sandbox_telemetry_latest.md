# sandbox_telemetry_parse — 2026-12-15 01:41:34 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2127640 lines=4677
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2077 |
| `process_role_sample` | 2077 |
| `store_fuse_start` | 515 |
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
| `chromeBrowserPssKb` | {'int': 2077} |
| `chromeGpuPssKb` | {'int': 2077} |
| `chromeOtherPssKb` | {'int': 2077} |
| `chromeProcesses` | {'int': 2077} |
| `chromeProfiles` | {'int': 2077} |
| `chromeRendererMaxPssKb` | {'int': 2077} |
| `chromeRendererPssKb` | {'int': 2077} |
| `chromeRenderers` | {'int': 2077} |
| `chromeTabs` | {'int': 2077} |
| `chromeTabsProbedProfiles` | {'int': 2077} |
| `chromeUtilityPssKb` | {'int': 2077} |
| `desktopPssKb` | {'int': 2077} |
| `hostPssKb` | {'int': 2077} |
| `kind` | {'str': 2077} |
| `memAvailableKb` | {'int': 2077} |
| `memTotalKb` | {'int': 2077} |
| `otherPssKb` | {'int': 2077} |
| `processes` | {'int': 2077} |
| `pssFallbackProcesses` | {'int': 2077} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2077} |
| `boundedLogPssKb` | {'int': 2077} |
| `boxNodeOtherPssKb` | {'int': 2077} |
| `cookiePersistPssKb` | {'int': 2077} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2077} |
| `execDaemonWindowProcesses` | {'int': 2077} |
| `execDaemonWindowPssKb` | {'int': 2077} |
| `kind` | {'str': 2077} |
| `playwrightServerPssKb` | {'int': 2077} |
| `playwrightWorkerPssKb` | {'int': 2077} |
| `sandHostPssKb` | {'int': 2077} |
| `sessionSyncPssKb` | {'int': 2077} |
| `supervisorPssKb` | {'int': 2077} |
| `uaGovernorPssKb` | {'int': 2077} |
| `unrecognizedNodeProcesses` | {'int': 2077} |
| `unrecognizedNodePssKb` | {'int': 2077} |
| `webBotAuthPssKb` | {'int': 2077} |
| `windowRouterPssKb` | {'int': 2077} |
| `xfcePanelPssKb` | {'int': 2077} |
| `xvfbPssKb` | {'int': 2077} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 515} |
| `kind` | {'str': 515} |
| `source` | {'str': 515} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2077 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
