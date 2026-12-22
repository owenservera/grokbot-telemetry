# sandbox_telemetry_parse — 2026-12-22 21:51:42 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7934205 lines=17213
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7740 |
| `process_role_sample` | 7740 |
| `store_fuse_start` | 1721 |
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
| `chromeBrowserPssKb` | {'int': 7740} |
| `chromeGpuPssKb` | {'int': 7740} |
| `chromeOtherPssKb` | {'int': 7740} |
| `chromeProcesses` | {'int': 7740} |
| `chromeProfiles` | {'int': 7740} |
| `chromeRendererMaxPssKb` | {'int': 7740} |
| `chromeRendererPssKb` | {'int': 7740} |
| `chromeRenderers` | {'int': 7740} |
| `chromeTabs` | {'int': 7740} |
| `chromeTabsProbedProfiles` | {'int': 7740} |
| `chromeUtilityPssKb` | {'int': 7740} |
| `desktopPssKb` | {'int': 7740} |
| `hostPssKb` | {'int': 7740} |
| `kind` | {'str': 7740} |
| `memAvailableKb` | {'int': 7740} |
| `memTotalKb` | {'int': 7740} |
| `otherPssKb` | {'int': 7740} |
| `processes` | {'int': 7740} |
| `pssFallbackProcesses` | {'int': 7740} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7740} |
| `boundedLogPssKb` | {'int': 7740} |
| `boxNodeOtherPssKb` | {'int': 7740} |
| `cookiePersistPssKb` | {'int': 7740} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7740} |
| `execDaemonWindowProcesses` | {'int': 7740} |
| `execDaemonWindowPssKb` | {'int': 7740} |
| `kind` | {'str': 7740} |
| `playwrightServerPssKb` | {'int': 7740} |
| `playwrightWorkerPssKb` | {'int': 7740} |
| `sandHostPssKb` | {'int': 7740} |
| `sessionSyncPssKb` | {'int': 7740} |
| `supervisorPssKb` | {'int': 7740} |
| `uaGovernorPssKb` | {'int': 7740} |
| `unrecognizedNodeProcesses` | {'int': 7740} |
| `unrecognizedNodePssKb` | {'int': 7740} |
| `webBotAuthPssKb` | {'int': 7740} |
| `windowRouterPssKb` | {'int': 7740} |
| `xfcePanelPssKb` | {'int': 7740} |
| `xvfbPssKb` | {'int': 7740} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1721} |
| `kind` | {'str': 1721} |
| `source` | {'str': 1721} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7740 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
