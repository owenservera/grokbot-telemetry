# sandbox_telemetry_parse — 2026-12-22 19:27:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7837328 lines=17001
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7646 |
| `process_role_sample` | 7646 |
| `store_fuse_start` | 1697 |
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
| `chromeBrowserPssKb` | {'int': 7646} |
| `chromeGpuPssKb` | {'int': 7646} |
| `chromeOtherPssKb` | {'int': 7646} |
| `chromeProcesses` | {'int': 7646} |
| `chromeProfiles` | {'int': 7646} |
| `chromeRendererMaxPssKb` | {'int': 7646} |
| `chromeRendererPssKb` | {'int': 7646} |
| `chromeRenderers` | {'int': 7646} |
| `chromeTabs` | {'int': 7646} |
| `chromeTabsProbedProfiles` | {'int': 7646} |
| `chromeUtilityPssKb` | {'int': 7646} |
| `desktopPssKb` | {'int': 7646} |
| `hostPssKb` | {'int': 7646} |
| `kind` | {'str': 7646} |
| `memAvailableKb` | {'int': 7646} |
| `memTotalKb` | {'int': 7646} |
| `otherPssKb` | {'int': 7646} |
| `processes` | {'int': 7646} |
| `pssFallbackProcesses` | {'int': 7646} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7646} |
| `boundedLogPssKb` | {'int': 7646} |
| `boxNodeOtherPssKb` | {'int': 7646} |
| `cookiePersistPssKb` | {'int': 7646} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7646} |
| `execDaemonWindowProcesses` | {'int': 7646} |
| `execDaemonWindowPssKb` | {'int': 7646} |
| `kind` | {'str': 7646} |
| `playwrightServerPssKb` | {'int': 7646} |
| `playwrightWorkerPssKb` | {'int': 7646} |
| `sandHostPssKb` | {'int': 7646} |
| `sessionSyncPssKb` | {'int': 7646} |
| `supervisorPssKb` | {'int': 7646} |
| `uaGovernorPssKb` | {'int': 7646} |
| `unrecognizedNodeProcesses` | {'int': 7646} |
| `unrecognizedNodePssKb` | {'int': 7646} |
| `webBotAuthPssKb` | {'int': 7646} |
| `windowRouterPssKb` | {'int': 7646} |
| `xfcePanelPssKb` | {'int': 7646} |
| `xvfbPssKb` | {'int': 7646} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1697} |
| `kind` | {'str': 1697} |
| `source` | {'str': 1697} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7646 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
