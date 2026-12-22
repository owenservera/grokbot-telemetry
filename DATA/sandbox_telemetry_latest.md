# sandbox_telemetry_parse — 2026-12-22 04:51:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7248116 lines=15718
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7073 |
| `process_role_sample` | 7073 |
| `store_fuse_start` | 1560 |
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
| `chromeBrowserPssKb` | {'int': 7073} |
| `chromeGpuPssKb` | {'int': 7073} |
| `chromeOtherPssKb` | {'int': 7073} |
| `chromeProcesses` | {'int': 7073} |
| `chromeProfiles` | {'int': 7073} |
| `chromeRendererMaxPssKb` | {'int': 7073} |
| `chromeRendererPssKb` | {'int': 7073} |
| `chromeRenderers` | {'int': 7073} |
| `chromeTabs` | {'int': 7073} |
| `chromeTabsProbedProfiles` | {'int': 7073} |
| `chromeUtilityPssKb` | {'int': 7073} |
| `desktopPssKb` | {'int': 7073} |
| `hostPssKb` | {'int': 7073} |
| `kind` | {'str': 7073} |
| `memAvailableKb` | {'int': 7073} |
| `memTotalKb` | {'int': 7073} |
| `otherPssKb` | {'int': 7073} |
| `processes` | {'int': 7073} |
| `pssFallbackProcesses` | {'int': 7073} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7073} |
| `boundedLogPssKb` | {'int': 7073} |
| `boxNodeOtherPssKb` | {'int': 7073} |
| `cookiePersistPssKb` | {'int': 7073} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7073} |
| `execDaemonWindowProcesses` | {'int': 7073} |
| `execDaemonWindowPssKb` | {'int': 7073} |
| `kind` | {'str': 7073} |
| `playwrightServerPssKb` | {'int': 7073} |
| `playwrightWorkerPssKb` | {'int': 7073} |
| `sandHostPssKb` | {'int': 7073} |
| `sessionSyncPssKb` | {'int': 7073} |
| `supervisorPssKb` | {'int': 7073} |
| `uaGovernorPssKb` | {'int': 7073} |
| `unrecognizedNodeProcesses` | {'int': 7073} |
| `unrecognizedNodePssKb` | {'int': 7073} |
| `webBotAuthPssKb` | {'int': 7073} |
| `windowRouterPssKb` | {'int': 7073} |
| `xfcePanelPssKb` | {'int': 7073} |
| `xvfbPssKb` | {'int': 7073} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1560} |
| `kind` | {'str': 1560} |
| `source` | {'str': 1560} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7073 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
