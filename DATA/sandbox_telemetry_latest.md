# sandbox_telemetry_parse — 2026-12-22 06:32:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7322577 lines=15878
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7146 |
| `process_role_sample` | 7146 |
| `store_fuse_start` | 1574 |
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
| `chromeBrowserPssKb` | {'int': 7146} |
| `chromeGpuPssKb` | {'int': 7146} |
| `chromeOtherPssKb` | {'int': 7146} |
| `chromeProcesses` | {'int': 7146} |
| `chromeProfiles` | {'int': 7146} |
| `chromeRendererMaxPssKb` | {'int': 7146} |
| `chromeRendererPssKb` | {'int': 7146} |
| `chromeRenderers` | {'int': 7146} |
| `chromeTabs` | {'int': 7146} |
| `chromeTabsProbedProfiles` | {'int': 7146} |
| `chromeUtilityPssKb` | {'int': 7146} |
| `desktopPssKb` | {'int': 7146} |
| `hostPssKb` | {'int': 7146} |
| `kind` | {'str': 7146} |
| `memAvailableKb` | {'int': 7146} |
| `memTotalKb` | {'int': 7146} |
| `otherPssKb` | {'int': 7146} |
| `processes` | {'int': 7146} |
| `pssFallbackProcesses` | {'int': 7146} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7146} |
| `boundedLogPssKb` | {'int': 7146} |
| `boxNodeOtherPssKb` | {'int': 7146} |
| `cookiePersistPssKb` | {'int': 7146} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7146} |
| `execDaemonWindowProcesses` | {'int': 7146} |
| `execDaemonWindowPssKb` | {'int': 7146} |
| `kind` | {'str': 7146} |
| `playwrightServerPssKb` | {'int': 7146} |
| `playwrightWorkerPssKb` | {'int': 7146} |
| `sandHostPssKb` | {'int': 7146} |
| `sessionSyncPssKb` | {'int': 7146} |
| `supervisorPssKb` | {'int': 7146} |
| `uaGovernorPssKb` | {'int': 7146} |
| `unrecognizedNodeProcesses` | {'int': 7146} |
| `unrecognizedNodePssKb` | {'int': 7146} |
| `webBotAuthPssKb` | {'int': 7146} |
| `windowRouterPssKb` | {'int': 7146} |
| `xfcePanelPssKb` | {'int': 7146} |
| `xvfbPssKb` | {'int': 7146} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1574} |
| `kind` | {'str': 1574} |
| `source` | {'str': 1574} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7146 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
