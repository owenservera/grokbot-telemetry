# sandbox_telemetry_parse — 2026-12-22 12:12:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7542184 lines=16361
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7359 |
| `process_role_sample` | 7359 |
| `store_fuse_start` | 1631 |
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
| `chromeBrowserPssKb` | {'int': 7359} |
| `chromeGpuPssKb` | {'int': 7359} |
| `chromeOtherPssKb` | {'int': 7359} |
| `chromeProcesses` | {'int': 7359} |
| `chromeProfiles` | {'int': 7359} |
| `chromeRendererMaxPssKb` | {'int': 7359} |
| `chromeRendererPssKb` | {'int': 7359} |
| `chromeRenderers` | {'int': 7359} |
| `chromeTabs` | {'int': 7359} |
| `chromeTabsProbedProfiles` | {'int': 7359} |
| `chromeUtilityPssKb` | {'int': 7359} |
| `desktopPssKb` | {'int': 7359} |
| `hostPssKb` | {'int': 7359} |
| `kind` | {'str': 7359} |
| `memAvailableKb` | {'int': 7359} |
| `memTotalKb` | {'int': 7359} |
| `otherPssKb` | {'int': 7359} |
| `processes` | {'int': 7359} |
| `pssFallbackProcesses` | {'int': 7359} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7359} |
| `boundedLogPssKb` | {'int': 7359} |
| `boxNodeOtherPssKb` | {'int': 7359} |
| `cookiePersistPssKb` | {'int': 7359} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7359} |
| `execDaemonWindowProcesses` | {'int': 7359} |
| `execDaemonWindowPssKb` | {'int': 7359} |
| `kind` | {'str': 7359} |
| `playwrightServerPssKb` | {'int': 7359} |
| `playwrightWorkerPssKb` | {'int': 7359} |
| `sandHostPssKb` | {'int': 7359} |
| `sessionSyncPssKb` | {'int': 7359} |
| `supervisorPssKb` | {'int': 7359} |
| `uaGovernorPssKb` | {'int': 7359} |
| `unrecognizedNodeProcesses` | {'int': 7359} |
| `unrecognizedNodePssKb` | {'int': 7359} |
| `webBotAuthPssKb` | {'int': 7359} |
| `windowRouterPssKb` | {'int': 7359} |
| `xfcePanelPssKb` | {'int': 7359} |
| `xvfbPssKb` | {'int': 7359} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1631} |
| `kind` | {'str': 1631} |
| `source` | {'str': 1631} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7359 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
