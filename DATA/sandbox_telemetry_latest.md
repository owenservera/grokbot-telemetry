# sandbox_telemetry_parse — 2026-12-21 17:53:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6778140 lines=14700
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6613 |
| `process_role_sample` | 6613 |
| `store_fuse_start` | 1462 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 6613} |
| `chromeGpuPssKb` | {'int': 6613} |
| `chromeOtherPssKb` | {'int': 6613} |
| `chromeProcesses` | {'int': 6613} |
| `chromeProfiles` | {'int': 6613} |
| `chromeRendererMaxPssKb` | {'int': 6613} |
| `chromeRendererPssKb` | {'int': 6613} |
| `chromeRenderers` | {'int': 6613} |
| `chromeTabs` | {'int': 6613} |
| `chromeTabsProbedProfiles` | {'int': 6613} |
| `chromeUtilityPssKb` | {'int': 6613} |
| `desktopPssKb` | {'int': 6613} |
| `hostPssKb` | {'int': 6613} |
| `kind` | {'str': 6613} |
| `memAvailableKb` | {'int': 6613} |
| `memTotalKb` | {'int': 6613} |
| `otherPssKb` | {'int': 6613} |
| `processes` | {'int': 6613} |
| `pssFallbackProcesses` | {'int': 6613} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6613} |
| `boundedLogPssKb` | {'int': 6613} |
| `boxNodeOtherPssKb` | {'int': 6613} |
| `cookiePersistPssKb` | {'int': 6613} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6613} |
| `execDaemonWindowProcesses` | {'int': 6613} |
| `execDaemonWindowPssKb` | {'int': 6613} |
| `kind` | {'str': 6613} |
| `playwrightServerPssKb` | {'int': 6613} |
| `playwrightWorkerPssKb` | {'int': 6613} |
| `sandHostPssKb` | {'int': 6613} |
| `sessionSyncPssKb` | {'int': 6613} |
| `supervisorPssKb` | {'int': 6613} |
| `uaGovernorPssKb` | {'int': 6613} |
| `unrecognizedNodeProcesses` | {'int': 6613} |
| `unrecognizedNodePssKb` | {'int': 6613} |
| `webBotAuthPssKb` | {'int': 6613} |
| `windowRouterPssKb` | {'int': 6613} |
| `xfcePanelPssKb` | {'int': 6613} |
| `xvfbPssKb` | {'int': 6613} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1462} |
| `kind` | {'str': 1462} |
| `source` | {'str': 1462} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6613 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
