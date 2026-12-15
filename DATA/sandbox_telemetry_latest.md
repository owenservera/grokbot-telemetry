# sandbox_telemetry_parse — 2026-12-15 05:17:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2279562 lines=5005
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2225 |
| `process_role_sample` | 2225 |
| `store_fuse_start` | 547 |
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
| `chromeBrowserPssKb` | {'int': 2225} |
| `chromeGpuPssKb` | {'int': 2225} |
| `chromeOtherPssKb` | {'int': 2225} |
| `chromeProcesses` | {'int': 2225} |
| `chromeProfiles` | {'int': 2225} |
| `chromeRendererMaxPssKb` | {'int': 2225} |
| `chromeRendererPssKb` | {'int': 2225} |
| `chromeRenderers` | {'int': 2225} |
| `chromeTabs` | {'int': 2225} |
| `chromeTabsProbedProfiles` | {'int': 2225} |
| `chromeUtilityPssKb` | {'int': 2225} |
| `desktopPssKb` | {'int': 2225} |
| `hostPssKb` | {'int': 2225} |
| `kind` | {'str': 2225} |
| `memAvailableKb` | {'int': 2225} |
| `memTotalKb` | {'int': 2225} |
| `otherPssKb` | {'int': 2225} |
| `processes` | {'int': 2225} |
| `pssFallbackProcesses` | {'int': 2225} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2225} |
| `boundedLogPssKb` | {'int': 2225} |
| `boxNodeOtherPssKb` | {'int': 2225} |
| `cookiePersistPssKb` | {'int': 2225} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2225} |
| `execDaemonWindowProcesses` | {'int': 2225} |
| `execDaemonWindowPssKb` | {'int': 2225} |
| `kind` | {'str': 2225} |
| `playwrightServerPssKb` | {'int': 2225} |
| `playwrightWorkerPssKb` | {'int': 2225} |
| `sandHostPssKb` | {'int': 2225} |
| `sessionSyncPssKb` | {'int': 2225} |
| `supervisorPssKb` | {'int': 2225} |
| `uaGovernorPssKb` | {'int': 2225} |
| `unrecognizedNodeProcesses` | {'int': 2225} |
| `unrecognizedNodePssKb` | {'int': 2225} |
| `webBotAuthPssKb` | {'int': 2225} |
| `windowRouterPssKb` | {'int': 2225} |
| `xfcePanelPssKb` | {'int': 2225} |
| `xvfbPssKb` | {'int': 2225} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 547} |
| `kind` | {'str': 547} |
| `source` | {'str': 547} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2225 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
