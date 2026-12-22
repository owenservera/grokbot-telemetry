# sandbox_telemetry_parse — 2026-12-22 20:38:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7889757 lines=17114
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7697 |
| `process_role_sample` | 7697 |
| `store_fuse_start` | 1708 |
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
| `chromeBrowserPssKb` | {'int': 7697} |
| `chromeGpuPssKb` | {'int': 7697} |
| `chromeOtherPssKb` | {'int': 7697} |
| `chromeProcesses` | {'int': 7697} |
| `chromeProfiles` | {'int': 7697} |
| `chromeRendererMaxPssKb` | {'int': 7697} |
| `chromeRendererPssKb` | {'int': 7697} |
| `chromeRenderers` | {'int': 7697} |
| `chromeTabs` | {'int': 7697} |
| `chromeTabsProbedProfiles` | {'int': 7697} |
| `chromeUtilityPssKb` | {'int': 7697} |
| `desktopPssKb` | {'int': 7697} |
| `hostPssKb` | {'int': 7697} |
| `kind` | {'str': 7697} |
| `memAvailableKb` | {'int': 7697} |
| `memTotalKb` | {'int': 7697} |
| `otherPssKb` | {'int': 7697} |
| `processes` | {'int': 7697} |
| `pssFallbackProcesses` | {'int': 7697} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7697} |
| `boundedLogPssKb` | {'int': 7697} |
| `boxNodeOtherPssKb` | {'int': 7697} |
| `cookiePersistPssKb` | {'int': 7697} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7697} |
| `execDaemonWindowProcesses` | {'int': 7697} |
| `execDaemonWindowPssKb` | {'int': 7697} |
| `kind` | {'str': 7697} |
| `playwrightServerPssKb` | {'int': 7697} |
| `playwrightWorkerPssKb` | {'int': 7697} |
| `sandHostPssKb` | {'int': 7697} |
| `sessionSyncPssKb` | {'int': 7697} |
| `supervisorPssKb` | {'int': 7697} |
| `uaGovernorPssKb` | {'int': 7697} |
| `unrecognizedNodeProcesses` | {'int': 7697} |
| `unrecognizedNodePssKb` | {'int': 7697} |
| `webBotAuthPssKb` | {'int': 7697} |
| `windowRouterPssKb` | {'int': 7697} |
| `xfcePanelPssKb` | {'int': 7697} |
| `xvfbPssKb` | {'int': 7697} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1708} |
| `kind` | {'str': 1708} |
| `source` | {'str': 1708} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7697 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
